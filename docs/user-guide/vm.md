# Virtual machines

Other operating systems running on the NAS, with the community module
**Virtual machines** (package `freedomnas-module-vm`): QEMU on every edition,
with KVM on Linux and NVMM on FreeBSD. The page is at the Advanced level.

!!! danger "Development channel only"
    The module is published in the `dev` package repositories of every edition,
    so the [Plugins page](plugins.md) offers it on systems that follow `dev`. It
    is not in the stable repositories yet: it stays out of them until it is
    stable and works fully. Its source is the `freedomnas-vm` git repository.

!!! warning "Still in development"
    There is no passthrough yet. Windows 11 has been installed and used on
    FreeBSD; on a mechanical disk it is very slow.

## Set up

Choose the pool that keeps the machines and press **Set up**. The module's package
has already brought QEMU and its UEFI firmware; Set up installs whatever is
missing. It creates the
`<pool>/vm` dataset. On a pool mounted nowhere (mountpoint `none` or `legacy`)
the dataset is mounted under `/var/lib/freedomnas/data/<pool>/vm`
(`/var/db/freedomnas/data/<pool>/vm` on FreeBSD) instead. If the processor's
virtualization is off, the page says so: turn on VT-x or AMD-V in the firmware
settings.

Every administrator joins the group that owns the accelerator: `kvm`
(`/dev/kvm`) on Linux, `nvmm` (`/dev/nvmm`) on FreeBSD. No other account may,
because it gives access to the hypervisor. Log out and back in first, also
over SSH: a session keeps the groups it started with. The WebUI does not need
this.

## Machines

**New** asks for a name, processors, memory, a disk and a network. A disk is a
sparse zvol, so it uses space only as the machine writes to it. It can also take
an install image: the machine then starts from it at once, or, with **Customize
the hardware before installing**, stays off with its **Hardware** tab open and a
button that starts the installation once you are done.

Select a machine for its **Summary** and **Hardware**:

| Action | What it does |
|--------|--------------|
| **Start** | Starts the machine, and from now on it starts with the NAS |
| **Shut down** | Asks the guest to shut down, and from now on it stays off at boot |
| **Power off** | Stops it at once, like pulling the plug, and from now on it stays off at boot |
| **Remove** | Removes a stopped machine; its disks stay unless you tick the box |

While a machine told to shut down still runs, the page shows **Stopping…**. Some
systems ignore the request: use **Power off** then.

A new machine with the name of a removed one uses its kept disks again.

## Hardware

The **Hardware** tab edits what the machine is made of, like virt-manager. Changes
are kept while the page refreshes, until you press **Save** or **Undo changes**.

| Part | Choices |
|------|---------|
| Processors and memory | Any number the NAS has |
| Firmware | UEFI or BIOS |
| Chipset | `pc` (i440FX) or `q35` |
| Video | VGA or virtio |
| Boot | From the disks, or from the CD drives first |
| CD drives | Up to two, each with an install image or empty |
| Disks | virtio or SATA (up to six), added, grown, or removed |
| Networks | virtio or Intel e1000e, on any bridge, added or removed |

A disk only grows. A disk taken out of a stopped machine can also be destroyed
with its data; otherwise it stays on the pool. A running machine keeps its old
hardware until it is off: the page shows that changes are pending, and the next
**Start** uses them.

Windows has no virtio drivers of its own: choose SATA and e1000e to install it
without, or use the VirtIO drivers below.

## Install images

**Install images** lists the `.iso` files on the pool, in `<pool>/vm/.iso`. Upload
one from your computer, or give an address and the NAS fetches it itself, which is
quicker for a large image.

An image whose label is a Windows one is marked **(Windows)**. When it is chosen,
the page offers the **VirtIO drivers**: it downloads the latest `virtio-win.iso`
from Red Hat's Fedora people site (the only place it is published) and puts it in
the second CD drive, so the Windows setup can load the drivers from there. The
Windows image itself is never changed. An image in a machine's CD drive cannot be
removed.

On a stopped machine, choose an image and press **Start from image**. The image
stays attached while the machine runs, also across restarts from inside the guest;
the next **Start** after the machine has been off goes to the disks. Like
**Start**, it also makes the machine start with the NAS from then on.

## Console

The **Console** tab shows the machine's screen in the browser, with **Ctrl+Alt+Del**
and **Full screen**. It opens no port on the network: the machine's VNC listens on
the NAS only and the WebUI bridges to it, after asking for your credentials.

After **Start from image** the console connects by itself.

A machine that FreedomNAS did not create is listed, but you manage it with the
hypervisor's own tools.

## Moving between editions

The configuration keeps what a machine is, never how a hypervisor runs it, and
every edition gives it the same hardware: UEFI, virtio disks and networks in the
same PCI slots, plain VGA, one serial port, and the same uuid and MAC addresses.
Disks are raw zvols on the pool, with no conversion.

So a machine is rebuilt when its pool comes back on another edition. Keep in mind:

- Every edition turns the same choices (firmware, chipset, buses, models) into the
  same hardware, so a machine keeps them when it moves.
- The firmware's boot entries stay behind, so the guest must also boot through
  the fallback path `\EFI\BOOT\BOOTX64.EFI`.
- A few virtual chipset details still differ, and Windows may notice.

An installed Debian guest has moved from FreeBSD to Artix this way and booted
unchanged. The way back, and Windows guests, have not been tested yet.
