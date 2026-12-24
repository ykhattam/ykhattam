# Yassine Elkhattam

Targeting Summer 2027 internships in machine learning engineering and quantitative analytics.
Licence → incoming Master 1 (M1), Management des Organisations (Université de Poitiers, delivered at DGCI, Cairo) and B.Com., Ain Shams University, Faculty of Commerce. Expected graduation 2028.

I work on measurement problems — does this actually work, by how much, and what
happens if it doesn't. I keep the receipts, including when the answer is "no".

This page is an index. Each project has its own repository, with its own
documentation, its own access rules, and its own release state.

---

## Projects

<!-- STATUS:BEGIN -->
| Project | What it is | State | Last commit | Access |
|---|---|---|---|---|
| **Janus Engine** | Prediction-market measurement study: whether an LLM has a tradeable edge over market prices after fees | **Complete** — measured, then stopped before going live | 24 Dec 2026 | private |
| **NFL Big Data Bowl 2027** | Analytics pipeline for 10 Hz player-tracking data (Kaggle, University Track) | In progress — competition deadline 6 Jan 2027 | 26 Nov 2026 | private |
| **Gemma 4 Kaggle Agent** | Declarative multi-agent ADK harness for W4A16-quantized Gemma 4 on 4×L4 (Kaggle) | Closed 2 Dec 2026 — final score 0.15 (rank 2,880) | 02 Dec 2026 | private |
| **Zeron Core** | B2B portfolio optimisation and scenario stress-testing middleware for Egyptian and frontier markets | v6.6.1 — in development | 23 Dec 2026 | private |
| **PLE Agent Harness** | Agent harness for a long-horizon engineering benchmark (Google) | Submitted — competition closes 6 Jan 2027 | 27 Nov 2026 | private |
| **Qat Lab** | On-premises invoice extraction for Egyptian e-invoicing | **Alpha pilot open** | 22 Nov 2026 | private |
| **Bermuth Vector** | Guardrail observability and attestation for autonomous AI agents | Phase 1 in progress | 07 Dec 2026 | private |
| **Eigenlog** | Local-first epistemic logging tool (Python, SQL, Bash) | v1 complete | 22 Nov 2026 | public |
| **Oubliette CLI** | Audit-grade local AI coding assistant with hard secret boundaries | v1 complete | 24 Dec 2026 | public |
<!-- STATUS:END -->

The table above is regenerated from live repository state by
`scripts/update_status.py`, so it cannot drift from what the projects actually
are. The narrative below it is written by hand.

**Janus Engine.** A prediction-market bot built to answer one question honestly:
does a model disagreeing with the market price by enough to cover fees actually
constitute an edge? It measured calibration against a base-rate baseline,
applied a pre-committed stopping rule, and **found no usable edge in the
markets it scored** — so it stopped rather than trading. Paper-trading mode
throughout; it never went live. The interesting part is not the bot, it is the
discipline of writing the stopping rule down first.

**NFL Big Data Bowl 2027.** A test-driven, local-first pipeline over 10 Hz
player-tracking data, built to surface linkages that box-score statistics miss.
It ships with an explicit limitations document listing what the measurement
cannot support — ordinal-but-not-cardinal rankings, the sampling ceiling, and
the fact that shoulder-pad tracking is a centre-of-mass proxy.

**Gemma 4 Kaggle Agent.** A declarative Google ADK harness for the `swegemma`
bug-fixing competition: W4A16-quantized Gemma 4 on 4×L4 with vLLM tensor
parallelism, a read-only explorer/coder context firewall, and BM25 plus
embedding-based code localisation. Closed 2 Dec 2026: final leaderboard **0.15
(rank 2,880)** on the 31B main slot, 0.05 on the E4B small-model slot.

**Zeron Core.** A FastAPI service for non-discretionary portfolio optimisation
under macro stress scenarios, with a tamper-evident hash-chained audit log for
compliance and tenant isolation derived from the authenticated key rather than
the request body. Its README is explicit about the features it does *not*
implement.

**PLE Agent Harness.** A harness for Google's Physical-Engineering's Last
Exam, a benchmark of long-horizon structural, civil, electrical and mechanical
engineering tasks with a 6-hour agent time limit and no internet access beyond
model calls. In progress for the Kaggle competition; **no result claimed.**

**Qat Lab.** On-premises invoice extraction for Egyptian e-invoicing (Law 151). Documents are
parsed in volatile memory inside the client's own network perimeter, verified by deterministic
decimal arithmetic, and exported as fixed-point ledgers. Alpha pilot open.

### Also on GitHub — not part of the finance lane

- **Bermuth Vector** — An AI assurance platform in Rust: observe, attest, and underwrite the
  guardrails that autonomous agents run inside. The thesis is that liability should attach to the
  client's *deterministic guardrail architecture* — attested with a Merkle chain, so "the
  guardrails were live and unaltered" is independently verifiable — rather than to the
  non-stationary output of an LLM. The client keeps the halt switch.
- **Eigenlog** *(public)* — a local-first epistemic logging tool in Python, SQL
  and Bash, with Pydantic-validated storage, owner-only permissions, and a
  local LLM critic.
- **Oubliette CLI** *(public, Apache 2.0)* — an audit-grade local AI coding
  assistant with a hard secret-blocklist, regex redaction, and metadata-only
  logging.

---

## How I work

- **Measure before deploying.** Ship the instrument before the conclusion.
- **Negative results are deliverables.** A retracted measurement is documented,
  not quietly replaced.
- **Cut claims the code doesn't support.** Zeron removed four advertised
  features from its README rather than leave them in as aspirations.
- **Security is architecture, not a setting.** Keyring-supplied secrets,
  owner-only files, hash-chained logs, tenant-scoped queries.
- **Cost and quota are design constraints.** Janus's cycle length is derived
  from a token budget, and that budget decided the measurement plan, the
  stopping rule, and the conclusion.

---

## Skills

**Tools** — Python (Pandas, NumPy, SciPy, FastAPI, Pydantic, pytest) · SQL (SQLite + FTS5, PostgreSQL) ·
Rust · Git · Linux · Docker · systemd · GitHub Actions
**Analysis** — probability & statistics · financial modelling · market microstructure · calibration
and Brier-score analysis · cluster-robust inference · scenario stress-testing · time-series smoothing
**AI/ML** — llama.cpp (GGUF) · vLLM · Ollama · Groq · Gemini · LightGBM · statsmodels · scikit-learn ·
Polars · Google ADK multi-agent pipelines
**Languages** — English, French, Arabic (native) · German, Spanish (intermediate)

---

## Currently exploring

Gated ideas, not claims: Fi-Nexus (a local EGP/GDR rate-gap terminal with dated,
schema-validated configuration that refuses stale inputs), Qat Lab's 100-invoice
validation gate (cohort-split field-level F1 > 0.95, not yet run), and Bermuth's
path from attestation into parametric underwriting. Each has explicit legal, data
or measurement preconditions before it becomes active work.

---

## Find me

[LinkedIn](https://linkedin.com/in/yassine-elkhattam) · GitHub [@ykhattam](https://github.com/ykhattam)
