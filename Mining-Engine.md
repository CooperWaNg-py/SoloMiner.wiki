# Mining Engine

The mining engine (`solominer/engine.py`) orchestrates the stratum connection and GPU/CPU mining loops.

## Constants

| Constant | Value | Purpose |
|----------|-------|---------|
| `GPU_BATCH_SIZE` | 4,194,304 (2^22) | Nonces per GPU dispatch |
| `CPU_BATCH_SIZE` | 65,536 (2^16) | Nonces per CPU batch |
| `STATS_PERSIST_INTERVAL` | 30 seconds | How often stats are written to disk |
| `TARGET_SHARE_INTERVAL` | 20 seconds | Target time between share submissions |
| `INITIAL_SUGGEST_DIFFICULTY` | 0.5 | Difficulty suggested before hashrate is measured |
| `HASHRATE_MEASUREMENT_PERIOD` | 15 seconds | Warmup time before auto-tuning difficulty |

## Mining Loop

The mining loop runs on one or more background threads (`_mining_loop` method). Each thread:

### 1. Startup

- Sleeps 2.0 seconds to allow the pool's `mining.set_difficulty` to arrive
- If difficulty is still 0 after initial wait, polls every 0.3s for up to 3 more seconds

### 2. Job Acquisition

- Reads `self.current_job` under `_job_lock`
- If no job available, waits on `_job_event` with 1-second timeout
- When a new job arrives (different `job_id`), resets nonce offset with random starting position

### 3. Nonce Space Partitioning

When multiple threads are running, the 32-bit nonce space is divided:
```
partition_size = 0xFFFFFFFF // n_threads
offset = random_start + thread_idx * partition_size
```

### 4. Block Header Construction

For each batch:
1. Generate random `extranonce2` (full entropy, `extranonce2_size` bytes)
2. Compute merkle root from coinbase + extranonce1 + extranonce2 + merkle branches
3. Build 80-byte header from version, prevhash, merkle root, ntime, nbits, nonce=0

### 5. GPU/CPU Dispatch

- GPU: `miner.mine_range_gpu(header, share_target, nonce_offset, GPU_BATCH_SIZE)`
- CPU: `miner.mine_range_cpu(header, share_target, nonce_offset, CPU_BATCH_SIZE)`
- Eco Mode: sleeps 0.05s between batches

### 6. Share Handling

When a nonce is found:
1. CPU-side verification (re-hash and compare against target)
2. If verification passes: `stratum.submit_share(job_id, extranonce2, ntime, nonce_hex)`
3. If verification fails: log warning, skip submission

### 7. Hashrate Calculation

Every >= 1.0 second (per-thread local timer):
```python
hashes = miner.get_and_reset_hashcount()
hashrate = hashes / elapsed_seconds
```
Peak hashrate is tracked for stats.

## Difficulty Auto-Tuning

SoloMiner automatically requests an optimal difficulty from the pool:

### Phase 1: Immediate (on auth)
Suggests `INITIAL_SUGGEST_DIFFICULTY = 0.5` right after authorization.

### Phase 2: Measured (after 15s)
After `HASHRATE_MEASUREMENT_PERIOD` seconds of mining:
```
optimal_diff = measured_hashrate * TARGET_SHARE_INTERVAL / 2^32
```
- Clamped to `[0.001, 1000000]`
- Rounded to 4 significant figures
- Sent to pool via `mining.suggest_difficulty`
- Only done once per session

This targets approximately 1 share every 20 seconds, which keeps the pool happy without flooding it.

## Reconnection Logic

On disconnect (if engine is still running):
1. Delay: `5 + random.uniform(0, 5)` seconds (jitter prevents thundering herd)
2. Status set to "Reconnecting"
3. `threading.Timer` fires `_reconnect()`:
   - Clears current job
   - Disconnects old stratum
   - Creates new `StratumClient` with same parameters
   - Calls `connect()`

The timer reference is stored so `stop()` can cancel it.

## Share Result Handling

```python
if accepted:
    shares_accepted += 1
else:
    shares_rejected += 1
```

Logging is done **outside** `_stats_lock` to avoid blocking mining threads on disk I/O.

## Session Stats

On engine stop, `_save_session_stats()` persists to `stats.json`:
- Adds runtime to `total_runtime_seconds`
- Adds `shares_accepted` to `shares_found`
- Updates `peak_hashrate`
- Appends session record: `{start_time, runtime_seconds, shares, peak_hashrate}`

Cumulative hashes are also persisted every 30 seconds during mining.
