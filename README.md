<p align="center">
  <img src="tumm-ci-header.png" alt="TUMM – The Ultimate Magic Mirror" width="800">
</p>

# TUMM — The Ultimate Magic Mirror

**One Mirror. Everything Connected.**

> **V8.5 · Project preview — public release coming soon.** Internally approved for production use; extended stability testing, platform validation and release reviews are ongoing. Source code and installation packages are not yet published.

TUMM is an independent smart-mirror project built on [MagicMirror²](https://github.com/MagicMirrorOrg/MagicMirror). It brings everyday information, smart-home data and media controls together in a unified, touch-friendly interface.

[Development changelog (German)](CHANGELOG.md) · [Preview gallery](#preview--v85) · [Deutsch](#deutsch)

## Preview · V8.5

Six connected views based on the actual V8.5 interface, with privacy-safe fictional demonstration data and regenerated imagery. These are illustrative mockups, not live system captures. Select any picture to view it at full size.

| Home | Handball | School |
| :---: | :---: | :---: |
| <a href="docs/screenshots/tumm-v85-demo-home.png"><img src="docs/screenshots/tumm-v85-demo-home.png" width="220" alt="Home dashboard with demo data"></a> | <a href="docs/screenshots/tumm-v85-demo-handball.png"><img src="docs/screenshots/tumm-v85-demo-handball.png" width="220" alt="Handball fixtures and results"></a> | <a href="docs/screenshots/tumm-v85-demo-school.png"><img src="docs/screenshots/tumm-v85-demo-school.png" width="220" alt="School timetable"></a> |
| Weather, calendars, news, transport and alerts | Fixtures, results and league standings | Timetable, substitutions and exams |

| Spotify | Energy | Vehicle |
| :---: | :---: | :---: |
| <a href="docs/screenshots/tumm-v85-demo-music.png"><img src="docs/screenshots/tumm-v85-demo-music.png" width="220" alt="Spotify playback and playlist controls"></a> | <a href="docs/screenshots/tumm-v85-demo-energy.png"><img src="docs/screenshots/tumm-v85-demo-energy.png" width="220" alt="Solar production and battery dashboard"></a> | <a href="docs/screenshots/tumm-v85-demo-vehicle.png"><img src="docs/screenshots/tumm-v85-demo-vehicle.png" width="220" alt="Vehicle dashboard"></a> |
| Playback, playlists and device selection | Solar production, battery status and historical data | Connected vehicle information and status |

## Browser access and control

View and control TUMM from a compatible browser on your local network — on a computer, tablet or smartphone. Full feature parity with the touch display, including the on-screen display (OSD) menu, is a release goal and will be validated before publication.

## TUMM Control Center

Central web-based configuration, system diagnostics, backups and updates. A dedicated community module installer is planned, using the [MagicMirror² module directory](https://modules.magicmirror.builders/). A browser-based custom school logo upload is planned, including preview, file validation, scaling, reset and backup support.

## Hardware and installation

- **x86-64 Linux mini-PCs:** our development reference is a Dell computer with a touch monitor. Verified specifications and setup details will follow.
- **Raspberry Pi:** Raspberry Pi 5 (8 GB preferred) is the initial target for compatibility testing. Support is not yet certified.
- A guided installer and German/English installation guides are planned.

## Version history

[V8.5 and previous development versions — full sanitized changelog](CHANGELOG.md). Historical test results and outstanding verification points are retained. The public software release is still pending.

## Roadmap

- [x] Publish privacy-safe V8.5 demo previews and sanitized development changelog
- [ ] Complete stability and performance testing
- [ ] Finalize the TUMM Control Center and Module Center
- [ ] Restore OSD menu functionality and validate full browser control
- [ ] Enable custom school logo upload from the browser
- [ ] Validate installation on both architectures and publish the hardware guide
- [ ] Complete privacy, security and license reviews
- [ ] Release the current TUMM version

## Credits

TUMM is an independent project based on MagicMirror², originally created by Michael Teeuw and maintained by its community. The module directory originated with Kristjan ESPERANTO and is maintained by MagicMirrorOrg. A complete list of upstream developers, reused modules and applicable licenses will be published with the software.

## Deutsch

TUMM vereint sechs Themenseiten und eine zentrale Verwaltung für deinen Smart Mirror. V8.5 ist intern produktiv freigegeben; der Langzeittest läuft. Eine öffentliche Installation ist noch nicht verfügbar. Die [bereinigte Entwicklungshistorie](CHANGELOG.md) und die [Vorschau mit fiktiven Demodaten](#preview--v85) sind bereits verfügbar.

**Browserzugriff:** TUMM lässt sich im lokalen Netzwerk auch über einen kompatiblen Browser auf Computer, Tablet oder Smartphone ansehen und bedienen. Unser Ziel ist die vollständige Bedienbarkeit einschließlich des OSD-Menüs. Diese wird vor dem Release geprüft.

**Control Center:** Geplant sind ein eigener Modul-Installer sowie der Upload eines individuellen Schullogos direkt im Browser, inklusive Vorschau, Größen- und Dateiprüfung, Reset und Backup.

**Follow this repository for updates.**
