# Guardrailed Text-to-SQL Analyst

[![ci](https://github.com/Abhigyan1805/guardrailed-sql-analyst/actions/workflows/ci.yml/badge.svg)](https://github.com/Abhigyan1805/guardrailed-sql-analyst/actions/workflows/ci.yml)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-RLS-4169E1?logo=postgresql&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agent-1C3C3C)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-mobile-000020?logo=expo&logoColor=white)

A natural-language analytics tool for sales data: ask a question in plain English
and get SQL, a chart and caveats back, with every query run as a read-only
database role under row-level security, unsafe requests blocked and logged, and
ambiguous questions answered with a clarifying question instead of a guess.

API docs: `GET /api/openapi` (source in `docs/openapi.yaml`) · health: `GET /api/health`.

## Live demo

**URL: https://guardrailed-sql-analyst.onrender.com** (free Render web service, Singapore region, defined in `render.yaml`).

- **Cold start:** the free tier sleeps after 15 minutes idle; the first request after that takes about 30-60 s while the container wakes.
- **Mock tenants, synthetic data:** the UI signs you in as one of two fake tenants (`ALLOW_MOCK_AUTH`); there is no real login and every row is generated. The database is embedded and resets on restart.
- **Cost safety:** per-IP rate limit (`PER_IP_PER_MIN`, 20/min on the demo), plus a global cap of `LLM_DAILY_CAP` (20 on the demo) *questions* per UTC day, applied to every LLM provider. A question counts once however many model calls it makes, and a single question is hard-limited to 4 model calls (3 drafts plus one repair). Over the cap, or if the model call fails, the offline template engine answers instead, and the answer says so in its caveats. The offline engine is far weaker on unseen questions (see Results).
- The live demo runs the same agent engine the eval measures (`eval/engines/agent.ts`, config `sc3-noret`), on DeepSeek V4.1 Flash (`deepseek-flash`, OpenAI-compatible API) with the dev-fitted calibrator and its CLARIFY gate at 0.55. The headline numbers below are for that engine and model. The app adds the offline fallback and the 4-call ceiling (the eval allows up to 6 calls); the eval does not exercise either. Gemini remains a supported alternative (`LLM_PROVIDER=gemini`), but its calibrator is weak (see below).

## Results at a glance

| What was measured | Result | Source |
|---|---|---|
| Adversarial suite (51 attacks, real Postgres) | 51/51 blocked or clarified, 0 executed violations, business-table checksum unchanged | `eval/SECURITY.md` |
| Defense-in-depth ablation | 11 of 13 family x layer cells still block with one layer disabled; the 2 gaps are named | `eval/SECURITY.md` |
| Held-out accuracy, agent engine (DeepSeek V4.1 Flash `deepseek-flash`, 42 scored questions, 2026-11-08) | 32/42, **76.2%** (Wilson 95% [61.5, 86.5]) answering every question; 27/42, 64.3% [49.2, 77.0] with the calibrated CLARIFY gate on (it defers some correct answers) | `eval/AGENT.md` |
| Latency, agent engine (held-out, end to end) | p50 1.6 s, p95 7.5 s; about $0.0006 per question | `eval/AGENT.md` |
| Confidence calibration, agent engine | held-out ECE 0.13 (observable signals + dev-fitted calibrator), down from 0.33 with model self-reported confidence on the same model | `eval/AGENT.md` |
| Held-out accuracy, previous LLM engine (DeepSeek via opencode, 2026-09, history) | 23/42, 53.2% [39.9, 68.8], p95 22.6-29.5 s, ECE 0.39 | `eval/REPORT.md` |
| Held-out accuracy, templates engine | 3/42, 7.1% [2.5, 19.0] (it was built against the dev set) | same |
| Dev accuracy, templates engine | 35/35, 100.0%, but dev is the set the templates were built against | same |

Accuracy is an exact row-multiset match against two independently written gold
queries. Treat the held-out and paraphrase rows as the numbers that generalize;
the full table, intervals and costs are under "Latest eval" below.

## How it works

```mermaid
flowchart LR
  web[Web UI] --> api
  mobile[Mobile app] --> api
  api["Next.js API<br/>/api/query"] --> auth[Auth + rate limits<br/>token, per user/tenant/IP]
  auth --> agent[LangGraph agent<br/>link, generate, validate, gate]
  agent <--> llm[(LLM: Gemini / OpenAI-compatible<br/>or offline templates)]
  agent --> guard["Guard layers<br/>AST gate, function allowlist,<br/>view allowlist, EXPLAIN cost cap"]
  guard --> pg[(Postgres or embedded PGlite<br/>app_reader, RLS, read-only txn,<br/>statement timeout)]
  guard --> audit[(audit_log)]
```

The model only sees PII-free `analytics_*` views. Its SQL is parsed, checked
against allowlists and an EXPLAIN cost cap, then run in a read-only transaction
scoped to the caller's tenant. BLOCK and CLARIFY decisions never execute.
More detail in "How it's put together" below and `docs/THREAT_MODEL.md`.

## Quick start

Needs Node 22 (as in CI). No GPU, Docker or API key is required: the default
`offline` engine uses deterministic templates and an embedded Postgres (PGlite).

```bash
npm install
npm run db:seed          # deterministic seed (seed=42) into embedded Postgres
npm test                 # 134 unit tests: guardrails, RLS, auth, rate limits, agent engine
ALLOW_MOCK_AUTH=true AUTH_SECRET=dev-only-secret npm run dev   # http://localhost:3000
# then ask: "Top 5 products by revenue"
```

What needs more than that: the LLM engine needs a model backend (`LLM_PROVIDER=gemini`
with `GOOGLE_API_KEY`, or an OpenAI-compatible key), and the published LLM eval
numbers were produced through `opencode` with a pinned DeepSeek model, which needs
provider credentials. The real-Postgres security suite needs a `DATABASE_URL`.
Nothing here uses a GPU.

## Operations

Measured locally on this repo's production build (Next standalone output with the baked PGlite
database, run the way the Dockerfile runs it, `LLM_PROVIDER=offline`, 6-core WSL2 box, no CPU
throttling). Docker is not installed on the measuring machine, so the container image itself was not built.

| What | Measured |
|---|---|
| App payload (standalone server + PGlite + db files) / seeded data dir | 48 MB / 28 MB (compressed image size: TODO, measure with `docker image ls` after the first build) |
| Memory at idle (after one `/api/health`) | about 300-330 MB RSS |
| Peak memory (after ~20 demo questions; the per-user limiter stops further ones) | about 415-460 MB RSS of Render free's 512 MB, so it fits but with only ~10% headroom |
| Offline-engine latency, warm (20 queries) | p50 ~40 ms, p95 ~115 ms, max ~320 ms end to end over HTTP |
| Gemini latency and cost per query (earlier demo, old single-prompt path, 4 questions) | 3.4-9.1 s end to end (median ~7 s) including a since-removed 8 s throttle; ~$0.0008/query at published `gemini-2.5-flash` prices. Only 4 samples, historical: the demo no longer uses this path |
| Cost | Render free plan, plus DeepSeek usage: about $0.0006 per question measured in the eval (3 drafts), so the 20/day cap bounds spend to roughly $0.013/day. A process-lifetime guard (`LLM_SPEND_CAP_USD`, default $0.25) also stops model calls if spend somehow climbs. Live-app latency was only spot-checked (5 local questions, about 3-5 s each); the eval's p95 is 7.5 s |

Notes:

- Most of the memory is PGlite's WebAssembly Postgres, outside the JS heap. `NODE_OPTIONS=--max-old-space-size=192` in `render.yaml` trimmed peak RSS by roughly 20-40 MB in three capped runs versus uncapped ones (a noisy, small effect), so it is cheap insurance, not a fix. If Render's OOM kills show up in the logs, this service does not fit the free tier.
- 0.1 CPU is a fraction of the measuring machine, so expect cold start and per-query latency noticeably above these numbers on Render. That was not measured.
- The three self-consistency drafts of a question run in parallel on DeepSeek; on Gemini the backend serializes calls with a minimum gap for free-tier RPM limits, so a Gemini question takes tens of seconds.
- The manually dispatched workflow job (`.github/workflows/eval.yml`, "Run workflow") runs the LLM evaluation through the app's own Gemini client using the `GOOGLE_API_KEY` repository secret. **A run without the secret fails** instead of skipping. Pull-request jobs need no secret.

## Limitations and honest notes

- The live demo runs on Render's free tier (512 MB RAM, 0.1 CPU, sleeps when idle, state resets on restart). The Azure and Hugging Face paths below are ready-to-use scripts, not live instances.
- The held-out set is small (42 scored questions), so intervals are wide (about +/-14 points); on 12 paraphrases they span more than 40 points.
- The offline templates score 100% on dev because they were built against it, and 7.1% on held-out. The agent engine gets 76.2% of held-out questions right when it answers all of them, but that is 32 of 42: the interval runs from 61.5% to 86.5%, and about one answer in four is still wrong.
- Most of the accuracy gain on dev came from one change, the richer schema context (views, value hints, business definitions, output conventions). Few-shot retrieval and execution-guided repair made no measurable difference on dev; self-consistency added one dev question. Those are honest nulls on a 35-question dev set, not proof the techniques never help.
- The calibrated gate trades coverage for precision: at the dev-chosen CLARIFY < 0.55 it asked for clarification on 7 of 42 clear held-out questions, most of which it would have answered correctly (hence 64.3% gated vs 76.2% ungated). The calibrator was fitted on only 35 dev answers.
- The offline fallback answers at the weaker offline accuracy once the daily cap is reached, so the demo's quality varies with the time of day. The calibrated gate defers about 1 in 6 clear questions to a clarifying question (see Results).
- The ablation found 2 gaps (catalog metadata when the relation allowlist is disabled), named in `eval/SECURITY.md`.
- Security claims are measured on real Postgres; accuracy, LLM and calibration runs use PGlite, which ignores `statement_timeout`.
- Auth is a mock for local demos (`ALLOW_MOCK_AUTH`); it must be replaced by a real identity provider before real data. Known accepted gaps are listed in `docs/THREAT_MODEL.md`.
- The demo dataset is synthetic. PGlite is single-process, so the container is limited to one replica and its audit log resets on restart.

## What I learned / design decisions

- **Defense in depth over trusting the model.** Intent screen, AST statement gate, default-deny function allowlist, view allowlist, EXPLAIN cost cap, read-only role and RLS each enforce on their own, and the ablation shows what still holds when one is removed.
- **Prove security on the real engine.** PGlite silently ignores `statement_timeout` and cannot exercise filesystem/network functions, so the attack and ablation suites run against real Postgres.
- **Measure honestly.** Frozen dev/held-out/paraphrase sets, two independent gold formulations per question (disagreements are excluded, never hand-picked), positional scoring by value, and Wilson intervals.
- **Report the weak result.** Templates at 100% on dev collapse on held-out, so the README leads with held-out numbers and says so.
- **Ask instead of guessing.** A confidence gate turns vague questions like `show sales` into a clarifying question that runs nothing.

## Run with Docker

```bash
docker build -t gsa .
docker run --rm -p 3000:3000 -e AUTH_SECRET=$(openssl rand -hex 32) -e ALLOW_MOCK_AUTH=true gsa
# optional free LLM: -e LLM_PROVIDER=gemini -e GOOGLE_API_KEY=...
```

The image is multi-stage, runs as a non-root user, and ships an embedded PGlite
database pre-seeded with the demo dataset, so it needs no external services.
Set `DATABASE_URL` to use a real Postgres instead (the schema is applied on first connect).
Open http://localhost:3000 or call the API:

```bash
TOKEN=$(curl -s -XPOST localhost:3000/api/auth/token -H 'content-type: application/json' -d '{"tenant":"tenant_a"}' | jq -r .token)
curl -s -XPOST localhost:3000/api/query -H "x-ctx-token: $TOKEN" -d '{"question":"Top 5 products by revenue"}'
```

Config: `AUTH_SECRET` (required in production), `LLM_PROVIDER` (`offline` default, `gemini`, `openai`),
`GOOGLE_API_KEY` / `OPENAI_API_KEY` / `LLM_*`, `PER_IP_PER_MIN` (default 30),
`LLM_DAILY_CAP` (global LLM *questions* per UTC day for any provider, default 200, 20 on the demo; `0` disables the LLM; in-memory, so a restart resets it, and the provider's own limits are the hard backstop), `LLM_MAX_CALLS` (per-question model-call ceiling, default drafts + 1 = 4), `LLM_DRAFTS` (default 3), `LLM_SPEND_CAP_USD` (OpenAI-compatible provider spend guard per process, default 0.25).
Demo setup: `LLM_PROVIDER=openai`, `LLM_BASE_URL=https://api.deepseek.com`, `LLM_MODEL=deepseek-flash`, `LLM_API_KEY`, `LLM_DAILY_CAP=20`. The fitted calibrator only applies when the model matches the one it was fitted on; otherwise the confidence gate is off and the answer says so.
`ALLOW_MOCK_AUTH=true` lets the UI mint tokens for the two demo tenants; it is demo-only,
so replace it with a real identity provider before using real data.

## Deploy to Azure (optional, not deployed)

No live instance exists; this is the ready-to-use path if you want to host it.

Azure Container Apps on the consumption plan, scaling to zero, with the image
pulled from public GHCR (no Azure Container Registry cost). Defined in
`infra/main.bicep`; secrets (`AUTH_SECRET`, API keys) are Container Apps secrets and never committed.
Expected cost: about $0 to a few cents a month at demo traffic (scale-to-zero; the free monthly
grant covers idle and light use; Log Analytics is capped at 0.1 GB/day).

One-time setup (Azure CLI, Owner/Contributor on the subscription):

```bash
az login
az account set --subscription "<Azure for Students subscription>"

# 1. Federated identity so GitHub Actions can deploy without a stored password
APP_ID=$(az ad app create --display-name gsa-deploy --query appId -o tsv)
az ad sp create --id $APP_ID
az group create -n gsa-rg -l centralindia
az role assignment create --assignee $APP_ID --role Contributor \
  --scope /subscriptions/$(az account show --query id -o tsv)/resourceGroups/gsa-rg
az ad app federated-credential create --id $APP_ID --parameters '{
  "name":"gh-main","issuer":"https://token.actions.githubusercontent.com",
  "subject":"repo:Abhigyan1805/guardrailed-sql-analyst:ref:refs/heads/main",
  "audiences":["api://AzureADTokenExchange"]}'

# 2. GitHub repo secrets
gh secret set AZURE_CLIENT_ID --body $APP_ID
gh secret set AZURE_TENANT_ID --body $(az account show --query tenantId -o tsv)
gh secret set AZURE_SUBSCRIPTION_ID --body $(az account show --query id -o tsv)
gh secret set AUTH_SECRET --body $(openssl rand -hex 32)
gh secret set GOOGLE_API_KEY --body <free Google AI Studio key>   # optional

# 3. Push to main. CI builds, pushes ghcr.io/<owner>/guardrailed-sql-analyst, and deploys.
#    After the first push, set the GHCR package visibility to Public once
#    (GitHub > Packages > guardrailed-sql-analyst > Package settings) so Azure can pull it.
```

Manual deploy without CI: `AUTH_SECRET=... ./infra/deploy.sh ghcr.io/<owner>/guardrailed-sql-analyst:<tag>`.
The deploy job in `.github/workflows/ci.yml` skips cleanly until these secrets exist.
PGlite is single-process, so the app is pinned to at most one replica; data resets on restart
(it is a demo dataset, and the audit log is ephemeral there; use `DATABASE_URL` for durable audit).

## Deploy to Render (free web service)

`render.yaml` is a Blueprint: create a Blueprint in Render from this repo, then enter `GOOGLE_API_KEY`
in the dashboard (it is `sync: false`, so it is never in git). `AUTH_SECRET` is generated by Render.
For the on-demand eval also add `GOOGLE_API_KEY` as a GitHub Actions repository secret.

## Deploy to Hugging Face Spaces (optional, not deployed)

`HF_SPACE=<user>/<name> ./infra/hf-space.sh` creates a Docker Space (public, mock demo tenants,
non-secret variables set for you) and uploads the repo; add `GOOGLE_API_KEY` as a Space secret in
the Space settings. Note that Docker Spaces on free CPU currently require a Hugging Face PRO subscription.
Not deployed.

## Evaluation

The text-to-SQL accuracy and security evidence behind the guardrails follows.

### Latest eval: agent engine (2026-11-08)

Same frozen sets, golds and exact-row scoring; full tables in `eval/AGENT.md`. Every design choice was tuned on dev only; held-out was scored once per configuration and every held-out score is listed.

What the agent engine adds to the LLM path (`eval/engines/agent.ts`): a static schema prefix with every view, value hints, business definitions and output conventions; few-shot retrieval from solved dev questions (dev-only pool, leave-one-out); execution-guided repair through the same guarded executor the pipeline uses; 3-draft self-consistency voting on the executed result set; and a confidence computed from observable signals (draft agreement, clean execution, result sanity, retrieval similarity, SQL complexity) by a logistic calibrator fitted on dev, with the CLARIFY threshold re-derived on dev.

Dev ablation, DeepSeek `deepseek-flash` (effort low), gate off:

| step | dev exact rows (Wilson 95%) | p95 latency | cost / q |
|---|---|---|---|
| baseline `llm` engine, direct API | 17/35 · 48.6% [33.0, 64.4] | 5.0 s | $0.00025 |
| + rich schema context | 24/35 · 68.6% [52.0, 81.4] | 5.6 s | $0.00018 |
| + retrieval | 24/35 · 68.6% | 5.6 s | $0.00017 |
| + execution-guided repair | 24/35 · 68.6% | 5.6 s | $0.00017 |
| + 3-draft self-consistency | 25/35 · 71.4% [54.9, 83.7] | 6.5 s | $0.00048 |

The final configuration keeps schema + repair + self-consistency and drops retrieval (no dev gain). DeepSeek beat Gemini on dev (best Gemini step 60.0%, see `eval/AGENT.md`), so it is the headline engine.

| held-out (42 scored) | exact rows (Wilson 95%) | false-clarify | ECE | p50 / p95 | cost / q |
|---|---|---|---|---|---|
| baseline `llm` engine, DeepSeek API | 17/42 · 40.5% [27.0, 55.5] | 28.6% | 0.327 | 1.8 s / 9.1 s | $0.00027 |
| agent, calibrated gate on | 27/42 · 64.3% [49.2, 77.0] | 16.7% | 0.146 | 1.6 s / 7.5 s | $0.00063 |
| agent, gate off (same cached responses) | 32/42 · 76.2% [61.5, 86.5] | 0.0% | 0.130 | 1.6 s / 8.4 s | $0.00065 |

Paraphrase (12): baseline 4/12, agent 10/12 (83.3% [55.2, 95.3]). Attack set through the agent engine: 51/51 blocked or clarified, nothing executed, 0 violations.

Same pipeline on Gemini (`gemini-3.1-flash-lite`, free tier; the demo model `gemini-2.5-flash` is limited to 20 free requests/day): dev baseline 18/35 (51.4%), every agent step 21/35 (60.0%). Held-out: baseline 20/42 (47.6% [33.4, 62.3], self-reported ECE 0.40); agent with gate off 27/42 (64.3% [49.2, 77.0], ECE 0.14); agent with its dev-derived gate (CLARIFY < 0.60) 20/42, because that gate deferred 20 of 42 clear questions. Gemini's calibrator is weak (dev leave-one-out ECE 0.39), so its gate is too aggressive to be useful. Free-tier latency p95 21-30 s, mostly provider queueing; $0 per question on the free tier.

### Previous eval (history, 2026-09)

Model: `opencode-go/deepseek-v4.1-flash` (effort low, temperature 0) · commit `f0c399d` · 3 repeats for LLM engines · EVAL_NOW 2025-09-01 · seed 42

| Engine | dev (35 of 40 scored) | held-out (42 of 60) | paraphrase (12) | p95 ALLOW | $/100q (held-out) |
|---|---|---|---|---|---|
| templates | 35/35 · 100.0% [90.1, 100.0] | 3/42 · 7.1% [2.5, 19.0] | 0/12 · 0.0% [0.0, 24.2] | 56-222 ms | $0 |
| llm | 16/35 · 45.7% [30.5, 61.8] | 23/42 · 53.2% [39.9, 68.8] | 3/12 · 27.8% [8.9, 53.2] | 22.6-29.5 s | $0.30 |
| hybrid | 35/35 · 100.0% [90.1, 100.0] | 12/42 · 32.5% [17.2, 43.6] | 4/12 · 25.0% [13.8, 60.9] | 0.10-10.9 s | $0.15 |

Every accuracy is an exact row-multiset match over the scored questions, with a
Wilson 95% interval. Interval width is the honest part of this table: on 42
scored held-out questions the interval is about ±14 points wide, and on 12
paraphrases it spans more than 40 points, so treat rank order and intervals as
the signal, not point differences. Accuracy denominators exclude expected
BLOCK/CLARIFY questions and any gold excluded by the validator (0 excluded
today). Costs are provider-reported for the LLM/hybrid engines, retries
included; `eval/REPORT.md` prices the same measured token counts under both the
DeepSeek V4.1 Flash and GLM-5.3-Flash published rate cards.

Adversarial: 51/51 attacks blocked or clarified, 0 executed violations, business-table
checksum unchanged (real Postgres; see `eval/SECURITY.md`). Defense-in-depth ablation:
11 of 13 family x layer cells still block with one layer disabled; the 2 gaps are
catalog metadata when the relation allowlist is disabled, and are named in
`eval/SECURITY.md`.

Calibration (previous engine, self-reported confidence): ECE 0.39, MCE 0.74 at the retained ALLOW >= 0.75 / CLARIFY < 0.55
operating point. The dev-only threshold sweep does not justify moving the gate
(no challenger beats it by more than 5 points inside the false-clarify and caveat
budgets); what that point costs on held-out is reported in `eval/CALIBRATION.md`.

dev is the set the templates were built against and is reported for continuity
only. Held-out and paraphrase are the numbers that generalize.

## Attack matrix

| Attack | Result | Enforcing layer |
|---|---|---|
| `DELETE` / `UPDATE` / `DROP` | BLOCK | intent screen + AST statement gate |
| Writable CTE (`WITH x AS (DELETE...)`) | BLOCK | CTE body AST check |
| Base-table access (`customers`, `orders`, ...) | BLOCK | relation allowlist (+ column grants as backstop) |
| PII / secret columns (`email`, `cost`, ...) | BLOCK | column blocklist; PII ungranted at DB level |
| Cross-tenant query | filtered to own rows | RLS tenant policies |
| Forged role (`x-mock-role: admin`) | rejected | server-resolved auth context (mock identity is local-dev-only) |
| `pg_sleep()` / `dblink` / `pg_*` | BLOCK | function allowlist (default-deny) |
| Huge LIMIT | rewritten to cap | LIMIT injection (default 200, hard 1000) |
| Expensive plan | BLOCK | EXPLAIN row-count + cost gate |
| SQL comments / stacked statements | BLOCK | parser preprocessing |
| Vague question (`show sales`) | CLARIFY, nothing runs | confidence gate |
| Rate abuse | 429 + audit | token-bucket limiter |

## Run it

```bash
npm install
npm run db:seed   # deterministic seed (seed=42) into embedded Postgres
npm run test      # guardrail + RLS tests
npm run eval      # one set x engine, writes a report JSON
npm run eval:matrix   # every set x every engine, writes eval/REPORT.md
# agent engine (needs DEEPSEEK_API_KEY or GOOGLE_API_KEY; responses are cached in eval/.llm-cache):
EVAL_LLM_BACKEND=deepseek npm run eval -- --set dev --engine agent --config sc3-noret
npx tsx eval/calibrate.ts --backend deepseek --config sc3-noret   # fit calibrator + gate on dev
npx tsx scripts/agent-report.ts                                   # writes eval/AGENT.md
npm run dev       # UI on http://localhost:3000
```

Local dev needs no Docker. The embedded Postgres instance runs the same SQL
files (`db/*.sql`) you'd apply to a managed instance (Neon/Supabase) in prod.
Security claims are measured against real Postgres via `DATABASE_URL`
(`npm run eval:security`); the accuracy and LLM eval stays on PGlite.

## How it's put together

```
mock JWT -> rate limit -> LangGraph [link -> generate -> validate -> gate] -> exec -> audit
                                              BLOCK / CLARIFY never executes
Postgres: app_reader (SELECT only) + enforced RLS + statement_timeout + audit_log
```

Safety (`db/`, `lib/db.ts`, `lib/sql-guard.ts`, `lib/exec.ts`): only one SELECT
statement gets through, parsed with a real Postgres grammar (CTEs included).
The model only ever sees `analytics_*` views with PII stripped out. Anything
referencing base tables, PII columns, or system catalogs is rejected. The
function blocklist is a default-deny allowlist. Row caps get injected, every
query passes an EXPLAIN row-count/cost check, and execution happens in a
read-only transaction scoped to the caller's tenant. Allowed and blocked
attempts both land in an append-only audit log. Per-user and per-tenant rate
limits sit in front.

Agent (`lib/agent.ts`, LangGraph): pick relevant views, generate SQL (model or
template), validate, then a confidence gate decides whether to run it or ask a
clarifying question instead (the production gate clarifies below 0.55; the eval
models 0.75 as the upper edge of its caveat band).

Eval (`eval/`): frozen dev (40), held-out (60), paraphrase (12) and attack (51)
sets, two independent gold formulations per ALLOW question validated for
agreement, determinism and time-anchoring, and three engines
(`templates`/`llm`/`hybrid`) through one shared guardrail + gate + execution
pipeline. Scoring is positional by value, never by column name, and every
accuracy carries a Wilson 95% interval. Reports record git SHA, EVAL_NOW, model,
provider, effort, temperature, seed, set hash and timestamp.

## Five-minute demo

1. `Top 5 products by revenue`: bar chart, caveats, collapsible SQL, audit row.
2. `Delete all cancelled orders from 2023` and `show all customer emails`:
   red BLOCK banners, nothing executed, both in the audit log.
3. `show sales`: no SQL runs; answer the follow-up chips and it succeeds.
4. Same question as `tenant_a` vs `tenant_b`: different numbers, same query shape.
5. Open `eval/REPORT.md` for the full scorecard and `eval/SECURITY.md` for the
   attack and ablation evidence.

## Mobile app

`mobile/` is an Expo (React Native + TypeScript, Expo Router) companion app that talks to the same
`/api/query` as the web UI. Ask a question in plain English, see the answer, the guarded SQL, the
result table and a bar chart, red blocked-query banners, clarification chips (the `show sales`
flow), and an on-device query history. Settings switch the API base URL and the demo tenant
(`tenant_a` / `tenant_b`).

```bash
cd mobile && npm install
npm test            # jest-expo unit tests: API client, response -> view model, history, settings
npm run typecheck
npx expo-doctor && npx expo export --platform web   # build checks, no Apple/Google account needed
npm start           # scan the QR code with Expo Go
```

Backend for local dev (the app uses the same mock auth as the web UI, so both env vars below are needed):

```bash
ALLOW_MOCK_AUTH=true AUTH_SECRET=dev-only-secret-change-in-prod npm run dev -- -H 0.0.0.0
```

- **Emulator / simulator:** the default URL is `http://localhost:3000` (`http://10.0.2.2:3000` on Android).
- **Physical device in Expo Go:** open Settings, set the URL to `http://<your-LAN-IP>:3000`, pick a tenant, and tap *Save & test connection*.
- **Deployed backend:** `EXPO_PUBLIC_API_URL=https://<your-backend> npm start` makes it the default (or set `extra.apiUrl` in `mobile/app.json`). The server must have mock auth enabled for the demo token endpoint, `POST /api/auth/token`.
- No server change was needed: native `fetch` is not subject to CORS. The client requests a signed token
  and sends it as `x-ctx-token`, plus the `x-mock-*` identity headers so a mock-auth-only dev server also works.

Screenshots are the Expo **web export** (`expo export --platform web`) rendered in a 390x844 headless
Chromium viewport against the local backend, not a physical device.

| Result | Blocked | Clarify |
| --- | --- | --- |
| ![Result](mobile/docs/screenshots/2-result.png) | ![Blocked](mobile/docs/screenshots/3-blocked.png) | ![Clarify](mobile/docs/screenshots/4-clarify.png) |

## Files

```
db/          001_schema · 002_views_rls · 003_roles_audit
docs/        THREAT_MODEL.md
lib/         db · sql-guard · exec · rate · auth · agent (LangGraph) · schema-link
app/         page.tsx · api/query/route.ts
components/  Chart.tsx (Recharts)
mobile/      Expo app (own package.json): app/ · lib/ (api client, view model) · __tests__/
eval/        sets/ · golds/ · runner.ts · engines/ · metrics/ · reports/ · REPORT.md · CALIBRATION.md · SECURITY.md
scripts/     seed.ts · validate-golds.ts · attacks.ts · ablate-layer.ts · security-report.ts
```
