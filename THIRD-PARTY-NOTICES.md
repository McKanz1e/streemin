# Third-Party Notices & Attribution

Streeming is based on MirrorCast for macOS and can ship a separate FFmpeg
executable. The original MirrorCast attribution and license are retained below.

These notices document the source and role of upstream components.

---

## 1. Tools invoked at runtime

### Sparkle
- **Project and source:** https://github.com/sparkle-project/Sparkle
- **License:** See the [Sparkle license](https://github.com/sparkle-project/Sparkle/blob/2.10.1/LICENSE), including third-party notices.
- **Use in Streeming:** Sparkle-enabled builds use the framework to check for and install signed updates. The full notice is bundled in `Streeming.app/Contents/Resources/Sparkle/LICENSE`.

### FFmpeg
- **Project:** https://ffmpeg.org
- **Source:** https://github.com/FFmpeg/FFmpeg
- **Licence:** LGPL-2.1-or-later; some builds/configurations are GPL-2.0-or-later —
  see https://ffmpeg.org/legal.html
- **Use in Streeming:** Builds with bundled FFmpeg launch it as a separate
  process and use standard input and output pipes. Those builds include the
  corresponding FFmpeg source, build script, and LGPL license in
  `Streeming.app/Contents/Resources/FFmpeg`. A locally installed FFmpeg can
  be used when a build has no bundled executable.
- **Trademark:** FFmpeg is a trademark of Fabrice Bellard, originator of the
  FFmpeg project.

### BlackHole (optional)
- **Project / Source:** https://github.com/ExistentialAudio/BlackHole
- **Author:** Existential Audio Inc.
- **Licence:** GPL-3.0 — https://github.com/ExistentialAudio/BlackHole/blob/master/LICENSE
- **Use in Streeming:** Optional on macOS 12. The audio setup can open a separate
  installer retrieved from Existential Audio. FFmpeg can use the installed driver
  as an audio input. Neither the driver nor the installer ships in the release
  archive. On macOS 13 and later, Streeming uses ScreenCaptureKit for system audio.
- **Developer licensing:** See the [upstream developer licensing
  statement](https://github.com/ExistentialAudio/BlackHole#developer-guides).

### Homebrew (recommended installation path)
- **Project:** https://brew.sh
- **Licence:** BSD-2-Clause — https://github.com/Homebrew/brew/blob/master/LICENSE.txt
- **Use in MirrorCast:** Referenced in documentation and in-app help text as the
  recommended way to install FFmpeg and BlackHole. Not bundled.

---

## 2. Apple frameworks (system-provided)

- **AppKit**, **SwiftUI**, **Foundation**, **CoreGraphics**, **Network**,
  **ScreenCaptureKit**, **AVFoundation**, and **Darwin/BSD sockets** —
  https://developer.apple.com/documentation/
- Used under the terms of the Apple SDK / macOS licence agreements. These
  frameworks ship with macOS and are not redistributed by this project.
- macOS, AppKit and AirPlay are trademarks of Apple Inc.

---

## 3. Open specifications implemented

- **UPnP Device Architecture** and **UPnP AV / AVTransport:1–3** —
  Open Connectivity Foundation,
  https://openconnectivity.org/developer/specifications/upnp-resources/upnp/
  MirrorCast implements SSDP discovery (`M-SEARCH`) and the AVTransport actions
  `SetAVTransportURI`, `Play`, `Stop`, `GetTransportInfo` from these public
  specifications.
- **DLNA guidelines** — the `contentFeatures.dlna.org` / `protocolInfo` profile
  flags (e.g. `MPEG_PS_PAL`, `MPEG_TS_SD_EU_T`) follow the DLNA media format
  profile names. See
  https://en.wikipedia.org/wiki/Digital_Living_Network_Alliance
- **HTTP/1.1 Range requests** — RFC 7233, https://www.rfc-editor.org/rfc/rfc7233
- **SSDP** — https://datatracker.ietf.org/doc/html/draft-cai-ssdp-v1-03

---

## 4. Documentation & research references (no code used)

The upstream MirrorCast notices identify these projects as compatibility and
testing references. Streeming does not bundle their code or binaries.

- **Universal Media Server** — renderer configuration files, notably
  `Philips-PFL.conf`
  https://github.com/UniversalMediaServer/UniversalMediaServer
  (GPL-2.0; consulted as documentation only)
- **Serviio community forums** — field reports on Philips DLNA quirks
  https://forum.serviio.org
- **MiniDLNA / ReadyMedia** — used during development as an independent
  reference server to verify TV behaviour
  https://sourceforge.net/projects/minidlna/ (GPL-2.0; not bundled)

---

## 5. Trademarks

Miracast and Wi-Fi are trademarks of the Wi-Fi Alliance. AirPlay, Mac, MacBook
and macOS are trademarks of Apple Inc. Chromecast and Google TV are trademarks
of Google LLC. Philips is a trademark of Koninklijke Philips N.V. Samsung,
Sony/Bravia, LG, Panasonic, Toshiba, Sharp, Grundig and Medion are trademarks of
their respective owners. DLNA is a trademark of the Digital Living Network
Alliance.

MirrorCast is an independent, noncommercial project. It is not affiliated with,
endorsed by, sponsored by or certified by any of the above. Brand names are used
solely to describe compatibility, as permitted by nominative fair use.

---

## 6. MirrorCast itself

Copyright © 2026 René Grebenstein · Greenstein Designagentur
https://greenstein.design · https://renegrebenstein.de

Licensed under the **PolyForm Noncommercial License 1.0.0** — see
[LICENSE.md](LICENSE.md).
