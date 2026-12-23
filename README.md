# SQT6.1 — SigQuantizer Lossless Compression Engine

`SQT6.1.py` is a **100% in-house, strictly lossless** file compressor powered by the **SigQuantizer** engine. It uses **zero external compression libraries** (no `lzma`, `bz2`, `brotli`, or `zlib.compress`) — only `zlib.crc32` for integrity verification — and guarantees bit-exact reconstruction (`Max Error: 0`).

---

## How the Engine Works

Instead of running one algorithm on every file, **SigQuantizer** competes multiple lossless pipelines (`modes 0–40`) and automatically picks the smallest verified output:

### 1. Structural & Deduplication Front-Ends

* **Periodic Pattern Folding (`mode 14`)**: Detects repeating byte patterns (1–4,096 bytes) via KMP and stores only the period and single pattern.
* **4 KB Block Deduplication + RLE (`mode 13`)**: Hashes 4 KB blocks with BLAKE2b, stores unique blocks once, and run-length encodes block references. Streams in bounded RAM for multi-GB files.
* **Content-Defined Chunking (`modes 26, 27`)**: Uses a rolling hash (8 KB average chunks in `mode 27`) to align and deduplicate shifted repeats anywhere in a file, then joins unique chunks so downstream stages see full context.
* **32 KB Segmented Multi-Mode (`mode 21`)**: Splits mixed files into 32 KB segments so each section independently picks its best mode.

### 2. Core Transforms

* **16 MB Sliding-Window LZ (`modes 3–6, 12, 16–18`)**: Depth-16 hash-chain LZ77 with lazy matching, unlimited ULEB128 match lengths, and LZMA-style repeat-distance caching (`rep0–rep3`) + log-slot bit-packed offsets (`d_flag = 3`).
* **128 KB Block BWT + MTF + RLE0 (`mode 2`)**: Burrows–Wheeler Transform groups similar contexts together, followed by Move-To-Front and zero-run-length encoding.
* **Byte-Plane Shuffle & Modular Deltas (`modes 4–11, 15–20`)**: Transposes 2-, 4-, or 8-byte elements into separate byte planes and applies 1st- to 6th-order modular finite differences (or XOR-deltas in `mode 12`).
* **Per-Plane Adaptive & ZigZag (`modes 22–25, 28–32`)**: Independently competes `RAW`, `RLE0+Entropy`, `BWT`, and `LZ` on each byte plane so noisy LSB planes never pollute sparse MSB planes. Optional bijective ZigZag mapping (`0→0, -1→1, +1→2, ...`) prevents `0x00`/`0xFF` sign-extension flips on oscillating signed residuals.
* **Integer Linear Predictive Coding (`modes 33–40`)**: Fits quantized `int16` predictor coefficients via least squares (`AR(4) Q10`, `AR(8) Q13`, `AR(16) Q14`, and `AR(32) Q15`) for 16-bit and 32-bit waveforms/telemetry. Decoding uses pure fixed-point integer arithmetic (`>> shift`) with zero floating-point drift, followed by ZigZag and per-plane compression.

### 3. Competing Entropy Coders

Every symbol stream competes multiple entropy coders and stores the smallest one with a 1-byte tag:

* `0xAA` — Global Canonical Huffman
* `0xBB` — 8K-Symbol Block-Adaptive Canonical Huffman
* `0xCC` / `0xCF` / `0xCE` — 32-bit Fenwick Order-0 Adaptive Range Coders (`step=8/16/32`)
* `0xDD` — Order-1 Context-Adaptive Fenwick Range Coder
* `0xEE` — Order-2 Context-Adaptive Fenwick Range Coder (for compact alphabets `<= 260`)

### 4. Constant-RAM Fallback (`mode 0`)

True random noise cannot be compressed losslessly (Pigeonhole Principle / Shannon entropy limit). When no mode shrinks the file, `SigQuantizer` stores raw bytes in constant memory with a minimal header and CRC32 check.

---

## Quick Usage (CLI)

```bash
# Compress with bit-exact verification
python3 SQT6.1.py -i input.bin -o output.sqt -e

# Decompress
python3 SQT6.1.py -i output.sqt -o restored.bin -d

# Verbose output
python3 SQT6.1.py -i input.bin -o output.sqt -v
```
