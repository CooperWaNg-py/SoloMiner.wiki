# Metal GPU Shader

The SHA-256d mining kernel is implemented as an Apple Metal Shading Language (MSL) compute shader embedded in `solominer/metal_miner.py`.

## Shader Overview

The kernel performs double-SHA-256 (`SHA256(SHA256(header))`) on 80-byte Bitcoin block headers with per-thread nonce variation.

### Kernel Signature

```metal
kernel void mine_sha256d(
    device const uint *header_data [[buffer(0)]],    // 20 uint32 (80-byte header, big-endian)
    device const uint *target [[buffer(1)]],          // 8 uint32 (LE convention)
    device atomic_uint *results [[buffer(2)]],        // [found_flag, winning_nonce, best_leading_zeros, best_nonce]
    device const uint *base_nonce_buf [[buffer(3)]],  // starting nonce
    uint gid [[thread_position_in_grid]]
)
```

### Buffer Layout

| Buffer | Size | Contents |
|--------|------|----------|
| 0 | 80 bytes (20 x uint32) | Block header as big-endian uint32 words |
| 1 | 32 bytes (8 x uint32) | Share target in Bitcoin LE convention |
| 2 | 16 bytes (4 x uint32) | Results: `[found, winning_nonce, best_zeros, best_nonce]` |
| 3 | 4 bytes (1 x uint32) | Base nonce (thread 0's starting value) |

### How It Works

Each GPU thread computes `nonce = base_nonce + gid` and processes the header in three steps:

**Step 1: First SHA-256, Block 0** (bytes 0-63)

The first 16 uint32 words of the header are loaded and hashed via standard SHA-256 compression.

**Step 2: First SHA-256, Block 1** (bytes 64-79 + padding)

```metal
block[0] = header_data[16];    // bytes 64-67
block[1] = header_data[17];    // bytes 68-71
block[2] = header_data[18];    // bytes 72-75
block[3] = swap32(nonce);      // bytes 76-79 (nonce, byte-swapped to match BE header)
block[4] = 0x80000000;         // SHA-256 padding bit
block[5..14] = 0;              // padding zeros
block[15] = 640;               // message length in bits (80 * 8)
```

The `swap32(nonce)` is critical: the header words are loaded as big-endian uint32, but the nonce is a native uint32. Byte-swapping ensures the nonce is placed in the correct byte order.

**Step 3: Second SHA-256** (32-byte intermediate hash + padding)

The 32-byte output of the first SHA-256 is hashed again with standard padding (length = 256 bits).

### Target Comparison

The comparison follows Bitcoin's little-endian convention:

```metal
for (int i = 0; i < 8; i++) {
    uint hash_word = swap32(state[7 - i]);  // convert to LE
    uint target_word = target[i];            // already LE
    if (hash_word < target_word) { below_target = true; break; }
    if (hash_word > target_word) { below_target = false; break; }
}
```

Words are compared from most-significant (i=0) to least-significant (i=7). This is a lexicographic comparison in the Bitcoin LE byte order.

### Atomic Result Storage

When a nonce meets the target:
```metal
atomic_store_explicit(&results[0], 1, memory_order_relaxed);           // found flag
atomic_store_explicit(&results[1], nonce, memory_order_relaxed);       // winning nonce
```

For best-share tracking (even when not below target), leading zero bits are counted and atomically updated via CAS loop:
```metal
uint zeros = clz(swap32(state[7]));  // count leading zeros of most-significant LE word
// CAS loop to update results[2] (best_zeros) and results[3] (best_nonce)
```

## GPU Dispatch

### Batch Size

- **GPU:** `GPU_BATCH_SIZE = 1 << 22` = **4,194,304 nonces** per dispatch
- **CPU fallback:** `CPU_BATCH_SIZE = 1 << 16` = **65,536 nonces** per batch

### Thread Configuration

```python
thread_group_size = min(pipeline_state.maxTotalThreadsPerThreadgroup(), 256)
grid_size = Metal.MTLSize(count, 1, 1)
```

Non-uniform grid dispatch is used (`dispatchThreads_threadsPerThreadgroup_`), so the batch count does not need to be a multiple of the thread group size.

### Synchronous Execution

Each batch is dispatched and waited on synchronously:
```python
command_buffer.commit()
command_buffer.waitUntilCompleted()
```

The engine's mining loop calls `mine_range_gpu()` repeatedly, checking for new jobs between batches.

## CPU Fallback

When Metal is not available (no GPU, older Mac), mining falls back to pure Python:

```python
for nonce in range(start, start + count):
    header_with_nonce = header[:76] + struct.pack("<I", nonce)
    hash_result = hashlib.sha256(hashlib.sha256(header_with_nonce).digest()).digest()
    value = int.from_bytes(hash_result, byteorder="little")
    if value < target_int:
        return nonce
return None
```

This is orders of magnitude slower (~10 KH/s vs ~70 MH/s on Apple Silicon).

## CPU-Side Share Verification

Before submitting any GPU-found share, the engine re-hashes on CPU:

```python
verify_header = header[:76] + struct.pack("<I", result)
verify_hash = hashlib.sha256(hashlib.sha256(verify_header).digest()).digest()
verify_int = int.from_bytes(verify_hash, byteorder="little")
if verify_int >= share_target:
    # Skip -- GPU produced invalid nonce
    continue
```

This catches any GPU bugs or memory corruption before wasting a share submission.

## Helper Functions

### `difficulty_to_target(difficulty)`

Converts pool difficulty to a 256-bit target integer:
```
DIFF1_TARGET = 0x00000000FFFF0000000000000000000000000000000000000000000000000000
target = DIFF1_TARGET / difficulty
```

### `build_block_header(version, prevhash, merkle_root, ntime, nbits, nonce)`

Constructs the 80-byte wire-format block header:
- Version: little-endian uint32
- Prevhash: stratum sends it with 4-byte groups reversed; this undoes that
- Merkle root: used directly as bytes
- ntime, nbits: little-endian uint32 from hex
- nonce: little-endian uint32

### `compute_merkle_root(coinb1, coinb2, extranonce1, extranonce2, merkle_branch)`

1. Concatenates `coinb1 + extranonce1 + extranonce2 + coinb2` as hex bytes
2. Double-SHA-256 hashes the coinbase transaction
3. Iteratively hashes with each merkle branch entry: `SHA256d(current + branch[i])`
