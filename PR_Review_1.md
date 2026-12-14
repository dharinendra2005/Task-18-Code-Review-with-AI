# Pull Request Review 1: `encode/httpx` #3935

## 1. PR Details

| Field | Value |
| --- | --- |
| **Repository** | `encode/httpx` ([https://github.com/encode/httpx](https://github.com/encode/httpx)) |
| **Pull Request** | [#3935 — Bound decompression steps in `GZipDecoder` and `DeflateDecoder`](https://github.com/encode/httpx/pull/3935) |
| **Author** | `Ramya-9353` |
| **State at Review** | Open |
| **Target / Source Branches** | `encode:master` ← `Ramya-9353:bounded-decompression-steps` |
| **Commit Reviewed (HEAD SHA)** | `592b0c36cadf5ddb759556b51518ebe072131087` |
| **Files Changed** | 3 (`httpx/_decoders.py`, `httpx/_models.py`, `tests/test_decoders.py`) |
| **Diff Size** | +90 / -8 lines |

---

## 2. Purpose of the Code Changes

This PR addresses a memory-amplification / decompression-bomb vulnerability (referenced in the PR body as CVE-2026-142228 / issue #3905). Previously:

- `DeflateDecoder.decode()` and `GZipDecoder.decode()` called `self.decompressor.decompress(data)` without a `max_length` cap, inflating an entire network chunk in one `zlib` call regardless of the caller's `chunk_size` in `Response.iter_bytes(chunk_size=...)`.
- Stacked encodings (`Content-Encoding: gzip, gzip`) via `MultiDecoder` multiplied expansion ratios across layers in a single step.

The PR introduces:
1. A constant `MAX_DECODE_SIZE = 512 * 1024` (512 KiB) in `httpx/_decoders.py`.
2. `ContentDecoder.is_pending()` (default `False`) and `ContentDecoder.iter_decode(data)` which calls `self.decode(data)` and loops `while self.is_pending(): yield self.decode(b"")`.
3. `max_length=MAX_DECODE_SIZE` in `DeflateDecoder.decode()` and `GZipDecoder.decode()`, feeding `self.decompressor.unconsumed_tail + data`, with `is_pending()` returning `bool(self.decompressor.unconsumed_tail) and not self.decompressor.eof`.
4. `MultiDecoder.is_pending()` returning `any(child.is_pending() for child in self.children)`.
5. Switching `Response.iter_bytes()` and `Response.aiter_bytes()` in `httpx/_models.py` from `decoder.decode(raw_bytes)` to `for decoded in decoder.iter_decode(raw_bytes):`.
6. Two unit tests in `tests/test_decoders.py`: `test_gzip_bounded_steps` and `test_multi_bounded_steps`.

---

## 3. Manual Review Process

Before generating any AI review output, I inspected the full diff (`pull/3935.diff`) along with the complete context of `httpx/_decoders.py` (426 lines) and `httpx/_models.py` (lines 830–1035) at commit `592b0c36cadf5ddb759556b51518ebe072131087`.

My manual review focused on:
1. Tracing `MultiDecoder` when **two or more** layers expand past `MAX_DECODE_SIZE` simultaneously.
2. Checking `flush()` semantics in `DeflateDecoder`, `GZipDecoder`, `MultiDecoder`, and `Response.iter_bytes()` / `aiter_bytes()`.
3. Inspecting `DeflateDecoder`'s raw-deflate fallback (`-zlib.MAX_WBITS`) across multiple network chunks.
4. Checking all other decoders (`BrotliDecoder`, `ZStandardDecoder`) and direct callers of `ContentDecoder`.
5. Writing and executing a local Python 3.14.3 verification script against the exact decoder logic to test edge cases empirically.

---

## 4. AI Review Process

- **Existing GitHub AI Bots on PR:** None (`0` PR review comments, `0` issue comments at review time).
- **AI-Assisted Review Workflow Used:** A blind diff-only LLM code review pass was executed against only the PR metadata and raw `.diff` (`httpx/_decoders.py`, `httpx/_models.py`, `tests/test_decoders.py`), without providing full-file context or manual findings, asking for P1/P2/P3 issues across bugs, security, performance, error handling, edge cases, and code quality.
- Afterward, every AI comment was independently verified against the full source files and tested in Python 3.14.3 (`zlib`).

---

## 5. AI Comments

The blind AI diff-only review produced 7 comments:

1. **[P1] `MultiDecoder` unbounded downstream buffering and $O(N^2)$ concatenation (`httpx/_decoders.py`):** `MultiDecoder` inherits `ContentDecoder.iter_decode()`, which calls `MultiDecoder.decode(b"")` on every step while `is_pending()` is `True`. When `children[0]` is still pending and emits 512 KiB/step into `children[1]`, `children[1].unconsumed_tail` grows unboundedly and `unconsumed_tail + data` copies it quadratically.
2. **[P1] Silent data truncation in `MultiDecoder.flush()` (`httpx/_decoders.py`, `httpx/_models.py`):** `MultiDecoder.flush()` calls `data = child.decode(data) + child.flush()`. AI claimed that if an earlier child's `flush()` expands beyond `MAX_DECODE_SIZE` in a downstream `GZipDecoder`/`DeflateDecoder`, `child.decode(data)` truncates at 512 KiB and `Response.iter_bytes()` never drains `is_pending()`.
3. **[P1] Breaking behavioral change in `ContentDecoder.decode()` risks silent truncation (`httpx/_decoders.py`):** AI claimed callers invoking `decoder.decode(data)` followed by `decoder.flush()` (including buffered `.read()` paths) will silently drop decoded output beyond 512 KiB.
4. **[P2] Unnecessary `bytes` concatenation on `unconsumed_tail + data` (`httpx/_decoders.py`):** Even when `unconsumed_tail` or `data` is empty, `unconsumed_tail + data` is evaluated on every call.
5. **[P2] Empty chunk yields in `iter_decode()` and stale `unconsumed_tail` when `eof=True` (`httpx/_decoders.py`):** `iter_decode()` can yield `b""` on header-only chunks; AI also warned that if `unconsumed_tail` remains non-empty when `eof=True`, subsequent `decode(data)` calls would prepend stale bytes.
6. **[P2] Missing test coverage (`tests/test_decoders.py`):** `test_multi_bounded_steps` uses `8 MiB` of `\x00` double-gzipped, so `layer1` is only ~8 KiB (`< MAX_DECODE_SIZE`) and never tests concurrent `is_pending()` across layers; also missing `DeflateDecoder`, `aiter_bytes()`, and `flush()` tests.
7. **[P3] Duplicated `zlib` logic and hardcoded `MAX_DECODE_SIZE` (`httpx/_decoders.py`):** `DeflateDecoder` and `GZipDecoder` duplicate bounded decompression and `is_pending()` code, and `MAX_DECODE_SIZE` is a module global rather than configurable.

---

## 6. Verified Bugs and Issues

| ID | Severity | Issue | Verification Evidence |
| --- | --- | --- | --- |
| **V1** | **High (P1)** | **`MultiDecoder` downstream `unconsumed_tail` grows past `MAX_DECODE_SIZE`** when an outer `gzip`/`deflate` layer produces > 512 KiB of intermediate stream and expands further in an inner layer. | Verified in Python 3.14.3 with an 8 MiB payload (`8 KiB random + 56 KiB zeros` repeated) compressed twice (`layer1 = 1,079,614 B`, `layer2 = 1,047,986 B`): on step 2 of `MultiDecoder.iter_decode()`, `children[1].decompressor.unconsumed_tail` grew to **913,586 bytes** (1.74x `MAX_DECODE_SIZE`), because `ContentDecoder.iter_decode()` pulled a second 512 KiB chunk from `children[0]` while `children[1]` was already pending. |
| **V2** | **Medium (P2)** | **`flush()` bypasses `MAX_DECODE_SIZE` memory bound** when `unconsumed_tail` is non-empty (e.g., direct `decode()` + `flush()` callers or `MultiDecoder.flush()` receiving large upstream flush output). | Verified in Python 3.14.3: `GZipDecoder.flush()` calls `self.decompressor.flush()` without a length argument, inflating all remaining `unconsumed_tail` in a single unbounded allocation (e.g., 4 MiB or 2 MiB in one call). |
| **V3** | **Medium (P2)** | **Insufficient test coverage in `tests/test_decoders.py`:** `test_multi_bounded_steps` only tests an ~8 KiB intermediate stream, never exercising concurrent `is_pending()`, `DeflateDecoder`, or `aiter_bytes()`. | Verified by inspecting `tests/test_decoders.py` lines 160–183 and running the 8 MiB `0x00` case vs. a >512 KiB intermediate payload. |
| **V4** | **Medium (P2)** | **`DeflateDecoder` empty-first-chunk bug breaks raw-deflate fallback** (`httpx/_decoders.py:87–98`). | Verified in Python 3.14.3: if the first streamed chunk is `b""`, `self.first_attempt` becomes `False` without raising `zlib.error`; when chunk 2 arrives as raw deflate (`-zlib.MAX_WBITS`), `was_first_attempt` is `False`, so it raises `DecodingError` instead of retrying with `-zlib.MAX_WBITS`. (Pre-existing, directly inside the modified `DeflateDecoder.decode()` method.) |
| **V5** | **Low (P3)** | **`iter_decode()` yields empty `b""` chunks** on header-only/empty input, and **`DeflateDecoder`/`GZipDecoder` duplicate `zlib` tail/pending code**. | Verified in `httpx/_decoders.py` lines 58–61, 87–136 (`Response.iter_bytes()` filters `b""` via `ByteChunker`, so impact is limited to direct `iter_decode()` callers). |

---

## 7. False Positives and Inaccurate AI Suggestions

1. **AI Comment #3 — "Direct `decode()` + `flush()` callers (and `.read()`) silently drop output beyond 512 KiB" — FALSE POSITIVE:**
   - **Code check (`httpx/_models.py:881, 979`):** `Response.read()` and `Response.aread()` call `b"".join(self.iter_bytes())` / `aiter_bytes()`, which already use `decoder.iter_decode()`, not `decoder.decode()`.
   - **Runtime check (Python 3.14.3):** Calling `GZipDecoder().decode(compressed_4mib) + GZipDecoder().flush()` returned all **4,194,304 bytes** (`remaining unconsumed_tail = 0`), because CPython's `zlib.decompressobj().flush()` (with no `length` argument) automatically decompresses and flushes the entire `unconsumed_tail`. Data is **not** lost; instead, calling `flush()` directly loses the *memory bound*.
2. **AI Comment #2 — "Silent data truncation in `MultiDecoder.flush()`" — FALSE POSITIVE on truncation (partially valid on unbounded memory):**
   - **Runtime check (Python 3.14.3):** Simulating `MultiDecoder.flush()` with an upstream decoder whose `flush()` emitted a 2 MiB gzip-compressed payload into `GZipDecoder` returned all **2,097,152 bytes** (`truncated=False`). Again, `child.flush()` drained `unconsumed_tail`, so data is not truncated, though `MAX_DECODE_SIZE` is bypassed during `flush()`.
3. **AI Comment #5 (second half) — "Stale `unconsumed_tail` when `eof=True` gets prepended to subsequent `decode()` calls" — FALSE POSITIVE for CPython `zlib`:**
   - **Runtime check (Python 3.14.3):** Decompressing two concatenated gzip streams with `max_length=MAX_DECODE_SIZE` confirmed that when `d.eof` becomes `True`, CPython `zlib` sets `d.unconsumed_tail` to `b""` (`len=0`) and moves trailing bytes into `d.unused_data` (`len=24`).

---

## 8. Manual Review Findings

- Identified **V1** (`MultiDecoder` intermediate `unconsumed_tail` accumulation when both layers exceed `MAX_DECODE_SIZE`), proved with a concrete 1.05 MiB intermediate payload where `children[1].unconsumed_tail` grew to 913,586 bytes.
- Identified **V2** (`flush()` inflates remaining `unconsumed_tail` unboundedly, without falsely claiming data truncation).
- Identified **V4** (`DeflateDecoder` consumes `first_attempt` on an empty `b""` chunk, breaking raw-deflate fallback).
- Noted documented scope limitation: `BrotliDecoder` and `ZStandardDecoder` remain unbounded on single `decode()` calls.
- Identified **V3** (test gap in `test_multi_bounded_steps` and missing `DeflateDecoder` / `aiter_bytes` tests) and **V5** (code duplication between `DeflateDecoder` and `GZipDecoder`).

---

## 9. AI Review Findings

- **Correctly caught:** `MultiDecoder` downstream `unconsumed_tail` growth + quadratic concatenation (**V1**), missing test coverage for multi-step `MultiDecoder` / `DeflateDecoder` / `aiter_bytes()` (**V3**), empty `b""` yields from `iter_decode()`, and `DeflateDecoder`/`GZipDecoder` duplication (**V5**).
- **False positives:** Incorrectly assumed `zlib.decompressobj().flush()` drops `unconsumed_tail` (AI Comments #2 and #3), missed that `Response.read()`/`aread()` already route through `iter_bytes()`/`aiter_bytes()`, and hypothesized an impossible CPython `zlib` state (`eof=True` with non-empty `unconsumed_tail`).
- **Missed by AI:** `DeflateDecoder`'s empty-first-chunk bug breaking raw-deflate fallback (**V4**), and the distinction that `flush()` breaks the *memory bound* rather than *data completeness*.

---

## 10. Final Conclusion

PR #3935 solves a real streaming DoS issue for single-layer `gzip`/`deflate` responses and dramatically cuts heap usage on compressed payloads. However, **it should request changes before merge**:

1. Override `iter_decode()` in `MultiDecoder` so downstream pending decoders drain completely before pulling the next 512 KiB step from upstream layers.
2. Add a test in `tests/test_decoders.py` where the intermediate `MultiDecoder` stream exceeds `MAX_DECODE_SIZE` (`> 512 KiB`), plus tests for `DeflateDecoder` and `aiter_bytes()`.
3. Optionally extract a shared `_ZlibDecoder` base class to eliminate duplication between `DeflateDecoder` and `GZipDecoder`.
