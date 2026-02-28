# Building

SoloMiner can be packaged as a standalone `.app` bundle using PyInstaller or py2app.

## App Icon

The `SoloMiner.icns` file is generated from `logo.png` (2400x2388 PNG) and contains all standard macOS icon sizes (16x16 through 1024x1024, including @2x variants). Both build tools reference this file.

To regenerate the icon from a new logo:
```bash
mkdir -p SoloMiner.iconset
for size in 16 32 64 128 256 512 1024; do
    sips -z $size $size logo.png --out SoloMiner.iconset/icon_${size}x${size}.png
done
# Create @2x variants
cp SoloMiner.iconset/icon_32x32.png SoloMiner.iconset/icon_16x16@2x.png
cp SoloMiner.iconset/icon_64x64.png SoloMiner.iconset/icon_32x32@2x.png
cp SoloMiner.iconset/icon_256x256.png SoloMiner.iconset/icon_128x128@2x.png
cp SoloMiner.iconset/icon_512x512.png SoloMiner.iconset/icon_256x256@2x.png
cp SoloMiner.iconset/icon_1024x1024.png SoloMiner.iconset/icon_512x512@2x.png
rm SoloMiner.iconset/icon_64x64.png SoloMiner.iconset/icon_1024x1024.png
iconutil -c icns SoloMiner.iconset -o SoloMiner.icns
rm -rf SoloMiner.iconset
```

## PyInstaller (Recommended)

```bash
pip3 install pyinstaller
pyinstaller SoloMiner.spec
```

Output: `dist/SoloMiner.app`

### Spec File Details (`SoloMiner.spec`)

**Entry point:** `main.py`

**Data files:** `logo.png` is bundled into the app root (used by the About screen).

**Hidden imports:** PyInstaller can't auto-detect all PyObjC submodules. The spec explicitly lists:
- 28 `objc._*` internal modules
- 7 `Foundation._*` modules
- 5 `AppKit._*` modules
- 4 `Metal._*` modules
- 7 `Quartz.*` modules (QuartzCore, CoreGraphics)
- All `solominer.*` modules

**EXE options:**
- `console=False` (GUI app, no terminal window)
- `argv_emulation=False` (not needed for menu bar app)
- `upx=True` (compress binaries)
- `strip=False` (preserve debug symbols for crash reports)

**BUNDLE (Info.plist):**
- `CFBundleIconFile: SoloMiner` (references `SoloMiner.icns`)
- `LSUIElement: True` (menu bar app, no dock icon)
- `NSHighResolutionCapable: True` (Retina support)
- `LSMinimumSystemVersion: 12.0` (macOS Monterey)
- Bundle identifier: `com.cooperwang.solominer`

## py2app

```bash
pip3 install py2app
python3 setup.py py2app
```

Output: `dist/SoloMiner.app`

### setup.py Details

- `iconfile: "SoloMiner.icns"`
- `data_files: [("", ["logo.png"])]` (bundles logo into Resources)
- Same `LSUIElement`, `NSHighResolutionCapable`, `LSMinimumSystemVersion` settings
- `packages: ["solominer"]`
- `includes: ["objc", "Foundation", "AppKit", "Metal", "Quartz"]`

Note: py2app requires Python <= 3.13 as of py2app 0.28.

## Nuitka (Advanced)

```bash
pip3 install nuitka
python3 -m nuitka --macos-app-name=SoloMiner --macos-app-mode=ui-element \
    --include-package=solominer --include-module=objc \
    --include-module=Foundation --include-module=AppKit \
    --include-module=Metal --include-module=Quartz \
    --standalone --onefile main.py
```

## CI/CD Pipeline

### Build Workflow (`.github/workflows/build.yml`)

**Trigger:** Push to `main` branch, but only builds every 4th commit:
```bash
COMMIT_COUNT=$(git rev-list --count HEAD)
if [ $((COMMIT_COUNT % 4)) -eq 0 ]; then
    # build
fi
```

**Environment:** macOS 14 runner, Python 3.12

**Steps:**
1. Install dependencies (`requirements.txt` + `pyinstaller`)
2. Verify imports work (smoke test)
3. Build with `pyinstaller SoloMiner.spec`
4. Verify app bundle exists and Info.plist is valid
5. Zip as `SoloMiner-macos.zip`
6. Upload as GitHub Actions artifact (30-day retention)
7. Create GitHub Release with tag `v{VERSION}-build{COMMIT_COUNT}`

### Pages Workflow (`.github/workflows/pages.yml`)

Deploys the `docs/` directory to GitHub Pages on changes to `docs/**`.

Uses `actions/upload-pages-artifact` + `actions/deploy-pages`.

## macOS Security (Gatekeeper)

Since the app is not signed with an Apple Developer certificate, macOS blocks it on first launch. Users need to:

1. Try to open the app (it gets blocked)
2. Go to **System Settings > Privacy & Security**
3. Click **Open Anyway** next to the SoloMiner blocked message
4. Click **Open** in the confirmation dialog

Alternative: Right-click > **Open** > **Open**.
