# Build and reproducibility

## Source inventory

- Published tag: [v0.3.1](https://github.com/Mnomik/StemSplit/tree/v0.3.1). The current `package.json` and application source files match the Git blob SHAs at that tag.
- Electron: `37.10.3` (exact version declared in `package.json`).
- Node.js/npm: used to launch the source; exact tested versions are not documented.
- Python: the README specifies Python 3.12 and Demucs `4.1.0`. The engine invokes Demucs and uses PyTorch to detect CPU/CUDA availability. FFmpeg may be needed for audio decoding. Exact transitive dependency and model-weight versions have not been recorded.
- Refer to [README.md](README.md#run-version-031-from-source-on-windows) for the source launch instructions.

## Checks performed (2026-12-20)

- Node.js 24.24.0: syntax checks passed for `src/main.js`, `src/preload.js`, `src/renderer/renderer.js` and `src/renderer/language.js`, without running Electron.
- `package.json` is valid JSON and declares the existing start script and Electron version.
- GitHub reports the original installers and their SHA-256 digests (see [RELEASES.md](RELEASES.md)). No installer was independently downloaded, hashed or executed for this review.

## Reproducing the Windows installer

Not yet verified. The published source tree does not include a package lockfile, a frozen Python dependency environment, a Windows packaging script/configuration or a manifest of the bundled engine and model files. The original packaging setup and exact toolchain must be recovered and tested on Windows. A clean dependency install, GUI test, audio extraction test and independent build comparison are still required.

No dependency versions, application source or existing release assets were changed during this documentation review.
