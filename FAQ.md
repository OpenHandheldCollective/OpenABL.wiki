# FAQ

### Does OpenABL change how Android boots?

No. Android boots from the device's own boot partitions the same way as
with Qualcomm's ABL, including verified boot and recovery.

### Do I still have fastboot?

Yes. Fastboot works over USB while the menu is open, and
`fastboot reboot bootloader` opens the menu.

### How do I get to Android if the boot mode is Linux?

Hold Volume Up at power-on, or set *Boot mode* to Android in the menu.

### Can I boot Linux from the SD card and keep Android on internal storage?

Yes. That is the usual set-up: set *Boot mode* to Linux and *Boot source* to
*SD card* (or *Auto*), and hold Volume Up when you want Android.

### Which bootloaders can I chain-load?

Any arm64 EFI loader at `\EFI\BOOT\BOOTAA64.EFI`, including GRUB and
systemd-boot. OpenABL can also boot BLS entries, UKIs and extlinux.conf
itself, so a separate loader is optional.

### Where are my settings stored?

In the last 4 KiB of the `misc` partition. *Off-mode charging* is stored in
`devinfo`, where Qualcomm's ABL keeps it.

### How do I see which version I have?

*Device info* in the menu, `fastboot getvar version-bootloader`, or
`/sys/firmware/efi/esrt/entries/entry0/fw_version` from Linux.

### Can OpenABL update itself from Linux?

Not yet. A safe update path is planned; see [[Roadmap]].

### What licence is it under?

GPL-3.0-or-later. See [[Credits and licence]].