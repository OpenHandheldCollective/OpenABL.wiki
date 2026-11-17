![OpenABL logo](https://raw.githubusercontent.com/OpenHandheldCollective/OpenABL/main/Docs/logo-light.png)

**OpenABL** is a graphical boot menu and a standard Linux boot for Qualcomm handhelds, built into Qualcomm's Android bootloader (ABL).

It is Qualcomm's own ABL with with a custom menu program. The ABL carries the menu program in its firmware volume and starts it instead of its usual fastboot menu, so Android keeps booting exactly as before while Linux gets a proper UEFI boot: Boot Loader Specification entries, unified kernel images, extlinux.conf, GRUB or systemd-boot, from internal storage, the SD card or a USB drive.

![Main menu](https://raw.githubusercontent.com/OpenHandheldCollective/OpenABL/main/Docs/main-menu.png)

### What it does
* Boots Linux or Android at power-on, chosen in the menu, with
  Volume Up as a one-press way to boot the other one.
* Opens a touch-free boot menu (Volume Down at power-on) that works with
  the device's volume and power buttons, while fastboot keeps working over USB.
* Boots Linux the standard way: Boot Loader Specification
  entries, UKIs, extlinux.conf and any EFI loader.

> [!WARNING]
> OpenABL replaces your device's bootloader. Flashing the wrong image, or a
> bad one, can leave the device unable to start until it is restored through
> Qualcomm's emergency download mode (EDL). Read [[Installation]] first and
> keep your device's stock firmware at hand.
