# LinkedIn Post Draft — Internship Task 18: Code Review with AI

I just completed **Internship Task 18 – Code Review with AI**, where I conducted independent manual code reviews and compared them against AI-assisted code reviews across three real open-source GitHub Pull Requests:

1. `encode/httpx` #3935 (Python — bounded streaming decompression for `gzip`/`deflate`)
2. `expressjs/express` #7626 (Node.js — refreshing cached views when render settings change)
3. `axios/axios` #11559 (JavaScript — bounding `AxiosError#toJSON()` snapshots with a node budget)

### What I Practiced and Verified

- **Manual review first, AI second:** Before reading any AI suggestions, I examined each PR's diff alongside the full surrounding source files (`_decoders.py`, `_models.py`, `application.js`, `view.js`, `AxiosError.js`, `utils.js`).
- **Comparing diff-only AI reviews, live GitHub AI bots, and human inspection:** On `axios/axios#11559`, I also evaluated real comments from automated GitHub review bots (`greptile-apps[bot]` and `cubic-dev-ai[bot]`) alongside a structured diff-only AI review pass.
- **Finding genuine bugs vs. catching AI false positives:**
  - Verified real issues with small Python and Node.js reproduction scripts—including multi-layer `unconsumed_tail` growth past 512 KiB in `httpx`, stale mounted sub-app caches in `express` when using custom `View` constructors or changing parent `views`, and a 28.3 MiB masked-key budget bypass and call-stack overflow at depth 4,500 in `axios`.
  - Caught real AI false positives—such as a diff-only AI claiming `zlib.decompressobj().flush()` silently drops data beyond 512 KiB (tested in Python: all bytes are flushed, though memory limits are bypassed) and flagging `this.cache = Object.create(null)` as inconsistent when `app.init()` already initializes it that way.
  - Caught cross-function issues that AI reviewers missed, such as opposite key-iteration order (`utils.forEach` backwards vs `Object.entries` forwards) causing different sibling keys to truncate depending on whether `config.redact` is set.

### Key Takeaway

AI code review tools are great at accelerating edge-case discovery, especially when they have full repository context—but **human verification is irreplaceable**. Reading the surrounding codebase and testing hypotheses locally turns raw AI feedback into reliable engineering decisions.

#SoftwareEngineering #CodeReview #AICodeReview #OpenSource #GitHub #Python #JavaScript #NodeJS #Internship #ContinuousLearning
