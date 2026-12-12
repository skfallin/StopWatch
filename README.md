<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![MIT License][license-shield]][license-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/skfallin/StopWatch">
    <img src="ios/StopWatch/Assets.xcassets/AppIcon.appiconset/AppIcon.png" alt="StopWatch logo" width="80" height="80">
  </a>

  <h3 align="center">StopWatch</h3>

  <p align="center">
    Community firmware for M5Stack StopWatch C152, with a native iPhone Companion app and optional Home Assistant and Spotify integrations.
    <br />
    <a href="docs/SETUP.md"><strong>Explore the docs &raquo;</strong></a>
    <br />
    <br />
    <a href="https://github.com/skfallin/StopWatch/issues/new?template=bug_report.md">Report Bug</a>
    &middot;
    <a href="https://github.com/skfallin/StopWatch/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

[![StopWatch firmware screens: clock faces, stopwatch, timer and focus mode][product-screenshot]](https://github.com/skfallin/StopWatch)

<sub>Screens rendered on the host with <code>tools/render_clock_preview.py</code>.</sub>

StopWatch is community firmware for the **M5Stack StopWatch C152** (ESP32-S3), paired with a native SwiftUI iPhone Companion app and optional Home Assistant / Spotify integrations. It is not an official M5Stack product.

Current status: public beta candidate **firmware `0.18.0-beta.1`**, **Companion `0.9.0` (build 22)**, **BLE protocol `1`**. Preparing this repository for a beta does not imply that signed apps or downloadable release binaries have already been published.

Everything core to the device works locally without a project account or shared cloud service:

* Clock faces, timer, stopwatch, Focus (Pomodoro) and voice recording directly on the C152.
* Badge photos and animated GIFs, voice-note downloads (over pinned HTTPS or BLE) and on-device Apple Speech transcription through the iPhone Companion.
* USB presentation remote (Slide) standalone, plus mouse pointer and keyboard input (Bridge) from the paired iPhone.
* English and Italian interfaces across firmware, local Wi-Fi portal and iPhone app. New devices start in English and UTC; existing saved configurations retain Italian and `Europe/Rome`.
* Optional Home Assistant (MQTT and blueprints) and Spotify control using your own installation and credentials, either over direct 2.4 GHz Wi-Fi or via the iPhone remote bridge.

Supported hardware is **M5Stack StopWatch C152 only**. Android, App Store/TestFlight distribution and Companion OTA firmware updates are not part of this beta.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![ESP32][ESP32-badge]][ESP32-url]
* [![C++][Cpp-badge]][Cpp-url]
* [![PlatformIO][PlatformIO-badge]][PlatformIO-url]
* [![Arduino][Arduino-badge]][Arduino-url]
* [![Swift][Swift-badge]][Swift-url]
* [![SwiftUI][SwiftUI-badge]][SwiftUI-url]
* [![Home Assistant][HomeAssistant-badge]][HomeAssistant-url]
* [![Python][Python-badge]][Python-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

Back up your voice notes and personal content before replacing firmware. Ordinary updates preserve the existing partition layout (`partitions.csv`), configuration, notes and Badge. **Do not erase flash or run `uploadfs` for an ordinary update.** Installing over another firmware's partition layout is a separate, potentially destructive step.

The USB FIDO2 security-key prototype is disabled in the default `stopwatch` build. The opt-in `stopwatch-lab` environment is strictly for test accounts; it has no flash-extraction protection or independent security audit. See [LAB limitations](docs/SECURITY_KEY.md).

### Prerequisites

* **Hardware:** M5Stack StopWatch C152 and a USB data cable.
* **Firmware build (macOS, Linux or Windows):** Git and Python 3.11+ with `venv` and `pip`, plus Internet access for pinned PlatformIO dependencies. Generated fonts, sound data and localization catalogs are already included in the repository.
* **Host tests:** `clang` / `clang++` with C++17 (the complete test suite, including audio archive and Swift checks, requires macOS).
* **iPhone Companion:** macOS, Xcode, an Apple signing team and an iPhone running **iOS 17+**.

### Installation

1. Clone the repository and create a Python virtual environment:
   ```sh
   git clone https://github.com/skfallin/StopWatch.git
   cd StopWatch
   python3 -m venv .venv
   .venv/bin/python -m pip install -r requirements-dev.txt
   ```
   On Windows, replace `.venv/bin/python` with `.venv\Scripts\python.exe`.

2. Build the normal firmware (`stopwatch` environment, with pinned PIOArduino 55.03.37, M5Unified 0.2.27, M5GFX 0.2.34 and ArduinoJson 7.4.2):
   ```sh
   .venv/bin/python -m platformio run -e stopwatch
   ```

3. Connect the C152 over USB, list serial ports and flash the firmware (replace `YOUR_PORT` with the detected port):
   ```sh
   .venv/bin/python -m platformio device list
   .venv/bin/python -m platformio run -e stopwatch --target upload --upload-port YOUR_PORT
   ```
   If flashing does not start, hold power/reset for about two seconds until the green LED lights up, release and retry. On a first installation with uninitialized storage, initialize it from `System -> Diagnostics -> Storage / RAM` on the device.

4. *(Optional)* Install or update the Microclick UI sound pack without erasing recordings:
   ```sh
   .venv/bin/python tools/build_sound_installer.py /tmp/stopwatch-sound-installer
   ```
   Follow the upload command printed by the script, wait for `[audio-store] pronto=1 cache=1`, then upload the normal `stopwatch` firmware again.

5. *(Optional)* Build and install the iPhone Companion:
   Open `ios/StopWatch.xcodeproj` in Xcode, select the `StopWatch` target and your Apple Team under Signing & Capabilities (pick a custom bundle ID if `dev.stopwatch.companion` is unavailable to your team, and keep it on future updates), connect your iPhone and run. See [ios/README.md](ios/README.md) for details.

6. *(Optional)* Configure Home Assistant and Spotify using your own MQTT broker and the blueprints in `home_assistant/blueprints/`. See [home_assistant/README.md](home_assistant/README.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE EXAMPLES -->
## Usage

### Initial device setup

1. On the C152, open `System -> iPhone` and press **B** to show the 6-digit pairing code (active for 90 seconds), then pair from the iPhone Companion.
2. In Companion `Settings -> Language and time zone`, choose English or Italian and a supported time zone. Alternatively, open `System -> Wi-Fi browser` on the device, scan the QR code to join the temporary network and open the local portal (username `stopwatch` and the random password shown on screen).
3. Select the on-device transcription language in Companion Settings (`en-US`, `en-GB` or `it-IT`). Device language, app language (which follows iOS), transcription language and USB keyboard layout are independent settings.

### Device controls

Apps are organized into three home groups: **Home** (Home, Spotify), **Pocket** (Notes, Badge, Clock, Focus) and **Tools** (System, Bridge, Key, Slide).

* **Tap / A or B on Home:** navigate groups and open the selected app.
* **Horizontal swipe:** switch group; **vertical swipe on Home:** rotate app selection.
* **Hold A:** back or cancel; **hold A+B:** return to Home.
* **Hold B, then release:** record a voice note (wait for `REC` before speaking) and save on release.
* **Swipe down from top center:** quick settings (Do Not Disturb, brightness, interface volume).
* **USB Slide (standalone):** A previous slide, B next slide, touch screen to blackout/resume.
* **USB Bridge (with iPhone):** one-finger pointer, two-finger scroll, one/two-finger tap for left/right click and keyboard entry matching your computer's layout (US/ABC or Italian PC).

### Verification and documentation

Run the local verification script without flashing a device:

```sh
.venv/bin/python tools/verify.py --firmware
```

| Guide | Purpose |
|---|---|
| [Setup](docs/SETUP.md) | Build, flash, sound pack, configure and update |
| [iPhone Companion](ios/README.md) | Xcode build, pairing, notes, Badge and USB Bridge |
| [Home Assistant & Spotify](home_assistant/README.md) | MQTT discovery, blueprints and iPhone remote bridge |
| [Navigation](docs/UI_NAVIGATION.md) | Touch and physical button controls |
| [USB Control](docs/USB_CONTROL.md) | Pointer, keyboard and presentation remote |
| [Architecture](docs/ARCHITECTURE.md) | Firmware modules, storage and transports |
| [Development](docs/DEVELOPMENT.md) | Repeatable local and CI verification checks |
| [Beta Status](docs/STATUS.md) | Scope, local verification results and hardware checklist |
| [Security Key (LAB)](docs/SECURITY_KEY.md) | Limits of the opt-in `stopwatch-lab` FIDO2 prototype |
| [Security](SECURITY.md) | Credentials handling and vulnerability reporting |
| [Third-party Notices](docs/THIRD_PARTY.md) | Dependency and asset licenses |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

The items below reflect the current beta candidate checklist in [docs/STATUS.md](docs/STATUS.md):

- [x] Core standalone firmware (clock faces, timer, stopwatch, Focus, voice notes, Badge, USB Slide/Bridge)
- [x] English and Italian localization across firmware, local Wi-Fi portal and iPhone Companion
- [x] Native iOS 17+ Companion app with BLE protocol 1, HTTPS note downloads and on-device transcription
- [x] Optional Home Assistant MQTT blueprints, Spotify controls and iPhone HTTPS/WebSocket remote bridge
- [x] Local verification suite (firmware, sound installer, C++/Python checks, 45 Swift tests, unsigned simulator build and host render checks)
- [ ] Physical C152 + iPhone hardware validation across new installs, upgrades, audio, Badge, Home Assistant/Spotify and USB layouts
- [ ] Remote GitHub Actions CI verification on the final release commit and signed/checksummed release artifacts
- [ ] Public release tagging and GitHub private vulnerability reporting setup

See the [open issues](https://github.com/skfallin/StopWatch/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are welcome. Before opening a pull request, read [CONTRIBUTING.md](CONTRIBUTING.md), [docs/SETUP.md](docs/SETUP.md) and [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md). Keep changes focused, preserve BLE protocol compatibility and user files, and clearly distinguish host test results from physical hardware checks.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/my-change`)
3. Run the relevant verification checks (`tools/verify.py`) and review your diff
4. Commit your changes (`git commit -m 'Add my change'`)
5. Push to the branch (`git push origin feature/my-change`)
6. Open a pull request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Top contributors

<a href="https://github.com/skfallin/StopWatch/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=skfallin/StopWatch" alt="contrib.rocks image" />
</a>

<!-- LICENSE -->
## License

Original project code is distributed under the MIT License. See [LICENSE](LICENSE) for full text. Third-party dependencies, assets and trademarks retain their own licenses and terms; see [docs/THIRD_PARTY.md](docs/THIRD_PARTY.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

* GitHub: [skfallin](https://github.com/skfallin)
* Website: [torinz.it](https://torinz.it)
* Project Link: [https://github.com/skfallin/StopWatch](https://github.com/skfallin/StopWatch)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [M5Unified](https://github.com/m5stack/M5Unified) & [M5GFX](https://github.com/m5stack/M5GFX) for M5Stack C152 hardware and display support
* [PIOArduino / Arduino ESP32](https://github.com/pioarduino/platform-espressif32) for the ESP32-S3 platform toolchain
* [ArduinoJson](https://arduinojson.org/) for firmware JSON serialization
* [Inter](https://rsms.me/inter/) font (SIL OFL) for UI typography
* [Kenney Interface Sounds](https://kenney.nl/assets/interface-sounds) (CC0) for the Microclick sound pack
* [CanoKey core](https://github.com/canokeys/canokey-core) (Apache-2.0) for the opt-in `stopwatch-lab` FIDO2 prototype

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/skfallin/StopWatch.svg?style=for-the-badge
[contributors-url]: https://github.com/skfallin/StopWatch/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/skfallin/StopWatch.svg?style=for-the-badge
[forks-url]: https://github.com/skfallin/StopWatch/network/members
[stars-shield]: https://img.shields.io/github/stars/skfallin/StopWatch.svg?style=for-the-badge
[stars-url]: https://github.com/skfallin/StopWatch/stargazers
[issues-shield]: https://img.shields.io/github/issues/skfallin/StopWatch.svg?style=for-the-badge
[issues-url]: https://github.com/skfallin/StopWatch/issues
[license-shield]: https://img.shields.io/github/license/skfallin/StopWatch.svg?style=for-the-badge
[license-url]: https://github.com/skfallin/StopWatch/blob/main/LICENSE
[product-screenshot]: images/screenshot.png
[ESP32-badge]: https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white
[ESP32-url]: https://www.espressif.com/
[Cpp-badge]: https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white
[Cpp-url]: https://isocpp.org/
[PlatformIO-badge]: https://img.shields.io/badge/PlatformIO-FF7F00?style=for-the-badge&logo=platformio&logoColor=white
[PlatformIO-url]: https://platformio.org/
[Arduino-badge]: https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white
[Arduino-url]: https://www.arduino.cc/
[Swift-badge]: https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white
[Swift-url]: https://www.swift.org/
[SwiftUI-badge]: https://img.shields.io/badge/SwiftUI-0D96F6?style=for-the-badge&logo=swift&logoColor=white
[SwiftUI-url]: https://developer.apple.com/xcode/swiftui/
[HomeAssistant-badge]: https://img.shields.io/badge/Home%20Assistant-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white
[HomeAssistant-url]: https://www.home-assistant.io/
[Python-badge]: https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white
[Python-url]: https://www.python.org/
