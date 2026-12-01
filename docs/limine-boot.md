# Limine as the boot menu (design; GRUB stays until the J413 rows pass)

Org decision: Limine on every Mac. This is the plan for alarm-aurora; the J413 proof rows come first
and decide the open points below.

## What changes

- **aurora-boot** depends on `limine` instead of `grub`. During the migration window it depends on both.
- **Kernel command line**: the GRUB drop-ins carry logic, not just values. `40-aurora-console.cfg` adds
  `plymouth.ignore-serial-consoles`, `45-aurora-mte.cfg` adds `arm64.nomte` on a SoC whose devicetree says
  `apple,t8142`, and linux-aurora's `50-aurora-user4k.cfg` adds `user4k=on`. They move to
  `/etc/kernel/cmdline.d/*.conf` fragments (one argument list each), read in order by the generator below.
  The T8142 test stays a devicetree property check, as now.
- **`aurora-limine-update`** (new, `/usr/libexec/aurora/`), run by `95-aurora-limine.hook` on the same
  triggers as `95-aurora-grub.hook` today (kernel vmlinuz, the cmdline fragments, `limine` itself):
  - Limine reads only FAT, so each installed kernel's Image and initramfs is copied to `ESP/aurora/<release>/`.
    Only the newest two releases are kept, which fits a 500 MB ESP (each pair is about 60 MB).
  - It writes `ESP/EFI/limine/limine.conf`: an entry per kept release, newest first and default, with no
    `dtb_path`, so the devicetree is the one Aura and U-Boot hand over, fixups included.
  - It installs or refreshes `ESP/EFI/limine/BOOTAA64.EFI` from `/usr/share/limine`, then syncs, unmounts the
    ESP if it mounted it, and clears the FAT dirty bit (`fsck.vfat -a`).
  - New file, then rename: a full ESP leaves the old menu, never a truncated one.
- **One-shot boots** (trial kernels, recovery) use Limine's `LoaderEntryOneShot` in U-Boot's variable
  file `ESP/ubootefi.var`. Limine clears it as it boots the entry, so any reset falls back to `default_entry`.

## Migration that keeps every install bootable

`aurora-limine-migrate` runs once from the package's post-install, and can be run again by hand:

1. Install Limine beside GRUB: run `aurora-limine-update`, and add a "Limine" entry to GRUB (chainload
   `/EFI/limine/BOOTAA64.EFI`). U-Boot still starts GRUB from `EFI/BOOT/BOOTAA64.EFI`; nothing changes yet.
2. Arm GRUB's one-shot (`grub-reboot`) to that entry, and leave a pending marker on the ESP.
3. A unit on the next boot finds the marker. If that boot came through Limine (`LoaderEntrySelected` is set)
   and reached `multi-user.target`, it switches the default loader:
   - GRUB moves to `EFI/grub/grubaa64.efi`.
   - Limine becomes `EFI/BOOT/BOOTAA64.EFI`.
   - A "GRUB (previous boot menu)" entry chainloads GRUB.
4. If the Limine boot fails, GRUB's one-shot is spent and the next boot is GRUB as before. The marker stays,
   the migration is retried once more, and then it reports and stops.
5. Rollback (`aurora-limine-migrate --undo`) copies GRUB back to `EFI/BOOT/BOOTAA64.EFI`.
   GRUB and grub.cfg stay installed and current for one release after the switch, then are removed.

## Open points, decided by the J413 rows

- Limine's menu keyboard under U-Boot (rubra: works on its Stage 2 U-Boot; payload U-Boot untested).
- Whether a `dtb_path` entry keeps the Aura/m1n1 runtime fixups. The design avoids `dtb_path`. A per-entry
  DTB is offered only if Limine passes the loader's DTB through unchanged.
- Limine's matching of nested entry paths for `default_entry` (once missed on a J613).
- fedora-aurora and nixos-aurora get the same layout: ESP copies, one generated `limine.conf`, and the same
  migration steps. Each in its own PR.
