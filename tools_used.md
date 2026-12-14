# Tools and Technologies Used

This document records the exact tools, AI review workflows, and runtime environments used to complete Task 18.

---

## 1. AI Code Review Tools & Workflows

| Tool / Workflow | Where Used | Purpose |
| --- | --- | --- |
| **Greptile AI Reviewer (`greptile-apps[bot]`)** | `axios/axios#11559` (live on GitHub) | Automated GitHub PR review bot that posted 2 inline review comments (P1 masked-key budget bypass, P2 JSON size claim) and a summary review. |
| **Cubic AI Reviewer (`cubic-dev-ai[bot]`)** | `axios/axios#11559` (live on GitHub) | Automated GitHub PR review bot that posted 5 inline review comments (call-stack overflow, wide-subtree markers, nested `toJSON`, non-shared payload compatibility, "shared budget" wording). |
| **Structured Blind Diff-Only AI Review Workflow** | PR 1 (`encode/httpx#3935`), PR 2 (`expressjs/express#7626`), PR 3 (`axios/axios#11559`) | Because PR 1 and PR 2 had no automated GitHub bot comments at review time, a structured AI code review pass was executed strictly on each PR's metadata JSON and raw `.diff` (without full-repo context or manual findings) using a standardized rubric (bugs, security, performance, error handling, edge cases, maintainability). This also enabled direct comparison between diff-only AI review, full-repo GitHub AI bots, and manual review. |

---

## 2. Source Code Inspection & Retrieval Tools

- **GitHub REST API & Raw GitHub Endpoints (`api.github.com`, `github.com/.../pull/<id>.diff`, `raw.githubusercontent.com`):**
  Used via Python `urllib.request` scripts to retrieve:
  - PR metadata (`head_sha`, `base_sha`, changed files, additions/deletions, PR descriptions).
  - Exact unified diffs (`.diff`).
  - Full source files at each PR's exact `head_sha` (`httpx/_decoders.py`, `httpx/_models.py`, `lib/application.js`, `lib/view.js`, `lib/core/AxiosError.js`, `lib/utils.js`).
  - Existing PR review comments and issue comments (`pulls/{num}/comments`, `pulls/{num}/reviews`, `issues/{num}/comments`).

---

## 3. Independent Verification & Reproduction Runtimes

Every verified finding and every suspected AI false positive was tested locally using real runtimes (no fabricated results):

- **Python `3.14.3`** (`zlib`, `os`, `tracemalloc`):
  - Verified `MultiDecoder` `unconsumed_tail` growth (`913,586` bytes on 8 MiB double-gzipped input).
  - Disproved AI truncation claims on `GZipDecoder.flush()` (`4,194,304` bytes returned) and `MultiDecoder.flush()` (`2,097,152` bytes returned).
  - Verified CPython `zlib` `eof=True` clears `unconsumed_tail` (`0`) and places trailing bytes into `unused_data` (`24`).
  - Verified `DeflateDecoder` empty-first-chunk `b""` failure on raw deflate (`-zlib.MAX_WBITS`).
- **Node.js `v26.13.0`** (`node:assert`):
  - Verified `expressjs/express#7626` sub-app staleness with custom `View` constructors and parent `set('views', ...)`.
  - Verified `axios/axios#11559` call-stack overflow at depth `4,500`, wide-array `1,345,012`-byte `[Truncated]` emission, `greptile-apps[bot]`'s `29,704,033`-byte masked-key bypass, `1,000`-record non-shared truncation, and `utils.forEach` reverse key order vs `Object.entries` forward order.

---

## 4. Documentation, Version Control & Browser Verification

- **Git (`2.55.0.windows.5`):** Used to structure the repository with clean, incremental commits and push to GitHub.
- **Markdown & Mermaid / Tables:** Structured technical reporting across `README.md`, `PR_Review_1..3.md`, `AI_vs_Manual_Comparison.md`, `Findings_Summary.md`, and `linkedin_post.md`.
- **Public URL Verification:** Verified unauthenticated `HTTP 200` accessibility of all three reviewed PR URLs; browser screenshot capture was skipped because Chrome remote debugging was not enabled in the local environment.
