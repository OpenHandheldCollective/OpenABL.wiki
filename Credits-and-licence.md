# Credits and licence

## Credits

- [loki666](https://github.com/loki666)
- [tiopex](https://github.com/tiopex)
- [spycat](https://github.com/spycat88)
- [sunshineinabox](https://github.com/sunshineinabox)
- [sunflower2333](https://github.com/sunflower2333)

Thanks also to:

- the [ROCKNIX](https://github.com/ROCKNIX) team
- Radical ([JustRadical](https://github.com/justradical)), for the
  devicetree fix-up for EFI and the display hand-over changes
- Qualcomm's [edk2](https://git.codelinaro.org/clo/la/abl/tianocore/edk2)
  project, which OpenABL is built from
- the community

## Licence

OpenABL is **GPL-3.0-or-later**, Copyright (C) 2026-present
[Open Handheld Collective](https://github.com/OpenHandheldCollective).

Two parts differ:

- **`Abl/`** is built into Qualcomm's LinuxLoader. On SM4450, SM6450,
  SM7675, SM8550, SM8650 and SM8750 that links BoringSSL code under the
  OpenSSL and SSLeay licences, which the GPL alone doesn't allow, so these
  files add a linking permission
  (`LICENSES/GPL-3.0-linking-source-exception.txt`). It allows that
  combination only and still requires its source.
- **`Linux/`**: the kernel patch is GPL-2.0-only, the Linux kernel's
  licence.

Third-party parts include fonts (Montserrat and Source Han Sans, OFL-1.1),
icons after Tabler Icons (MIT), a rasteriser ported from font-rs and
ab_glyph_rasterizer (Apache-2.0), and microui and qtestsign fetched at build
time. `LICENSES.md` in the repository lists every component with its
licence, and the texts are in `LICENSES/`.