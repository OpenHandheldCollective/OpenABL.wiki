# Troubleshooting

Start with the menu's **Log** screen (hold Volume Down at power-on, then
*Log*). It shows both the ABL's and the menu's log and usually says why a
boot failed. For more detail while booting, set *ABL mode* to *Verbose*, or
turn on *Boot log on screen* in [[Developer options|Using the menu#developer-options]].

## "Couldn't boot Linux": no bootable image was found

OpenABL found nothing to boot on the drives *Boot source* allows.

- Check that the drive has one of the files listed in
  [[Booting Linux#where-openabl-looks]], on a FAT partition.
- Check *Boot source*. *SD card* or *USB* only looks there; *Auto* tries
  internal storage first.
- For a USB drive, make sure it is plugged in at power-on.

## "Couldn't boot Linux": no device model is set

The boot entry has no devicetree of its own, and none is selected. Open
*Device model* and choose your device. If the list is empty, put the `.dtb`
files in `\dtbs` or `\dtbs\qcom` on the boot drive (see
[[Booting Linux#choosing-the-devicetree]]), or add a `devicetree` line to the
boot entry.

## "Couldn't start Linux"

The kernel or loader was found but didn't start. Check the files the entry
names exist and are not damaged, then look at the Log screen.

## "Couldn't start Android"

Android's boot images didn't start. The Log screen says why. Check the
Android boot partitions of the active slot, or try *Boot other slot*.

## The screen goes black when Linux starts

Without a `splash_region` in the kernel's devicetree, OpenABL switches the
display off before Linux, and the screen stays black until Linux's display
driver brings the panel up. If it never comes back, the devicetree or the
kernel's display driver is the problem, not OpenABL. Check that the right
*Device model* is chosen.

## The menu is sideways or upside down

Set *Display rotation* to the angle that fits. *Auto* takes the rotation
from the selected device model, so choosing the right *Device model* usually
fixes it.

## Volume buttons move the wrong way

Turn on *Reverse volume buttons*.

## The SD card isn't found

Reseat the card and restart. On SM4450, SM6450 and SM7675 OpenABL applies a
fix for XBL's SD card handling; turn on *SD card diagnostics* in the
developer options and send the Log screen with your report.

## `bootctl` or `efibootmgr` can't see the UEFI variables

Linux needs the QSEECOM driver and the kernel patch from the repository's
`Linux/` folder. See [[Booting Linux#uefi-variables-from-linux]].

## Settings act strangely after an update

Use *Reset OpenABL settings* in the developer options. It deletes every
saved setting and restarts into the bootloader with the defaults, without
asking first.

## Android OTA brought back the stock bootloader

If you flashed with fastboot, flash OpenABL again after the update. The
recovery-flashable zip installs an addon.d script that does this
automatically; see [[Installation#2b-flash-from-android-recovery]].

## The device doesn't start at all

If nothing appears on screen after flashing, the ABL image isn't one XBL
accepts. Restore the stock firmware through EDL (USB ID 9008) with your
device's flat build and the manufacturer's flashing tool, then check you have
the image for the right chipset.

## Reporting a problem

Open an issue with:

- your device and chipset, and the OpenABL version from *Device info*;
- what you held at power-on and what you expected;
- a photo of the Log screen, or the error shown.