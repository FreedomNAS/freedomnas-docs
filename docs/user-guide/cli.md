# Command Line (fnas-cli)

Administrators who log in over SSH, or on the console, land in **fnas-cli**:
FreedomNAS's own prompt, with commands that do what the WebUI's pages do.

```
$ ssh sarah@nas
FreedomNAS CLI: sarah on nas (artix)
Type 'help' for the commands, '!shell' for a shell, 'exit' to log out.
fnas sarah@nas> pool list
NAME   HEALTH  SIZE   USED   FREE   USED
rpool  ONLINE  222.5G  9.8G  212.7G  4%
tank   ONLINE  3.6T    1.2T  2.4T    33%
```

No password is asked again: the system already knows who logged in.

## Commands

Type `help` for the list, `help <section>` for one section. Tab completes
section and command names. Every command takes `--json`, which prints the
API's own answer instead of a table.

| Command | What it shows |
|---------|---------------|
| `system info` | Host name, edition, version, init system, uptime |
| `system health` | The state of every FreedomNAS module, as the Dashboard shows it |
| `system boot` | Boot state and automatic rollback |
| `pool list` | ZFS pools with size, use and health |
| `pool status POOL` | One pool's state, scrub or resilver, and its devices with their errors |
| `dataset list [POOL\|DATASET]` | Datasets, all of them or under one pool or dataset |
| `snapshot list [POOL\|DATASET]` | Snapshots, all of them or of one pool or dataset |
| `share list` | SMB and NFS shares |
| `user list` | The accounts FreedomNAS manages |
| `user me` (or `whoami`) | The account you are logged in as |
| `service list` | Services, running or not, and whether they start at boot |
| `network list` | Network interfaces with their state, addresses and saved settings |
| `disk list` | Disks and their SMART health |
| `update status` | Pending updates |
| `module list` | Installed and available modules |

This first version only **shows** things. Commands that change something
(create a dataset, add a share, start a service) come section by section.
Until then the WebUI or the shell does it.

## The shell is one command away

| Typed at the prompt | What happens |
|---------------------|--------------|
| `!shell` (or just `!`) | Opens the system's shell (`bash`; `sh` on FreeBSD). `exit` brings you back to fnas-cli |
| `!COMMAND` | Runs one command in the shell, e.g. `!zpool iostat -v 5`, and comes back |
| `exit`, `quit`, `logout`, Ctrl-D | Logs out |

Ctrl-C clears the line you are typing; it never logs you out.

fnas-cli never stands in the way of tools that log in to run something:

- `ssh nas 'zfs list'`, `scp`, `sftp`, `rsync` and `zfs send | ssh nas zfs receive`
  go straight to the system's shell, as if fnas-cli were not there.
- A session without a terminal (`ssh nas < script.sh`) goes to the shell too.
- If fnas-cli cannot start, or stops on an error, the shell opens in its
  place, with a message saying why.

From inside the shell, `fnas-cli pool list` runs one command and returns.

## Who gets it

- **Administrators** whose login shell is the system's default one (`bash`,
  or `sh` on FreeBSD) get fnas-cli as their login shell. It is set when the
  account is created, when it is made an administrator, and at every boot.
- An administrator who chose another shell (zsh, fish…) keeps it.
- An account that stops being an administrator gets the system's shell back.
- Other accounts are not touched.

To keep an administrator on the plain shell, set `cli: false` in their entry
under `users` in the configuration; the next boot (or reconcile) gives them
the system's shell back.

## When the WebUI is not running

fnas-cli asks the WebUI for everything, so a stopped WebUI means its
commands answer *The FreedomNAS WebUI is not answering*. The prompt and
`!shell` keep working, so the shell is there to find out why.

## How it works

fnas-cli is a client of the WebUI's API, so every command goes through the
same checks and records the same things as the button that does it on a
page. It talks to the WebUI through a Unix socket in the system's run
directory (`/run/freedomnas/api.sock`, `/var/run/freedomnas/api.sock` on
FreeBSD) instead of the network port. On that socket the kernel tells the
WebUI which account opened the connection, so no password travels and none
is stored; an account that is not an administrator is refused what only
administrators may do, exactly as on the WebUI. See
[Authentication](../api/authentication.md#local-socket-fnas-cli).

The shells come from the edition's `users` profile: `users.cli_shell` is
fnas-cli's path, `users.login_shell` the system's shell. `users.shell_register`
adds fnas-cli to `/etc/shells` and `users.shell_set` changes an account's
shell.
