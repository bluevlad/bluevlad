## AI-Driven Self-Evolving Operations Framework

> A heterogeneous service fleet that **inspects itself · repairs itself · learns from itself**. Four AI verticals share one engine — multi-source ingestion → normalization → dedup → RAG index → LLM digest → delivery — and every vertical is read through the same **four lenses, top-down**: what a person gets (**User Journey**), how data becomes knowledge (**Data Flywheel**), what runs and who watches it (**Pipeline Ops**), and who verifies the output and feeds it back (**Expert Loop**). Local models run first, cloud models handle complexity, and every LLM call is measured — so model choices are data, not habit.

<sub>Four lenses · one engine, N domains · tool-calling over RAG · local-first LLM strategy · closed-loop autonomy · measured AI (LLMOps SSoT)</sub>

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

### Four Lenses × Four Verticals — top-down

> 🎯 Read **down** a column for one service's full stack; read **across** a row to compare how the four verticals solve the same layer. A request enters at the top, evidence accumulates downward, and human verification at the bottom loops back into the flywheel. Each row header links to the same lens rendered as a **live animated demo** on the medical vertical.

<table align="center">
<tr>
<th align="left">Lens</th>
<th align="center">🧬 AllergyInsight<br/><sub>Medical · Vertical #1</sub></th>
<th align="center">🎯 SkillRadar<br/><sub>AI Learning · Vertical #2</sub></th>
<th align="center">📰 NewsletterPlatform<br/><sub>Delivery · Shared core</sub></th>
<th align="center">🗂️ DocPipeline<br/><sub>Document Intelligence · Vertical #3</sub></th>
</tr>

<tr>
<td valign="top"><a href="https://allergyinsight.unmong.com/insight?view=user">🧍 <b>User Journey</b></a><br/><sub>what a person gets</sub></td>
<td align="center">🧍 <b>Question → cited answer</b><br/><sub>emergency-signal check ➜ evidence search ➜ tool-calling agent<br/>anonymous portal · PWA · in-store kiosk<br/>consent-scoped shareable profile</sub></td>
<td align="center">📚 <b>Daily lesson → AI tutor</b><br/><sub>today's curriculum ➜ quiz &amp; practice ➜ streaming tutor chat<br/>offline cohort sessions with QR check-in<br/>web + email digest</sub></td>
<td align="center">✉️ <b>Subscribe → morning briefing</b><br/><sub>abuse-guarded subscription form<br/>daily / weekly / monthly issues per tenant<br/>staggered morning send slots</sub></td>
<td align="center">📄 <b>Upload → LLM overview</b><br/><sub>Google-OAuth sign-in ➜ document batch ➜ analysis request<br/>queued worker ➜ overview + pipeline flow-diagram UI<br/>PDF · scanned images · HWP / HWPX</sub></td>
</tr>
<tr><th colspan="5" align="center">⬇ &nbsp; the surface is only the top of the stack — every answer is backed by a corpus that keeps growing &nbsp; ⬇</th></tr>

<tr>
<td valign="top"><a href="https://allergyinsight.unmong.com/insight?view=eco">🌱 <b>Data Flywheel</b></a><br/><sub>how data becomes knowledge</sub></td>
<td align="center">🔬 <b>Papers + real questions</b><br/><sub>academic APIs ➜ parallel merge ➜ dedup ➜ allergen tagging<br/>canonical store + ChromaDB paper index<br/>community Q&amp;A inflow ➜ gap tally ➜ targeted enrichment</sub></td>
<td align="center">🎓 <b>Courses · seminars · policy</b><br/><sub>admin-managed source configs ➜ SSRF-guarded fetch<br/>natural-key corrective upsert ➜ pgvector corpus<br/>daily issue editorial ➜ newsletter supply API</sub></td>
<td align="center">🔗 <b>Upstream APIs, one cache</b><br/><sub>consumes AllergyInsight · SkillRadar · StandUp APIs<br/>single collection cache shared by every slot<br/>cross-day + SQL-layer article dedup</sub></td>
<td align="center">🧩 <b>Parse → chunk → embed</b><br/><sub>local · NAS · web · PubMed sources<br/>Korean office-format chain + dual-engine OCR<br/>local embedding on Apple MPS ➜ pgvector</sub></td>
</tr>
<tr><th colspan="5" align="center">⬇ &nbsp; nothing in the flywheel turns by hand — schedulers, workers and watchers run it &nbsp; ⬇</th></tr>

<tr>
<td valign="top"><a href="https://allergyinsight.unmong.com/insight?view=ops">🛰️ <b>Pipeline Ops</b></a><br/><sub>what runs, when, who watches</sub></td>
<td align="center">🌙 <b>Nightly jobs + control board</b><br/><sub>paper search · clinical implication · translation · RAG enrich · Q&amp;A flywheel<br/>admin console polls job health, replays last night<br/>node-level history + manual trigger</sub></td>
<td align="center">⏰ <b>Pre-dawn curriculum batch</b><br/><sub>theme ➜ resource pick ➜ local Gemma 4 generation ➜ validation ➜ fallback<br/>collect / enrich / retention schedulers with watermarks<br/>JSON stdout ➜ LogAnalyzer ➜ agent auto-fix</sub></td>
<td align="center">🛡️ <b>Collect → guard → send</b><br/><sub>early-morning collection ➜ slot sends<br/>stale-cache send guard · per-slot statistics<br/>abuse telemetry · proxy-aware rate limits</sub></td>
<td align="center">⚙️ <b>Queued worker + S2S API</b><br/><sub>per-stage instrumentation on every parse<br/>server-to-server parse / analyze API consumed by the fleet<br/>gateway upload limits synced to app spec</sub></td>
</tr>
<tr><th colspan="5" align="center">⬇ &nbsp; automation is trusted only because a human or an eval gate checks it &nbsp; ⬇</th></tr>

<tr>
<td valign="top"><a href="https://allergyinsight.unmong.com/insight?view=expert">🩺 <b>Expert Loop</b></a><br/><sub>who verifies, how it feeds back</sub></td>
<td align="center">🩺 <b>Reviewer desk → golden set</b><br/><sub>three-pane answer desk with evidence beside the draft<br/>approve / hold / retract with review audit<br/>golden answers + preference pairs ➜ SFT / DPO</sub></td>
<td align="center">⚖️ <b>Judge harness + regression</b><br/><sub>local LLM-as-judge on digest summaries<br/>consult golden-set regression: citations · banned phrases · abstain<br/>editorial console · completion reports</sub></td>
<td align="center">🚦 <b>Operator gate</b><br/><sub>admin-only alert mode when the cache is stale<br/>tenant onboarding is an operator decision<br/>incident-driven hardening, not speculation</sub></td>
<td align="center">🔍 <b>Admin review + cross-check</b><br/><sub>admin history and aggregate views<br/>overview quality evaluation<br/>two OCR engines cross-checked on scanned input</sub></td>
</tr>
<tr><td colspan="5" align="center">↺ &nbsp;<b>feeds back into the Data Flywheel</b> — approved answers become training data, unanswerable questions become new collection triggers, eval gates decide which model serves next</td></tr>
</table>

> 📐 **Live view of the same four lenses** → [allergyinsight.unmong.com/insight](https://allergyinsight.unmong.com/insight) — an animated, API-free demo of the medical vertical (user · eco · ops · expert tabs). **Cross-service links**: SkillRadar supplies the AI-briefing tenant of NewsletterPlatform through a keyed supply API; AllergyInsight feeds the medical tenant; DocPipeline's server-to-server parse API is consumed by other fleet services.

---

### 🧍 Lens 1 — User Journey

*What a person gets, and what the surface refuses to do.*

Every vertical exposes an anonymous or lightly-authenticated surface, and every surface is deliberately bounded. AllergyInsight replaced free-generation RAG with a **tool-calling agent**: a `ToolRegistry` exposes OpenAI/Ollama-compatible tool schemas (symptom lookup · drug-class mapping · ingredient detail · cross-check · route-burden calculation · evidence fetch · guideline snippet); the system prompt injects citation-required, no-prescription, uncertainty-hedging and disclaimer disciplines; a **response validator** enforces citations and banned phrases with bounded regeneration. A **PWA** runs on a device auth plane separated from user JWT (one-time pairing code → hashed device token → short-lived opaque session with instant revocation), its matching path is a rule engine with no real-time LLM, and shareable profiles are consent-gated, rotatable, revocable tokens (revoked → 404).

SkillRadar's learner surface is a **blended-learning loop**: a daily lesson with quiz and practice, a streaming AI tutor with track-specific tone and per-session concurrency limits, and offline cohort sessions with QR attendance and a facilitator board. NewsletterPlatform's surface is the inbox — subscription hardened with Turnstile, rate limits, honeypot and bot-pattern detection. DocPipeline's surface is an analysis request: upload, queue, overview, and a flow diagram that shows the document moving through the pipeline.

> 🎯 **Shared principle** → the surface never calls the model directly. Emergency keywords, rule engines, validators and device sessions sit in front of every LLM.

---

### 🌱 Lens 2 — Data Flywheel

*How data becomes knowledge — and how usage grows the corpus.*

One ingestion engine, abstracted into **DomainPack YAML + Source Connector Registry + pack linter**, runs all four columns; a new domain attaches through configuration and prompts with zero core changes. The medical corpus merges parallel academic searches, deduplicates in three stages, tags allergens, and refreshes its ChromaDB paper index nightly; community Q&A ingestion (search-API scoped to question text + timestamp) feeds classification, seasonality trends and RAG-grounded drafts, and **unanswerable questions become new collection triggers**. SkillRadar's corpus lives on the shared framework with natural-key corrective upsert (app + DB constraint), watermark-based incremental collection and weekly retention. DocPipeline parses Korean office formats through a conversion chain, runs dual-engine OCR on scans, embeds locally on Apple MPS, and stores in pgvector (ChromaDB in dev).

NewsletterPlatform is the flywheel's outlet: it never scrapes on its own. Each tenant consumes an upstream service API — the AI-briefing tenant pivoted its entire collection domain (Java/React ecosystem → AI/LLM ecosystem) through **configuration alone**, and later moved to consuming SkillRadar's keyed supply API with cross-day dedup.

> 🎯 **Shared principle** → services may pause; **capabilities compound**. SkillRadar was built by recombining StandUp's ingestion + local-LLM digest cascade with HopenVision's web/auth architecture. Proven patterns are extracted into shared libraries and re-applied fleet-wide:

| Library | Extracted from | Provides |
|---------|----------------|----------|
| `shared/ingestion` | AllergyInsight's cursor-delta drug ingest | incremental cursors · exponential backoff · near-dup detection · upsert / retention / run history |
| `shared/security` | SkillRadar hardening | SSRF defense — public-URL assertion + redirect re-validation guards for requests/httpx |
| `shared/llm_eval` | vertical digest pipelines | deterministic output checks + injectable LLM-as-judge harness (stdlib-only) — the kernel behind the LLMOps Eval Profile |

---

### 🛰️ Lens 3 — Pipeline Ops

*What runs, when, and who watches — the fleet-wide operations loop behind every column.*

Inside each vertical the pipeline is scheduled, instrumented and observable: AllergyInsight's admin console polls job health, replays last night's scheduler log on a virtual clock, and lets an operator open any node's history or trigger it by hand; SkillRadar's pre-dawn curriculum batch validates every generated lesson and falls back with an alert; NewsletterPlatform refuses to send from a stale cache; DocPipeline instruments every parse stage. Around the verticals runs one **operations loop** shared by the whole fleet:

<table align="center">
<tr><th colspan="3" align="center">Observe → Inspect → Repair</th></tr>
<tr>
<td align="center">📡 <b>InfraWatcher</b><br/><sub>Real-time Docker telemetry<br/>WebSocket push · auto-recovery<br/>single pane for the whole fleet</sub></td>
<td align="center">🔍 <b>QA-Agent</b><br/><sub>Nightly Playwright E2E/API<br/>origin-tagged findings<br/>Git-verified GitHub Issues</sub></td>
<td align="center">🤖 <b>Auto-Tobe-Agent</b><br/><sub>Dual-engine fix + to-be enhancement<br/>Claude + local Ollama<br/>auto-PR with rationale</sub></td>
</tr>
<tr><th colspan="3" align="center">⬇ &nbsp;&nbsp;&nbsp; Record → Measure → Learn &nbsp;&nbsp;&nbsp; ⬇</th></tr>
<tr>
<td align="center">📊 <b>QA Dashboard</b><br/><sub>Fix-result aggregation<br/>agent + developer fixes converge<br/>into one prevention dataset</sub></td>
<td align="center">📈 <b>LLMOps</b><br/><sub>Every local-LLM call metered<br/>fire-and-forget SDK<br/>eval-gated model swaps</sub></td>
<td align="center">🧾 <b>Fix Compliance Standard</b><br/><sub>Structured commit footers<br/>Discovery-Method · Root-Cause<br/>Recurrence · Prevention</sub></td>
</tr>
<tr><td colspan="3" align="center">↺ &nbsp;<b>feeds back into Operate</b> — every merged PR and every recorded fix refines the next cycle</td></tr>
</table>

Each vertical emits structured JSON logs to **LogAnalyzer**, which is the error-pattern source for the loop; **QA-Agent** inspects the active fleet nightly with Playwright and files Git-verified, origin-tagged Issues; **Auto-Tobe-Agent** fixes them with two engines — Claude Code CLI for complex multi-layer work, an Ollama ReAct loop (qwen2.5-coder) for routine fixes at zero cost, auto-fallback to Claude on failure — and opens a PR whose fix-compliance footer lands in the **QA Dashboard**'s single prevention dataset alongside developer fixes. **InfraWatcher** auto-recovers containers on health-check failure before an operator is needed. AllergyInsight also **documents itself**: a self-hosted runner snapshots ingestion and RAG state into a daily status report and a weekly MkDocs wiki, computed by the same helpers the dashboard uses.

> 🎯 **Operator sees** → labeled Issues, PRs with rationale, live container state, recurrence patterns. **Decides** → thresholds and merges; the loop closes itself.

---

### 🩺 Lens 4 — Expert Loop

*Who verifies the output, and how verification flows back to the top.*

Automation is trusted only because something checks it. In the medical vertical the check is a person: a **three-pane reviewer desk** shows the model draft, the evidence and the edit side by side; reviews are scoped by organization and audited; approved answers and preference pairs become a golden set for SFT / DPO, held answers surface the recurring failure classes (insufficient evidence · diagnostic phrasing · format and citation). In SkillRadar the check is a harness: a local LLM-as-judge scores digest summaries, and a consult regression replays golden-set questions with deterministic checks (citation validity · banned phrases · abstain behaviour) plus judged usefulness and groundedness. NewsletterPlatform's gate is the operator's alert mode; DocPipeline's is admin review plus two OCR engines cross-checked on scanned input.

Above all four columns sits **LLMOps**: every local-LLM consumer reports each run through a fire-and-forget SDK (Python + TypeScript, stdlib-only, short timeout, no retry, never blocking the producer); a batch-run reporting standard fixes the metric vocabulary so trends aggregate across consumers; and an **Eval Profile** — deterministic checks (accuracy · macro-F1 · set-F1 · schema conformance), an injectable judge rubric, ops metrics (latency · tokens · cost · win-rate), pass/fail `gates:` declared in YAML — **gates every model swap**. The resident local model is **Gemma 4 on MLX**, with qwen2.5-coder on Ollama for code and Gemini 2.5 Flash for free-tier RAG and native function calling; the pool has been swapped across generations (Qwen 2.5 → EXAONE 3.5 → Gemma 4) for documented reasons, and because every consumer speaks an OpenAI-compatible interface a swap is an environment-variable change. Operational lessons become standards: Gemma 4 is a *thinking* model, so short structured outputs must disable reasoning or the budget is consumed before any content is emitted.

> 🎯 **Shared principle** → verification output is never a dead end. Golden answers retrain, gap tallies re-trigger collection, gate results pick the next model — the bottom row feeds the second.

---

### Service Fleet Topology — 5 Layers

> 🎯 **What the four lenses run on** — the active fleet behind `*.unmong.com`, all containerized on a single operations host.

<table align="center">
<tr><th colspan="4" align="left">Layer 1 — User-Facing AI Verticals</th></tr>
<tr>
<td align="center" colspan="2">🧬 <b>AllergyInsight</b><br/><sub>allergyinsight.unmong.com<br/>B2C anonymous medical-info portal<br/>tool-calling agent · RAG chatbot · daily briefing · PWA · kiosk</sub></td>
<td align="center">🎯 <b>SkillRadar</b><br/><sub>skillradar.unmong.com<br/>AI-learning curation + blended learning<br/>daily digest · daily lesson · AI tutor</sub></td>
<td align="center">🗂️ <b>DocPipeline</b><br/><sub>docpipeline.unmong.com<br/>document RAG + analysis requests<br/>local LLM · OCR · HWP · pgvector</sub></td>
</tr>

<tr><th colspan="4" align="left">Layer 2 — Shared Platform Services</th></tr>
<tr>
<td align="center" colspan="2">📰 <b><a href="https://github.com/bluevlad/NewsLetterPlatform">NewsletterPlatform</a></b><br/><sub>newsletter.unmong.com<br/>multi-tenant collection + delivery core<br/>AI/LLM briefing tenant · incident-hardened send guards</sub></td>
<td align="center" colspan="2">📊 <b><a href="https://github.com/bluevlad/QA-Dashboard">QA Dashboard</a></b><br/><sub>qaagent.unmong.com<br/>fix-result aggregator<br/>prevention-model dataset</sub></td>
</tr>

<tr><th colspan="4" align="left">Layer 3 — Operations & Gateway</th></tr>
<tr>
<td align="center">📡 <b><a href="https://github.com/bluevlad/InfraWatcher">InfraWatcher</a></b><br/><sub>infrawatcher.unmong.com<br/>real-time Docker telemetry<br/>+ container actions</sub></td>
<td align="center">🪵 <b><a href="https://github.com/bluevlad/LogAnalyzer">LogAnalyzer</a></b><br/><sub>loganalyzer.unmong.com<br/>error-pattern source<br/>for the ops loop</sub></td>
<td align="center">📈 <b><a href="https://github.com/bluevlad/LLMOps">LLMOps</a></b><br/><sub>llmops.unmong.com<br/>local-LLM usage SSoT<br/>fire-and-forget ingest · eval gates</sub></td>
<td align="center">🔐 <b>Nginx Gateway</b><br/><sub>www.unmong.com<br/>Let's Encrypt wildcard SSL<br/>multi-subdomain + sub-path routing<br/>+ Docker / launchd schedules</sub></td>
</tr>

<tr><th colspan="4" align="left">Layer 4 — Autonomous Agents</th></tr>
<tr>
<td align="center" colspan="2">🔍 <b>QA-Agent</b> <i>(Inspector)</i><br/><sub>Playwright E2E/API · multi-stage nightly<br/>origin-tagged · Git-verified Issues</sub></td>
<td align="center" colspan="2">🤖 <b><a href="https://github.com/bluevlad/Auto-Tobe-Agent">Auto-Tobe-Agent</a></b> <i>(Builder)</i><br/><sub>dual-engine fix + to-be<br/>auto-PR + rolling deploy</sub></td>
</tr>

<tr><th colspan="4" align="left">Layer 5 — AI Foundation</th></tr>
<tr>
<td align="center">🧠 <b>Claude API</b><br/><sub>complex multi-layer fixes<br/>long-context work</sub></td>
<td align="center">💻 <b>Ollama + MLX (Local)</b><br/><sub>Gemma 4 resident<br/>qwen2.5-coder · zero-cost</sub></td>
<td align="center">🔍 <b>Gemini</b><br/><sub>2.5 Flash<br/>free-tier RAG · function calling</sub></td>
<td align="center">🗂️ <b>ChromaDB / pgvector</b><br/><sub>paper corpus index<br/>+ vertical & document corpora</sub></td>
</tr>
</table>

<sub>⏸️ **On hold** — [HopenVision](https://github.com/bluevlad/hopenvision) · [StandUp](https://github.com/bluevlad/StandUp) (engines inherited by SkillRadar) · [CompanyAnalyzer](https://github.com/bluevlad/CompanyAnalyzer) · Academy · [OpsConsole](https://github.com/bluevlad/OpsConsole) · ImageInsight · ImagesToAiPipeLine &nbsp;|&nbsp; 🗄️ **Archived** — EduFit · medium-digest-agent &nbsp;|&nbsp; 🔒 private — AllergyInsight · SkillRadar · DocPipeline · QA-Agent</sub>

> 📐 **Live interactive view** → [unmong.com/architecture.html](https://www.unmong.com/architecture.html) — full layered flow with hyperlinks to each service. The table above is the README snapshot; **unmong.com is canonical**.

#### Document RAG — Free vs Local-First Production

The same RAG pipeline (ingestion → chunking → embedding → vector DB → hybrid search → LLM synthesis) runs on two stacks, selectable per use case.

| | **Free Tier — Gemini** | **Local-First Production — DocPipeline** |
|---|---|---|
| **Repo** | [Google-Gemini-Ai-PipeLine](https://github.com/bluevlad/Google-Gemini-Ai-PipeLine) | DocumetsToAiPipeLine *(private)* |
| **Embedding** | Gemini `text-embedding-004` | local `bge-m3`-family on Apple MPS (OpenAI pluggable) |
| **LLM** | Gemini 2.x Flash | Gemma 4 on MLX (cloud switch = config flag) |
| **Vector DB** | ChromaDB | ChromaDB (dev) → pgvector (prod, dedicated container) |
| **Input** | text documents | PDF · scanned images (PaddleOCR + Tesseract) · HWP / HWPX |
| **When to Pick** | Fast validation · offline · small | Korean office documents · private corpora · zero per-token cost |

---

### AllergyInsight Pipeline Control Model

> 🎯 The medical vertical's pipeline as its **operator sees it** — four lanes stacked top-down, the bottom lane looping back into the top. The same map runs twice: as an API-free simulated demo on the public site ([`/insight?view=ops`](https://allergyinsight.unmong.com/insight?view=ops)), and as the admin console on real scheduler data, where the operator polls job health, replays last night on a virtual clock, opens any node's run history and triggers a job by hand.

<table align="center">
<tr><th colspan="6" align="center">🛰️ Control Board</th></tr>
<tr>
<td align="center" colspan="2"><b>Mode</b><br/><sub>Live monitoring<br/>Last-night replay (virtual clock)</sub></td>
<td align="center" colspan="2"><b>Job badges</b><br/><sub>ok · running · waiting · failed · live<br/>each batch node stamped with its last run</sub></td>
<td align="center" colspan="2"><b>KPI tiles · operator actions</b><br/><sub>new papers today · indexed chunks · review queue · coverage gaps<br/>node history · manual trigger · scheduler log</sub></td>
</tr>
<tr><th colspan="6" align="center"><sub>legend — 🌐 collect &nbsp;·&nbsp; ⚙️ refine / rule &nbsp;·&nbsp; ✨ LLM call &nbsp;·&nbsp; 🧭 vector / RAG &nbsp;·&nbsp; 👤 human / output</sub></th></tr>

<tr><th colspan="6" align="left">Lane ① — Collect <sub>(late-night batch)</sub></th></tr>
<tr>
<td align="center">🌐 <b>Academic sources</b><br/><sub>PubMed · Semantic Scholar · Europe PMC<br/>OpenAlex · preprints · CORE</sub></td>
<td align="center">⚙️ <b>Parallel search &amp; merge</b><br/><sub>allergen-rotation queries<br/>fan-in from every source</sub></td>
<td align="center">⚙️ <b>Dedup</b><br/><sub>DOI ➜ PMID ➜ S2 ➜ title<br/>staged identity matching</sub></td>
<td align="center">⚙️ <b>Allergen tagging</b><br/><sub>paper ↔ allergen links<br/>whitelist-driven</sub></td>
<td align="center" colspan="2">🗄️ <b>PostgreSQL</b><br/><sub>canonical paper store<br/>live · nightly delta</sub></td>
</tr>
<tr><th colspan="6" align="center">⬇ &nbsp; stored papers are enriched before they are searchable &nbsp; ⬇</th></tr>

<tr><th colspan="6" align="left">Lane ② — Enrich <sub>(pre-dawn batch)</sub></th></tr>
<tr>
<td align="center">✨ <b>Clinical implication</b><br/><sub>Gemini · short Korean summary<br/>daily-quota-aware backfill</sub></td>
<td align="center">✨ <b>Korean translation</b><br/><sub>local LLM · title / abstract<br/>backlog-driven</sub></td>
<td align="center">⚙️ <b>Chunking</b><br/><sub>fixed window + overlap<br/>only un-indexed papers</sub></td>
<td align="center">🧭 <b>ChromaDB</b><br/><sub>paper index · cosine<br/>live</sub></td>
<td align="center" colspan="2">🌐 <b>Full-text enrichment</b><br/><sub>CORE · Unpaywall PDFs<br/>⇐ merged into the index</sub></td>
</tr>
<tr><th colspan="6" align="center">⬇ &nbsp; the index serves questions around the clock &nbsp; ⬇</th></tr>

<tr><th colspan="6" align="left">Lane ③ — Serve <sub>(always on)</sub></th></tr>
<tr>
<td align="center">💬 <b>User question</b><br/><sub>consult API<br/>emergency-signal check first</sub></td>
<td align="center">🧭 <b>RAG search</b><br/><sub>similarity floor<br/>reads the ChromaDB index</sub></td>
<td align="center" colspan="2">✨ <b>Guarded generation</b><br/><sub>tool-calling agent · response validator<br/>bounded regeneration</sub></td>
<td align="center" colspan="2">👤 <b>Answer + sources</b><br/><sub>citations · confidence<br/>medical disclaimer</sub></td>
</tr>
<tr><th colspan="6" align="center">⬇ &nbsp; real questions from outside the service decide what to collect next &nbsp; ⬇</th></tr>

<tr><th colspan="6" align="left">Lane ④ — Q&amp;A Flywheel <sub>(morning batch)</sub></th></tr>
<tr>
<td align="center">🌐 <b>Community Q&amp;A collect</b><br/><sub>search-API scoped<br/>question text + timestamp only</sub></td>
<td align="center">⚙️ <b>Rule classification</b><br/><sub>allergen · question type<br/>no LLM</sub></td>
<td align="center">🧭 <b>Coverage probe</b> <i>(gate)</i><br/><sub>evidence-sufficiency check<br/>against the paper index</sub></td>
<td align="center">✨ <b>AI draft</b><br/><sub>RAG citations + disclaimer<br/>queued for review</sub></td>
<td align="center">👤 <b>Reviewer desk</b><br/><sub>approve · hold · retract<br/>audited</sub></td>
<td align="center">👤 <b>Publish · Golden set</b><br/><sub>published answers<br/>SFT / DPO samples ➜ fine-tuning</sub></td>
</tr>
<tr>
<td align="center" colspan="2"><sub>└ below the gate</sub></td>
<td align="center">⏸ <b>Abstain</b><br/><sub>insufficient evidence<br/>LLM is not called</sub></td>
<td align="center">⚙️ <b>Gap tally</b><br/><sub>abstain distribution<br/>per allergen</sub></td>
<td align="center" colspan="2">⟲ <b>Targeted reinforcement</b><br/><sub>gap-allergen PubMed queries<br/>scheduled for the next Lane ① run</sub></td>
</tr>
<tr><td colspan="6" align="center">↺ &nbsp;<b>back to Lane ①</b> — every unanswerable question becomes a collection query; the flywheel turns without anyone typing a search</td></tr>
</table>

> 🎯 **Operator sees** → which job ran, when, and what it produced; where last night stalled; how many drafts wait for review; which allergens the corpus cannot yet answer. **Decides** → re-run a node, approve a draft, promote a gap query. The public demo simulates all of this without touching the API; the admin console attaches the same engine to real data.
