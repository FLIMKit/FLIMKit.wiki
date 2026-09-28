# Compiled App (macOS / Windows / Linux)

FLIMKit can be packaged as a standalone executable - no Python needed on the target machine.

## Build

```bash
python install.py --dev   # installs PyInstaller (and test requirements)
python build_and_sign.py
```

Output: `dist/FLIMKit.app` (macOS) or `dist/FLIMKit` / `dist/FLIMKit.exe` (Linux/Windows).

## GPU acceleration in the compiled app

The compiled app bundles whatever GPU libraries are present on the **build machine**. The GPU backend is not fetched or probed at runtime from an external install, it must be baked in at build time.

| Build machine | GPU bundled |
|---|---|
| Apple Silicon (M-series) Mac with `mlx` installed | MLX + PyTorch MPS |
| Intel Mac | CPU only (no Metal GPU) |
| Linux/Windows with CUDA PyTorch | CUDA |
| Linux/Windows with ROCm PyTorch | ROCm |

**If you need GPU acceleration in the compiled app, build it yourself on the machine (or OS/hardware type) where it will run.** A pre-built binary downloaded from Releases will only have GPU support if it was built on matching hardware.

`build_and_sign.py` detects and bundles GPU backends automatically, run it on the target hardware after running `python install.py` to install the right backend.

## Development builds

Every push to `main` that touches the code builds the app again as FLIMKitDEV
and publishes it on the [Releases](https://github.com/FLIMKit/FLIMKit/releases)
page as a pre-release tagged `dev-YYYY.MM.DD`, with the documentation PDF as it
stood at that commit. It is not a release: nothing goes to PyPI, and the update
check ignores it. A second push on the same day replaces that day's build.

`FLIMKitDEV-macos.zip`, `FLIMKitDEV-windows.zip` and `FLIMKitDEV-linux.zip`
unzip to an app named FLIMKitDEV, so it can sit beside the released FLIMKit. Its
version reads as the last release plus the date, for example
`0.13.8+dev.2026.09.30`. Both share the settings in `~/.flimkit`.

A push that changes `flimkit/_version.py` is a release, so the version tag
builds it instead.

## Documentation PDF

`Docs/build_pdf.py` turns this file into a PDF. It needs `markdown` and
`weasyprint`, and WeasyPrint needs Pango.

```bash
pip install markdown weasyprint
python Docs/build_pdf.py FLIMKit-docs.pdf
```

## macOS notes

The app is self-signed (ad-hoc). If you built it locally, Gatekeeper won't prompt because there's no quarantine flag. For distribution to other machines, you need a paid Apple Developer ID and notarization via `xcrun notarytool`.

Uses `--onedir` for a proper `.app` bundle and avoids the two-dock-icon issue you get with `--onefile`'s two-stage launcher.

## Output file location

All output files are saved to the same directory as the input PTU file. The working directory inside the bundle is read-only.

## Machine IRF

Machine IRFs are stored in `~/.flimkit/machine_irf/` (created automatically). The app ships with a bundled default until you build your own. After saving a new machine IRF, restart the app, or point File > Preferences... > Files > Default machine IRF (.npy) at it, which takes effect at once.
