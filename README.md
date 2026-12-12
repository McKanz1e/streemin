# Streemin'

**Your Mac on the big screen.** 📺

Streemin' is a free macOS menu bar app for **Mac screen mirroring and local media streaming to compatible DLNA TVs**. Use it to mirror your Mac over your home network, play a movie or queue up several local files, or share a folder of videos, music, and photos you can browse on the TV.

Ever picked a movie on your Mac, then had to find the same file again using the TV remote? With Streemin', select your TV, queue your files, and hit Play right from your Mac. You can also pause, skip, and adjust the TV volume from the menu bar when your TV supports those controls. For a presentation or a browser demo, you can share just one window.

I built Streemin' for my own setup and use it myself. I wanted one app where I could mirror my screen, play a movie in a few clicks, and open a shared folder from the couch. I’ve used it with my Hisense TV running VIDAA, and I’m sharing it for anyone who wants the same setup on a compatible TV.

## Support Streemin'

Enjoying the app? You can support Streemin’ with a voluntary contribution via monobank. Thanks for giving it a spin. ❤️

[![Donate via monobank](https://img.shields.io/badge/Donate-monobank-9f1853?style=for-the-badge)](https://send.monobank.ua/jar/HPFdL9Mzw)

![Streemin' showing the file queue, TV playback controls, screen mirroring, folder sharing, and the settings menu](streeming-demo.gif)

*Streemin' 1.9.5 interface demo with sample media, simulated playback, and an illustration of the settings menu. [Dark appearance](streeming-panel.png) · [Light appearance](streeming-panel-light.png).*

## What you can do

1. **Mirror your Mac or a single window at up to 4K with compatible TVs.** Put your whole display on the TV, or share one window's video on macOS 12.3 or later.
2. **Play files right from your Mac.** Hold one or more files from Finder over the Streemin’ icon in the macOS menu bar. When the panel opens, drop them into the highlighted **Files** section. Double-click a queued video, audio file, or photo to play it on the selected TV. A single click selects it. Use **Previous** and **Next** to browse photos. Streemin’ converts HEIC and HEIF to JPEG for direct playback.
3. **Browse your media folder on the TV.** Share a folder from your Mac and open it from the TV’s media sources.
4. **Run the playlist from your Mac.** Pick any file in the queue, play or pause, stop, or skip back and forth. The player shows elapsed and remaining time when available, with scrubbing on TVs that support seeking.
5. **Choose where mirroring audio plays.** Tick Mac, TV, or both. Changing TV audio during mirroring restarts the stream. On macOS 12, audio on both devices requires a multi-output device with BlackHole.
6. **Turn the TV up from your Mac.** Use the TV Volume slider in Files to adjust supported DLNA TVs from 0 to 100%, even with an empty queue. Full-display mirroring on macOS 13 or later can boost the signal sent to the TV up to 150%. Supported audio and video files played from the app can also be boosted to 150%. File boost prepares a temporary copy with re-encoded audio and reloads it on the TV. Resuming at the previous position depends on the TV’s seek support.
7. **Keep a streaming format for each TV.** Pick a preset once. Streemin' remembers the format you selected or the one your TV confirmed.
8. **Give your TV a quick test.** **Settings → Test TV** sends a short color pattern and tone, then checks whether the TV reports playback progress.
9. **Tune the startup buffer.** Adjust it for the H.264/AAC MPEG-TS compatibility format if you want to try reducing delay or making playback steadier.
10. **Feel the 100% boundary.** On a compatible Force Touch trackpad, you get one tap when you enter the boost range and another when your pointer enters the menu bar icon.

And more (TV discovery and refresh, permission reminders and shortcuts, automatic macOS appearance and language, audio setup help, Sparkle updates when a feed is configured).

## Languages

Streemin' follows your preferred languages in macOS. You can also choose a language just for Streemin' in **System Settings → General → Language & Region → Applications**. English is the fallback when none of your preferred languages is available.

The interface is available in Arabic, Cantonese, Chinese (Simplified and Traditional), Danish, Dutch, English, Finnish, French, German, Hebrew, Indonesian, Italian, Japanese, Korean, Malay, Norwegian Bokmål, Polish, Portuguese (Brazil and Portugal), Russian, Spanish, Swedish, Thai, Turkish, Ukrainian, and Vietnamese.

## Requirements

- A Mac running **macOS 12 or later**, with Apple silicon or an Intel processor. Single-window mirroring requires **macOS 12.3 or later**. System audio for full-display mirroring uses ScreenCaptureKit on macOS 13 or later. On macOS 12, BlackHole 2ch is an optional separate installation for system audio.
- A compatible **DLNA/UPnP TV or receiver**. For playback started from the Mac, it must accept remote playback commands. For browsing a shared folder, it needs a DLNA media browser.
- A Mac and TV on the **same local network**. They can use the same Wi‑Fi or connect to the same home router by Ethernet. Guest Wi‑Fi or device isolation can prevent discovery.
- **Local Network** access when macOS asks. **Screen Recording** permission is required for screen or window mirroring.
- Install [FFmpeg](https://ffmpeg.org/download.html) for screen mirroring and media that needs transcoding. With Homebrew, run `brew install ffmpeg`.

## Build from source

Download `streemin-source-1.11.6.zip` from the [1.11.6 release](https://github.com/McKanz1e/streemin/releases/tag/v1.11.6). Extract it on a Mac with the Xcode command-line tools and Python 3, then run `bash build.sh` in the extracted directory. The archive includes `BUILD.md` with the details.

## Get started

1. Open your local build from `dist/`. Streemin’ appears in the macOS menu bar.
2. Connect your Mac and TV to the same local network.
3. Open Streemin' from the menu bar and select your TV. To share your screen, grant screen recording permission when macOS asks.

While you play a file, mirror a display or window, or keep the media library shared, Streemin' prevents the Mac from sleeping due to inactivity. The built-in display can still turn off according to your macOS settings. Symbols beside the menu bar icon identify each active mode.

Click outside the panel, click the menu bar icon again, or press **Esc** to hide it. Your queue stays in place. Drag the handle at the bottom of the panel to adjust its height.

## TV compatibility and feedback

Direct file playback and browsing a shared folder were tested on a Hisense TV running VIDAA. Screen mirroring and format support can vary by TV model.

The **Streaming Quality** picker in **Main Display** controls live screen and window mirroring. It offers 576p, 720p, 1080p, 1440p (QHD) and 2160p (4K UHD) profiles at up to **25 fps** over DLNA. Above 1080p, the TV must support the selected resolution in a live H.264 MPEG-TS stream.

**Direct file playback and the DLNA media server** send the original file with the default picture settings and playback controls. File boost alone re-encodes audio and preserves the video stream. Streemin' applies no frame-rate cap in either mode. A 60 fps file reaches the TV at its original frame rate. Whether the TV plays it smoothly depends on the TV’s support for the codec, resolution, and frame rate, plus the available network speed. Playback at 4K, 8K, and 60 fps has not been verified.

Open **Settings → TV Picture Settings** to adjust brightness, contrast, saturation, gamma and hue for the selected TV. Turn on **Remember picture settings for this TV** to keep them across app launches. The Mac processes the picture before sending it to the TV. Applying changes reconnects live DLNA streams. Reopen a library video to apply changes there. Adjusted files need time to prepare. The **Video adjustments** button in **Files** also offers speed, aspect ratio, crop and rotation for direct playback. Use **Use Default**, then **Apply**, to reset the controls together.

Live screen mirroring has a delay. On one Hisense TV running VIDAA, the picture was roughly 7–8 seconds behind with Streemin' 1.6.2. The delay can vary with the TV, streaming format, and network conditions. Mirroring works best for showing slides or other content that can tolerate a delay. For tasks that need instant feedback, such as typing, moving windows, or gaming, use a directly connected second monitor.

Use **Settings → Streaming Buffer** to set the startup buffer for the H.264/AAC MPEG-TS compatibility format. The default is 3 MiB. A smaller buffer may reduce delay and can make playback less stable. You can save a change during mirroring. It takes effect the next time you start a stream.

Tried it on your TV? I’d love to hear how it went. 💬 Open **Issues → New issue** to share a compatibility report, report a bug, or suggest a feature. Include your TV model, macOS version, Streemin' version, and what you tried. If something broke, a few steps to reproduce it help.

## Developer website

See the [Streemin’ page on Apparoo Labs](https://apparoolabs.pages.dev/streemin/) for the demo and app details.

<!-- Turn the text above into a link when the developer website is ready. -->

## License and redistribution

Streemin' is a noncommercial fork of MirrorCast for macOS. Use, modification, and redistribution of the fork are permitted for noncommercial purposes under [PolyForm Noncommercial 1.0.0](LICENSE.md). Keep the license and required notices when sharing copies. For commercial use of the inherited MirrorCast code, see the [upstream licensing terms](https://github.com/greensteindesign/mirrorcast-macos#licence).

Bundled FFmpeg is distributed under its own LGPL 2.1-or-later license.

## Credits

- Thanks to the [Sparkle contributors](https://sparkle-project.org/) for the macOS update framework. See the [Sparkle license](https://github.com/sparkle-project/Sparkle/blob/2.10.1/LICENSE).
- Thanks to René Grebenstein and Greenstein Design for [MirrorCast for macOS](https://github.com/greensteindesign/mirrorcast-macos), the foundation for screen mirroring and TV discovery and control in Streemin'. MirrorCast is licensed under [PolyForm Noncommercial 1.0.0](LICENSE.md).
- Thanks to the [FFmpeg contributors](https://ffmpeg.org/) for the screen capture and encoding tools. Builds with bundled FFmpeg run it as a separate executable under the [LGPL 2.1 or later](https://ffmpeg.org/legal.html). The corresponding source, build script, and license are in `Contents/Resources/FFmpeg/` inside the application bundle.
- Thanks to [Existential Audio](https://github.com/ExistentialAudio/BlackHole) for BlackHole 2ch, an optional audio loopback driver on macOS 12. The driver is installed separately. On macOS 13 and later, Streemin' uses Apple’s [ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) for system audio.
- Thanks to the [Universal Media Server](https://github.com/UniversalMediaServer/UniversalMediaServer) contributors and the [Serviio community](https://forum.serviio.org/) for TV compatibility references. See also the [UPnP specifications](https://openconnectivity.org/developer/specifications/upnp-resources/upnp/).

See [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for the component details and original copyright notice.
