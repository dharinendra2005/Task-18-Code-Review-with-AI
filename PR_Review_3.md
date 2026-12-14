# Pull Request Review 3: `axios/axios` #11559

## 1. PR Details

| Field | Value |
| --- | --- |
| **Repository** | `axios/axios` ([https://github.com/axios/axios](https://github.com/axios/axios)) |
| **Pull Request** | [#11559 — fix(core): bound AxiosError toJSON snapshots with a shared node budget](https://github.com/axios/axios/pull/11559) |
| **Author** | `Hiten-dev-ai` |
| **State at Review** | Open |
| **Target / Source Branches** | `axios:v1.x` ← `Hiten-dev-ai:fix/tojson-snapshot-node-budget` |
| **Commit Reviewed (HEAD SHA)** | `5c562185887a256efa17f21ad03e2c3e56ce1406` |
| **Files Changed** | 6 (`lib/core/AxiosError.js`, `lib/utils.js`, `tests/unit/core/AxiosError.test.js`, `tests/unit/utils.test.js`, `PRE_RELEASE_CHANGELOG.md`, `PRE_RELEASE_DOCS.md`) |
| **Diff Size** | +135 / -0 lines |

---

## 2. Purpose of the Code Changes

This PR addresses issue #11557 (related to #11145), where `AxiosError#toJSON()` could expand shared object graphs (such as Node.js `http.Agent` sockets/timers referenced from multiple `config` keys) exponentially—because both `utils.toJSONObject` and `AxiosError`'s `redactConfig` only detected ancestor cycles on the active recursion path (`visited.delete(source)` / `seen.pop()`), re-serializing shared DAG nodes along every path.

The PR implements:
1. `TO_JSON_OBJECT_NODE_BUDGET = 5000` and `TO_JSON_OBJECT_TRUNCATED = '[Truncated]'` in `lib/utils.js`, exported as `toJSONObjectNodeBudget` and `toJSONObjectTruncatedMarker` on the default export.
2. A per-call `visitedCount` counter in both `utils.toJSONObject` (`lib/utils.js`) and `redactConfig` (`lib/core/AxiosError.js`); once `++visitedCount > 5000`, `visit()` returns `'[Truncated]'` instead of descending further.
3. Unit tests in `tests/unit/utils.test.js` and `tests/unit/core/AxiosError.test.js` covering 18-level shared DAGs, within-budget arrays, and post-budget truncation.
4. Release entries in `PRE_RELEASE_CHANGELOG.md` and `PRE_RELEASE_DOCS.md`.

---

## 3. Manual Review Process

Before reviewing AI bot comments on the PR, I examined the full diff (`pull/11559.diff`) and read the complete `lib/core/AxiosError.js` (288 lines) and `lib/utils.js` (lines 1000–1120 and exports) at commit `5c562185887a256efa17f21ad03e2c3e56ce1406`.

My manual review examined:
1. Whether `redactConfig` and `utils.toJSONObject` actually share a counter or are mutually exclusive in `AxiosError#toJSON()`.
2. Whether `visitedCount` covers redacted/masked keys, wide containers (large arrays/objects), deep linear chains (V8 call stack limit), `Buffer`s, and nested `.toJSON()` hooks.
3. Behavioral differences between `redactConfig` and `utils.toJSONObject` (`AxiosHeaders`, `Set`, key-iteration order, and cycle-tracking data structures).
4. Accuracy of claims in `PRE_RELEASE_CHANGELOG.md` and `PRE_RELEASE_DOCS.md`.

All findings were tested directly in Node.js v26.13.0.

---

## 4. AI Review Process

This PR is uniquely instructive because it has **two distinct AI review sources**:

1. **Live Automated GitHub AI Bots on PR #11559** (fetched via GitHub REST API):
   - **`greptile-apps[bot]`** (2 review comments + summary, confidence 4/5)
   - **`cubic-dev-ai[bot]`** (5 review comments + summary, confidence 3/5)
2. **Blind Diff-Only AI Review Pass** (run on the raw PR metadata and `.diff` independently of our manual findings, producing 7 comments).

Every comment from both the live GitHub bots and the blind diff-only AI pass was verified against the full source code and Node.js runtime tests.

---

## 5. AI Comments

### A. Live GitHub AI Bot Comments on PR #11559

1. **`greptile-apps[bot]` [P1] — Masked values escape the budget (`lib/core/AxiosError.js:40–42`):** When a key matches `lowerKeys`, `redactConfig` assigns `REDACTED` directly without calling `visit(value)`. A config `{ items: Array(4000).fill(shared), redact: ['password'] }` where `shared` has 256 case variants of `password` spends only 4,004 visits while emitting 1,024,000 masked values.
2. **`greptile-apps[bot]` [P2] — JSON size guarantee is overstated (`PRE_RELEASE_CHANGELOG.md:9`):** Buffers and values returned by nested `.toJSON()` methods cost 1 visit each and can still produce arbitrarily large JSON strings.
3. **`cubic-dev-ai[bot]` [P2] — Recursive walker can stack-overflow before 5000 visits (`lib/utils.js:1036`):** Deeply nested configs exhaust the JS call stack before reaching `visitedCount > 5000`.
4. **`cubic-dev-ai[bot]` [P2] — Budget does not bound wide subtrees (`lib/utils.js:1036`):** Parent loops continue after budget exhaustion, emitting one `'[Truncated]'` marker per remaining child.
5. **`cubic-dev-ai[bot]` [P2] — `JSON.stringify(error)` not bounded when nested `toJSON` returns a shared DAG (`PRE_RELEASE_CHANGELOG.md:9`):** `toJSONObject` returns objects with `.toJSON` unexpanded, so `JSON.stringify` later expands any DAG they return.
6. **`cubic-dev-ai[bot]` [P2] — Compatibility overstated (`PRE_RELEASE_CHANGELOG.md:9`):** The 5,000-value budget also truncates large non-shared request payloads (e.g., an array of ~1,000 objects).
7. **`cubic-dev-ai[bot]` [P3] — "Share one budget" wording inaccurate (`PRE_RELEASE_DOCS.md:27`):** Each `AxiosError#toJSON()` call runs only one walker (`redactConfig` OR `toJSONObject`), not both sharing one counter.

### B. Blind Diff-Only AI Review Pass Comments

1. **[P1] Unbounded output on wide arrays/objects after budget exhaustion** (matches `cubic-dev-ai` #4).
2. **[P2] Snapshot budget not shared when `AxiosError#toJSON()` invokes both walkers** (claims both walkers can run in a single `toJSON()` call).
3. **[P2] Mutable `utils` exports (`toJSONObjectNodeBudget`, `toJSONObjectTruncatedMarker`) allow budget bypass/drift in `redactConfig`**.
4. **[P2] Quadratic $O(D^2)$ `seen.indexOf` cycle check in `redactConfig`** vs `WeakSet` in `toJSONObject`.
5. **[P2] Budget check runs before cycle detection**, converting post-5000 circular references into `'[Truncated]'` instead of omitting them (`undefined`).
6. **[P3] Missing edge-case tests** (exact `5000` boundary, redacted key after budget exhaustion, wide containers).
7. **[P3] Duplicated walker logic and overly verbose `PRE_RELEASE_CHANGELOG.md` entry**.

---

## 6. Verified Bugs and Issues

| ID | Severity | Issue | Verification Evidence |
| --- | --- | --- | --- |
| **V1** | **High (P1)** | **Masked keys bypass the node budget in `redactConfig`** (`lib/core/AxiosError.js:71`). | Verified in Node.js v26.13.0: reproducing `greptile-apps[bot]`'s input (`4000` refs to an object with 256 case-variants of `password`) produced **29,704,033 bytes (~28.3 MiB)** of JSON with **`[Truncated]` never triggered** (`contains Truncated = false`). |
| **V2** | **High (P1)** | **Wide arrays/objects remain unbounded after budget exhaustion** (`lib/utils.js:1065–1068`, `lib/core/AxiosError.js:57–75`). | Verified in Node.js v26.13.0: a 100,000-element array exhausted the budget at element 4,999, continued looping all 100,000 entries, and emitted **95,001 `'[Truncated]'` strings** (**1,345,012 bytes** JSON). (Note: `tests/unit/utils.test.js:207` explicitly asserts `result.length === values.length`, so changing this requires updating that test's contract.) |
| **V3** | **Medium (P2)** | **Recursive `visit()` stack-overflows before reaching the 5,000-visit budget** (`lib/utils.js:1035`, `lib/core/AxiosError.js:34`). | Verified in Node.js v26.13.0: a chain of **4,500 nested objects** (< 5,000 budget) threw `RangeError: Maximum call stack size exceeded`. |
| **V4** | **Medium (P2)** | **Changelog/docs overstate byte bounds, backward compatibility, and "shared budget" semantics** (`PRE_RELEASE_CHANGELOG.md:9`, `PRE_RELEASE_DOCS.md:22–26`). | Verified in Node.js v26.13.0: (a) 1,000 non-shared 4-field records (`{ data: records }`) got truncated (`contains Truncated = true`); (b) Buffers and nested `.toJSON()` return values bypass the node budget; (c) `AxiosError#toJSON()` runs either `redactConfig` OR `utils.toJSONObject` (mutually exclusive ternary at `lib/core/AxiosError.js:247–250`), each with its own `let visitedCount = 0`. |
| **V5** | **Medium (P2)** | **Reverse key-iteration order (`utils.forEach` vs `Object.entries`) causes `toJSONObject` and `redactConfig` to truncate opposite sibling keys**, plus **`AxiosHeaders` / `Set` divergence**. | Verified in `lib/utils.js:1056–1068` & `lib/core/AxiosError.js:48–75` and Node.js: `utils.forEach` iterates `Object.keys` **backwards** (`while (i-- > 0)`), whereas `redactConfig` uses `Object.entries` **forwards** (`['b','a']` vs `['a','b']`). Also `redactConfig` expands `AxiosHeaders` (counting N nodes) and turns `Set` into `{}` (`Object.entries`), whereas `toJSONObject` skips `AxiosHeaders` via `'toJSON' in source` (1 node) and serializes `Set` to `[...]`. |
| **V6** | **Low-Med (P2/P3)** | **Mutable `utils.toJSONObjectNodeBudget` export, $O(D^2)$ `seen.indexOf` in `redactConfig`, and budget check running before cycle check.** | Verified directly in `lib/core/AxiosError.js:36, 45, 51` and `lib/utils.js:1036–1043, 1226–1227`. |

---

## 7. False Positives and Inaccurate AI Suggestions

1. **Blind Diff-Only AI Comment #2 (partial) — *"When `AxiosError#toJSON()` invokes both walkers, each gets 5000 visits"* — FALSE PREMISE:**
   - **Code check (`lib/core/AxiosError.js:247–250`):** `AxiosError#toJSON()` uses a ternary (`utils.isArray(redactKeys) && redactKeys.length > 0 ? redactConfig(config, redactKeys) : utils.toJSONObject(config)`). It **never** invokes both walkers in one `toJSON()` call (though `PRE_RELEASE_CHANGELOG.md` and `PRE_RELEASE_DOCS.md` indeed misworded this as a "shared budget per snapshot", which `cubic-dev-ai[bot]` diagnosed accurately).
2. **Test Contract Tension in `cubic-dev-ai` #4 & Blind AI #1 (`result.length === values.length`):**
   - While wide containers *do* remain unbounded, `tests/unit/utils.test.js:207–211` deliberately specifies per-element `'[Truncated]'` replacement (`assert.strictEqual(result.length, values.length)`). Suggesting to simply `break` out of the loop without flagging that it breaks the PR's explicit test contract is an incomplete recommendation unless container-level truncation is agreed upon.

---

## 8. Manual Review Findings

- Independently identified **V1** (masked values escape budget), **V2** (wide arrays/objects emit `N` markers), **V3** (stack overflow before 5,000 visits), **V4** (docs/changelog overstatements + ternary means only one walker runs), **V6** (`seen.indexOf` quadratic scan, mutable exports, budget-before-cycle check).
- **Exclusive manual discovery (V5):** Discovered three behavioral divergences between `toJSONObject` and `redactConfig` missed by all AI reviewers:
  1. **Opposite key traversal order** (`utils.forEach` backwards vs `Object.entries` forwards) truncates different sibling keys depending on whether `config.redact` is configured.
  2. **`AxiosHeaders` budget discrepancy** (`redactConfig` calls `.toJSON()` and charges every header entry; `toJSONObject` hits `'toJSON' in source` and charges 1 node).
  3. **`Set` serialization discrepancy** (`toJSONObject` -> array; `redactConfig` -> `{}`).

---

## 9. AI Review Findings

- **Live GitHub AI bots (`greptile-apps[bot]` + `cubic-dev-ai[bot]`) performed very well here:** Together they found **V1** (28.3 MiB masked-key bypass), **V2** (wide-subtree marker spam), **V3** (call-stack overflow < 5,000), and all three **V4** documentation inaccuracies (1,000-record non-shared truncation, Buffer/nested `toJSON` exceptions, and "share one budget" wording).
- **Blind AI diff-only pass** caught **V2**, **V6** (mutable `utils` exports, `seen.indexOf`, budget-before-cycle, missing tests), and documentation verbosity, while making one false premise (assuming `AxiosError#toJSON()` invokes both walkers).
- **Missed by ALL AI reviewers (`greptile-apps`, `cubic-dev-ai`, and blind pass):** **V5** — the reversed key-iteration order (`utils.forEach` vs `Object.entries`) and `AxiosHeaders`/`Set` divergence between the two walkers.

---

## 10. Final Conclusion

PR #11559 addresses a genuine exponential DoS vector in `AxiosError#toJSON()`, and the PR's benchmarks and tests are thorough for the shared-DAG case. However, **changes are required before merge**:

1. Charge redacted/masked keys in `redactConfig` against `visitedCount` (fixing the verified 28.3 MiB bypass, **V1**).
2. Add a recursion depth guard (or iterative traversal) so deeply nested configs truncate cleanly instead of throwing `RangeError` (**V3**), and decide on container-level truncation for wide arrays/objects (**V2**).
3. Update `PRE_RELEASE_CHANGELOG.md` and `PRE_RELEASE_DOCS.md` to state accurately that each `toJSON()` call runs one walker with a 5,000-visit cap, that non-shared large payloads (>5,000 values) also truncate, and that `Buffer` / nested `.toJSON()` payloads are not byte-bounded (**V4**).
4. Consider unifying `redactConfig` and `toJSONObject` (or aligning key order and `AxiosHeaders` handling, **V5**) and eliminating `seen.indexOf` / mutable `utils` budget exports (**V6**).
