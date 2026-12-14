## AI-Driven Autonomous Dev & Ops — a Content Fleet That Builds, Runs and Measures Itself

> Three content platforms keep **information** current; two autonomous agents keep the **platforms themselves** current. A user service (**AllergyInsight**), a learning platform (**SkillRadar**) and a multi-tenant editorial layer (**NewsletterPlatform**) share one content loop — collect → refine → serve / teach → curate → feed back. That is the **Ops** side: what the fleet runs every day. Around them, an inspector (**Autonomous-QA-Agent**) and a builder (**Auto-Tobe-Agent**) run a second loop — inspect → repair → adopt → measure. That is the **Dev** side: how the fleet changes. A third axis cuts across both — **right-sized intelligence**: every task goes to the smallest model that passes its gate, and the frontier model is an escalation target, not a default.

<sub>Two loops · three platforms + two agents · service-to-service supply contracts · human-gated autonomy · local-first, tiered model routing · measured AI</sub>

**AI/ML**&ensp;
![Claude API](https://img.shields.io/badge/Claude_API-191919?style=flat&logo=anthropic&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat&logo=googlegemini&logoColor=white)
![Gemma](https://img.shields.io/badge/Gemma_4-673AB7?style=flat&logo=google&logoColor=white)
![MLX](https://img.shields.io/badge/MLX-000000?style=flat&logo=apple&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61?style=flat)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat)
![RAG](https://img.shields.io/badge/RAG-555555?style=flat)
![PaddleOCR](https://img.shields.io/badge/PaddleOCR-0062B0?style=flat)

**Backend**&ensp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Java](https://img.shields.io/badge/Java-437291?style=flat&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)

**Frontend**&ensp;
![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Ant Design](https://img.shields.io/badge/Ant_Design-0170FE?style=flat&logo=antdesign&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat&logo=pwa&logoColor=white)

**Infra**&ensp;
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![OrbStack](https://img.shields.io/badge/OrbStack-2A2A2A?style=flat&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=flat&logo=letsencrypt&logoColor=white)
![launchd](https://img.shields.io/badge/launchd-000000?style=flat&logo=apple&logoColor=white)

**Testing**&ensp;
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)

---

### Platform Map — 3 Platforms + 2 Agents

> 🎯 Read the top row left to right for the **content loop**; read the bottom row for the **platform loop** that keeps the top row healthy and current.

<table align="center">
<tr><th colspan="6" align="center">Content Loop — collect ➜ refine ➜ serve / teach ➜ curate ➜ feed back</th></tr>
<tr>
<td align="center" colspan="2">🧬 <b>AllergyInsight</b><br/><sub>User service · medical information<br/>question ➜ cited answer<br/>tool-calling agent · PWA · in-store kiosk</sub></td>
<td align="center" colspan="2">🎯 <b>SkillRadar</b><br/><sub>Learning platform · AI skills<br/>daily lesson ➜ quiz ➜ AI tutor<br/>blended online + offline cohorts</sub></td>
<td align="center" colspan="2">📰 <b><a href="https://github.com/bluevlad/NewsLetterPlatform">NewsletterPlatform</a></b><br/><sub>Multi-tenant editorial &amp; curation layer<br/>upstream supply APIs ➜ one cache ➜ issues<br/>daily / weekly / monthly per tenant</sub></td>
</tr>
<tr><th colspan="6" align="center">⬇ &nbsp; the platforms emit logs, findings and fixes — the agents read them &nbsp; ⬇</th></tr>
<tr><th colspan="6" align="center">Platform Loop — inspect ➜ repair ➜ adopt ➜ measure</th></tr>
<tr>
<td align="center" colspan="3">🔍 <b>Autonomous-QA-Agent</b> <i>(Inspector)</i><br/><sub>nightly Playwright E2E / API / security runs<br/>origin-tagged findings with evidence<br/>never edits code</sub></td>
<td align="center" colspan="3">🤖 <b><a href="https://github.com/bluevlad/Auto-Tobe-Agent">Auto-Tobe-Agent</a></b> <i>(Builder)</i><br/><sub>repo-owned fix skills · Claude Code engine<br/>PR with rationale · build, deploy, rollback<br/>never decides what is a defect</sub></td>
</tr>
<tr><td colspan="6" align="center">↺ &nbsp;<b>every recorded fix becomes prevention data</b> — and every unanswerable question becomes the next collection query</td></tr>
</table>

---

### 🔄 Content Loop — one supply chain, three surfaces

*How new information reaches a person, and which platform owns which step.*

**AllergyInsight — the user service.** An anonymous medical-information portal where a question becomes a cited answer. Free-generation RAG was replaced by a **tool-calling agent**: a `ToolRegistry` exposes OpenAI/Ollama-compatible tool schemas (symptom lookup · drug-class mapping · ingredient detail · cross-check · evidence fetch · guideline snippet), the system prompt enforces citation, no-prescription and uncertainty disciplines, and a **response validator** checks citations and banned phrases with bounded regeneration. An emergency-signal check runs before any model call. The PWA and in-store kiosk run on a device auth plane separate from user JWT, and their matching path is a rule engine with no real-time LLM.

**SkillRadar — the learning platform.** AI courses, seminars and policy updates are collected from admin-managed sources into a pgvector corpus, then turned into a **daily curriculum**: a pre-dawn batch picks a theme and resources, generates the lesson on a local model, validates it, and falls back with an alert when validation fails. Learners get a lesson with quiz and practice, a streaming AI tutor with track-specific tone, and offline cohort sessions with QR check-in and a facilitator board.

**NewsletterPlatform — the editorial and curation layer.** It never scrapes on its own. Each tenant consumes an upstream service through a **supply contract** — a keyed API with a fixed response schema — and composes daily, weekly and monthly issues from a single collection cache. The AI-briefing tenant is fed by SkillRadar's supply API; the medical tenant is fed by AllergyInsight. One tenant pivoted its entire subject domain through configuration alone.

| Step | AllergyInsight | SkillRadar | NewsletterPlatform |
|------|----------------|------------|--------------------|
| **Collect** | academic APIs in parallel · community Q&A | admin-managed source configs · SSRF-guarded fetch | upstream supply APIs only |
| **Refine** | staged dedup · allergen tagging · translation · chunk + index | natural-key corrective upsert · local-LLM enrichment | cross-day + SQL-layer dedup · importance ordering |
| **Serve** | cited answers · daily briefing | daily lesson · tutor · digest | per-tenant issues |
| **Feed back** | reviewer desk ➜ golden set | judge harness ➜ regression | stale-cache alert ➜ operator |

> 🎯 **Shared principle** → a platform owns its corpus and exposes it through a contract; the editorial layer composes, it does not re-collect. New surfaces attach by configuration.

---

### 🌱 Freshness Mechanisms — what keeps content current without anyone asking

| Platform | Mechanism | What it does |
|----------|-----------|--------------|
| 🧬 AllergyInsight | **Gap-driven collection** | questions the corpus cannot answer are tallied per allergen and become targeted queries for the next nightly run |
| | **Nightly index refresh** | only un-indexed papers are chunked and merged; full text is enriched when open-access copies exist |
| | **Abstain gate** | when evidence is insufficient the model is not called — stale or thin answers are never generated |
| 🎯 SkillRadar | **Watermark incremental collection** | each run extends from the last successful one, so an outage leaves no gap |
| | **Corrective upsert** | a changed source item updates its row and invalidates the summary and embedding for re-enrichment |
| | **Retention** | scheduled pruning with reference protection keeps the corpus recent without breaking published issues |
| | **Validated daily curriculum** | every generated lesson passes validation or falls back |
| 📰 NewsletterPlatform | **Stale-cache guard** | an issue is not sent from an out-of-date cache; the operator gets an alert instead |
| | **Cross-day dedup** | an article that already appeared does not return in a later issue |
| | **Config-only domain pivot** | a tenant's subject area changes without code changes |

The ingestion engine behind these is abstracted into **DomainPack YAML + Source Connector Registry + pack linter**, so a new domain attaches through configuration and prompts. Proven patterns are extracted into shared libraries and re-applied across the fleet:

| Library | Provides |
|---------|----------|
| `shared/ingestion` | incremental cursors · exponential backoff · upsert / retention / run history |
| `shared/security` | SSRF defense — public-URL assertion + redirect re-validation |
| `shared/llm_eval` | deterministic output checks + injectable LLM-as-judge harness (stdlib-only) |

---

### 🤖 Agent Augmentation — keeping the platforms current

*Two agents with a strict separation of duties: the inspector finds, the builder fixes, a person approves.*

<table align="center">
<tr><th colspan="3" align="center">Observe → Inspect → Repair</th></tr>
<tr>
<td align="center">🪵 <b><a href="https://github.com/bluevlad/LogAnalyzer">LogAnalyzer</a></b><br/><sub>structured JSON logs from every platform<br/>error-pattern source for the loop</sub></td>
<td align="center">🔍 <b>Autonomous-QA-Agent</b><br/><sub>multi-phase nightly run<br/>health · E2E · API · security<br/>origin-tagged findings + evidence</sub></td>
<td align="center">🤖 <b>Auto-Tobe-Agent</b><br/><sub>issue ➜ fix ➜ PR with rationale<br/>merged PR ➜ build ➜ deploy ➜ rollback<br/>container health watch + restart</sub></td>
</tr>
<tr><th colspan="3" align="center">⬇ &nbsp;&nbsp;&nbsp; Record → Measure → Learn &nbsp;&nbsp;&nbsp; ⬇</th></tr>
<tr>
<td align="center">🧾 <b>Fix Compliance Standard</b><br/><sub>structured commit footers<br/>Discovery-Method · Root-Cause<br/>Recurrence · Prevention</sub></td>
<td align="center">📊 <b><a href="https://github.com/bluevlad/QA-Dashboard">QA Dashboard</a></b><br/><sub>agent and developer fixes converge<br/>into one prevention dataset<br/>inspect ➜ fix ➜ verify lifecycle</sub></td>
<td align="center">📈 <b><a href="https://github.com/bluevlad/LLMOps">LLMOps</a></b><br/><sub>every local-LLM call metered<br/>eval-gated model swaps</sub></td>
</tr>
<tr><td colspan="3" align="center">↺ &nbsp;<b>feeds back into Operate</b> — recurrence patterns shape the next inspection</td></tr>
</table>

**Autonomous-QA-Agent (Inspector).** A scheduled multi-phase pipeline runs Playwright E2E, API and security checks against the platforms, classifies each finding by origin with an evidence schema, and reports to Slack and the QA Dashboard. Domain-specific standards extend it beyond generic testing — for example a RAG-quality rubric with a golden set for the medical platform.

**Auto-Tobe-Agent (Builder).** Fixes run on a headless Claude Code engine with a per-run tool allowlist and timeout policy. Today every fix inherits the engine's default model; routing routine fixes to a lighter tier — and promoting only failures and multi-layer work — is the next step (see *Right-Sized Intelligence*). The fix rules are not hard-coded in the agent — each target repository ships its own **fix skill** that states what may be touched and what is off-limits (secrets, security modules, existing migrations). Every fix produces a report whose compliance footer is parsed on push and registered in the same dataset as developer fixes.

**Two inbound channels, routed by label.** Besides defects, the builder accepts **technology-adoption** proposals. The two are deliberately treated differently:

| | Defect channel | Tech-adoption channel |
|---|---|---|
| **Is there a right answer?** | yes — tests decide | no — it is a decision |
| **Scope the agent may change** | bounded by the repo's fix skill | dependency-only or config-only; code-modifying proposals are skipped |
| **Output** | PR with rationale | always a draft PR, flagged for human review |
| **Verification** | inspector re-check updates the lifecycle | a person |

**Human-gated autonomy.** The agents are not left to close the loop alone. Managed platforms currently run in **monitor-only** mode: inspection, health checks and reporting run every night, while issue filing and automated fixing require an explicit opt-in label. Merges are always a human decision.

> 🎯 **Operator sees** → nightly findings with evidence, PRs with rationale, recurrence patterns. **Decides** → which findings become work, and what merges.

---

### ⚖️ Right-Sized Intelligence — the smallest model that passes the gate

*The frontier model is an escalation target, not a default.*

The run side already works this way: content-loop batches run on resident local models, and deterministic rules handle everything that does not need a model at all. The build side does not yet — the builder agent and day-to-day development still send every task, including lookups and routine edits, to the most capable model. The plan is to put both sides on the same ladder.

| Tier | Runs on | Work it owns | Status |
|------|---------|--------------|--------|
| **T0 · Rules** | code, no model | emergency-signal check · kiosk matching · citation and banned-phrase validation · abstain gate | in place |
| **T1 · Local** | Gemma 4 (MLX) · EXAONE 3.5 · local embeddings | summarize · tag · translate · compose digests · LLM-as-judge | in place |
| **T2 · Light** | Claude Haiku | issue triage · failure classification · log summaries · exploration sub-agents | planned |
| **T3 · Standard** | Claude Sonnet | QA deep analysis · weekly reports · routine fixes bounded by a fix skill | analysis in place · fixes planned |
| **T4 · Frontier** | Claude Opus / Fable | multi-layer design · escalated failures · security-sensitive changes | default today → escalation-only |

**How a task moves between tiers**

- **Escalate on evidence.** A task starts at the lowest tier whose eval profile it passes. A failed attempt, multi-layer scope or a security-sensitive path promotes it one tier — the reason is recorded with the fix.
- **Context is the cost.** In agent sessions most tokens are re-read context, not generated output. Exploration and lookups move to lightweight sub-agents so the main context stays small.
- **Same gate, both directions.** Moving a route *down* a tier is a model swap like any other — it passes the same Eval Profile or it does not ship. The metric is cost per completed task, not cost per request.
- **Effort before cascade.** Lowering reasoning effort on one model is measured before a route is split across models, because prompt caches do not carry across models.

> 🎯 **Shared principle** → capability is spent where it changes the outcome. Everything else runs local, light, or without a model.

---

### 🩺 Verification &amp; Measurement

*Automation is trusted only because something checks it.*

- **Reviewer desk (AllergyInsight)** — a three-pane desk shows the model draft, the evidence and the edit side by side; approved answers and preference pairs become a golden set for SFT / DPO, and held answers surface recurring failure classes.
- **Judge harness (SkillRadar)** — a local LLM-as-judge scores digest summaries; a consult regression replays golden-set questions with deterministic checks (citation validity · banned phrases · abstain behaviour).
- **Operator gate (NewsletterPlatform)** — a stale cache switches the tenant to admin-only alert mode; tenant onboarding is an operator decision.
- **LLMOps** — every local-LLM consumer reports each run through a fire-and-forget SDK (Python + TypeScript, stdlib-only, never blocking the producer). An **Eval Profile** — deterministic checks, an injectable judge rubric, ops metrics and pass/fail `gates:` declared in YAML — gates every model swap. Because every consumer speaks an OpenAI-compatible interface, a swap is an environment-variable change; the resident local model is **Gemma 4 on MLX** for structured output, with EXAONE 3.5 for Korean prose and Gemini 2.5 Flash for free-tier RAG and function calling.

---

### 🧱 Foundation

<table align="center">
<tr>
<td align="center">📡 <b><a href="https://github.com/bluevlad/InfraWatcher">InfraWatcher</a></b><br/><sub>real-time Docker telemetry<br/>auto-recovery on health-check failure</sub></td>
<td align="center">🗂️ <b>DocPipeline</b><br/><sub>document RAG · OCR · HWP / HWPX<br/>server-to-server parse API</sub></td>
<td align="center">🔐 <b>Nginx Gateway</b><br/><sub>wildcard SSL<br/>multi-subdomain + sub-path routing</sub></td>
</tr>
<tr>
<td align="center">🧠 <b>Claude (tiered)</b><br/><sub>Haiku · Sonnet · Opus / Fable<br/>escalation ladder for agents</sub></td>
<td align="center">💻 <b>Ollama + MLX (Local)</b><br/><sub>Gemma 4 resident<br/>EXAONE 3.5 · zero-cost batches</sub></td>
<td align="center">🗄️ <b>ChromaDB / pgvector</b><br/><sub>paper index<br/>+ platform corpora</sub></td>
</tr>
</table>

<sub>⏸️ **On hold** — [HopenVision](https://github.com/bluevlad/hopenvision) · [StandUp](https://github.com/bluevlad/StandUp) (engines inherited by SkillRadar) · [CompanyAnalyzer](https://github.com/bluevlad/CompanyAnalyzer) · Academy · [OpsConsole](https://github.com/bluevlad/OpsConsole) · ImageInsight · ImagesToAiPipeLine &nbsp;|&nbsp; 🗄️ **Archived** — EduFit · medium-digest-agent &nbsp;|&nbsp; 🔒 private — AllergyInsight · SkillRadar · DocPipeline · Autonomous-QA-Agent</sub>

> 📐 **Live views** → [allergyinsight.unmong.com/insight](https://allergyinsight.unmong.com/insight) — an animated, API-free demo of the medical platform's pipeline (user · eco · ops · expert tabs) · [unmong.com/architecture.html](https://www.unmong.com/architecture.html) — the full layered fleet map.

---

### 🧭 Roadmap

- **Tier the inspector** — make the analysis model configurable; send failure classification and summaries to the light tier, keep deep analysis on the standard tier, and move nightly work to batch processing.
- **Tier the builder** — choose the fix model from the repo's fix skill and issue priority, promote on failure, and record engine, model and token use alongside each fix.
- **Shrink development context** — delegate exploration to light sub-agents and keep frontier sessions for design and escalations.
- **Meter remote models like local ones** — extend the LLMOps inventory and eval gates to hosted models so a tier change is measured as cost per completed task.
- **Reconnect a trend source to the tech-adoption channel** — the channel contract is in place, but its original inbound source is retired; the next source is to be attached to the same label contract.
- **Graduate platforms from monitor-only to gated auto-fix** — one platform at a time, behind the opt-in label.
- **Semantic near-duplicate detection** in the shared ingestion library, beyond exact and natural-key matching.
- **Roll the eval harness out** to the remaining LLM consumers so every model swap is gated the same way.
