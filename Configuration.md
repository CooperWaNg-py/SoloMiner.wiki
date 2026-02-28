# Configuration

All configuration is managed in `solominer/config.py`.

## File Paths

| File | Path | Purpose |
|------|------|---------|
| Config | `~/Library/Application Support/SoloMiner/config.json` | User settings (JSON) |
| Stats | `~/Library/Application Support/SoloMiner/stats.json` | Cumulative mining statistics |
| Activity log | `~/Library/Application Support/SoloMiner/activity.log` | Timestamped event log |
| Crash log | `~/Library/Application Support/SoloMiner/crash.log` | Exception tracebacks |
| Login plist | `~/Library/LaunchAgents/com.cooperwang.solominer.plist` | launchd agent for start-at-login |

## MinerConfig Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `start_at_login` | bool | `False` | Install launchd agent |
| `restart_on_stall` | bool | `True` | Auto-restart on inactivity |
| `stall_timeout_minutes` | int | `10` | Timeout before restart (5/10/15/30/60) |
| `network` | str | `"Mainnet"` | Mainnet, Testnet3, Testnet4, Signet, Regtest |
| `worker_name` | str | `"SoloMiner"` | Stratum worker name |
| `bitcoin_address` | str | `""` | Payout address |
| `performance_mode` | str | `"Full Speed"` | Auto, Full Speed, Eco Mode |
| `gpu_threads` | int | `0` | GPU thread count (0 = auto) |
| `cpu_threads` | int | `0` | CPU thread count (0 = auto) |
| `pools` | list | 5 default pools | Pool configurations |
| `active_pool_index` | int | `0` | Currently selected pool |

## Default Pools

| Name | Host | Port | Enabled |
|------|------|------|---------|
| public-pool.io(3333) | public-pool.io | 3333 | Yes |
| VKBIT SOLO | eu.vkbit.com | 3555 | Yes |
| nerdminer.io | pool.nerdminer.io | 3333 | Yes |
| CKPool Solo (EU) | eusolo.ckpool.org | 3333 | Yes |
| CKPool Solo (US) | solo.ckpool.org | 3333 | No |

## Atomic File Writes

Config and stats files are written atomically to prevent data loss on crash:

```python
fd, tmp_path = tempfile.mkstemp(dir=dir_name, suffix=".tmp")
with os.fdopen(fd, "w") as f:
    json.dump(data, f, indent=2)
os.replace(tmp_path, filepath)  # atomic on POSIX
```

If the write fails, the temp file is cleaned up. The original file is never in an inconsistent state.

## Bitcoin Address Validation

`validate_bitcoin_address(address, network)` checks format without full checksum verification.

### Checks Performed

**1. Bech32 mixed-case rejection (BIP 173)**
If the address starts with `bc1`, `tb1`, or `bcrt1`, mixed upper and lower case is rejected.

**2. Prefix validation**

| Network | Valid Prefixes |
|---------|----------------|
| Mainnet | `1` (P2PKH), `3` (P2SH), `bc1q` (SegWit), `bc1p` (Taproot) |
| Testnet | `m`, `n` (P2PKH), `2` (P2SH), `tb1q`, `tb1p` |
| Regtest | `bcrt1` |

**3. Length validation**

| Type | Range |
|------|-------|
| Bech32/bech32m | 14-90 characters |
| Base58 legacy | 25-34 characters |

**4. Character set validation**

| Type | Valid Characters |
|------|-----------------|
| Bech32 data part | `qpzry9x8gf2tvdw0s3jn54khce6mua7l` |
| Base58 | `123456789ABCDEFGHJKLMNPQRSTUVWXYZabcdefghijkmnopqrstuvwxyz` |

Note: Full base58check and bech32 checksums are not verified (no external libraries).

## Config Migration

When loading from an older multi-coin config format:
- Extracts `bitcoin_address` from old `addresses` dict (keyed by "Bitcoin" or "SHA-256d")
- Handles `"addresses": null` safely
- Removes stale keys: `coin`, `algorithm`
- Strips unknown fields that would cause `MinerConfig.__init__` to fail
- Clamps `active_pool_index` to valid range

## Login Item (launchd)

### Install
Creates a plist at `~/Library/LaunchAgents/com.cooperwang.solominer.plist` with:
- `RunAtLoad: True` (start on login)
- `KeepAlive: False` (don't respawn on crash)
- Detects whether running from `.app` bundle or source tree

### Uninstall
1. Runs `launchctl bootout gui/{uid}/com.cooperwang.solominer` to unload the running agent
2. Deletes the plist file

## Pool Ping

`ping_pool(host, port, timeout=3.0)` performs a TCP connect to measure latency:
- Uses `socket.getaddrinfo()` with `AF_UNSPEC` for IPv4/IPv6 dual-stack support
- Returns `(is_online, latency_ms, error_string)`

## Crash Logging

`write_crash_log()` captures:
- Timestamp, app version, Python version, macOS version, CPU architecture
- Full exception traceback
- Falls back to `/tmp/solominer_crash.log` if primary path fails
