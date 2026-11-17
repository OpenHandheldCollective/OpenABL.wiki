# Supported devices

OpenABL is built per **chipset**, not per device. One image serves every
device on that chipset; the menu then detects the device model, its panel and
rotation at run time.

## Chipsets

| Chipset | Marketing name | Image |
|---|---|---|
| SDM845 | Snapdragon 845 | `abl_signed-SDM845.elf` |
| SM4450 | Snapdragon 4 Gen 2 | `abl_signed-SM4450.elf` |
| SM6115 | Snapdragon 662 | `abl_signed-SM6115.elf` |
| SM6450 | Snapdragon 6 Gen 1 | `abl_signed-SM6450.elf` |
| SM7675 | Snapdragon 7+ Gen 3 | `abl_signed-SM7675.elf` |
| SM8250 | Snapdragon 865 / 870 | `abl_signed-SM8250.elf` |
| SM8475 | Snapdragon 8+ Gen 1 | `abl_signed-SM8475.elf` |
| SM8550 | Snapdragon 8 Gen 2 | `abl_signed-SM8550.elf` |
| SM8650 | Snapdragon 8 Gen 3 | `abl_signed-SM8650.elf` |
| SM8750 | Snapdragon 8 Elite | `abl_signed-SM8750.elf` |

The images are test-signed (with qtestsign), so the device's XBL must accept
a test-signed ABL. The handhelds below do; a phone with secure boot enabled
will not.

## Devices with specific support

These devices have device-specific handling in OpenABL (display hand-over
lines, panel rotation or both). Other devices on a supported chipset may
work too.

| Device | Chipset |
|---|---|
| Anbernic RG 55G1 | SM4450 |
| AYANEO Pocket ACE | SM8550 |
| AYANEO Pocket DMG | SM8550 |
| AYANEO Pocket DS | SM8550 |
| AYANEO Pocket EVO | SM8550 |
| AYANEO Pocket S | SM8550 |
| AYANEO Pocket S Mini | SM8550 |
| AYANEO Pocket S2 | SM8650 |
| KONKR Pocket FIT | SM8650 |
| KONKR Pocket FIT Elite | SM8750 |
| AYN Odin | SDM845 |
| AYN Odin 2 | SM8550 |
| AYN Odin 2 Mini | SM8550 |
| AYN Odin 2 Portal | SM8550 |
| AYN Odin 3 | SM8750 |
| AYN Odin 3 Portal | SM8750 |
| AYN Thor | SM8550 |
| AYN Thor Lite | SM8250 |
| Retroid Pocket 5 | SM8250 |
| Retroid Pocket 6 | SM8550 |
| Retroid Pocket Classic | SM4450 |
| Retroid Pocket Flip 2 | SM8250 |
| Retroid Pocket Mini / Mini V2 | SM8250 |
| Retroid Pocket Nova | SM8550 |
| Mangmi Pocket Air X | SM6115 |
| Mangmi Pocket Air Y | SM6115 |
| MANGMI Pocket Max | SM8250 |
| MANGMI Air Y Pro | SM8250 |

## Chipset notes

| Chipset | Notes |
|---|---|
| SDM845 | XBL lacks `SetVirtualAddressMap` and the kernel protocol; OS-loader workarounds are built in. |
| SM6115 | XBL has no runtime services and no USB host stack, so OpenABL bundles edk2's. |
| SM4450, SM6450, SM7675 | Built with an SD card fix for their XBL. |
| SM8650, SM8750 | The display is parked at hand-over when Linux has no devicetree, as Qualcomm's loader did. |
| SM8750 | Uses a scaled system font fallback. |