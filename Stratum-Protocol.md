# Stratum Protocol

SoloMiner implements a Stratum v1 client (`solominer/stratum.py`) for communicating with Bitcoin mining pools.

## Protocol Flow

```
Client                              Pool
  |                                   |
  |---  mining.subscribe  ----------->|
  |<--  subscribe result  ------------|   (extranonce1, extranonce2_size)
  |                                   |
  |---  mining.authorize  ----------->|
  |<--  authorize result  ------------|   (true/false)
  |                                   |
  |<--  mining.set_difficulty  -------|   (may arrive before auth response)
  |<--  mining.notify  --------------|   (may arrive before auth response)
  |                                   |
  |---  mining.suggest_difficulty  -->|   (optional, after measuring hashrate)
  |                                   |
  |    ... mining ...                 |
  |                                   |
  |---  mining.submit  ------------->|
  |<--  submit result  --------------|   (accepted/rejected)
```

Jobs and difficulty changes can arrive before authorization completes. SoloMiner handles this by processing them anyway (`_jobs_before_auth` counter tracks this).

## Message Routing

All communication is newline-delimited JSON over TCP.

- Messages **with** a `"method"` field = server-initiated notifications
- Messages **without** `"method"` but **with** `"id"` = responses to client requests

Responses are matched to requests via `_pending_requests` dict (`msg_id -> purpose_string`).

## Server Methods

| Method | Action |
|--------|--------|
| `mining.notify` | Creates `StratumJob`, fires `on_job` callback |
| `mining.set_difficulty` | Updates share difficulty, fires `on_difficulty` |
| `mining.set_extranonce` | Updates `extranonce1` and `extranonce2_size` mid-session |
| `client.get_version` | Responds with `"SoloMiner/{APP_VERSION}"` |
| `client.show_message` | Logs the pool's human-readable message |
| `client.reconnect` | Ignores if different host (security); otherwise triggers disconnect |

## StratumJob

Created from `mining.notify` params (requires >= 8 params):

| Index | Field | Description |
|-------|-------|-------------|
| 0 | `job_id` | Unique job identifier |
| 1 | `prevhash` | Previous block hash (reversed 4-byte groups) |
| 2 | `coinb1` | Coinbase transaction part 1 (hex) |
| 3 | `coinb2` | Coinbase transaction part 2 (hex) |
| 4 | `merkle_branch` | List of merkle branch hashes |
| 5 | `version` | Block version (hex) |
| 6 | `nbits` | Compact target (hex) |
| 7 | `ntime` | Block timestamp (hex) |
| 8 | `clean_jobs` | Whether to discard previous jobs (optional, default false) |

The `target` is computed from `nbits` via standard Bitcoin compact format decoding.

## Keepalive Mechanism

| Parameter | Value |
|-----------|-------|
| `KEEPALIVE_INTERVAL` | 60 seconds |
| `INACTIVITY_TIMEOUT` | 120 seconds |
| Check frequency | Every 5 seconds |

- **Keepalive ping:** If no data sent for 60 seconds, sends `mining.suggest_difficulty` with current difficulty value. This is harmless and keeps the TCP connection alive. `mining.subscribe` is never used as a keepalive (it would corrupt `extranonce1`).
- **Inactivity detection:** If no data received for 120 seconds, considers the connection dead and triggers disconnect.

## Share Submission

```python
params = [worker_str, job_id, extranonce2, ntime, nonce]
```

Where `worker_str = "{bitcoin_address}.{worker_name}"` and `nonce` is 8 hex characters.

### Response Parsing

A share is considered accepted only if `result` is truthy **and** `error` is null/absent:
```python
accepted = bool(result) and not error
```

If `error` is a list (common format: `[error_code, "message"]`), the message is extracted from index 1.

## Connection Safety

- **Socket cleanup:** `_close_socket()` helper safely closes the socket from any thread
- **Single disconnect:** `_disconnected` flag under lock prevents `on_disconnect` from firing twice (recv thread and keepalive thread could both detect the disconnect)
- **Reset state:** `_reset_state()` closes any existing socket before reinitializing, preventing socket leaks on reconnect
- **Buffer overflow guard:** Receive buffer is capped at 1MB to prevent memory exhaustion from a malicious/broken pool
