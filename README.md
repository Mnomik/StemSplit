# StemSplit

**Local audio stem separation for Windows, powered by Demucs. No cloud uploads required.**

**v0.3.1 · Windows · GPL-3.0-or-later**

[Download Windows installer](https://github.com/Mnomik/StemSplit/releases/download/v0.3.1/StemSplit-Setup-0.3.1.exe) · [Release notes](https://github.com/Mnomik/StemSplit/releases/tag/v0.3.1) · [Release history](RELEASES.md)

![StemSplit for Windows, showing the track, separation settings and output folder](CapturaStemsSpit.PNG)

## Overview

StemSplit separates music tracks into individual stems on your Windows computer using Demucs. Your audio is processed locally, without uploading your tracks to the cloud.

## Features

- Local audio source separation powered by Demucs.
- Separation profiles and configurable output folder.
- Audio preview.
- Compact English and Spanish controls for the main interface.

Version 0.3.1 fixes audio preview loading and adds compact **ES** and **EN** controls. Some dialogs and engine messages remain in Spanish.

## Installation

Download `StemSplit-Setup-0.3.1.exe` (approximately 271 MB) and run it to install StemSplit or update an existing installation. It includes Electron, Python and Demucs. The first separation may need an internet connection to download model weights.

The installer SHA-256 digest published by GitHub is:

```text
88073a967584a68b2a0865fe14bba4627e8b048f3c8bc1e4d475cc9ca906f873
```

To compare the installer with the published digest, run `Get-FileHash -Algorithm SHA256` followed by the path to the downloaded file in PowerShell.

## System requirements

- Windows for the downloadable installer.
- Sufficient free disk space for the installation, model weights and separated audio.
- Internet access may be required for the initial model download.

Processing time and resource usage depend on the separation model, track length and hardware. Exact minimum CPU, RAM and supported Windows versions have not been established here.

## Usage

1. Choose a track.
2. Select a separation profile and an output folder.
3. Click **Separate stems**.

The file picker and drop zone accept MP3, WAV, FLAC, M4A, OGG, AAC and AIFF extensions. Actual decoding depends on the audio codec and installed backend; these formats have not all been tested in this review.

Each result is saved in a folder ending in `_stems`, named after the track.

## Run version 0.3.1 from source on Windows

Install Node.js with npm, Python 3.12 with the Windows Python launcher, and Git. For audio formats that need FFmpeg, install FFmpeg and make sure `ffmpeg` and `ffprobe` are on your PATH. Run the following in PowerShell:

```powershell
git clone https://github.com/Mnomik/StemSplit.git
cd StemSplit
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install "demucs==4.1.0"
npm.cmd install
npm.cmd start
```

If Demucs is already installed, you can skip the two Python commands and set `$env:STEM_LOCAL_PYTHON` to the full path of that environment's `python.exe` before starting StemSplit. The first separation may need internet access to download model weights. Your audio is processed on your computer.

## Build and reproducibility

See [BUILD.md](BUILD.md) for the verified source/dependency inventory, checks performed and outstanding Windows packaging requirements.

## Feedback and support

- [Report an issue or suggest an improvement](https://github.com/Mnomik/StemSplit/issues).
- Include your application version, Windows version, steps to reproduce the issue and any relevant error message. Avoid including private files or personal information.
- For vulnerabilities, follow the private reporting instructions in [SECURITY.md](SECURITY.md).
- Explore the other tools in the [ON AIR software collection](https://github.com/Mnomik/On-AIR).

## License

StemSplit is licensed under the GNU General Public License, version 3 or any later version (`GPL-3.0-or-later`). See [LICENSE](LICENSE).

---

Part of [ON AIR](https://github.com/Mnomik/On-AIR) · Developed by [Mnomik](https://github.com/Mnomik).
