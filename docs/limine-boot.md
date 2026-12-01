# Limine as the boot menu (design; GRUB stays until the J413 rows pass)

Org decision: Limine on every Mac. This is the plan for alarm-aurora; the J413 proof rows come first
and decide the open points below.

## What changes

Reuse, not rewrite: omarchy-aurora#8 already boots Omarchy Aurora with Limine. These tools move into
`aurora-boot` so every alarm-aurora install gets them, unchanged where possible:
- `limine-cmdline` derives the kernel command line from the inputs grub-mkconfig reads (`/etc/default/grub`
  and `/etc/default/grub.d`), so aurora-boot's console and MTE drop-ins and linux-aurora's `user4k=on`
  carry over with their logic (the T8142 test stays a devicetree property check).
- `limine-setup` builds one UKI per kernel into `ESP:/EFI/Linux` with limine-mkinitcpio-hook and writes the
  menu. Every entry takes the devicetree Aura and U-Boot hand over (no `dtb_path`), runtime fixups included.
- `limine-deploy` puts Limine into U-Boot's `ESP:/EFI/BOOT/BOOTAA64.EFI` by staging and renaming.

`aurora-boot` depends on `limine` and `limine-mkinitcpio-hook`. It keeps `grub` for one release as the
fallback below. One-shot boots (trial kernels, recovery) use Limine's `LoaderEntryOneShot` in U-Boot's
variable file `ESP/ubootefi.var`. Limine clears it as it boots the entry, so any reset falls back to `default_entry`.

Image builds must call `/usr/bin/mkinitcpio`: limine-mkinitcpio-hook's `/usr/local/bin/mkinitcpio` wrapper
runs limine-mkinitcpio, which refuses an image's `uninitialized` machine-id (omarchy-aurora#8 does the same).

The new part for alarm-aurora is the migration of installs that already boot GRUB:

## Migration that keeps every install bootable

`aurora-limine-migrate` runs once from the package's post-install, and can be run again by hand:

1. Install Limine beside GRUB: run `limine-setup`, put Limine at `EFI/limine/BOOTAA64.EFI` (not yet the
   U-Boot slot), and add a "Limine" entry to GRUB that chainloads it. U-Boot still starts GRUB from `EFI/BOOT/BOOTAA64.EFI`; nothing changes yet.
2. Arm GRUB's one-shot (`grub-reboot`) to that entry, and leave a pending marker on the ESP.
3. A unit on the next boot finds the marker. If that boot came through Limine (`LoaderEntrySelected` is set)
   and reached `multi-user.target`, it switches the default loader:
   - GRUB moves to `EFI/grub/grubaa64.efi`.
   - `limine-deploy` puts Limine in `EFI/BOOT/BOOTAA64.EFI`.
   - A "GRUB (previous boot menu)" entry chainloads GRUB.
4. If the Limine boot fails, GRUB's one-shot is spent and the next boot is GRUB as before. The marker stays,
   the migration is retried once more, and then it reports and stops.
5. Rollback (`aurora-limine-migrate --undo`) copies GRUB back to `EFI/BOOT/BOOTAA64.EFI`.
   GRUB and grub.cfg stay installed and current for one release after the switch, then are removed.

## Pieces on this branch (not yet wired into the PKGBUILD)

- `packages/aurora-boot/aurora-limine-migrate`: the staged migration above (stage, `--confirm`, `--undo`).
- `packages/aurora-boot/aurora-limine-oneshot`: get, set or clear `LoaderEntryOneShot` in `ESP/ubootefi.var`,
  rebuilding the file with every other variable, its padding and CRC unchanged. Proven on J413 and J613 with the
  same editor: Limine boots the entry once and clears it, and the next boot is `default_entry`.
- `packages/aurora-boot/aurora-limine.hook`: refreshes Limine on the ESP on every `limine` upgrade, never pinned.
  Before the switch it refreshes the copy beside GRUB; after it, it runs `limine-deploy`.

## Open points, decided by the J413 rows

- Limine's menu keyboard under U-Boot (rubra: works on its Stage 2 U-Boot; payload U-Boot untested).
- Whether a `dtb_path` entry keeps the Aura/m1n1 runtime fixups. The design avoids `dtb_path`. A per-entry
  DTB is offered only if Limine passes the loader's DTB through unchanged.
- Limine's matching of nested entry paths for `default_entry` (once missed on a J613).
- fedora-aurora and nixos-aurora get the same layout: ESP copies, one generated `limine.conf`, and the same
  migration steps. Each in its own PR.
