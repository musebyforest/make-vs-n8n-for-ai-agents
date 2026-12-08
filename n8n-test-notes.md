# n8n test notes — "Agent webhook summarizer" (Make vs n8n article)

Test date: 2026-12-08 (Asia/Shanghai). Tester: sea subagent, local VM only. Nothing published externally.
Raw data: `results.json` (same folder). Build/test scripts: `scripts/build_workflows.py`, `scripts/run_tests.py`, `scripts/mock_server.py`.
Exported template: `n8n-agent-webhook-summarizer.template.json` (13 nodes, dedupe + retry wiring included, secrets stripped — see §6).

## 1. Environment

| Item | Value |
|---|---|
| n8n version | 2.50.8 (Community Edition, self-hosted) |
| Install method | `npm install n8n` into a local folder (2,267 packages, ~2.6 GB `node_modules`). No Docker in this VM. |
| Node | v24.22.1 |
| Bind | `127.0.0.1:5679` only (`N8N_LISTEN_ADDRESS=127.0.0.1`), runners broker on 5690. Not publicly exposed. |
| RAM | VM 8 GB total, tight (~1–4.6 GB available during test). n8n RSS ≈ 490 MB at boot, ≈ 630–790 MB under test. Heap capped: `NODE_OPTIONS=--max-old-space-size=768` for the server. |
| Database | Default SQLite in `n8n-home-mine/` |
| LLM | Z.AI GLM-4.5-Flash via `https://api.z.ai/api/paas/v4/chat/completions`, `thinking: disabled`, `max_tokens: 512`, `temperature: 0.2`. Key held in an n8n Header Auth credential (encrypted in DB), never in workflow JSON. |
| Workflow | Webhook POST `{text}` → Validate (Code) → IF → Dedupe check (Code, workflow static data) → HTTP Request (LLM, retry 3×/1s, error output) → Parse LLM JSON (Code) → IF → Store result → Respond to Webhook `{summary, sentiment, next_action, dedupe_key, duplicate}`. Error branches: 400 JSON for bad input, 502 JSON for upstream/parse failure. |

Restart (one command, from `~/workspace/goals/x/hidden_files/affiliate-make-vs-n8n/`):
`N8N_USER_FOLDER=$PWD/n8n-home-mine N8N_LISTEN_ADDRESS=127.0.0.1 N8N_PORT=5679 N8N_RUNNERS_BROKER_PORT=5690 WEBHOOK_URL=http://127.0.0.1:5679/ NODE_OPTIONS="--max-old-space-size=768" ./n8n-install/node_modules/.bin/n8n start`
Owner login (local test instance only): `sea-test@example.local` / password set at setup (in `scripts/run_tests.py`).

## 2. Setup timeline (honest)

- Install attempt 1: OOM-killed after ~11.5 min — my own `--max-old-space-size=512` cap was too small for npm resolving n8n's dependency tree (heap OOM at ~517 MB). Friction point, partly self-inflicted.
- Install attempt 2 (`--max-old-space-size=1536`): **12 min**, 2,267 packages.
- First boot: migrations + editor ready in ~45 s. Gotcha: default task-runners broker port is 5679, which collided with my chosen `N8N_PORT=5679` ("Task Broker's port 5679 is already in use") — set `N8N_RUNNERS_BROKER_PORT` explicitly.
- Workflow build/import via REST API: ~15 min including three real fixes (see §5 friction): n8n 2.x `activate` requires `versionId`; auth cookie is Secure-flagged so a plain HTTP client must forward it manually; HTTP-node JSON body must be a whole-body `={{ JSON.stringify(...) }}` expression (embedded `{{ }}` inside a JSON string failed with "JSON Body is not valid JSON").
- **Setup minutes (install → first successful end-to-end run): ~35 min wall-clock in this constrained VM**, of which 12 min was the successful install itself. On a normal laptop/VPS with Docker this is typically much faster; the 12-min npm install and ~2.6 GB footprint are the irreducible parts of the npm route.
- Webhook registration lag: first POST within ~1–2 s of activation returned 404; after ~6 s it served normally. Budget a settle delay after every activation.

## 3. Main runs (live, real Z.AI calls)

Final clean run (after the parse-hardening fix in §5):

| # | Input (abridged) | HTTP | Latency | Sentiment returned |
|---|---|---|---|---|
| 1 | Deploy pipeline broke twice, cache invalidation silently failed, stale prices 40 min | 200 | 10.44 s | negative |
| 2 | Onboarding flow lifted activation 31%→44%, support tickets halved | 200 | 3.04 s | positive |
| 3 | Vendor raised prices, API rate limit trips nightly sync job | 200 | 6.40 s | (valid JSON summary returned) |

Latency range across all live runs that day: **3.0–43.6 s**, dominated entirely by the Z.AI free-tier endpoint (a direct curl to the same endpoint took 31.2 s once). n8n's own overhead is sub-second (see iterator + malformed rows: 0.02–0.39 s). Practical consequence: set the HTTP node timeout generously (we used 90 s); a 30 s timeout would have failed real calls.

Executions consumed: exactly 1 per webhook POST (v1 total 6 executions for 3 runs + 2 malformed + 1 duplicate-probe pair counted per POST — see §4).

Malformed / edge inputs (error branch genuinely exercised):
- Missing `text` field → **400** `{"error":"missing_or_empty_text",...}` in 0.15 s, 1 execution, LLM never called.
- Syntactically invalid JSON body → **422** from n8n's webhook layer itself (`Failed to parse request body`) in 0.02 s, before any node ran.
- LLM returned non-JSON once (run 3, first attempt) → **502** `{"error":"llm_bad_json",...}` from our error branch. Fixed by stripping code fences / extracting the first `{...}` before parsing; rerun passed. Keep both behaviors in the article: the model *will* occasionally break format, so the parse guard is not optional.

## 4. Failure harness

### 4.1 Duplicate delivery
- **Before guard (v1):** identical payload POSTed twice → 2 executions, **2 real LLM calls** (13.53 s and 3.59 s), two independently worded summaries. n8n has no built-in idempotency: without a guard, duplicate delivery = duplicate side effects (here: double LLM spend; in production: double emails/charges).
- **After guard (v2):** dedupe key = hash of `text`, stored in workflow static data with the cached result. 1st POST 200 in 35.96 s (`duplicate:false`); 2nd identical POST 200 in **0.15 s** with the byte-identical cached summary (`duplicate:true`), no second LLM call. Still 2 executions consumed (the guard runs inside an execution) — dedupe saves downstream cost, not execution count.
- Honest caveat: firing the 2nd POST *immediately* after the 1st response once raced the static-data save and re-ran the LLM. Static data persists at execution end, while Respond-to-Webhook answers mid-execution, so there is a small race window. For hard guarantees use a real store (DB/Redis) with an atomic check-and-set; static data is fine for low-stakes dedupe.
- Recommendation: dedupe on a caller-supplied idempotency key when available; content-hash (as here) when not. Return the cached result with `duplicate:true` so callers can tell.

### 4.2 Downstream 429
- Setup: HTTP node pointed at a local mock returning 429 (`Retry-After: 1`). Node settings: `retryOnFail: true`, `maxTries: 3`, `waitBetweenTries: 1000 ms`, `onError: continueErrorOutput`.
- Observed: 3 attempts over ~2.3 s total (1 s fixed waits; n8n's built-in retry wait is fixed-interval, it does not honor `Retry-After` or do exponential backoff), then the error output fired → clean **502** `{"error":"upstream_error","status":429}`. Executions consumed: **1** (retries happen inside the execution). Execution status in the log: `success` (because the error branch handled it) — a solo builder must check the response body / node output, not just the green checkmark.
- Recommendation: 3 tries × 1 s is a reasonable default for transient 429s; for real rate-limit windows, add an explicit wait/retry loop or a queue, and alert on the 502 branch — n8n will happily mark the run "success" while every call fails.

### 4.3 Timeout-after-save / slow downstream
- Setup: mock delays 8 s before returning a valid LLM-shaped reply; caller timeout 3 s.
- Caller sees: **timeout at 3.0 s, no response body** (connection abandoned). Execution log shows: **1 execution, status `success`**, completed after the downstream replied (~8 s) — the work finished and the Respond node fired into a dead connection. Nothing in the caller's view distinguishes "still processing" from "failed".
- Recommendation: this is the classic webhook trap. Either (a) respond immediately with 202 + job id and deliver the result async (callback/polling), or (b) make the caller timeout longer than worst-case downstream latency and make the operation idempotent (§4.1) so the caller's retry is safe. Never leave a synchronous webhook in front of a slow LLM without one of these.

### 4.4 Malformed payload
- Missing field → 400 with a helpful JSON error (0.15 s). Invalid JSON → n8n's own 422 before any node runs (0.02 s). Both consume ≤1 execution and never reach the LLM. Recommendation: validate before any paid call (as here) and return machine-readable errors; n8n's built-in 422 is fine but its body shape differs from your own errors — document both for API consumers.

### 4.5 Iterator stress
- 120 items generated in one Code node, processed via Loop Over Items (SplitInBatches, batch 10) with a trivial per-batch Code step.
- Observed: **1 execution consumed for all 120 items**, total latency 0.35 s, status success. Confirms n8n's execution-based counting: items/steps inside one run don't multiply the bill. (On Make, the same shape would be charged per operation/module run — the article should make this contrast explicit with Make-side numbers.)
- Recommendation: batch aggressively inside one execution; watch memory instead — all items live in RAM for the run, so very large payloads need streaming/chunking discipline on small instances.

## 5. Friction points (top 3 for the article)

1. **Install weight.** npm route: 12 min, 2,267 packages, ~2.6 GB, and npm itself OOMs if you cap its heap too low. Docker is the sane self-host route; npm is workable but heavy. Boot RAM ~0.5–0.8 GB before any workflow runs.
2. **n8n 2.x API/body-format sharp edges.** Activation requires `versionId`; HTTP JSON bodies need whole-body expressions; webhook paths 404 for a few seconds after activation. None are documented prominently where a first-time builder looks; each cost a debug cycle.
3. **"Success" can hide failure.** With error outputs wired, executions log as `success` even when the downstream 429'd or the caller timed out. Observability (error-branch alerting, response-shape checks) is the builder's job, not the platform's default.

Other honest notes: the Code node + static data made dedupe a 10-line job (genuine strength vs. no-code-only tools); the editor/REST round-trip for building workflows as JSON is smooth once the 2.x quirks are known; GLM-4.5-Flash free-tier latency variance (3–44 s) swamps any platform overhead — the article must not attribute LLM latency to n8n.

## 6. Template export & secret check

- File: `n8n-agent-webhook-summarizer.template.json` — exported from the live v2 workflow (13 nodes incl. dedupe + retry + error branches), credential replaced with a placeholder (`id: null`, name instructs creating a Header Auth credential `Authorization: Bearer <YOUR_ZAI_API_KEY>`), webhook ids removed.
- Checks run 2026-12-08: `grep` for the actual key value → **absent**; `grep` for `Bearer` token material → only the placeholder text `<YOUR_ZAI_API_KEY>`, no token. The key exists only in the local key file and n8n's encrypted credential store.
- Import test: the same JSON shape was imported and activated repeatedly via REST during this test (v1/v2/failure/iterator variants), so the template structure is import-proven on n8n 2.50.8.

## 7. Self-host vs Cloud (what matters for the article)

- **Execution counting is identical in spirit:** 1 execution = 1 full workflow run regardless of steps/items (verified in §4.5). Self-host Community Edition has **no vendor execution cap** — capacity is your server's RAM/CPU. Cloud meters executions per plan.
- **Affiliate reality (must be stated in the article):** n8n's affiliate program pays 30% for 12 months **only on Cloud Starter/Pro subscriptions**. Self-hosting — the setup tested here — earns the referrer **nothing**. The article must say this plainly: we recommend self-hosting for control/cost where it fits, and we only earn if a reader chooses Cloud through our link.
- **Cloud-only conveniences a solo builder feels:** managed updates/backups, public webhook URLs without exposing a home/VM port, included AI credits, insights/history retention by plan. Self-host wins on: no per-execution meter, data stays on your box, full Code-node freedom, cost floor = a small VPS.
- **License:** Community Edition is fair-code under n8n's Sustainable Use License — free for your own internal business/personal use; offering n8n itself as a hosted service to others needs a commercial license.

## 8. Official pricing/limits relied on (accessed 2026-12-08)

Source: n8n official pricing page, https://n8n.io/pricing/ (crawled 2026-12-08 12:12 UTC; EUR prices shown):

- Starter: **€20/mo billed annually** (Save 17% vs monthly), hosted by n8n, **2,500 executions/mo**, 5 concurrent executions, 1 shared project, 1,600 AI Assistant credits/mo.
- Pro: **€50/mo billed annually**, hosted by n8n, 20/50 concurrent executions, 3 shared projects, up to 9,600 AI Assistant credits/mo. (Execution allowance row on the crawled page rendered as 2.5k / 25k / 50k across tiers; multiple Dec-2026 third-party reads of the same page report Pro at 10,000 executions with a larger 50,000 tier — **re-verify the exact Pro execution number on the live page on publish day** before printing it.)
- Business: €667/mo billed annually, self-hosted only, 40,000 executions/mo.
- Community Edition: free self-hosted download (GitHub), no execution meter.
- n8n's own framing on the page: "only pay when a workflow runs from start to finish" — execution-based, not per-step/per-user. Overage listed as "Capped" on Starter/Pro.
- Cloud has a free trial (no credit card required per the page); no permanent free Cloud tier was listed.

Cross-checks (secondary, Dec 2026): https://www.inteliard.com/us/blog/n8n-pricing (US prices $20/$50 annual, 2,500/10,000 executions, read 2026-11-30) and https://tray.ai/blog/n8n-pricing/ (read 2026-11-26/28). Where they differ from the official page crawl, the official page wins and the discrepancy is flagged above.

## 9. Pros/cons for a solo AI-agent builder (from this test)

Pros:
- Execution-based pricing + free self-host = the cheapest way to run chatty multi-step agent glue at solo scale (120 items = 1 execution).
- Code nodes everywhere: validation, dedupe, JSON repair are trivial to add; nothing forces a no-code straitjacket.
- Error outputs + per-node retry are first-class and genuinely useful (§4.2).
- Workflow-as-JSON export/import makes templates shippable (this test's template is import-proven).

Cons:
- Self-hosting is real ops: 2.6 GB install, ~0.5–0.8 GB idle RAM, updates/backups/security are yours; public webhooks need a reachable HTTPS endpoint you arrange.
- 2.x sharp edges (activation `versionId`, body-expression format, post-activation webhook lag) cost first-timers time.
- No built-in idempotency, no `Retry-After`-aware backoff, and "success" executions can hide handled failures — production hardening is on you.
- Cloud economics flip at volume: 2,500 executions/mo (Starter) is ~83 runs/day; a busy agent webhook eats that fast, and the jump to Pro/Business is steep vs. a $5–10 VPS self-host.
