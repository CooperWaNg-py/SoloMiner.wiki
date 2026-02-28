# Modifying the Code

This guide explains how SoloMiner is structured and how to make changes. It covers conventions, where things live, and how to add new features.

## Project Structure

```
SoloMiner/
    main.py                  Entry point, crash handlers, --tui routing
    cli.py                   Standalone CLI miner
    setup.py                 py2app build config
    SoloMiner.spec           PyInstaller build config
    SoloMiner.icns           macOS app icon (generated from logo.png)
    logo.png                 App logo (2400x2388 PNG)
    requirements.txt         Python dependencies
    solominer/
        __init__.py          Package init, __version__
        config.py            Configuration, persistence, validation, launchd
        engine.py            Mining engine, job processing, stratum orchestration
        metal_miner.py       Metal shader, GPU/CPU mining, header building
        stratum.py           Stratum v1 protocol client
        ui.py                PyObjC/AppKit macOS GUI
        tui.py               Curses terminal UI
    docs/
        index.html           GitHub Pages website
        logo.png             Logo for website
    .github/workflows/
        build.yml            PyInstaller build (every 4th commit)
        pages.yml            GitHub Pages deployment
```

## File Responsibilities

Each file has a clear responsibility. Don't mix concerns:

| File | Owns | Does NOT Touch |
|------|------|----------------|
| `config.py` | Config schema, file I/O, address validation, ping, launchd | Engine logic, UI, stratum protocol |
| `engine.py` | Mining loop, job processing, stratum lifecycle, stats | UI widgets, config file format, shader code |
| `metal_miner.py` | Metal shader, GPU dispatch, CPU fallback, header building | Stratum, UI, config |
| `stratum.py` | TCP connection, JSON protocol, subscribe/auth/submit | Mining logic, UI, config schema |
| `ui.py` | All AppKit views, navigation, animations, user actions | Mining internals, protocol details |
| `tui.py` | All curses views, key handling, screen drawing | AppKit, Metal, stratum internals |

## Conventions

### Version

The version string `1.3.0` appears in:
- `solominer/__init__.py` (`__version__`)
- `solominer/config.py` (`APP_VERSION`)
- `SoloMiner.spec` (`CFBundleVersion`, `CFBundleShortVersionString`)
- `setup.py` (`CFBundleVersion`, `CFBundleShortVersionString`)

Update all four when bumping the version.

### No Emojis

The UI uses no emojis anywhere -- not in labels, logs, buttons, or status text.

### Menu Bar Only

The app must always run as `NSApplicationActivationPolicyAccessory`. Never switch to `NSApplicationActivationPolicyRegular`. No dock icon, no separate windows.

### Fixed Popover Size

The popover is always 380x600. Never call `setContentSize_` during navigation. All views must fit within the content container (380 x 564 after the nav bar).

### Thread Safety

- Always use `_stratum_lock` when accessing `self.stratum`
- Always use `_job_lock` when accessing `self.current_job`
- Never do file I/O inside `_stats_lock`
- GUI updates must happen on the main thread (use `performSelectorOnMainThread_withObject_waitUntilDone_`)

## Common Modifications

### Adding a New Pool

Add it to `DEFAULT_POOLS` in `config.py`:
```python
DEFAULT_POOLS = [
    PoolConfig("public-pool.io(3333)", "public-pool.io", 3333, True),
    # ... existing pools ...
    PoolConfig("Your Pool", "pool.example.com", 3333, True),
]
```

Users can also add pools dynamically via the GUI/TUI.

### Changing the GPU Batch Size

In `engine.py`:
```python
GPU_BATCH_SIZE = 1 << 22  # 4M nonces -- increase for higher throughput, decrease for responsiveness
CPU_BATCH_SIZE = 1 << 16  # 65K nonces
```

Larger batches = higher throughput but slower job switching. Smaller batches = faster response to new jobs but more GPU dispatch overhead.

### Modifying the Metal Shader

The shader source is the `METAL_SHADER_SOURCE` string constant in `metal_miner.py`. Edit the MSL code inline. Key things to know:

- The shader is compiled at runtime via `device.newLibraryWithSource_options_error_()`
- Header words are big-endian uint32 (loaded with `struct.unpack(">I", ...)` in Python)
- The nonce must be `swap32()`-ed before insertion into the header block
- Target comparison is in Bitcoin LE convention (swap32 the hash words, compare against LE target)
- Use `atomic_store_explicit` with `memory_order_relaxed` for results

### Adding a New Setting

1. **Add field to `MinerConfig`** in `config.py`:
   ```python
   @dataclass
   class MinerConfig:
       my_setting: str = "default_value"
   ```

2. **Add UI control** in `ui.py` (in the appropriate settings tab builder method):
   ```python
   # In _build_settings_general, _build_settings_mining, etc.
   self._my_field = NSTextField.alloc().initWithFrame_(...)
   self._my_field.setStringValue_(self._config.my_setting)
   card.addSubview_(self._my_field)
   ```

3. **Save in the save handler**:
   ```python
   # In saveMiningConfig_ or saveGeneralConfig_
   self._config.my_setting = str(self._my_field.stringValue())
   save_config(self._config)
   ```

4. **Add to TUI** in `tui.py` if needed (in the corresponding `_draw_settings_*` and key handler).

### Adding a New Screen

1. Add a builder method in `ui.py`:
   ```python
   def _build_my_screen(self, w, h):
       view = NSView.alloc().initWithFrame_(NSMakeRect(0, 0, w, h))
       # ... add subviews ...
       return view
   ```

2. Add navigation in `_navigate_to`:
   ```python
   elif screen_name == "myscreen":
       self._my_view = self._build_my_screen(w, content_h)
       self._content_container.addSubview_(self._my_view)
   ```

3. Add the title:
   ```python
   titles = {
       "settings": "Settings",
       "stats": "Statistics",
       "logs": "Mining Logs",
       "myscreen": "My Screen",
   }
   ```

4. Add a button to navigate there from the dashboard.

### Changing the Color Theme

All colors are defined at the top of `ui.py` as module-level constants:
```python
BG_DARK = rgba(30, 30, 30)
ACCENT_BLUE = rgba(0, 122, 255)
# etc.
```

The `rgba()` helper takes 0-255 RGB values and 0.0-1.0 alpha:
```python
def rgba(r, g, b, a=1.0):
    return NSColor.colorWithCalibratedRed_green_blue_alpha_(r/255, g/255, b/255, a)
```

### Adding Address Validation for a New Format

Edit `validate_bitcoin_address()` in `config.py`. The function checks prefix, length, and character set. Add new cases to the mainnet/testnet prefix checks:

```python
# Example: add support for a new prefix
valid_bech32 = address.lower().startswith(("bc1q", "bc1p", "bc1newprefix"))
```

### Modifying the Stratum Client

Key callbacks in `stratum.py` that the engine depends on:

| Callback | Signature | Set By |
|----------|-----------|--------|
| `on_job` | `(StratumJob) -> None` | Engine stores job in `current_job` |
| `on_authorized` | `(bool) -> None` | Engine starts mining threads |
| `on_difficulty` | `(float) -> None` | Engine updates share difficulty |
| `on_share_result` | `(bool, Optional[str]) -> None` | Engine tracks accepted/rejected |
| `on_disconnect` | `() -> None` | Engine triggers reconnect |
| `on_error` | `(str) -> None` | Engine logs error |
| `on_status_change` | `(str) -> None` | Engine updates UI status |

If you add a new callback, set it up in `MiningEngine.start()` where the stratum client is created.

## Testing Changes

### Run from source
```bash
python3 main.py          # GUI
python3 main.py --tui    # Terminal UI
python3 cli.py --benchmark  # Quick GPU test
```

### Syntax check all files
```bash
python3 -m py_compile solominer/config.py
python3 -m py_compile solominer/engine.py
python3 -m py_compile solominer/metal_miner.py
python3 -m py_compile solominer/stratum.py
python3 -m py_compile solominer/ui.py
python3 -m py_compile solominer/tui.py
```

### Test a build
```bash
pip3 install pyinstaller
pyinstaller SoloMiner.spec
open dist/SoloMiner.app
```

## CI/CD Notes

- Builds trigger on every 4th commit to `main` (commit count % 4 == 0)
- The build runs on a macOS 14 GitHub Actions runner with Python 3.12
- Releases are tagged `v{VERSION}-build{COMMIT_COUNT}` (e.g. `v1.3.0-build12`)
- `logo.png` is bundled into the app as a data file
- `SoloMiner.icns` provides the app icon in Finder and the Dock (when dragging)

## Common Pitfalls

1. **Forgetting `_stratum_lock`**: Any access to `self.stratum` from a mining thread must go through the lock. The engine's `stop()` can set it to `None` at any time.

2. **Popover resizing**: Never change the popover's content size. Rebuild views at the fixed dimensions instead.

3. **File I/O in locks**: Never call `append_log()`, `save_stats()`, or any disk operation inside `_stats_lock`. Copy the values out, release the lock, then write.

4. **GPU nonce byte order**: The Metal shader loads header words as big-endian. The nonce must be `swap32()`-ed before insertion. The result nonce from the GPU is the raw value -- format it directly as `format(nonce, "08x")` for stratum.

5. **NSTimer leaks**: Any `NSTimer` created for a subview (like the logs refresh timer) must be invalidated when leaving that screen and when the popover closes.

6. **Global event monitor**: The handler must NOT return the event. Only local monitors return events.

7. **Version sync**: Update the version in all 4 files when bumping (`__init__.py`, `config.py`, `SoloMiner.spec`, `setup.py`).
