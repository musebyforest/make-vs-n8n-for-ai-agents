# Publish-day pricing verification (2026-12-08 20:54–20:57 CST)

Read on official pages via browser: https://www.make.com/pricing and https://n8n.io/pricing/. Read-only; no signup or checkout.

## Make (slider at 10,000 credits/month; page shows "$" with no currency code)

| Plan | Annual (per mo) | Monthly | Credits/mo | Active scenarios | Min interval | Execution cap | Log retention |
|---|---|---|---|---|---|---|---|
| Free | $0 | $0 | 1,000 | 2 | 15 min | 5 min | 7 days |
| Core | $12 ($1.20/1k) | $16 ($1.60/1k) | 10,000 | unlimited | 1 min | 40 min | 30 days |
| Pro | $21 ($2.10/1k) | $28 ($2.80/1k) | 10,000 | unlimited | 1 min | 40 min | 30 days |
| Teams | $38 ($3.80/1k) | $51 ($5.10/1k) | 10,000 | unlimited | 1 min | 40 min | 30 days |

Core ladder: 20,000 credits annual $21/mo ($1.05/1k), monthly $28 ($1.40/1k); 40,000 annual $38 ($0.95/1k), monthly $51 ($1.28/1k).

Facts: one credit = one module action (Router and error-handler modules excluded). Pricing page gives no numeric AI credit multiplier (FAQ: advanced Make AI Provider features may use more credits); only explicit non-1 rate on page: Make Code App 2 credits per second of code execution (paid plans). Extra credits sold in 1,000/10,000 packs at subscription-fixed prices (no per-pack price printed on the pricing page); Core/Pro/Teams can auto-buy 10,000-credit packs. Credits expire at term end; 12-month credit flexibility on yearly billing is Pro/Teams/Enterprise only (not Core annual). Secondary-source conflicts resolved: Core is $12 annual / $16 monthly at 10k (the $9/$10.59 figures in older guides are stale). Make "Save%" badges are computed against the 10k monthly per-credit rate, not same-tier monthly price; do not quote badge percentages without that caveat. Tax inclusion not stated on cards.

## n8n (session rendered USD after an initial EUR render; see currency note)

| Plan | Annual | Monthly | Executions/mo | Concurrent | Shared projects | Execution cap | Execution retention |
|---|---|---|---|---|---|---|---|
| Starter | $20/mo billed annually | $24/mo billed monthly | 2,500 | 5 | 1 | 5 min | 7 days |
| Pro 10k | $50/mo billed annually | $60/mo billed monthly | 10,000 | table "20 / 50", card "Up to 50" | 3 | 40 min | 30 days |
| Pro 50k | $120/mo billed annually | $144/mo billed monthly | 50,000 | same note | 3 | 40 min | 30 days |

Business: 40k executions, $800/mo annual / $960 monthly, self-hosted only (Cloud waitlist). Retention also capped by count/size (Starter 2.5K executions / 2.5 GB; Pro 25K / 25 GB) and a separate "Workflow history" metric (Starter 1 day, Pro 5 days) — do not conflate. Overage: capped; executions pause at limit, no overage fees.

Currency note: the page first rendered EUR (20€/50€/667€ annual) then switched to USD ($20/$50/$800) in the same session; EUR monthly prices were not stably captured. Article quotes USD as read 2026-12-08 and notes regional rendering may show EUR. Pro concurrency 20-vs-50 mapping to tiers is inference; article quotes the page's wording ("up to 50") without assigning. Tax inclusion not stated on cards.

## Solo math anchors (from measured unit costs)

- Make measured run: 4.04 credits (4 billable modules). Free 1,000 credits ≈ 247 runs/month. Core 10,000 credits ≈ 2,475 runs/month at $12 annual ($16 monthly) → ~$0.0048/run annual. A 120-item batch through per-item modules ≈ 245 credits (arithmetic from measured module costs, labeled).
- n8n: 1 execution per workflow run regardless of steps/items (measured: 120-item batch = 1 execution). Starter 2,500 executions at $20 annual → $0.008/run. Self-hosted Community: $0 license, server cost excluded (stated).
