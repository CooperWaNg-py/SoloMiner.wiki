# Architecture

## System Overview

SoloMiner is a macOS menu bar application for solo Bitcoin mining. It runs as `NSApplicationActivationPolicyAccessory` (no dock icon, menu bar only) and uses Apple Metal for GPU-accelerated SHA-256d hashing.

```
+-----------------+
|  macOS Menu Bar |
|   (NSStatusBar) |
+--------+--------+
         |
  +------v-------+
  |  NSPopover    |    Single fixed-size popover (380x600)
  |  (380x600)    |    with in-place navigation
  |               |
  | +-----------+ |
  | | Dashboard | |<---+
  | | Settings  | |    |  All screens render in the
  | | Stats     | |    |  same content container
  | | Logs      | |----+
  | +-----------+ |
  +------+--------+
         |
  +------v--------+
  | MiningEngine  |    Orchestrates stratum + GPU mining
  +---+-------+---+
      |       |
+-----v--+ +--v---------+
| Stratum| | MetalMiner  |
| Client | | (GPU/CPU)   |
+--------+ +-------------+
```

## Thread Model

SoloMiner uses multiple threads, each with a specific role:

| Thread | Name | Role |
|--------|------|------|
| Main thread | `main` | NSRunLoop, AppKit UI updates via NSTimer (1s interval) |
| Stratum receiver | `stratum-recv` | Reads JSON messages from pool TCP socket |
| Stratum keepalive | `stratum-keepalive` | Sends pings every 60s, detects inactivity (120s timeout) |
| Mining loop(s) | `mining-loop-{N}` | Dispatches GPU/CPU batches, submits shares |
| Reconnect timer | (threading.Timer) | Delayed reconnect with jitter (5-10s) after disconnect |

### Thread Safety

- **`_stratum_lock`** (threading.Lock) -- Protects `self.stratum` reference. Mining threads capture a local reference under this lock before calling `submit_share()` or `suggest_difficulty()`.
- **`_job_lock`** (threading.Lock) -- Protects `self.current_job`. Engine sets it from stratum callbacks; mining threads read it.
- **`_stats_lock`** (threading.Lock) -- Protects share counters (`shares_submitted`, `shares_accepted`, `shares_rejected`). Log I/O is done outside this lock to avoid blocking mining threads on disk.
- **`_hashcount_lock`** (threading.Lock) -- In MetalMiner, protects the hash counter. `get_and_reset_hashcount()` atomically reads and resets.
- **`_disconnect_lock`** (via `_lock` in StratumClient) -- Ensures `on_disconnect` fires exactly once per connection via `_disconnected` flag.
- **Per-thread hashrate timer** -- Each mining thread uses a local `last_hr_time` variable instead of a shared `_last_hashrate_time` to avoid races.

## Data Flow

### Startup

1. `main.py` parses `--tui` flag, sets up crash handlers and logging
2. Creates `NSApplication`, sets activation policy to `Accessory`
3. `SoloMinerAppDelegate` creates `MiningEngine` and `PopoverViewController`
4. `NSStatusBar` item created with "SoloMiner" title
5. `NSPopover` (380x600, transient behavior) attached to status item

### Mining Flow

1. User clicks **Start** -- `_start_mining()` validates address, loads pool config
2. `MiningEngine.start()` creates `StratumClient`, connects to pool
3. Stratum subscribe -> authorize -> pool sends `mining.notify` with job
4. `on_job` callback stores job in `self.current_job`, sets `_job_event`
5. Mining loop wakes, builds block header from job params
6. GPU dispatches 4M nonces per batch via Metal compute shader
7. If nonce meets share target: CPU-side verification, then `stratum.submit_share()`
8. Pool responds with accepted/rejected

### Config/Stats Persistence

```
~/Library/Application Support/SoloMiner/
    config.json       -- MinerConfig (atomic writes via tempfile + os.replace)
    stats.json        -- Cumulative stats (persisted every 30s + on stop)
    activity.log      -- Append-only timestamped log
    crash.log         -- Exception tracebacks with system info
```

All file writes use atomic write pattern: write to `.tmp` file, then `os.replace()` to target. This prevents data loss if the app crashes mid-write.
