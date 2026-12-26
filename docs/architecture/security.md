# Security

## No `shell=True` (except where unavoidable)

All subprocess calls use `shell=False` via `shlex.split()`. This prevents
shell injection attacks.

The only exception: profile templates that contain `|`, `>`,
`&&`, or `$()` metacharacters (e.g. `apt list --upgradable | tail`) run with
`shell=True` inside `engine._run_safe()`. This is:

- **Isolated to one function** in the engine
- **Driven by the profile template**, never by a value substituted into it
- **Protected by `_quote_kwargs()`** (see below)

## Password Protection

Passwords are never visible in the process list or log files.

| Operation | Method |
|-----------|--------|
| OS user password | `execute_with_stdin()` — piped via stdin to `chpasswd` |
| Samba password | `execute_with_stdin()` — piped via stdin to `smbpasswd` |
| Config persistence | `config.yaml` never stores plaintext passwords |

```python
# Correct — the password only ever travels on stdin
payload = engine.get_profile_value("users", "password_stdin_format")
engine.execute_with_stdin("users", "set_password_stdin",
                          payload.format(username="admin", password=pw), username="admin")

# Wrong — the password is in argv, visible in ps aux
subprocess.run(["sh", "-c", f"echo 'admin:{pw}' | chpasswd"])
```

`chpasswd` reads one `user:password` per line, so a line break in a password
would start a second line — for another account. The WebUI (`422`) and the
installer refuse line breaks and control characters in passwords, and `:` in
usernames, before any payload is built.

## Input Quoting

Every template variable is quoted with `shlex.quote()` before substitution
(`_quote_kwargs()`), so a value reaches the command as **exactly one
argument** whatever it contains — spaces, quotes, `;`, `$(…)`, `>` — on the
`shlex.split()` path and through `sh` alike. An empty value is an empty
argument. Values are refused, never cleaned: a control character (`\n`,
`\r`, NUL), or a single argument starting with `-` that the command would
read as an option, raises `CommandTranslationError`.

A variable that carries several arguments on purpose — `{devices}`,
`{package_list}`, an optional `{force}` flag — is listed under its
category's `multi_args` in the profile. Its value is split on whitespace and
each word is quoted on its own; an empty value then adds nothing.

```json
"zfs": {
  "pool_add_cache": "zpool add {pool_name} cache {devices}",
  "multi_args": ["devices", "vdev_type"]
}
```

Because the engine quotes, a placeholder must never sit inside quotes of
its own in a template: `'{path} {clients}'` would let a quote in the value
close the template's. Where a value has to be part of a larger word,
concatenate: `{path}' '{clients}'('{options}')'`, `"root=ZFS="{dataset}" rw"`.

Until 2026-09-22 values were *stripped* of `;|&$`\` instead. That left three
holes, each now covered by a test: a value with spaces became several
arguments (`tank/old -r tank`), a value containing `>` switched the command
to `shell=True` because the decision was taken on the formatted string, and
a newline in a password added a line to `chpasswd`'s input. The NFS
routes had the same flaw one level up: they wrote the export line into
`/etc/exports` themselves, so a line break in the allowed hosts added an
export of the caller's choosing. They now refuse any field with whitespace or
a control character, and go through `nfs.export_add` / `nfs.export_remove`.

## File Permissions

`config.yaml` is always written with `chmod 0o600` (owner read/write only).
The file is owned by root. No other user can read it.

## Encrypted Pool Keyslots

ZFS native encryption allows only one active key per encryption root — there
is no LUKS-style multi-keyslot mechanism built into ZFS itself. `keymgmt.py`
works around this by generating its own random 32-byte raw ZFS key (never
stored in the clear) and keeping **two independently-wrapped copies** of it in
a keyslot file outside the encrypted pool, at
`<config_dir>/keyslots/<pool>.json` (`/etc/freedomnas`, `/usr/local/etc/freedomnas`
on FreeBSD), so it is readable before the pool
unlocks. The same slots are also recorded on the pool, in the ZFS user
property `org.freedomnas:keyslots` (properties are not encrypted), so the
pool can be unlocked on another system or after the boot disk is lost —
at the cost of letting whoever holds the data disks alone attempt the
Master Passphrase offline against scrypt. The boot-time unlock uses that
copy when the system has no keyslot file for the pool (a reinstall, a restore
from the data pool, a pool brought from another NAS), then keeps it as this
system's file: before 2026-12-26 it looked only at the file, so after a
restore an encrypted data pool stayed locked even with its USB key plugged in
(found by the unmodified-image test, blocker 8). See
[Encrypted Pools](../developer/zfs.md#encrypted-pools).

| Slot | Wrapped by | Delivered via |
|------|-----------|----------------|
| `usb` | The byte content of a `freedomnas.key` file | Removable media, scanned via the `media` profile category |
| `passphrase` | The operator's Master Passphrase | TTY prompt on the edition's unlock console (`/dev/tty12`, FreeBSD `/dev/ttyv8`), tried only if no USB key matches |

Each slot has its own random salt and AES-256-GCM nonce. Wrapping derives a
key-encryption-key with `hashlib.scrypt` and encrypts/decrypts the raw key
with `cryptography.hazmat.primitives.ciphers.aead.AESGCM` (the `cryptography`
package is a required dependency — the standard library has no AES). A
tampered or mismatched slot fails authentication (`SlotUnavailableError`)
rather than silently returning a wrong key, and compromising one slot never
exposes the other slot or the pool key.

At boot, `PoolUnlocker` (invoked by `python -m freedomnas unlock-pools` from
`firstboot.sh`) tries the USB slot first and falls back to the passphrase
slot only if no USB key matches. The passphrase is asked on a console of
its own (`unlock-pools --console`: the OS profile's `system.unlock_tty`,
`/dev/tty12` on Linux, `/dev/ttyv8` on FreeBSD), which `unlock-pools` opens,
brings to the front (`system.unlock_tty_show`: `chvt 12`, `vidcontrol -s 9`;
FreeBSD's vt refuses to switch to a console nobody has opened) and leaves
again once it is done (`unlock_tty_back`); the system console says where to
type (`Alt+F12`, `Alt+F9`), for a system that cannot switch by itself (a
Debian installed before `kbd`, which brings `chvt`, joined its packages).
Until 2026-12-26 the prompt was on `/dev/console`, the console a login
prompt also reads: on Debian the keys went half to `login:` and half to the
prompt, and the pool could not be unlocked at the console. A `firstboot.sh`
whose core is older than `--console` (exit code 2) falls back to
`--tty /dev/console`. The prompt disables local echo
and retries for up to `--tty-timeout` seconds (default 300). If nobody
answers in time, `unlock-pools` **fails open**: it logs a warning and returns
non-zero, but `firstboot.sh` still boots the WebUI rather than blocking
indefinitely — the pool simply stays locked until unlocked manually.

The timeout bounds the *wait for input* itself (`select` on the tty for the
time remaining), not only the gap between attempts. Until 2026-09-18 it did
not: with nobody at the console the read never returned, and a headless
appliance with a locked pool and no USB key stopped at `unlock-pools` for
good. `test_tty_unlock_gives_up_when_nobody_answers` guards it.

**Key material.** The unwrapped raw key is never written to a file: it
reaches `zfs` only on its standard input, as bytes (`zfs load-key -L prompt`
for an unlock, `zpool create … -O keylocation=prompt` for a new pool;
`engine.execute_with_stdin` accepts bytes for it). A pipe is kernel memory,
read once; argv and the log carry only the command. Until 2026-12-26 the key
went to a `0600` file in the runtime directory, read by `-L file://…` and
then shredded: on FreeBSD that directory (`/var/run`) is on the ZFS root
disk, where a deleted file can survive in old blocks and in snapshots.
Errors carry zfs's stderr, never the key (`test_keymgmt.py` checks that the
key is in no argument and in no file).

The key stick is mounted at the storage profile's `media.key_mountpoint`,
inside the edition's `run_dir` (`/run/freedomnas/usbkey`,
`/var/run/freedomnas/usbkey` on FreeBSD), a `0700` directory; the
`freedomnas.key` file written there is written until every byte is out — a
short `write()` would leave a different key behind.

## Sessions, PAM underneath

The WebUI checks passwords with PAM, against the OS user database; it stores
none. The browser signs in once (`POST /api/auth/login`) and gets a session
kept by the server (`api/sessions.py`): the browser holds only a random token
in the cookie `fnas_session`, `HttpOnly` (no script reads it), `Secure` and
`SameSite=Strict` (no other site's page sends it), and the account's name in
`sessionStorage` for the page to show. The password never stays in the
browser. Before 2026-12-21 the page kept `user:password` in `sessionStorage`
and sent it as Basic on every request, with no end: a browser that restores
its tabs restored the sign-in too.

A session ends:

- after **15 minutes** without anything the person did. Requests a page
  sends by itself (the refresh of a status every few seconds) do not count:
  the page marks with `X-FreedomNAS-Active: 1` only the requests sent within
  a minute of a click, a key, a wheel turn or a touch, and while someone
  types into a long form it tells the server once a minute
  (`GET /api/auth/session` with that header);
- after **2 hours** in any case;
- at **Sign Out** (`POST /api/auth/logout` forgets it on the server);
- when the account's password changes (its own change, or an administrator
  setting it) or the account is removed: every session of that account
  ends;
- when the WebUI restarts: sessions live in its memory.

Values decided by Sarah on 2026-12-21. A page whose session ended goes back
to the sign-in page with "Your session ended: sign in again."

Scripts and other clients may still send `Authorization: Basic` on each
request: PAM checks it every time, with the same lockout. fnas-cli uses the
local socket instead (below).

### Authentication is not authorisation

PAM answers *who you are*, not *what you may do*. Every account that can
authenticate used to reach every endpoint — including one created only to
mount a share, which could then delete users or reboot the appliance.

`is_administrator()` closes that: the account must be in the edition's admin
group, read from `users.sudo_group` (`sudo` on Debian, `wheel` elsewhere) and
compared against `users.list_groups` (`id -nG`). `root` always passes. The
same check guards the updates WebSocket, which runs a system update as the
caller. Wrong password gives 401, right password without the group gives 403.

### Groups that give root's power

`docker` (the daemon's socket) and `kvm` (the hypervisor's device) let their
members do anything root can. They are the `admin_groups` of the containers
and virtualization package categories, and only administrators are in them:

- the administrator role adds them and taking it takes them all
  (`POST /api/users/{target}/admin`); a configuration entry does not name
  them, they come from `admin: true`;
- `POST /api/users` answers `422` when an account that is not an
  administrator asks for one;
- the reconciler takes every account of the configuration that is not an
  administrator out of them, with a warning in the log. Accounts that are
  not in the configuration (a CI runner's own user) are left alone;
- the virtual machines module puts the administrator who set it up in
  its `access_group` (`kvm` on Linux) at once, and nobody else.

The one exception is `/api/account/*`, what an account sees and does for
itself (`authenticate_account()`: PAM only): its own details, the shares it
may use, the web pages of the NAS and its own password. The WebUI sends an
account that is not an administrator to its [account page](../user-guide/account.md)
instead of refusing it.

### Guessing limit

Five failed attempts for one username inside 60 seconds lock that username
out for 5 minutes, counted in memory and reset by a successful login. The
trade-off is deliberate: whoever can reach the port can keep an administrator
locked out by failing on purpose. On a LAN appliance a five-minute wait is
the cheaper of the two risks, but it is a choice, not an oversight.

### The transport

The sign-in carries the password and every request carries the session's
token (a script's Basic credentials carry the password every time), so the
WebUI speaks TLS. `python -m freedomnas ensure-tls`
runs from `firstboot.sh` at every boot, before the reconcile (so apps that
serve HTTPS with the certificate get the current one) and once more after it
with `--names-only` (a restore may have changed the hostname; addresses the
reconcile brought up, such as the jails' bridge, wait for the next boot so
the WebUI and the apps keep presenting the same certificate). The names are
those of the hostname the configuration records (an image restored from its
pool still runs under the image's hostname until the reconcile sets it, and
apps such as the proxy take their copy of the certificate during that
reconcile), else the system's; `--hostname` overrides both. `supervisor.sh`
runs it too before every WebUI start, so an update installed without a
reboot gets the CA at once. It keeps two things in
`<config_dir>/tls`:

| File | What |
|------|------|
| `ca.pem`, `ca-key.pem` | FreedomNAS's own certificate authority (EC P-256, twenty years, `CA:TRUE`, path length 0), made once and never replaced |
| `cert.pem`, `key.pem` | the server certificate, signed by that CA, followed by the CA in the same file (EC P-256, 800 days, `serverAuth`) |

Keys are `0600`, the directory `0700`. The server certificate's SANs are the
hostname, `<hostname>.local`, `localhost`, `127.0.0.1`, `::1` and every
address of the NAS read through the network profile's interface listing
(`list_interfaces_json`, else `list_interfaces`), loopback and link-local left
out. It is issued again when a name or address is missing from it, when it
was not signed by this CA (installs from before the CA had a self-signed
certificate: they get one at the next boot) and when fewer than 90 days are
left. A changed address therefore costs nothing to whoever trusts the CA; the
WebUI serves the new certificate from the next boot. 800 days stays under the
825 that Apple devices accept for a certificate from an installed authority.

The supervisor passes `cert.pem` to uvicorn, so the WebUI answers
`https://<host>:8080`. It starts the WebUI through `api.serve`, which looks at
the first byte of every connection on port 8080 before anything reads it: a
TLS handshake goes to uvicorn as it is (the accepted socket itself, so the
WebUI still sees the client's own address), while a plain `http://` request
gets a 308 to `https://` on the same host, port and path, with a short page
linking there for clients that do not follow redirects. Nothing is ever
served over plain HTTP: the redirect carries no data and asks for no
password. The CA's certificate (never its key) is served without
credentials at `/freedomnas-ca.crt`, so a phone can download it, and the
System page shows its fingerprint to compare with what the device displays
before trusting it.

What this does and does not buy: until the CA is installed on a device, the
certificate stops anyone on the network from reading the password but does
not prove the appliance's identity. Once installed, it does, for every name
and address the NAS has. Whoever reads `ca-key.pem` (root on the NAS) can
sign certificates the devices trust: the CA is limited by nothing but its
trust on those devices, which is why it is per NAS and never shared. An
installation from before TLS existed keeps serving plain HTTP rather than
refusing to start; it gains TLS as soon as the certificate is there.

## Local Socket (fnas-cli)

The WebUI also listens on `<run_dir>/api.sock`, mode `0666`, for
[fnas-cli](../user-guide/cli.md). No password is sent there: the kernel gives
the uid of the connecting process (`SO_PEERCRED` / `LOCAL_PEERCRED`), which
only a process running as that account can present, and the WebUI applies the
same administrator check as for a signed-in browser. The uid travels in the
request's ASGI scope (`freedomnas.peer_uid`), set only by the socket's own
connection handler, so no header and nothing sent to the port can claim it.
Anyone on the machine can connect; what they may do is decided by who they
are, as on the port. See [Authentication](../api/authentication.md#local-socket-fnas-cli).

## WebSocket Terminal

The browser's session cookie goes with the WebSocket handshake, so
`/ws/updates/terminal` takes the session first; another client, which has
none, sends Basic credentials as its first frame
(`{"auth": "<base64(user:pass)>"}`), checked with PAM. Either way
`is_administrator()` decides before anything runs: no session and no frame
within 10 seconds, or bad credentials, close with `4401`, a
non-administrator with `4403`. An update that has started runs to its end
even if the session ends meanwhile. The update
then runs as that user (`su - {username}` in the profile). The terminal only
shows Topgrade output — it cannot be used as an interactive shell. See
[WebSocket Terminal](../api/websocket.md).

## Threat Model

| Threat | Mitigation |
|--------|-----------|
| Command injection via API input | `_quote_kwargs()` quotes every value into exactly one argument; shell use decided by the template |
| Password injection into `chpasswd` | Line breaks refused in passwords, `:` in usernames |
| Export injection into `/etc/exports` | NFS path, hosts and options must each be one word; the line is written by the profile's `nfs.export_add`, never by the WebUI |
| Password exposure in logs/ps | `execute_with_stdin()` for all password operations |
| Config file reading by non-root | `0o600` permissions on `config.yaml` |
| Encrypted pool key exposure | Two independently-wrapped keyslots (scrypt + AES-256-GCM), on the boot device and as a property of the pool; raw key only ever reaches zfs on its standard input, never a file |
| Unauthorized API access | Server-side sessions (15 min idle, 2 h at most) or Basic checked by PAM on all non-exempt routes; administrator group required; the session or first-frame auth on the updates WebSocket; on the local socket the kernel's peer uid instead of a password, with the same administrator check |
| Browser-cached credentials (CSRF) | The session cookie is `SameSite=Strict`, so no other site's page sends it; 401 announces `WWW-Authenticate: FreedomNAS`, which no browser answers with its own dialog, so a password never enters the browser's automatic auth cache |
| OS command hardcoding | All commands in JSON profiles — no commands in Python |
| XSS via Jinja2 | Jinja2 auto-escaping enabled (default) |
| XSS in the page scripts | `esc()` escapes quotes too; values reach click handlers through `data-*` attributes, never inline `onclick`; toasts use `textContent`. The session cookie is `HttpOnly`, so a script that got in still could not read it |
| Path traversal through the timezone | Several editions run `ln -sf /usr/share/zoneinfo/{timezone} /etc/localtime`: every part of a zone name must start with a letter and the name must be in the host's zone database, in the wizard and in `POST /api/system/timezone` |
| Option injection into `zpool` | Devices must be `/dev/...` paths and `vdev_type` one of `""`/`mirror`/`raidz1-3`: both are `multi_args`, where the engine does not refuse a leading `-` |
