# Roadmap

## Firmware updates from Linux

XBL starts the ABL in the active slot and never falls back to the other
slot, so an update must never write an image XBL would reject. The plan:

1. Linux puts `abl_signed-<CHIPSET>.elf` and its `.sha256` in
   `\openabl\update\` on the boot drive. No UEFI variables are needed, which
   Linux can't write persistently on every chip.
2. At the next boot, before the menu, OpenABL checks the file: its SHA-256,
   the ELF and its segment hashes (what XBL checks), its size, the chip it
   was built for, a newer version unless forced, and enough battery or a
   charger.
3. It writes the inactive slot's `abl` and reads it back, then the active
   slot's. A failed write of the active slot is redone from the checked
   copy. The file is then removed and the device restarts.
4. The result goes in a UEFI variable, which the ESRT reports as
   `last_attempt_version` and `last_attempt_status`.
5. fwupd's UEFI capsule path needs `UpdateCapsule` or a persistent
   `OsIndications`, which XBL doesn't offer, so fwupd needs a small plugin
   for steps 1 and 4.

A safer step can come later: start the new ABL in memory first and write it
only once its menu comes up. A bad ABL can always be restored through EDL
(9008) with the device's flat build.
