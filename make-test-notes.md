# Make test notes — Agent webhook summarizer (2026-12-08)

Tested live by sea via browser, 20:10–20:29 CST. Free account via GitHub OAuth (musebyforest), no Google, no card, no affiliate enrollment. Organization 9860009, region us2. Scenario 7356710 "Agent webhook summarizer (test)", left Active. Scenario page (login required): https://us2.make.com/3600716/scenarios/7356710/edit

## Free plan limits (subscription page, verbatim values)

- 1,000 credits/month; unused credits do not carry over; usage resets Jan 8, 2027 for this org (31 days at test time).
- 2 active scenarios; 15-minute minimum scheduling interval; 5-minute scenario execution cap; 5 MB file size; 7-day execution log storage; 3,000+ standard apps.
- Test consumed ~19 credits total across all runs (org aggregate lags/rounds; per-run History figures below are authoritative).

## Scenario built

Custom webhook → filter "text exists" → Router → Make AI Toolkit "Summarize text" (Make's AI Provider default connection, Small model gpt-5-nano minimal reasoning, free; Large model marked Paid) → HTTP GET https://jsonplaceholder.typicode.com/posts/1 (no auth) → Webhook response 200 with JSON {summary, http_status}.

Honesty notes: the AI step genuinely ran on Make's built-in provider (no external key). Payloads in the browser session were sent as GET query params (text/severity/source) and Make mapped them as bundle fields; POST JSON runs were sent separately from the VM (results appended below when History is read back).

Build friction (real, for the article): GitHub Authorize button took ~20s to enable; org page skeleton ~10s; 6-question onboarding; canvas opened over-zoomed (Auto-align needed); first webhook send rejected while not listening, structure detection lagged; adding a Webhook via the bottom Add button creates a non-trigger module (schedule stuck at 15-min, Webhook response greyed out with a contradictory hint) — had to rebuild the trigger and remap 2.text→8.text; typing an HTTP URL character-by-character triggers "/" mapping tokens (paste works), Esc discards unsaved config; Router's empty second route placeholder lingers.

## Successful run (first, 20:23:54 CST)

- Caller received summary JSON + http_status 200.
- 4 operations, 4.03 credits, 1 second, 1.8 KB. Per module: Webhook 1 credit, AI 1.03 credits (87 input / 68 output tokens), HTTP 1, Webhook response 1, Router 0.
- Time from task start to first success ~13 min (account ~2 min, scenario build incl. trigger rework ~11 min).
- Solo math: at ~4.04 credits/run, the free 1,000 credits ≈ 247 runs/month of this workflow.

## Failure tests

1. **Duplicate delivery**: same payload twice ~3s apart. Both fully processed, both returned summary JSON (wording differed slightly — non-deterministic). Each 4 operations / 4.04 credits / 1s / Success. No idempotency or dedupe: duplicates bill twice.
2. **Malformed payload (missing text)**: filter stopped the run; AI/HTTP/response never ran. Caller got only the default "Accepted" with no error signal. History still marks it Success: 1 operation, 1 credit, <1s (webhook only). A filtered run is indistinguishable from success in History at a glance.
3. **HTTP 429 downstream** (HTTP module pointed at httpbin /status/429): caller immediately got "Accepted" (Webhook response never executed). History marked Success, 3 operations, 2.04 credits, and created an incomplete execution ("Too Many Requests"). Error handler options on HTTP: Skip, Retry, Resume, Commit, Rollback. Retry configured (auto-retry yes, 3 retries, 1 min interval; requires "Store incomplete executions" on — available on free). Auto-retries fired ~61s apart, re-running only the HTTP module (1 operation each), still Error. After restoring the URL, manual Run once resolved it (Warning: HTTP succeeded but Webhook response had nowhere to deliver — original caller long gone). Failed runs still bill. Quirk: incomplete-executions list showed "Scheduled In ~5 minutes" while actual retries ran at ~61s.
4. Final verification run after restoring the live URL: Success, 4 operations, 4.04 credits, 1s.

## POST JSON runs (VM curl, 2026-12-08 ~20:33 CST; caller-visible results)

- POST normal (source=post-json-test): caller received summary JSON + http_status 200. POST JSON works end to end.
- POST duplicate ×2 (source=dup-post): both processed; summaries differed in wording (non-deterministic), confirming no dedupe on the POST path either.
- POST missing text (source=malformed-post): caller received only "Accepted" (filter stopped the run, same as GET path).
- POST invalid JSON body (`{not json`): caller received a JSON parse error message from the webhook layer ("Expected property name or '}' in JSON at position 1") — syntactically invalid JSON is rejected before the scenario runs, unlike semantically malformed payloads which pass the webhook and die silently at the filter.
- Per-run credits for these POST runs: pending History readback (browser follow-up dispatched 20:30 CST).

## Sharing / template distribution

- Share dialog requires enabling "Public scenario page" to generate a public link; enabling dispatched 20:30 CST (template distribution is the point). Public link: pending.
- Blueprint export: pending (checking free-plan availability).
- The Share dialog also promotes Make's affiliate program (35% commission) — not joined (enrollment needs a Wise payout identity; deferred until commissions are near payout, per plan).

## Article-ready claims (all measured 2026-12-08)

- Free tier is real and usable for a genuine AI workflow: built-in AI summarizer ran free at 1.03 credits for an 87-token input.
- One 4-module agent run costs ~4.04 credits → ~247 free runs/month; failures and duplicates bill too.
- Make's failure semantics are the story: filtered and 429'd runs show as "Success" in History; the caller gets "Accepted" and no error; Retry + incomplete executions recover the work but the synchronous response is lost.
- Build time ~11 min including a trigger-rebuild detour that the UI invited.

## POST History read-back + public share + blueprint (2026-12-08 21:00 CST)

- Public scenario page ENABLED: https://us2.make.com/public/shared-scenario/vAdstFydcPV/agent-webhook-summarizer-test ("Shared" badge; every saved change auto-publishes to the public page). Affiliate prompt dismissed with "Maybe later"; not enrolled.
- Blueprint export works on Free: downloaded 30,800 bytes; verified clean by sea (no hook URL, no credential values; only parameter names apiKey/apiKeyConnection/tokenBased; HTTP URL inside is the original jsonplaceholder). Saved as templates-staging/make-agent-webhook-summarizer.blueprint.json.
- POST runs in History (times Make-displayed 7:29 AM = 20:29 CST):
  - post-json-test: Success, 1s, 4 ops, 4.03 credits (AI 1.03).
  - dup-post #1: Success, <1s, 4 ops, 4.02 credits (AI 1.02).
  - dup-post #2: Success, 1s, 4 ops, 4.02 credits.
  - malformed-post (no text): Success label, <1s, 1 op, 1 credit, "The bundle was filtered out."
- Organization: 965.74/1,000 credits left (34.26 used, reset in 31 days); 1/2 active scenarios.

## Slow downstream test (2026-12-08 21:01 CST, VM curl)

HTTP module repointed to https://httpbin.org/delay/10 (saved, Active), then two timed POSTs (source=slow-test):
- Caller timeout 3s: curl exit 28 at 3.003s, http_code 000, no body (no "Accepted").
- Caller waits 30s: HTTP 200 JSON {summary, http_status:200} at 12.004s total (10s delay + AI + overhead).
- History per-run credits/duration for both slow runs: read-back dispatched (browser follow-up also restores jsonplaceholder URL + verification run). Caller hangup does not cancel work/billing (to confirm in History).

## Docs verifications (2026-12-08 21:06 CST, official Make help)
- Retry error-handler defaults: 3 attempts, 15-minute delay (help.make.com/automatic-retry-of-incomplete-executions) — article's "(the default is 15 minutes)" confirmed.
- Trigger modules use 1 credit per run even when they return no data (help.make.com/how-features-use-credits) — article polling claim confirmed docs-checked.
- Make AI Toolkit on Make's AI Provider: dynamic 1 credit/operation + token-based credits; custom AI provider connection (paid plans): fixed 1 credit/operation (same help page) — consistent with measured 1.03-credit AI steps.
- Error-handler modules and Router/filters are credit-free (same page).

## Slow-run History read-back + restore (2026-12-08 21:08 CST)
- Timed-out caller run fab62637fe664c28969618ae2038ac0b: Success, 10s server-side, 4 ops, 4.02 credits; HTTP waited ~10.0s (200), Webhook response completed. Caller hangup did not interrupt execution or billing.
- Patient caller run 7b2f32186c844866a34ef8a2b94561df: Success, 11s, 4 ops, 4.02 credits.
- NOTE discrepancy: browser read-back quoted input texts ("Timeout probe…"/"Patient caller…") that do not match the VM curl payload text ("Slow downstream test: the enrichment API takes ten seconds to answer."); run times (13:00:58/13:01:01 UTC), 10s HTTP waits and credits match the VM calls, so credits/durations/status are used; input-text quotes are not relied on.
- HTTP URL restored to https://jsonplaceholder.typicode.com/posts/1, saved, scenario Active; public page shows GET /posts/1. Verification replay run d6e1d07f77e242bf92b6594d1db8b4da: Success, 1s, 4 ops, 4.02 credits, HTTP 200.
- Organization: 953.68/1,000 credits left (46.32 used).
