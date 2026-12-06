# Air Translator

**Live voice translator for Second Life DJs, radio hosts and streamers.**
Speak your language — your listeners hear it in English (or 22 other languages) in real time.

**[⬇ Download the latest version](https://github.com/Salmadevaro1/AirTranslator/releases/latest)** ·
**[Installation guide with screenshots](docs/INSTALL.md)** ·
**[Visual guide (EN/RU)](https://salmadevaro1.github.io/AirTranslator/)**

![Air Translator main window](docs/img/app_main.png)

## What it does

- Listens to your microphone and recognises speech offline (Whisper small).
- Translates into 23 languages.
- Speaks the translation with a natural studio voice.
- Sends the translated voice into VB-Audio Virtual Cable, so SAM Broadcaster, RadioBOSS, BUTT or the Second Life viewer picks it up as a microphone.
- Music keeps playing in your broadcasting app; only the translated voice goes into the cable.
- Hotkeys: **F9** start / finish, **F10** abort.

## Demo and license

- **Demo** — 7 days or 20 phrases. No key needed, the trial starts on first launch.
- **PRO** — 1-year license key (starts with `AT1-`), **L$1,990**. The key is delivered after buying the HUD on the Second Life Marketplace.
- **Lifetime** — perpetual license key, **L$7,000**. No renewal.
- The key is offline and tied to a date, not to a computer — you can move it to another PC.

## Quick start

1. Download `AirTranslator-Setup-X.Y.Z.exe` and run it. Windows SmartScreen: **More info → Run anyway** (the installer is not code-signed).
2. Install [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) and reboot.
3. In Air Translator: **МИКРОФОН** = your microphone, **ВЫХОД** = **CABLE Input**, choose your language and the listeners' language.
4. In SAM / RadioBOSS / BUTT / Second Life: microphone = **CABLE Output**.
5. Press **F9**, speak a phrase, press **F9** again.

Full step-by-step guide: **[docs/INSTALL.md](docs/INSTALL.md)** — English and Russian.

## Requirements

- Windows 10/11 64-bit
- A microphone
- VB-Audio Virtual Cable (free)
- SAM Broadcaster, RadioBOSS, BUTT or the Second Life viewer
- Internet for translation (speech recognition works offline)

## Support

IM **SebastyanSalmadevaro** in Second Life. When reporting a problem, include the app version (window title), the first log lines and the selected MIC / OUTPUT devices.

## Notes

- Interface: **English, Russian and Turkish** — auto-detected from Windows, switch with **LANG** in the top-left corner.
- The installer is not code-signed, so Windows SmartScreen may warn. This is expected.
