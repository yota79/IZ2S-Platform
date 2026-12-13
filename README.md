# IZ2S

[Installation](docs/INSTALLATION.md) · [FAQ](FAQ.md) · [Compatibility](COMPATIBILITY.md)

FAQ: [English](FAQ.md) · [Russian](FAQ.ru.md) · [Simplified Chinese](FAQ.zh.md) · [Spanish](FAQ.es.md)

IZ2S combines a PC setup panel and a console application launcher for **Nintendo Switch 2**, using **Civilization VII** as the entry point. This edition is dedicated to Civilization VII. The SmileBASIC 4 edition and its input-device setup are now maintained in the separate [IZ2S-SB4 repository](https://github.com/byizmysh/IZ2S-SB4).

The panel guides SD preparation, PC preparation, connection with automatic save installation, and launch. Once IZ2S is running, PC Link connects the application library and FTP provides file access.

**IZ2S 0.6.0 uses one combined installation: the IZ2S launcher now runs on top of KaiHEN.** The [SD package](https://github.com/byizmysh/IZ2S-Platform/releases/download/v0.6.0/iz2sciv-core-sd.zip) includes **IZ2S + KaiHEN 20261208.1** from [SeanHeuc/kaihen](https://github.com/SeanHeuc/kaihen); no separate KaiHEN download is needed. **Completely remove the previous IZ2S build before installing this package**, after backing up your personal data. See [Installation](#installation) below.

Load Game preparation and console menu startup have been significantly accelerated by reducing repeated processing and streamlining file reads. [Changes in 0.5.0](https://github.com/byizmysh/IZ2S-Platform/releases/tag/v0.5.0).

IZ2S supports **LayeredFS** based on **KaiHEN 20261201.1** for game mods. It runs on the console without a continuously open PC panel. [Mod setup](tools/layeredfs/README.md).

![IZ2S 0.5.0 console launcher](docs/images/iz2s-launcher-0.5.0.jpg)

## Requirements

- Nintendo Switch 2 with firmware **23.0.1**.
- The **Nintendo Switch 1 cartridge of Civilization VII, version 1.0.0**.
- A microSD card and card reader for the matching SD package.
- For the first wireless-lobby installation: native Linux x64 / ARM64, a compatible Wi-Fi radio and your own Switch 1 `prod.keys`. Windows and WSL do not provide this initial LDN step.
- Set the console interface to **English** and USB keyboard input to **English (US)** before starting Civilization VII. The exact settings paths are in the [installation guide](docs/INSTALLATION.md).

Firmware, game edition and version are specific requirements; this release does not claim compatibility with other combinations. No Nintendo keys, BIOS, game images or personal saves are included.

## Installation

**The IZ2S launcher now runs on top of KaiHEN.** [iz2sciv-core-sd.zip](https://github.com/byizmysh/IZ2S-Platform/releases/download/v0.6.0/iz2sciv-core-sd.zip) already includes **IZ2S + KaiHEN 20261208.1** from [SeanHeuc/kaihen](https://github.com/SeanHeuc/kaihen). Install this single combined SD package; there is no separate IZ2S or KaiHEN installation to choose. **DualBoot, IZ2S and KaiHEN** are startup-menu choices available after installation.

1. **If an older IZ2S build is on the SD card, remove it completely first.** Back up the card and any personal files stored inside the old installation, then remove the previous IZ2S build. Do not merge this release into it or reuse its launcher and system files. Keep the `Nintendo` folder and personal applications, saves and other user data; do not format the card. If IZ2S has never been installed on this card, skip this cleanup step.
2. Download one PC package — [**Full**](https://github.com/byizmysh/IZ2S-Platform/releases/download/v0.6.0/IZ2S-0.6.0-linux-full.zip) or [**Lite**](https://github.com/byizmysh/IZ2S-Platform/releases/download/v0.6.0/IZ2S-0.6.0-linux-lite.zip) — for Linux x86_64 or ARM64, plus [iz2sciv-core-sd.zip](https://github.com/byizmysh/IZ2S-Platform/releases/download/v0.6.0/iz2sciv-core-sd.zip). Both PC packages install the same panel and use the same SD archive.
3. **Extract the contents of [iz2sciv-core-sd.zip](https://github.com/byizmysh/IZ2S-Platform/releases/download/v0.6.0/iz2sciv-core-sd.zip) directly into the root of your microSD card.** The resulting paths must include `SD:/iz2s/`, `SD:/kaihen/`, `SD:/switch/` and `SD:/hbmenu.nro`. Do not leave the ZIP itself on the card or put its contents inside an extra enclosing folder. Keep the existing `Nintendo` folder and personal files.
4. Extract the **Linux Full or Lite ZIP on your PC**. Open a normal desktop terminal in the extracted folder containing `install.sh` and run:

   ```sh
   sh ./install.sh
   ```

   Run it as your normal user. The installer selects x86_64 or ARM64 automatically, prepares missing system packages with administrator authorization, creates the **IZ2S 0.6.0** application shortcut and opens the panel in your existing browser. Full includes Node.js, Python and application dependencies. Lite checks installed dependencies first, reuses compatible versions and automatically downloads missing components from official sources; verified downloads are cached and reused.


**Later updates:** once the card has been migrated to this combined IZ2S/KaiHEN installation, use **Update via card reader** in the panel to preserve applications and the saved startup choice. This update option does not replace the required cleanup when moving from an older IZ2S build. A fresh SD installation starts with DualBoot selected.

## Applications and controls

The single embedded **`iz2sciv-core-sd.zip`** includes the console environment, launcher and these applications. Other applications can be installed separately.

| Application | Version | Included in SD package |
| --- | --- | --- |
| [IZ2S Cheese](https://github.com/byizmysh/iz2s-cheese) | 0.8.7 | Yes |
| [IZPSX emulator](https://github.com/byizmysh/IZPSX-emulator) | 0.5.3 | Yes |
| [NX2 BreRun](https://github.com/byizmysh/nx2-brerun) | 0.9.0 | Yes, full-screen NRO |
| Foldrift | 0.3.3 | Yes |

In the launcher, **A** opens the selected application and **X** opens Add app. **R + L3** toggles PC Link; **L + R3** toggles FTP. L3/R3 mean clicking the left/right stick. Enabling FTP on the console and connecting the panel's FTP client are separate states.

Use **R + Up** to select two Split-compatible IZA applications. Press **+ and -** together to open window controls. NX2 BreRun and other NRO applications open full screen.

[**NX2 BreRun 0.9.0**](https://github.com/byizmysh/nx2-brerun) launches compatible Switch 1 and Switch 2 game dumps on Nintendo Switch 2; Switch 1 launches require an active compatible LayeredFS environment. Its NRO and `standin.nso` companion are included together at `SD:/iz2s/modules/nx2-brerun/`. Keep existing game data beside `launcher.nro` when updating.

Application companions, manifests and license files must stay with their launchers. See [application storage and updates](docs/APPLICATIONS.md). The SD package includes `iz2s/` and `dualboot/defaults/`.

## Documentation and support

- [Release notes for 0.5.0](https://github.com/byizmysh/IZ2S-Platform/releases/tag/v0.5.0): DualBoot, Switch 1 title support on Switch 2, faster startup and the updated PC panel.
- [Compatibility](COMPATIBILITY.md) lists the supported console and host configurations.
- [Source layout and component origins](SOURCES.md).
- [Support](SUPPORT.md): useful diagnostics without sharing private keys or session tokens.

## Authors, upstream work and licenses

**IZMYSH (@byizmysh)** develops and maintains IZ2S integration and the application adaptations. The console runtime, PC tools and SD applications retain their upstream authorship and licenses.

- **BermTheSequel, pepsipu and kurumuz**: the [ns2jb family](https://gitlab.com/BermTheSequel/ns2jb2) and console connection work.
- **Gezine, ItsNerisma / Nerisma, ave, Kinnay / Yannik Marchand**, and the contributors acknowledged by CivSwitchFS: [CivSwitch](https://github.com/Gezine/CivSwitch), [CivSwitchLDN](https://github.com/ItsNerisma/CivSwitchLDN), [CivSwitchFS](https://github.com/ItsNerisma/CivSwitchFS), its [kaiHEN port](https://github.com/s8n/CivSwitchFS-kaiHEN) and the [LDN library](https://github.com/kinnay/LDN).
- **ouncebrew and contributors**: [kaiHEN](https://github.com/ouncebrew/kaihen), LayeredFS, libkaihen and libounce. **OunceVK, Mesa/NVK/Zink, devkitPro and switchbrew contributors**: graphics and homebrew runtime components.
- **misshexa66 and OunceCake contributors**: [filesystem tools](https://github.com/misshexa66/OunceCake).
- **PCSX-ReARMed and contributors**: the emulator used by IZPSX. **Olmectron**: the nx2-relink and nx2-flow code used by NX2 BreRun. IZ2S Cheese, IZPSX, Foldrift and NX2 BreRun keep their component licenses in the SD package at `iz2s/licenses/applications/`.
- **DejaVu/Bitstream, Monocypher, GitHub Octicons, Terser, Acorn and their dependencies' authors**: fonts, signature verification, icons and JavaScript processing. **Node.js, Python, Pillow, uv, OpenSSH, FFmpeg and other host-tool contributors** retain their own notices and terms.

Full credits, including dependencies retained in native components, are recorded in [AUTHORS.md](AUTHORS.md) and the [license index](LICENSES/INDEX.md).

`LICENSE` and `COPYRIGHT` cover independently authored IZMYSH code under **GPL-2.0-or-later**. Components with explicit licenses, including the MIT-licensed Foldrift and IZ2S Cheese, retain their own terms. See [LICENSE-SCOPE.md](LICENSE-SCOPE.md), [THIRD_PARTY.json](THIRD_PARTY.json) and [SOURCES.md](SOURCES.md).
