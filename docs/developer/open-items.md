# Open Items

What is still open across the FreedomNAS repositories: work agreed and not
finished, things done but not yet tested where they matter, known limitations,
and ideas not started. Finished work is not listed here; it is in the git
history of each repository.

*Last reviewed: 2026-12-08.* Features are frozen until 1.0: only the release blockers are worked on; containers and proxy are part of 1.0, the VM module is not.

## Next up

| Item | Notes |
|------|-------|
| Installer restore on real hardware | Install from the live ISO with a data pool attached; expected result: configuration restored, modules installed in the chroot, 0 failures at first boot. The publish workflows of 2026-11-02 succeeded on Debian, Arch, Void and FreeBSD, and the Debian registry has a core that includes `069047c`. The fix that adds `samba-cifs` and `acl` to the restored features was not retested in a VM either. |
| Image build with the latest changes | The last complete image build is from 2026-10-29, before pkgbase and the supervisor running apart from cron. Run the CI build, then test its images. |
| Unmodified dev image test | Boot the newest dev Debian image, unmodified, against a data pool with apps; expected: 0 failures. |
| Supervisor apart from cron | Verified in VMs on Debian, FreeBSD and Artix with dinit, on UEFI. Not tested on OpenRC, runit, s6 or the test box. |
| Cancelled image builds | Cancelling an image build job can leave its root processes running on the self-hosted runner, which then keeps other jobs waiting. `ci/stop-leftovers.sh` cleans up only when the next job starts, so a way to end the build with its job is still needed. |
| fnas-cli on the test box | fnas-cli (2026-12-04) makes its commands from the API's OpenAPI schema, modules' routes included ([Commands from the API](cli-commands.md)); verified in QEMU on Debian and FreeBSD dev images, with the proxy module. Not yet on the test box, nor with the containers and vm modules installed. Routes take an untyped JSON body, so `help` cannot list a route's `key=value` fields: typed request models would let it. |
| Test box on packages again | The test box runs dev trees copied over the installed packages. The next `pacman -Syu` there needs `--overwrite '/usr/lib/freedomnas/*'`. |

## Found by the codebase check (2026-11-01)

The check found no broken references. Test suites: core 703, WebUI 535,
containers 224 and proxy 80 tests pass, and the installer dry run passes for
every edition (Artix with s6 too). Every literal profile command called from
Python exists in every edition that can reach it, with all its placeholders
passed. All profile shell commands pass `sh -n`. The WebUI pages only call API
routes that exist, and use HTML ids and handlers that are defined. Core
functions used by the WebUI and modules exist, as do CLI subcommands and
options used by scripts and profiles. Config keys are written where they are
read. Packaging declares the same dependencies and copies every core file on
all editions. shellcheck finds no errors.

Fixed the same day: snapshot schedules on the Snapshots tab (they had an API
but no page), Pi-hole's DNS address now honoured on FreeBSD too, the module
template shows `links()`, `prepare()` and `after`, and the stale descriptions
and unused names are gone.

| Item | Notes |
|------|-------|
| Pi-hole fix on existing FreeBSD installs | Reaches them with the next FreeBSD publish of `freedomnas-module-containers` followed by the app's **Update** (reinstall from the catalogue). |
| Installer tests | `freedomnas-installer/tests` has only `dryrun_smoke.py` (a script, not pytest), so `pytest` there runs nothing. |

## Restore and edition switch

| Item | Notes |
|------|-------|
| Data newer than code | The reconciler never overwrites a differing identity copy and snapshots the data pool's `.freedomnas` before applying it, but there is no format/version check of the stored configuration against the running code yet (update FreedomNAS first, or hold the sections it does not know). |
| SSH right after the restore wizard | Once, the first SSH login right after the wizard was refused and worked later. Probably a fluke; recheck on the next restore. |
| Package-manager updates without a snapshot | A raw `pacman -Syu` (not through the WebUI) takes no pre-update root snapshot, so an automatic rollback can only restore the UKI. |
| Restore source probe | The installer's probe (`StateWriter.find_restorable` in `lib/state_installer.py`) may still offer another installation's root pool as a restore source; boot and sync already skip foreign root pools. |
| Forged or wrong CA in the copy | A CA stored in the data pool copy is restored as it is; a wrong one can only be recovered from older snapshots. Known limitation. |
| Cosmetic log lines | First edition move logs a harmless `containers.apps.vaultwarden.down` failure (compose file missing before the reinstall). When the hostname changes during a boot, Caddy's certificate copy keeps the old names until the next boot. |

## Containers module

| Item | Notes |
|------|-------|
| Release pinning on Linux | Pinned catalogue releases were verified on FreeBSD only; check on Debian with the pinned tags, including the MariaDB auto-upgrade of an existing Nextcloud. |
| FreeBSD side of the move hook | The Nextcloud move hook (`freedomnas-move.sh`) was not tested live moving an app from Linux to FreeBSD. |
| AppJail log datasets | Removing an app on FreeBSD leaves its AppJail log datasets behind. |
| Nextcloud shares | The group shares Nextcloud mounts are chosen at install; a share created later needs a reinstall on kept data. |
| Plugins page | Live install/remove from the Plugins page untested on Debian, Void, Gentoo and FreeBSD. Removing a module leaves `modules/<id>/__pycache__`; the banner says "FreedomNAS was updated." also after a module install. |

## Virtual machines module

`freedomnas-module-vm`: QEMU on every edition through the module's `bin/freedomnas-qemu-vm`, with KVM on Linux (since 2026-11-30; libvirt before) and NVMM on FreeBSD (since 2026-11-25; vm-bhyve before). Published in the `dev` repositories of every edition since 2026-11-30 (repository renamed `freedomnas-vm`, like the other modules; package `freedomnas-module-vm`). Machines come from
a neutral record, with the same hardware and identity on every edition, on raw
zvols. The page lists them, with Summary, Hardware and Console; images are
uploaded or fetched, and a machine starts from one once. The same Alpine guest saw
the same uuid, MAC and PCI slots on bhyve and on KVM. Set up from the page and install
images have run live on FreeBSD only, where Debian 13 was installed
from the page through the console (keyboard, network, boot from disk and Shut down
all work). On 2026-11-05 the pool carried that guest from FreeBSD to Artix with dinit:
it boots unchanged on KVM, with the same uuid, MAC, address and PCI slots, its login
screen in the console, Shut down, and back up after the box restarts.

| Item | Notes |
|------|-------|
| Publish the packages | In the `dev` repositories of every edition since 2026-11-30; not in the stable ones before the module is stable and works fully. |
| Linux run | QEMU with KVM (2026-11-30): the script and the Gentoo profile's definition booted Alpine with OVMF on real hardware (Sarah's PC, no network card). Not tried yet on a Linux NAS: Set up from the page, taps on the bridge, the other editions' OVMF paths (taken from their packages' file lists). Machines that libvirt defined before stay in libvirt, unused. |
| Shut down on Alpine | Shut down works on installed Debian (2026-11-05, clean poweroff in its journal). A live Alpine guest ignored it even with acpid and its button driver running, cause not found; the page shows Stopping… and offers Power off. |
| Move between editions | FreeBSD to Artix done with Debian. Not done: Artix back to FreeBSD with the same guest, Windows guests. |
| Hardware editing | Since 2026-11-30 the Hardware tab edits processors, memory, firmware, chipset, video, boot order, two CD drives, disks (virtio/SATA, grow only) and networks (virtio/e1000e), with Customize before install and the VirtIO drivers download for Windows images. Verified on box .200 (Debian) through the API: q35/BIOS/SATA/e1000e boot, pending changes, refused shrink, two CDs with a SATA disk. The page itself still needs Sarah's check; Windows install not tried yet. |
| Disks on another pool | Windows 11 installed on box .200 on 2026-11-30 (SATA disk, e1000e), but slow: the pool is on hard disks. Later: let a machine (or each disk) live on a pool other than the one chosen at Set up, e.g. an SSD or NVMe pool. |
| Interface name in the guest | The same slot was `enp0s5` on bhyve and `ens5` on KVM; not checked again with QEMU on FreeBSD. NetworkManager's automatic connection follows; a guest with a configuration tied to the name would lose its network. |
| Rest of the page | The Passthrough, Options and Snapshots tabs (hardware editing done 2026-11-30). |
| Install more systems | Debian's text installer works from the page; its graphical one drew but failed to write, and it took several tries, cause not looked at. Windows is untried and needs a second image for the virtio drivers. Accented keys in the console are not checked. |
| NVMM packages | Published in pkg-15-dev since 2026-11-25: `freedomnas-nvmm` (port sysutils/freedomnas-nvmm, from the FreedomNAS/freebsd-nvmm tag) and `qemu-nox11` (port emulators/qemu with the NVMM patches, x86 targets only, with pixman and VNC), verified on box .200 (UEFI guest, VNC, NVMM). 0.2.0 (2026-11-30) adds the AMD SVM backend, verified on the ASUS AIO (Ryzen 7 3700U): Alpine and Devuan guests under QEMU. 0.3.0 (2026-11-30) adds PCI passthrough (see below); the qemu port builds `nvmm-pci-passthru` and needs `freedomnas-nvmm>=0.3.0`. Every change to freebsd-nvmm needs a new tag and the port's distinfo. Systems installed before then have no `priority` in `FreedomNAS.conf`: add `priority: 10` by hand, or Set up can install FreeBSD's `qemu-nox11`, which has no NVMM. |
| IOMMU passthrough | FreeBSD: working in freebsd-nvmm 0.3.0 (PORTING.md section 16): bhyve's VT-d/AMD-Vi and ppt in nvmm.ko, BARs and MSI/MSI-X, QEMU `-device nvmm-pci-passthru,host=BB:DD.F`. Verified on the ASUS (AMD-Vi): an xHCI controller in a Linux guest, on pc and q35 (root bus and pcie-root-port), stick read with the host's checksum. Needs `nvmm_load="YES"`, `pptdevs` and on AMD `hw.nvmm.amdvi.enable=1` in `loader.conf`. VT-d verified 2026-12-01 on box .200 (i5-4440): the onboard Intel I217 (MSI only) in an Alpine guest on pc and on q35 behind a pcie-root-port, driver up, link up, host and guest interrupts 28/27, no DMAR faults, domain released on exit. On q35 behind the root port the guest sees 256 bytes of config space, not PCIe's 4096. Not yet: legacy INTx, the VM module's tab. `pptdevs` names bus/slot/function, and bus numbers move with the cards present (2026-12-01 on .200: without the NVMe the JMB585 went from 4:0:0 to 3:0:0 and re0 from 3:0:0 to 2:0:0): the tab must keep vendor/device next to the address and check them at boot, or a missing card hands the network card to ppt. Linux: VFIO, not started. |
| Network on Linux when a machine starts | Measured on Artix: 0 of 200 pings to the NAS lost during a start; not measured on other editions or at a stop. |

## Reverse proxy module

| Item | Notes |
|------|-------|
| Linux service in restored FreeBSD | A configuration restored on FreeBSD from Linux keeps `services.dockerd`, and accounts keep the `docker` group, which now gives a warning at every reconcile. |
| Let's Encrypt with a real domain | Tested only with Pebble; needs a real domain and a DNS provider token. |
| Names for apps with their own HTTPS | Vaultwarden and Pi-hole have no name yet (site with an HTTPS upstream). |
| Public resolver warning | Warning in the Names card when a public resolver sits beside the Pi-hole in the DNS list (offered, not done). |
| Pi-hole DHCP | Needs the app on the LAN itself (VNET jail on the bridge, or Docker host network); broadcast never passes NAT or the proxy. |
| Home Assistant on FreeBSD | Maybe through the Linuxulator. |
| Names on Arch and Gentoo | Names and low ports not tested live there. |

## Pi-hole on FreeBSD

| Item | Notes |
|------|-------|
| New port versions | Check that `pihole-ftl 6.8_3` and `pihole 6.5_4` reached `15-dev` with the next FreeBSD publish. |
| Next FTL release | Patches for upstream's development branch are kept in `freedomnas-freebsd` `ports/dns/*/next/` (refresh with `bin/update-pihole.sh ftl|core next`). No upstream pull request for now. |

## Packaging, CI and docs build

| Item | Notes |
|------|-------|
| `follow-lts` series change | The nightly runs work (2026-10-31: overlay auto-bump of topgrade-bin, arch-install-scripts and Zensical; `follow-lts` moved the kernel to 6.18.60 with OpenZFS 2.4.4). The path that moves to a new LTS series has never run. |
| Zensical everywhere | The overlay builds the docs with Zensical; deb, Arch, Void, FreeBSD and the image builder still use MkDocs. Deferred to 2027 (Material for MkDocs is supported until then). |
| Notify workflows | Actions are disabled on core, WebUI and profiles, so `notify-*` workflows never run: enable them (with secrets) or drop them. |
| Debian sudoers on existing installs | The `DEBIAN_FRONTEND` `env_keep` line reaches only new installs; existing ones keep the debconf warnings. |
| Debian repository package | The installer could install `freedomnas-repository` instead of writing the APT source itself. |
| Kernel in `main` | The Debian kernel and zfsutils were last published to `trixie dev`; check that `main` gets them for release installs. |
| Leftovers in the image builder | `common/zfs-layout.sh`, `partition.sh` and `freebsd/guest/build-in-guest.sh` are unused and still say `rpool`. |
| Arch/Artix dracut hook | The stock `90-dracut-install.hook` also builds an initramfs for every kernel (harmless error for kernels without ZFS); maybe mask it. |
| Installer smoke test | `tests/dryrun_smoke.py` needs `PYTHONPATH` pointing at a directory with `freedomnas` → `freedomnas-core`. |
| ZFS and Linux licensing | Decision on distributing images with ZFS and Linux together. |

## Networking

| Item | Notes |
|------|-------|
| Untested live | FreeBSD `lagg`; WireGuard on Debian and Arch. |
| VPN to LAN | Reaching the LAN through the WireGuard VPN is not offered. |
| Existing installs | `wireguard-tools` and `qrencode` must be installed by hand on installs older than the networking work (overlay and Arch packages not updated). |
| New bridge drops the network (FreeBSD) | 2026-11-26 on box .200: creating `fnas_bridge2` (free port, DHCP) from the page restarted the whole network, `fnas_bridge1` included; the checkpoint put it back. Adding a bridge should not touch the ones in use. |
| Ports of an existing bridge from the page | No way in the WebUI, Expert included, to add a port to an existing bridge; done by hand in config.yaml on box .200 (fnas_lan1 into fnas_bridge1). |
| Missing bridge port drops the bridge (FreeBSD) | 2026-11-30 on box .200: with em0 (fnas_lan1) taken by ppt, `ifconfig_fnas_bridge1="inet … addm fnas_lan2 addm fnas_lan1"` stopped at the missing port and the bridge came up without its address: box up, no network. A port that is not there must not cost the bridge its address (and the passthrough tab must take a claimed card out of its bridge). Also: a card removed by hand only in the root pool's config.yaml comes back at boot from the data pool's copy. Deleting a bridge from the page leaves its ports with neither `master` nor `config`, and the reconciler reads `entry["config"]` for every card without a master: a KeyError at the next reconcile if the card is there (2026-12-01 on .200 the card was taken out of the state instead). |
| Existing FreeBSD rc.conf | Before profiles 9d3755d a second bridge or bond port lost its keyword (`addm a b`): check `ifconfig_<bridge>` on FreeBSD installs with two ports. |

## Storage and boot

| Item | Notes |
|------|-------|
| FreeBSD ZFS views | `zpool status -j`, ARC statistics, `zfs allow`, events and live I/O unverified on FreeBSD. |
| FreeBSD kernel check | `bootloader.kernel_installed` (reboot notice) not tested live. |
| FreeBSD updates on the box | Updates into a boot environment (trial start, rollback after a panic, Previous systems) were verified in a FreeBSD 15.1 VM on 2026-11-01; not yet on the real box. Existing installs drop the fixed `vfs.root.mountfrom` from `loader.conf` at the first boot with the new core. |
| pkgbase on FreeBSD | Done on 2026-11-01: the installer and the live ISO install the base system from `FreeBSD-base`, and updates convert an older install inside the boot environment copy, then run one `pkg upgrade`. Verified in the FreeBSD 15.1 VM (conversion, trial start, a second update with nothing to do, installer bootstrap), and with a full local build: the live ISO built by `freebsd/live.sh`, then an unattended install from it with `common/vm-install.sh` that boots on UEFI as 15.1-p6 with the base system as packages and the WebUI waiting for its setup. Not yet verified: the CI build, and the box. A minor release upgrade (15.1 to 15.2) is not offered by the WebUI, as before. |
| Init coverage | `list_all` / `is_running` untested on real s6 and systemd systems. |
| Two FreeBSD disks | The GPT label `efiboot` used in `fstab` would clash with a second FreeBSD disk. |
| ESP on another disk | Installer choice of the bootloader target, for boards that cannot boot NVMe on PCIe. |
| Wipe disk | "Wipe disk" in pool creation, Advanced level only. |
| SMART alerts | Notifications from `smartd` (it runs on every edition and calls the scripts in `smartd-warning.d`, see the user guide's Disks tab; nothing is put there yet). |
| Remote replication | Replication over SSH to another NAS (only local replication exists). |
| Ideas | Initramfs importing the root pool by GUID instead of by name; installer proposing `<edition>pool` as the default pool name; `vfs.mountroot.timeout` for slow USB on FreeBSD. |

## Not started (roadmap ideas)

- Virtualization module: QEMU on every edition (KVM on Linux, NVMM on FreeBSD), with device passthrough. Starts after the open items above.
- Active Directory / LDAP.
- Cloud sync and remote encrypted backups.
- Profile packages split per distribution and init system.
- ARM64 editions (Debian and FreeBSD only).
- Template repository for community-run editions.
- Fedora / Rocky / Alma through the installer's rootfs-tarball method.
