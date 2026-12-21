# Storage (ZFS)

The Storage page manages ZFS pools, datasets, and snapshots.

## Pools Tab

Lists all ZFS pools as cards with their health status, a usage bar, size,
used and free space. Pool data comes from `zpool list`, plus the cache and
log devices recorded in `config.yaml`.

| Field | Description |
|-------|-------------|
| Name | Pool name (e.g. `datapool`) |
| Health | `ONLINE`, `DEGRADED`, `FAULTED`, `UNAVAIL` |
| Size | Total raw capacity |
| Used | Used space |
| Free | Available space |

The dashboard does not yet reflect pool health: check it here.

### Creating a Pool

1. Click **Create Pool** (top right of the Storage page)
2. Fill in the form:

| Field | Description |
|-------|-------------|
| **Pool Name** | A letter, then letters, digits, `_ . : -` |
| **Layout** | Single / stripe, Mirror, RAIDZ1, RAIDZ2 (default), RAIDZ3 |
| **Data Devices** | Checkbox list from `GET /api/storage/devices`; devices that carry a filesystem or are mounted are greyed out |
| **Cache device (L2ARC)** | Optional SSD read cache |
| **Log device (SLOG)** | Optional, **Advanced** level and above — only helps synchronous writes (NFS, databases) |
| **Encrypt this pool** | ZFS native encryption; asks for a **Master Passphrase** of at least 12 characters |
| **USB keys** | With encryption: the USB sticks plugged into the NAS. A `freedomnas.key` file is written onto each ticked one (what is already there stays). With one plugged in at boot the pool unlocks by itself; without, the Master Passphrase is asked on the console |

3. Tick **I understand the selected devices will be erased** and click
   **Create Pool**; a final confirmation lists the devices to be destroyed

The API call is `POST /api/storage/pools` — see
[Storage API](../api/storage.md). After the pool exists, the cache/log
devices are attached, the `<pool>/.freedomnas` dataset for the copy of the
configuration is created (mountpoint `<config_dir>/shared`, never mounted
there) and the pool is recorded in `config.yaml`.

!!! warning "Data loss"
    Everything on the selected data devices is destroyed. `-f` is never
    passed, so ZFS itself refuses a disk that already belongs to another pool.

!!! note "Encryption from the WebUI"
    Only partitions of removable USB devices are offered, and a stick must
    hold a filesystem the NAS can write (FAT32 works on every edition).
    Anyone holding a stick can unlock the pool: keep a spare away from the
    NAS. The keyslots are also recorded on the pool, so the pool can be
    imported and unlocked on another FreedomNAS — see
    [Encrypted Pools](../developer/zfs.md#encrypted-pools).

### Importing a Pool

**Import Pool** brings in a pool that already exists on an attached disk:
the data pool of another FreedomNAS, or a pool some other system made.

1. Choose the pool from the list. A pool marked **other system** was last
   used by another machine: tick the confirmation that it is not in use
   there any more.
2. Click **Check**. The pool is imported read-only for a moment and exported
   again — nothing on it changes. The report shows each dataset and where it
   would mount.
3. Adjust what the report asks for, then **Check** again:
    - **Name on this system** — needed when a pool with that name is
      already here.
    - **Mountpoint** — where the pool's own dataset mounts; the datasets
      that inherit it follow. For a pool not made by FreedomNAS, check it:
      changing it runs `zfs set mountpoint=` on the pool.
    - **Passphrase** — one field per encryption root. A wrong passphrase is
      reported here, before anything is imported.
    - **Unlock — encrypted by FreedomNAS** — for FreedomNAS's own encrypted
      pools: its **USB key plugged into this NAS**, the **freedomnas.key
      file** chosen from your computer, or its **Master Passphrase**. After
      the import this system can unlock the pool at boot like one created
      here. Its shares and users appear once it is unlocked. A pool
      encrypted with another kind of raw key can be imported, but stays
      locked.
4. For a FreedomNAS pool, its shares are listed, ticked. The users they need
   that do not exist here are listed too, each with a password field:
   passwords are never stored in the configuration, so each needs a new one.
   **Administrator, as on the other system** gives the account this
   system's administrator group; it is off unless you tick it.
5. Click **Import** and confirm.

A pool that holds another system's root — a dataset that mounts on `/` or
on `/usr`, `/etc`, `/boot` and the like — cannot be imported: it would mount
over this system's own directories. A dataset that only inherits such a
mountpoint is resolved by choosing another mountpoint for the pool.

After the import the pool is recorded in `config.yaml`, so it is imported
again at every boot. The imported pool's own configuration is kept beside
this system's copy as `.freedomnas/config.yaml.imported`.

### Exporting and Deleting a Pool

!!! info "Advanced level required"
    Visible at **Advanced** UI level and above.

Each pool card has **Export** and **Delete pool**:

- **Export** takes the pool off this system (`zpool export`). Its data stays
  on the disks and it is no longer imported at boot; **Import Pool** brings
  it back, here or on another system. An encrypted pool keeps its keyslots
  here, and a copy travels with the pool.
- **Delete pool** destroys it and everything on it (`zpool destroy`) — type
  its name to confirm. An encrypted pool's keyslots are removed, so its USB
  key opens nothing any more.

Both list the pool's datasets first. Shares on the pool go only if you tick
**Remove these shares too**, otherwise the action is refused; its snapshot
schedules are removed, and so is its entry in `config.yaml`. `-f` is never
used: if something still uses a dataset, ZFS refuses and says so.

Instead of the buttons, a card explains why a pool must stay: it is the pool
the system runs from, it holds the configuration this system is using, or a
dataset in it mounts on a system directory or through `/etc/fstab` — the same
rule as the **system** badge on the Datasets tab.

### Cache and Log Devices

!!! info "Advanced level required"
    Visible at **Advanced** UI level and above.

Each pool card lists its attached cache (L2ARC) and log (SLOG) devices, as
the pool itself reports them — also for a pool created or imported outside
the WebUI.
**Add cache or log device** opens a window: choose the role — **Cache
(L2ARC)**, an SSD used as a read cache, or **Log (SLOG)**, which only helps
synchronous writes (NFS, databases) — and the device from the list of disks
and partitions, where those already in use are greyed out — including the
small "ZFS reserved" partition ZFS leaves on every disk it was given whole. Tick **I
understand the selected device will be erased** and confirm: everything on
the device is destroyed. The **×** next to an attached device detaches it.
Neither kind holds data, so detaching loses nothing.

### Pool Details and Devices

!!! info "Advanced level required"
    Visible at **Advanced** UI level and above. At the Assisted level a pool is
    created and imported with the defaults and nothing else is shown.

**Details and devices** on a pool card opens the pool's own page:

- its state, and — when something is wrong — ZFS's own explanation of the
  problem and of what to do about it;
- the last scrub or resilver, or its progress while it runs (the page
  refreshes itself every few seconds until it is done), and how many data
  errors ZFS knows of;
- every vdev, grouped by role (data, special, dedup, log, cache, hot
  spares), with each device's state and read/write/checksum error counts.

The buttons above the tables act on the whole pool:

| Button | What it does |
|--------|--------------|
| **Start scrub** / **Pause scrub** / **Stop scrub** | Read every block and repair what a redundant copy allows |
| **Start TRIM** / **Stop TRIM** | Tell SSDs which blocks are free |
| **Clear errors** | Reset the error counters after the cause has been fixed |
| **Add vdevs** | Add data, special, dedup or spare vdevs (see below) |
| **History** | Every command ever run on the pool, newest first |

Each device has an **Actions…** menu: **Take offline** / **Bring online**,
**Replace…** (by a free disk, or by the new disk put in the same place),
**Attach a mirror…** (turns a single disk into a mirror, or adds a copy to a
mirror), **Detach** (a mirror member), **Expand to full size** (after a
smaller disk was replaced by a bigger one), **Clear errors**, and **Remove
from pool** for top-level vdevs, spares, cache and log devices. Replacing or
attaching erases the new disk and starts a resilver. When ZFS refuses — for
example removing a data vdev from a pool with RAID-Z vdevs, or detaching the
last copy of the data — its own message is shown.

**Add vdevs** lists the free disks; for each one choose **Data vdev 1–4**,
**Special (metadata)**, **Dedup table** or **Hot spare**. Data vdevs use the
layout chosen above the list; special and dedup vdevs become a mirror when
they get two or more disks. A data vdev usually cannot be removed again, so
match the redundancy of the vdevs already in the pool. The same per-disk
choice appears in **Create Pool** at the Advanced level, to create a pool with
several data vdevs and special, dedup or spare vdevs in one go; leaving every
disk on **Not used** creates the usual single-vdev pool.

**Live I/O** shows what the pool is reading and writing right now, measured
every two seconds with `zpool iostat`: a graph of the last two minutes (read
and write throughput) and a table with operations and bytes per second for
the pool and for each vdev and device. Measuring stops when you leave the
page.

!!! warning "Expert level"
    At the **Expert** level the pool page also offers **Pool properties**
    (autotrim, autoexpand, autoreplace, comment, failmode, listsnapshots,
    delegation, multihost, compatibility), **Initialize free space**,
    **Create** / **Discard checkpoint** (the whole pool can be rewound to it at
    the next import), **Upgrade features** and **New GUID**, plus **Take
    offline until reboot** for a device and internal events in the history.
    Upgrade and New GUID are refused on the pool the system boots from: the
    boot loader or the initramfs might no longer find it.

### ARC — read cache in RAM

!!! info "Advanced level required"
    Visible at **Advanced** UI level and above.

Above the pool cards, the **ARC** card shows how much RAM ZFS uses as read
cache, its current target and maximum, and the share of reads served from
RAM since boot. When a pool has a cache device, the L2ARC size and its hit
rate are shown too. A high hit rate means most reads never touch the disks.

## Datasets Tab

Lists all ZFS datasets with used, available and referenced space and their
mountpoint. Data comes from `zfs list -Hp`.

!!! note
    The creation time and size on the Snapshots tab are still shown as the
    raw numbers ZFS prints with `-p` — seconds since 1970, and bytes.

### Creating a Dataset

**Create Dataset** (every UI level) asks for:

| Field | Description |
|-------|-------------|
| **Inside** | The pool or dataset it goes in |
| **Name** | A letter or digit, then letters, digits, `_ . : -` |
| **Mountpoint** | **Inherit from the parent** (shown: parent's mountpoint + name), **This path**, or **Not mounted** |
| **compression**, **quota** | Optional; left empty they are inherited |
| **casesensitivity**, **normalization** | **Expert** level; they can only be set now, at creation. `casesensitivity=insensitive` or `mixed` suits shares used from Windows |

A mountpoint is refused when it is a system directory (`/usr`, `/etc`,
`/home`, …), something already mounted, or a directory holding files.

### Mountpoint, Rename, Delete

!!! info "Advanced level required"
    These buttons, like **Properties**, are visible at **Advanced** UI level
    and above.

- **Mountpoint** moves a dataset: inherit it from the parent again, a path,
  or not mounted. Children that inherit it move along. If shares live under
  it, **Point them at the new place** (ticked) re-creates them at the new
  path; untick it and they keep the old path — Samba drops a share whose
  directory is gone, so they stop working until you fix them.
- **Rename** gives a dataset another name within its pool; another parent
  moves it there. An inherited mountpoint moves with the name (shares can
  follow, as above); a mountpoint of its own stays. Snapshot schedules
  follow the new name.
- **Delete** destroys the dataset: type its full name to confirm. Child
  datasets and snapshots go only if you tick **Also destroy …**; shares
  under it are removed only if you tick **Remove these shares too** —
  otherwise the deletion is refused. Its snapshot schedules are removed.

Some datasets show a **system** badge and no buttons. Hover the badge for the
reason: they belong to the pool the system runs from, hold the FreedomNAS
configuration (`.freedomnas`), are mounted through `/etc/fstab` (`legacy`),
mount on a system directory such as `/home` or `/var/lib/…`, or contain a
dataset that does — moving or deleting them could leave the system unable
to start.

**Properties** edits the dataset's ZFS properties (compression, quota, …).
The catalogue comes from the edition's profile; expert-only properties
appear only at **Expert** level, and those that can only be set at creation
are not offered. A property set on the dataset itself has a **Reset** button
next to its name: it goes back to the value inherited from the parent.

### More: mount, quotas, snapshots, volumes

!!! info "Advanced level required"
    Visible at **Advanced** UI level and above; the Expert entries only at
    **Expert** level.

Each dataset that is not a system one has a **More…** menu:

- **Mount** / **Unmount** — a dataset whose mountpoint is a path. Shares on an
  unmounted dataset stop working until it is mounted again.
- **User and group quotas…** — how much each user or group uses on the
  dataset and the limit set for them; set a space limit (`50G`, `none`) and,
  at Expert level, a limit on the number of files.
- **Show snapshots** — opens the Snapshots tab filtered on the dataset.
- **Promote** (Expert, clones only) — the clone stops depending on the
  snapshot it was made from; the origin becomes a clone of it instead.
- **User properties…** (Expert) — free properties with a colon in the name,
  such as `com.example:note`, inherited by the children like any other.

- **Delegated permissions…** (Expert) — let ordinary users or groups run
  some `zfs` commands on the dataset themselves (`zfs allow`), for example
  `snapshot,send` for a backup user. Grant to **Users**, **Groups**,
  **Everyone**, **Whoever creates a dataset below** (permissions the creator
  of a new child dataset gets on it), or define a **permission set**
  (`@name`) to reuse in other grants. **Applies to** limits a grant to this
  dataset only or to the datasets below it. Beside the ticked permissions,
  more permissions, property names or `@sets` can be typed, comma separated.
  The list at the top shows what is delegated now, with **Revoke** on each
  line. Delegation works only when the pool's `delegation` property is on
  (the default).

**Create Volume** creates a zvol — a block device rather than a directory,
for virtual machines or iSCSI — inside a dataset: its size (`40G`), whether
it is thin provisioned (space taken only when written) and its block size.
A volume has no mountpoint.

## Snapshots Tab

The Snapshots tab is there at every UI level. At **Assisted** it shows the
schedules and the list of snapshots; making, rolling back or destroying a
snapshot by hand is for **Advanced** and above.

### Schedules

A schedule takes snapshots automatically — a copy of how the files were at
that moment — and deletes the old ones by itself. The **Schedules** table
lists every dataset that has one, what it keeps in plain words ("every day,
kept 1 week · every month, kept 1 year") and whether the datasets inside it
are included.

**Add Schedule** asks for the dataset and, for each of *every hour*, *every
day*, *every week* and *every month*, whether to take a snapshot and how long
to keep each one:

| | Keep each for | Proposed |
|---|---|---|
| Every hour | 6 hours, 12 hours, 1 day, 2 days, 1 week | 1 day |
| Every day | 3 days, 1 week, 2 weeks, 1 month | 1 week |
| Every week | 2 weeks, 1 month, 2 months, 3 months | 1 month |
| Every month | 3 months, 6 months, 1 year, 2 years | 1 year |

At least one must be ticked. Volumes and the `.freedomnas` configuration
datasets are never offered.

- **Assisted**: only the datasets of the data pools are offered (not the pool
  the system runs from), and a new schedule always **includes the datasets
  inside** — one schedule on `tank` protects everything in it.
- **Advanced / Expert**: every dataset is offered, and **Include the datasets
  inside it** can be unticked: then only that dataset is snapshotted, and
  each dataset inside can get a schedule of its own, with its own times.

No dataset is ever under two schedules: a dataset inside one whose schedule
includes the datasets inside is not offered (and refused by the API), and a
schedule cannot include the datasets inside while one of them has its own.

**Edit** changes the times (and, from Advanced, the choice above); **Remove**
stops the schedule. The snapshots it already took stay until you destroy
them, and snapshots made by hand are never deleted by a schedule.

Cron takes the snapshots (hourly at minute 0, daily at 00:05, weekly on
Sunday at 00:10, monthly on the 1st at 00:15). A schedule that includes the
datasets inside takes them all at the same moment under the same name and
deletes them together; see [Scheduled Work](../architecture/snapshots.md).

### Snapshot list

!!! info "Advanced level required for the actions"
    At Assisted the list is read only.

Lists all ZFS snapshots with their creation time, the space each one holds
on its own (**Used**), the size of the data it refers to (**Referenced**),
its holds and the clones made from it. The box above the table filters by
dataset or name.

Each snapshot has an **Actions…** menu:

| Action | What it does |
|--------|--------------|
| **Roll back…** | The dataset goes back to how it was at the snapshot; everything written since is lost. Snapshots taken after it are listed and destroyed too. Refused for the system's own datasets. |
| **Clone…** | A writable dataset that starts as the snapshot, in the same pool |
| **Rename…** | Another name for the snapshot, same dataset |
| **Holds…** | Add or release holds: a held snapshot cannot be destroyed |
| **Changes since…** | Every file created, modified, renamed or removed since the snapshot, compared with the dataset now or with a later snapshot |
| **Bookmark…** (Expert) | Keeps the point in time of the snapshot, as the base of an incremental send, after the snapshot is destroyed |
| **Destroy…** | Destroys it — optionally the snapshot of the same name on every child dataset too |

Tick several snapshots and **Destroy selected** destroys them one after the
other, stopping at the first that ZFS refuses (a hold, or a clone that
depends on it). At Expert level the bookmarks are listed below the
snapshots, each with a **Delete** button.

### Creating a Snapshot

!!! info "Advanced level required"
    The snapshot creation button is only visible at **Advanced** UI level and above.

1. Click **Create Snapshot** (top right of the Storage page)
2. Enter the dataset path (e.g. `datapool/documents`) and a **Snapshot Name**
3. Tick **Also every child dataset** to snapshot the children at the same moment
4. Click **Create Snapshot**

The API call: `POST /api/storage/snapshots`

```json
{
  "dataset": "datapool/documents",
  "snap_name": "pre-update-20260627"
}
```

### Snapshot Naming Convention

FreedomNAS uses this naming pattern for automatic pre-update snapshots,
taken recursively on the system's pool and every pool recorded in
`config.yaml`, so each of their datasets gets one:

```
<dataset>@pre-update-YYYYmmdd-HHMMSS
```

Scheduled snapshots are named `freedomnas-<interval>-<YYYYmmdd-HHMMSS>` — see
[Scheduled Work](../architecture/snapshots.md).

For manual snapshots, use any descriptive name: it starts with a letter or
digit and holds letters, digits and `_ . : -` — no spaces.

## Replication Tab

!!! info "Advanced level required"
    The Replication tab is visible at **Advanced** UI level and above.

Copies a snapshot with `zfs send | zfs receive` to another dataset of this NAS
— typically on a second pool used for backups — or into a stream file, and
back from one. Sending to another machine is not offered yet.

**Send a snapshot**:

1. Choose the **Snapshot** to send.
2. **Incremental from**: leave **Nothing** for a full copy, or choose an older
   snapshot (or a bookmark) of the same dataset that the target already has:
   only what changed since then is sent. **Include the snapshots in between**
   also copies every snapshot between the two.
3. **Send to** a dataset — one that does not exist yet is created by the
   transfer; the system's pool is refused — or to a stream file on a
   dataset. An existing file is never overwritten.
4. **Stream options**: **Replication stream** takes the children,
   properties, snapshots and clones along; **Raw** keeps encrypted data
   encrypted, so the copy needs no key; **Compressed** and **Large blocks**
   (ticked) send the blocks as they are on disk. Expert level adds embedded
   data, properties, holds and skipping missing snapshots.
5. **Receiving side**: by default what arrives is not mounted, the transfer
   can be resumed if it stops, and the mountpoint is not copied, so the copy
   never mounts over the original. At Expert level, **Roll the target back
   if it changed (-F)** lets an incremental land on a target that was
   modified — destroying what the source does not have.
6. **Estimate size** tells how much will be sent; **Start** begins.

**Transfers** lists every transfer since the WebUI started, with its
progress, speed and — when it failed — ZFS's message. **Cancel** stops a
running one. A resumable transfer that stopped (cancelled, or the NAS was
restarted) appears under **Interrupted receives**: **Resume** continues
from where it stopped, **Discard** throws away what was received.

**Receive from a stream file** loads a file written by **A stream file** into
a dataset.

## Events Tab

!!! warning "Expert level required"
    The Events tab is visible at the **Expert** UI level only.

The ZFS event log (`zpool events`): what the ZFS kernel module reported since
boot — pools imported or changed, scrubs and resilvers started and finished,
device errors and checksum problems — newest first. Click an event to see
all its fields. Error reports are shown in red.

- **Filter** searches the event names and their fields.
- **Errors only** keeps the error reports.
- **Hide command history** (ticked by default) leaves out the
  `history_event` entries, one for every `zpool`/`zfs` command run, which
  would otherwise fill the list.
- **Clear all** empties the log for every pool. Use it after a problem has
  been fixed, to see whether new errors show up.

The log lives in kernel memory: it starts empty after a reboot.

## Disks Tab

The health of every disk in the system, read with `smartctl` (from
`smartmontools`, installed with FreedomNAS on every edition) — the pools tab
says whether ZFS is happy, this one says whether the hardware under it is.

Each disk gets one verdict:

| Badge | Meaning |
|-------|---------|
| **OK** | SMART reports nothing worrying |
| **Attention** | Signs of wear: reallocated, pending or unreadable sectors, errors the disk could not correct, transfer (CRC) errors — often a bad cable — entries in the disk's error log, a failed last self-test, or a worn NVMe |
| **Failing** | The disk's own SMART check fails, an attribute is below its failure threshold, or an NVMe raises a critical warning or runs out of spare capacity |
| **Asleep** | The disk is in standby; FreedomNAS does not wake it up just to read it |
| **No SMART data** | The disk, or the USB adapter it sits behind, does not report SMART |

Every level shows the verdict, model, size, serial, the pool the disk
belongs to, its temperature and how many hours it has been powered on, with
a plain hint when a disk needs attention.

*Advanced level* adds why the verdict is what it is, the last self-test,
and a **Short self-test** button (about two minutes; the disk stays usable).

*Expert level* adds a **Long self-test** (reads the whole surface, can take
hours) and the full table of SMART attributes with the number of errors in
the disk's log.

### smartd

Besides the tab, `smartd` (from the same package) runs on every edition from
installation on and checks every disk it finds every 30 minutes, without
waking a disk in standby. It keeps running on a machine with no SMART disk
(`-q never`), and on Debian and Arch it does not start inside a virtual
machine (their units say `ConditionVirtualization=no`). What it finds goes to
the system log. Its configuration is FreedomNAS's own, `smartd.conf` in the
configuration directory (`/etc/freedomnas`, FreeBSD
`/usr/local/etc/freedomnas`), so no package's configuration file is touched:
each edition passes it with `-c` (Debian a systemd drop-in for
`smartmontools.service`, Arch and Artix `/etc/conf.d/smartd`, Gentoo
`/etc/conf.d/smartd`, FreeBSD `/usr/local/etc/rc.conf.d/smartd`, Void its own
`/etc/sv/smartd/run`, kept across updates by `noextract` in
`/etc/xbps.d/20-freedomnas-smartd.conf`). Artix's smartmontools has no
service script for any init: `smartmontools-openrc`, `-dinit`, `-runit` and
`-s6` come from the FreedomNAS repository (freedomnas-arch).

When smartd finds a problem it runs `smartd-warning`, next to `smartd.conf`,
which runs every executable in `smartd-warning.d/` with smartd's `SMARTD_*`
variables set (`SMARTD_DEVICE`, `SMARTD_DEVICEINFO` with model and serial,
`SMARTD_FAILTYPE`, `SMARTD_MESSAGE`, `SMARTD_SUBJECT`, …; see
`smartd.conf(5)`). That directory is where a module that reports disk
problems puts its script; a script that fails is logged (`smartd-warning`)
and the others still run. FreedomNAS itself puts nothing there yet.

Systems installed before 2026-12-21 do not get smartd with an update: enable
it on the Services page after writing these files by hand.

If `smartmontools` is missing — a system installed before it was added —
the tab says so instead of failing. The API is described in
[Storage API](../api/storage.md#get-apistoragedisks).

## ZFS Best Practices

- **Device names may change**: the Create Pool form lists disks as
  `/dev/sdX`, and ZFS finds its disks by their labels, so a pool still
  imports when the names move. From the shell, prefer `/dev/disk/by-id/`
- **Use compression**: `lz4` is the recommended default (fast, transparent)
- **Set `ashift=12`** for modern drives (4K sector alignment)
- **For redundancy**: mirror (2 drives) or RAIDZ2 (4+ drives)
- **No separate boot pool**: there is no `bpool` — that existed only for GRUB
  compatibility and was removed when the boot chain moved to a dracut UKI.
  `rpool` alone holds both the OS and its boot environments

!!! tip
    **Create ZFS snapshot before updating** (Updates → Configure) snapshots
    the system's pool and your data pools, recursively, before `topgrade`
    runs — see [Updates](updates.md#pre-update-snapshots).
