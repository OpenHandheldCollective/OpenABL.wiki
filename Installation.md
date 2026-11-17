# Installation

> [!WARNING]
> OpenABL replaces the `abl` partition. XBL starts the ABL in the active
> slot and never falls back to the other one, so a wrong or damaged image
> stops the device from starting. Make sure you have the right image for
> your chipset, and keep your device's stock firmware (its flat build for
> EDL) so you can always restore it.

## 1. Get the image

Download the release for your version and pick the files for your chipset
(see [[Supported devices]]):

- `abl_signed-<CHIPSET>.elf`, to flash with fastboot

## 2. Flash with fastboot

Boot the device into fastboot and flash the image to **both** slots on A/B
devices, so it doesn't matter which slot is active:

```bash
fastboot flash abl_a abl_signed-SM8550.elf
fastboot flash abl_b abl_signed-SM8550.elf
fastboot reboot
```

## 3. First boot

With nothing held, OpenABL boots the selected boot mode, which is **Linux**
by default. If it finds nothing to boot, the menu opens and says why. Hold
**Volume Down** at power-on to open the menu, and **Volume Up** to boot
Android. See [[Using the menu]].

To boot Linux, put a Linux image on the SD card, a USB drive or internal
storage; [[Booting Linux]] lists what OpenABL looks for.

## Checking the installed version

- The menu's *Device info* shows it.
- `fastboot getvar version-bootloader` reports it.
- From Linux: `cat /sys/firmware/efi/esrt/entries/entry0/fw_version`
  (major × 65536 + minor; 1.2 is 65538).

## Uninstalling

Flash your device's stock `abl` image to both slots with fastboot, the same
way as above.

## If the device no longer starts

A device that shows nothing at all after flashing can always be restored
through Qualcomm's emergency download mode (EDL, USB ID 9008) with the
device's flat build and the manufacturer's flashing tool. If the menu still
opens, you can use *Emergency download mode* in it to get there.
