# Authentication

## Method

FreedomNAS uses **HTTP Basic Auth** via PAM. Credentials are validated against
the OS user database — no separate user store.

## Sending Credentials

Include an `Authorization` header on every API request:

```
Authorization: Basic <base64(username:password)>
```

JavaScript example (from `main.js`):

```javascript
const headers = { 'Content-Type': 'application/json' };
const auth = sessionStorage.getItem('fnas_auth');  // stored as btoa("user:pass")
if (auth) headers['Authorization'] = `Basic ${auth}`;

const res = await fetch('/api/users/', { method: 'GET', headers });
```

## Exempt Routes

These routes do not require authentication:

| Route | Reason |
|-------|--------|
| `GET /api/system/status` | Health check (monitoring tools) |
| `GET /api/setup/status` | First-run wizard must check state before login |
| `POST /api/setup/initialize` | First-run wizard runs before any user exists |

## Response Codes

| Code | Meaning |
|------|---------|
| `401 Unauthorized` | Missing or invalid credentials (`detail`: `Invalid credentials`) |
| `401 Unauthorized`, `detail`: `Password expired` | The right password, but a temporary one (given after a restore): PAM says it has expired, or the configuration still records `temporary_password`. It opens nothing until its owner changes it with [`/api/account/password`](users.md#post-apiaccountpassword) |
| `403 Forbidden` | The right password of an account that is not an administrator: only `/api/account/*` is open to it |
| `503 Service Unavailable` | System not initialized — complete `/setup/` first |

The WebUI handles these automatically: 401 redirects to `/auth/`, 503 redirects to `/setup/`,
403 to the [account page](../user-guide/account.md). On the sign-in page, `Password expired`
asks for a new password right away, changes it and signs in with it.

### The 401 challenge is `FreedomNAS`, not `Basic`

Every 401 carries `WWW-Authenticate: FreedomNAS`. The credentials are still
Basic, as above; only the challenge differs. A browser that sees
`WWW-Authenticate: Basic` opens its own login dialog in front of the sign-in
page, keeps the page's request waiting until the dialog is closed (so the page
never shows its error), and then sends whatever was typed there on every
request by itself, cross-site ones included. No browser acts on an unknown
scheme, so the sign-in page stays the only place credentials are entered.

API clients are unaffected: `curl -u` and most HTTP libraries send the
`Authorization` header up front and never read the challenge. A client that
waits for a `Basic` challenge before sending credentials has to be told to send
them preemptively.

## Local socket (fnas-cli)

Besides its port, the WebUI answers on a Unix socket in the edition's run
directory: `<paths.run_dir>/api.sock` (`/run/freedomnas/api.sock`,
`/var/run/freedomnas/api.sock` on FreeBSD), mode `0666`. It is the way
[fnas-cli](../user-guide/cli.md) reaches the API.

A request on the socket carries no `Authorization` header. The kernel reports
the uid of the process that opened the connection (`SO_PEERCRED` on Linux,
`LOCAL_PEERCRED` on FreeBSD); `api/serve.py` puts it in the request's scope
as `freedomnas.peer_uid`, and `deps.local_account()` turns it into the account
name. From there the checks are the ones above: an administrator gets
through, any other account gets `403` outside `/api/account/*`, a uid with no
account `401`. The temporary-password check does not apply: that account has
already logged in to the system.

Only the socket sets `freedomnas.peer_uid`: it is not a header and nothing a
client sends over the port can put it there. Without a run directory the
WebUI starts without the socket and logs a warning; `--socket PATH` on
`python3 -m api.serve` puts it elsewhere.

## First-Run Guard

Before the system is initialized (`config.is_initialized() == False`), all
authenticated API routes return 503. Page routes are always served (the
browser loads the HTML, JavaScript handles the redirect to `/setup/`).

## Session Storage

Credentials are stored in `sessionStorage` (browser session only, cleared
on tab close) — not in `localStorage` or cookies.
