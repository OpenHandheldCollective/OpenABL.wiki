# Using the menu

## Buttons at power-on

| Held | What happens |
|---|---|
| Nothing | Boots the selected *Boot mode* (Linux or Android) from the *Boot source*. If nothing boots, the menu opens and shows why. |
| Volume Down | Opens the menu. Fastboot still works over USB while it is open. `fastboot reboot bootloader` also opens it. |
| Volume Up | Boots Android when the boot mode is Linux, or Android recovery when it is Android. With *Volume up at boot* set to *Linux (external)*, boots Linux from the SD card or a USB drive instead. |

## Moving around

Volume Up and Volume Down move the selection, and Power selects. If your
device's buttons point the other way from its screen, turn on *Reverse
volume buttons*. That setting only affects the menu, not the keys held at
power-on.

## Menu items

| Item | What it does |
|---|---|
| Start | Boots the current boot mode (*Start Linux* or *Start Android*). |
| Boot entries | Lists everything *Start* would try, in order: boot entries, then each drive's `\EFI\BOOT\BOOTAA64.EFI`. Picking one boots only that entry. Shown only when there is more than one. |
| Restart bootloader | Restarts into the menu. |
| Recovery mode | Restarts into Android recovery. |
| Emergency download mode | Restarts into Qualcomm EDL mode, after a confirmation. The screen stays off in EDL; you need a computer with Qualcomm flashing tools to leave it. |
| Boot other slot | Switches to the other A/B slot. Shown on A/B devices. |
| Log | Shows the ABL's and the menu's log. |
| Device info | Shows the chip, platform, PMICs, memory, storage, panel and firmware versions. |
| Uninstall CFW | Removes a Linux install from internal storage. Shown only when one is installed. It lists the partitions it will erase and asks twice, then restarts into recovery to wipe Android's data. **This can't be undone.** |
| Power off | Shuts down. |

## Settings

| Setting | Choices | Default |
|---|---|---|
| Language | English, Español, Français, Русский, Українська, 日本語, 简体中文, 한국어 | English |
| Boot mode | Linux, Android | Linux |
| ABL mode | Silent, or Verbose to show the ABL's log on screen while booting | Silent |
| Volume up at boot | The other boot mode (*Android* when booting Linux, *Recovery* when booting Android), or *Linux (external)* | The other boot mode |
| Reverse volume buttons | Swap Volume Up and Down in the menu | Off |
| Boot source | Auto (internal storage first), Internal, SD card, USB | Auto |
| Off-mode charging | Show the charger screen when plugged in while powered off. Stored in `devinfo`, like Qualcomm's own flag | |
| Display rotation | Auto (from the device model), or 0, 90, 180 or 270 degrees | Auto |
| Custom boot logo | Replace the manufacturer's logo with your own; see [[Custom boot logo]] | Off |
| Device model | The devicetree Linux boots with; see [[Booting Linux#choosing-the-devicetree]] | Firmware default |

Settings are saved in the last 4 KiB of the `misc` partition (only those
changed from the default) and kept across restarts and reflashes of OpenABL.

## Developer options

Hidden until you open *Device info* and select *Bootloader* seven times.
Every switch is off by default.

| Option | What it does |
|---|---|
| Live USB host | Starts USB host mode without a restart, where supported. |
| Park display | Switches the display off at hand-over to the OS. |
| Panel lines off | Also switches off the backlight and panel supplies at hand-over. |
| Boot log on screen | Shows the boot's steps on screen and leaves them there when the OS starts. |
| SD card diagnostics | Logs the SD slot's state around the SD card fixes. |
| Reset OpenABL settings | Deletes every saved setting, including the device model, and restarts into the bootloader with the defaults. It does not ask first. |