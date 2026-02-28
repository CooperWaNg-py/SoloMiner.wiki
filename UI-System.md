# UI System

SoloMiner has three interfaces: a native macOS GUI, a curses-based TUI, and a CLI. All share the same engine.

## macOS GUI (`solominer/ui.py`)

### Popover Architecture

The GUI uses a single `NSPopover` attached to an `NSStatusBar` item. All screens (Dashboard, Settings, Stats, Logs) render inside the same popover with in-place navigation.

**Fixed size:** `380 x 600` pixels. The popover size never changes during navigation. This prevents the macOS "teleporting popover" bug where the system repositions the popover when its content size changes.

**Layout:**
```
+------ 380px -------+
| Nav Bar (36px)     |  Hidden on Dashboard, shown on subpages
| [Back]  [Title]    |
+--------------------+
|                    |
| Content Container  |  564px tall (600 - 36)
| (screen views)     |  Screens are rebuilt on each navigation
|                    |
+--------------------+
```

### Navigation

- `_current_screen`: tracks active screen name (`"dashboard"`, `"settings"`, `"stats"`, `"logs"`)
- `_navigate_to(screen_name)`: removes all subviews from content container, builds new screen view, adds it
- No frame changes, no `setContentSize_` calls
- Settings has 4 sub-tabs (General, Pools, Mining, About) via `NSSegmentedControl`
- Stats has 3 sub-tabs (Overview, Sessions, Blocks)

### Dashboard Widgets

| Widget | Update Source |
|--------|-------------|
| Status dot + label | `engine.status` (color-coded: green=mining, orange=connecting, red=error) |
| Hashrate card | `engine.hashrate` (auto-scaled: H/s, KH/s, MH/s, GH/s) |
| Thread badge | `engine.active_thread_count` |
| Pool, Network, Algorithm | Config values |
| Shares | `accepted / (accepted + rejected)` |
| Difficulty | Scientific notation from `engine.difficulty` |
| Uptime | Computed from `engine.uptime_start` |
| GPU, Best Share, Peak, Jobs | From `engine.miner` and engine stats |

### Update Timer

An `NSTimer` fires every 1.0 second on `NSRunLoopCommonModes`. The `updateStats_` method only runs when `_current_screen == "dashboard"` to avoid manipulating views that no longer exist.

### Color Palette

| Name | RGB | Alpha | Usage |
|------|-----|-------|-------|
| `BG_DARK` | 30, 30, 30 | 1.0 | Main background |
| `BG_CARD` | 255, 255, 255 | 0.06 | Card backgrounds (glass effect) |
| `BG_CARD_HIGHLIGHT` | 255, 255, 255 | 0.10 | Active pool card |
| `TEXT_PRIMARY` | white | 1.0 | Primary text |
| `TEXT_SECONDARY` | 160, 160, 165 | 1.0 | Labels, hints |
| `ACCENT_BLUE` | 0, 122, 255 | 1.0 | Buttons, links |
| `ACCENT_GREEN` | 48, 209, 88 | 1.0 | Active/success states |
| `ACCENT_RED` | 255, 69, 58 | 1.0 | Errors, stop button |
| `ACCENT_ORANGE` | 255, 159, 10 | 1.0 | Warnings, connecting |
| `BORDER_COLOR` | 255, 255, 255 | 0.06 | Separators, borders |

### Log Colors

| Pattern (case-insensitive) | Color | Font |
|---|---|---|
| `SHARE FOUND` | Bright green (80, 255, 100) | Bold mono |
| `ERROR`, `REJECTED`, `FAILED` | Red (255, 69, 58) | Regular mono |
| `ACCEPTED`, `SUCCESSFUL`, `AUTHORIZED` | Green (48, 209, 88) | Regular mono |
| `[STRATUM` | Blue (50, 150, 255) | Regular mono |
| `[ENGINE` | Cyan (100, 210, 255) | Regular mono |
| Default | Gray (180, 180, 185) | Regular mono |

### Core Animation

All animations use `Quartz.CABasicAnimation` and only run when the Quartz framework is available:

| Animation | Property | From | To | Duration | Trigger |
|-----------|----------|------|----|----------|---------|
| Status dot pulse | `opacity` | 1.0 | 0.3 | 1.5s | Mining active |
| Hashrate card glow | `shadowOpacity` | 0.0 | 0.5 | 2.5s | Mining active |
| Connecting pulse | `opacity` | 1.0 | 0.3 | 1.0s | Connecting states |

All animations autoreverse and repeat infinitely. Timing function is `kCAMediaTimingFunctionEaseInEaseOut`.

### Bezel Style

Uses `NSBezelStyleRounded` (modern API). Falls back to numeric value `1` on older PyObjC versions:
```python
try:
    from AppKit import NSBezelStyleRounded as _BezelStyle
except ImportError:
    _BezelStyle = 1
```

### Event Monitor

A global event monitor closes the popover when clicking outside:
```python
NSEvent.addGlobalMonitorForEventsMatchingMask_handler_(
    NSEventMaskLeftMouseDown | NSEventMaskRightMouseDown,
    handler
)
```
This is necessary because `NSPopoverBehaviorTransient` doesn't work reliably with `NSApplicationActivationPolicyAccessory` apps. The handler does **not** return the event (global monitors must not return events, per Apple docs).

### Logs Refresh

When viewing logs, a 2-second `NSTimer` auto-refreshes the log view and scrolls to bottom. The timer is invalidated when navigating away from logs or when the popover closes.

---

## Terminal UI (`solominer/tui.py`)

### Architecture

Pure stdlib `curses` with `curses.wrapper()`. 500ms refresh (`stdscr.timeout(500)`).

### Screens

- **Dashboard:** Hashrate box with animated status indicator (`>>>` mining, `...` connecting, `!!!` error), stats rows, action hints
- **Settings:** 4 tabs (Mining, Pools, General, About) with field navigation
- **Stats:** 2 tabs (Overview with 2x2 card grid, Sessions table)
- **Logs:** Scrollable color-coded viewer

### Key Bindings

**Dashboard:**
| Key | Action |
|-----|--------|
| `M` | Toggle mining |
| `S` | Settings |
| `T` | Stats |
| `L` | Logs |
| `B` | Benchmark |
| `Q` | Quit |

**Settings:**
| Key | Action |
|-----|--------|
| `Tab` / `Shift-Tab` | Cycle tabs |
| `Up` / `Down` | Navigate fields |
| `Enter` | Edit/toggle field |
| `Left` / `Right` | Cycle values |
| `S` | Save |
| `Esc` / `Q` | Back |

**Pools tab:**
| Key | Action |
|-----|--------|
| `A` | Set active pool |
| `P` | Ping pool |
| `D` | Delete pool |
| `N` | Add new pool (interactive prompt) |
| `R` | Reset defaults |

**Logs:**
| Key | Action |
|-----|--------|
| `Up` / `Down` | Scroll 1 line |
| `PgUp` / `PgDn` | Scroll 20 lines |
| `R` | Refresh |
| `C` | Clear |

### Color Pairs

11 curses color pairs: header (white), accent (cyan), green, red, orange (yellow), dim, cyan, status bar (black on white), card, selected (black on cyan), blue.

---

## CLI (`cli.py`)

Standalone headless miner with ANSI-colored output. Uses `argparse`:

```bash
python3 cli.py --address bc1q... --pool public-pool.io --port 3333
python3 cli.py --benchmark
```

Features:
- Live stats line (overwritten with `\r\033[K`)
- SIGINT/SIGTERM handling
- Log drainer that tails `activity.log`
- `try/finally` around `engine.stop()` for clean shutdown
