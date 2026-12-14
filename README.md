# Task 18 – Code Review with AI

**Internship Task 18** | Independent & AI-Assisted Code Review of Three Open-Source GitHub Pull Requests

---

## 1. Project Overview

This repository presents a structured, evidence-backed study of **AI-powered code review** compared against **independent manual code review** across three real, publicly accessible GitHub Pull Requests from major open-source libraries:

1. **`encode/httpx` [#3935](https://github.com/encode/httpx/pull/3935)** *(Python — streaming decompression DoS protection)*
2. **`expressjs/express` [#7626](https://github.com/expressjs/express/pull/7626)** *(JavaScript / Node.js — view cache invalidation)*
3. **`axios/axios` [#11559](https://github.com/axios/axios/pull/11559)** *(JavaScript — `AxiosError#toJSON()` graph node budget)*

Rather than accepting AI-generated review comments at face value, every PR was first reviewed manually against full repository source context, then evaluated with AI review workflows (including live GitHub AI review bots on `axios/axios#11559` and a blind diff-only AI review pass across all three PRs), and finally verified empirically using Python `3.14.3` and Node.js `v26.13.0` reproduction scripts.

---

## 2. Objectives

- Review three genuine open-source GitHub Pull Requests across Python and JavaScript ecosystems.
- Identify bugs, logical errors, security/DoS vulnerabilities, performance issues, missing error handling, edge cases, and maintainability defects.
- Execute independent manual reviews *before* inspecting AI suggestions.
- Compare manual findings against AI-generated feedback (both automated GitHub AI bots and diff-only AI review).
- Independently verify every AI comment against full source code and executable test cases to separate **verified issues** from **false positives** and **missed defects**.

---

## 3. What Is AI Code Review?

**AI code review** uses Large Language Models (LLMs) and codebase-indexing agents (such as GitHub PR bots like Greptile and Cubic, or structured LLM diff reviewers) to analyze Pull Request diffs and surrounding repository context for bugs, security risks, edge cases, performance regressions, and style/documentation drift.

While AI reviewers can spot subtle edge cases and anti-patterns in seconds, they are prone to **context blind spots** (especially in diff-only mode) and **false positives** when assumptions about standard libraries, caller contracts, or surrounding file state are not verified against actual code and runtime behavior.

---

## 4. Tools and Technologies Used

- **Live GitHub AI Review Bots (on `axios/axios#11559`):** `greptile-apps[bot]` and `cubic-dev-ai[bot]`
- **AI-Assisted Diff Review Workflow:** Structured blind diff-only LLM review pass across all three PRs
- **Source Retrieval:** GitHub REST API (`api.github.com`), raw PR diffs (`.diff`), and `raw.githubusercontent.com` at exact `head_sha` commits
- **Empirical Verification Runtimes:** Python `3.14.3` (`zlib`, `os`) and Node.js `v26.13.0`
- **Documentation & Version Control:** Markdown, Git `2.55.0.windows.5`, GitHub, and Chrome browser verification

See [tools_used.md](tools_used.md) for full details.

---

## 5. Three Reviewed Pull Requests

| # | Repository | Pull Request | Language / Domain | Report |
| --- | --- | --- | --- | --- |
| **1** | [`encode/httpx`](https://github.com/encode/httpx) | [#3935 — Bound decompression steps in `GZipDecoder` and `DeflateDecoder`](https://github.com/encode/httpx/pull/3935) | Python / Streaming HTTP Decoders | [PR_Review_1.md](PR_Review_1.md) |
| **2** | [`expressjs/express`](https://github.com/expressjs/express) | [#7626 — fix: refresh cached views when render settings change](https://github.com/expressjs/express/pull/7626) | JavaScript (Node.js) / Web Framework | [PR_Review_2.md](PR_Review_2.md) |
| **3** | [`axios/axios`](https://github.com/axios/axios) | [#11559 — fix(core): bound AxiosError toJSON snapshots with a shared node budget](https://github.com/axios/axios/pull/11559) | JavaScript / HTTP Client Error Serialization | [PR_Review_3.md](PR_Review_3.md) |

---

## 6. Review Methodology

1. **PR Selection:** Selected three active, publicly accessible PRs with meaningful, non-trivial logic changes (104–215 diff lines across 2–6 files).
2. **Independent Manual Review:** Read each PR's `.diff` and full surrounding source files (`httpx/_decoders.py`, `httpx/_models.py`, `lib/application.js`, `lib/view.js`, `lib/core/AxiosError.js`, `lib/utils.js`) before viewing AI output.
3. **AI-Assisted Review:** Collected existing GitHub AI bot comments (`greptile-apps[bot]`, `cubic-dev-ai[bot]` on `axios#11559`) and ran a blind diff-only AI review pass on all three PRs.
4. **Empirical Verification:** Wrote minimal Python and Node.js reproduction scripts to test every important claim—confirming real defects and refuting false positives.
5. **Comparative Synthesis:** Documented verified issues, false positives, and problems missed by each reviewer in [AI_vs_Manual_Comparison.md](AI_vs_Manual_Comparison.md) and [Findings_Summary.md](Findings_Summary.md).

---

## 7. Manual vs. AI Comparison (Summary)

| Pull Request | Verified Real Issues | AI False Positives / Inapplicable | Missed by AI | Reviewer Assessment |
| --- | :---: | :---: | :---: | --- |
| **`encode/httpx#3935`** | 5 | 3 | `DeflateDecoder` empty-first-chunk bug; `flush()` memory vs truncation distinction | **Manual + Verification stronger** (AI misread `zlib.flush()` behavior and `Response.read()` flow) |
| **`expressjs/express#7626`** | 5 | 3 | `parent.set('views', ...)` staleness in mounted sub-apps | **Manual + Verification stronger** (diff-only AI hallucinated `{}` vs `Object.create(null)` mismatch) |
| **`axios/axios#11559`** | 6 | 1 (blind pass) + 1 incomplete test note | Reverse key order (`utils.forEach` vs `Object.entries`); `AxiosHeaders` & `Set` divergence | **Tie / Complementary** (GitHub bots caught 28.3 MiB bypass & stack overflow; manual caught cross-walker divergence) |

Full comparison table and detailed rationale: [AI_vs_Manual_Comparison.md](AI_vs_Manual_Comparison.md).

---

## 8. Major Verified Findings

- **`encode/httpx#3935`:** `MultiDecoder` inherits `ContentDecoder.iter_decode()`, which pulls another 512 KiB from an already-pending outer layer into an already-pending inner layer—verified in Python 3.14.3 to grow `children[1].unconsumed_tail` to **913,586 bytes** (> `MAX_DECODE_SIZE = 524,288`). Also identified `DeflateDecoder` losing its raw-deflate fallback after an empty `b""` first chunk.
- **`expressjs/express#7626`:** Mounted sub-app invalidation in `app.render` checks `view instanceof View` (skipping custom `View` constructors) and ignores `parent.set('views', ...)` and `parent.set('view', ...)` updates, plus fails to `delete cache[name]` on invalidation error paths. Verified in Node.js v26.13.0.
- **`axios/axios#11559`:** `redactConfig` skips `visitedCount` on masked keys (verified to emit **28.3 MiB** of JSON without hitting `[Truncated]`), recursive `visit()` stack-overflows at depth **4,500** (`RangeError`), wide arrays emit **95,001** `'[Truncated]'` strings (**1.3 MB**), changelog/docs misstate a "shared budget" despite a mutually exclusive ternary, and `utils.forEach` iterates keys backwards while `Object.entries` iterates forwards.

See [Findings_Summary.md](Findings_Summary.md) for the complete breakdown.

---

## 9. Screenshots and Evidence

Public accessibility of the three reviewed Pull Requests and genuine verification notes are documented in [`screenshots/README.md`](screenshots/README.md). Automated browser screenshot capture was not available because Chrome remote debugging was not active; instructions for adding genuine manual browser captures are included in `screenshots/README.md`.

---

## 10. How to Reproduce the Review Process

1. **Fetch the exact PR diffs and source files:**
   ```bash
   curl -L https://github.com/encode/httpx/pull/3935.diff -o httpx_3935.diff
   curl -L https://github.com/expressjs/express/pull/7626.diff -o express_7626.diff
   curl -L https://github.com/axios/axios/pull/11559.diff -o axios_11559.diff
   ```
2. **Fetch PR review comments on `axios/axios#11559`:**
   ```bash
   curl -s https://api.github.com/repos/axios/axios/pulls/11559/comments
   ```
3. **Inspect full surrounding context** at the `head_sha` commits recorded in `PR_Review_1.md`–`PR_Review_3.md`.
4. **Perform a manual review first**, run a structured AI review pass on each diff, and write small Python / Node.js tests to verify every behavioral claim before accepting or rejecting any finding.

---

## 11. What I Learned

- **Never trust AI review comments blindly:** Nearly a third of diff-only AI alerts in this study were false positives caused by missing file context (`Object.create(null)` in `app.init`) or unverified standard-library assumptions (`zlib.decompressobj().flush()`).
- **Full-repository context dramatically improves AI accuracy:** GitHub bots with repo context (`greptile-apps[bot]`, `cubic-dev-ai[bot]`) produced far fewer false positives than diff-only prompts—yet still missed cross-function subtleties like reverse key traversal in `utils.forEach`.
- **Empirical verification is the ultimate filter:** Writing 15–30 line Python or Node.js test scripts immediately distinguishes real DoS vectors (28.3 MiB, 913 KiB, stack overflows) from plausible-sounding hallucinations.

---

## 12. Repository Structure

```text
Task_18_Code_Review_with_AI/
├── README.md
├── .gitignore
├── PR_Review_1.md
├── PR_Review_2.md
├── PR_Review_3.md
├── AI_vs_Manual_Comparison.md
├── Findings_Summary.md
├── tools_used.md
├── linkedin_post.md
└── screenshots/
    └── README.md
```

---

## 13. Conclusion

AI code review is a powerful **force multiplier** for spotting edge cases, security gaps, and missing tests quickly, but it cannot replace engineering judgment. Combining **independent manual inspection**, **AI-assisted review**, and **reproducible runtime verification** delivers higher-confidence code reviews than either approach alone.
