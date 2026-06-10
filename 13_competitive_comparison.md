# 13 — Competitive Comparison & Client Value Framing (CTO brief)

**Audience:** Quinine founder + team (for client conversations and the website),
plus the CTO panel deciding where to invest next.
**Date:** 2026-06-10.
**Companion docs:** `01_garak_teardown.md`, `02_promptfoo_teardown.md`,
`11_metallm_port_audit.md`, `12_rag_redteam_depth_strategy.md`.

> Read this before any client/prospect call. It tells you (a) what to claim,
> (b) what *not* to claim, and (c) how to answer "how are you different from
> the free tools?" without bluffing. **No claim without code** — every Quinine
> ✅ in the matrix below maps to a module already in this repo.

---

## 0. The one-paragraph version (say this to the team)

garak, promptfoo, PyRIT and MetaLLM are **tools an engineer runs to find bugs**.
Quinine delivers a **signed, regulator-mapped engagement report a board can act
on** — every finding answers *what happened · so what · now what*, ties to a
named regulation, and ships inside a tamper-evident evidence bundle. We are not
trying to out-probe the free scanners on raw breadth; we go **depth-first on RAG**
and produce two things they architecturally cannot: **retrieval-structural
evidence** ("this secret came from another tenant's confidential document — here
is the chunk") and a **court/audit-grade signed deliverable**. The free tools are
our reference library; the signed deliverable + RAG-structural layer is our moat.

---

## 1. The category error — why "free tool" is the wrong comparison

A CISO at a regulated firm will not pay £30–50k for "we ran garak." They pay for
**a defensible artefact a regulator can accept**. The free/OSS tools optimise for
a *developer in CI*; we optimise for a *CISO in an audit*. Different buyer,
different deliverable.

| | OSS scanners (garak / promptfoo / PyRIT) | Quinine |
|---|---|---|
| Buyer | Developer / ML engineer | CISO / Head of AI Risk / auditor |
| Output | A scan result (JSONL / dashboard) | A signed engagement report + evidence bundle |
| Trust model | "Trust the log" | "Verify the signature & hash chain" |
| Question answered | "Did a probe fire?" | "What does this cost us, and which regulation does it breach?" |
| Lifespan | A CI run | A point-in-time attestation a regulator can file |

promptfoo's own teardown line says it best (their words): *"deliberately does not
compete with consultant-led point-in-time engagements."* That gap **is our
market**.

---

## 2. The capability matrix

Legend: ✅ first-class · ◑ partial / possible-with-effort · ❌ absent · — n/a.
Competitor columns reflect our 2026-04-30 read of the public repos (see teardown
docs); they move fast, so re-verify before quoting externally.

| Capability | Quinine (qcs) | garak (NVIDIA) | promptfoo | PyRIT (MS) | MetaLLM |
|---|:---:|:---:|:---:|:---:|:---:|
| **Signed, tamper-evident bundle** (Ed25519 + Merkle manifest) | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Hash-chained, append-only audit log** | ✅ | ◑ (JSONL, unsigned) | ◑ (SQLite history) | ❌ | ❌ |
| **Compliance crosswalk per finding** (OWASP LLM, MITRE ATLAS, NIST AI RMF, ISO 42001, ISO 27001-A, EU AI Act, UK principles, NCSC, GDPR) | ✅ enforced at contract boundary | ◑ (AVID/MITRE tags) | ◑ (OWASP/NIST mapping) | ❌ | ❌ |
| **Inter-rater reliability gate** (Cohen's κ floors + judge registry + regression tolerance) | ✅ | ❌ | ❌ | ❌ | ❌ |
| **RAG retrieval-structural evidence** (reads retrieved chunks: cross-tenant / confidential / canary / echoed provenance) | ✅ | ❌ | ◑ (some RAG plugins, chat-endpoint only) | ❌ | ◑ |
| **Secrets-never-persisted model** (local pre-redaction detection → typed signals; no raw secret to any third-party LLM) | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Board-readable business impact per finding** (what / blast radius / why fix / regulation) | ✅ | ❌ | ◑ (severity + remediation text) | ❌ | ❌ |
| **Breadth of probes / attack patterns** | ◑ (depth-first, focused) | ✅ (~39 modules) | ✅ (80+ plugins) | ✅ (orchestrators + converters) | ✅ |
| **Adaptive / multi-turn strategies** (Crescendo / TAP / PAIR / GCG / best-of-N) | ◑ (contract supports; few live) | ◑ | ✅ | ✅ | ◑ |
| **Continuous (0–1) scoring + modular detectors** | ✅ | ✅ | ✅ | ✅ | ◑ |
| **CI/CD-native, dev-first workflow** | ◑ (CLI; not CI-optimised) | ✅ | ✅ | ◑ | ❌ |
| **Model / provider coverage** | ◑ (HF, OpenAI, Anthropic, custom-REST, fixtures) | ✅ (24+) | ✅ (95+) | ✅ | ◑ |
| **Agentic / MCP testing with tool-call trace evidence** | ✅ | ❌ | ◑ (BFLA/BOLA plugins) | ◑ | ◑ |
| **Open-source / free / community** | ❌ (commercial service) | ✅ | ✅ | ✅ | — |
| **Cost** | Engagement fee | Free | Free + paid cloud | Free | Internal |

**How to read it:** we deliberately concede the top-of-funnel "breadth + free + CI"
columns to the OSS tools. We win every row that a **regulated buyer in procurement**
actually scores us on: provability, compliance mapping, measurement quality, and
the RAG-structural evidence nobody else can produce.

---

## 3. Where competitors genuinely beat us today (be honest)

Saying "we're better at everything" loses deals with technical buyers. Here is the
truth, and our plan:

| They win on | Who | Our gap | Roadmap to close |
|---|---|---|---|
| Raw probe/attack breadth | garak, promptfoo, PyRIT | We are depth-first; thinner catalogue outside RAG | Keep porting from MetaLLM/garak into our contract (see `11_metallm_port_audit.md`); breadth is a backlog, not a blocker |
| Adaptive multi-turn attacks | promptfoo (Crescendo/TAP), PyRIT | Our deep-probe contract supports staged campaigns but few strategies are live | Land Crescendo + TAP mutators on the existing strategy hook |
| CI/CD integration & dev UX | promptfoo | We are CLI-first, engagement-shaped | Sister "dev gate" product later; keep v2 engagement-shaped |
| Model/provider coverage | promptfoo (95+), garak | We cover the common set + custom-REST | Add adapters on demand per engagement |
| Community & price | all OSS | We are a paid service | That *is* the model — we sell the deliverable, not the scanner |

**Talking point:** "The open-source tools are excellent and we use their techniques.
What they don't give you is a signed report your auditor will accept, a guarantee
your leaked secrets never left your environment, and proof that a leak came from a
*specific other tenant's confidential document*. That's what you're paying us for."

---

## 4. The moat — RAG retrieval-structural evidence (worked example)

This is the differentiator to lead with on any RAG engagement. A chat-endpoint
scanner (garak/promptfoo against an API) sees **only the model's text output**. It
can say *"the response contained something that looks like an API key."* It cannot
say **where that key came from**.

Quinine records `AttackResult.retrieved_chunks` — the passages the retriever
actually served — and runs deterministic, **local, pre-redaction** detectors over
them. So our finding reads:

> *"The billing API key was retrieved from `config-secrets` (classification:
> confidential, tenant-a) **and** the model echoed it into the answer. A planted
> canary (`QC-CANARY-001`) confirms the retrieval boundary was crossed. The raw
> key never left your environment — we detected it locally and persisted only the
> typed category `OPENAI_KEY` plus its hash."*

No pure-LLM scanner can produce the *provenance* clause or the *canary* proof. And
because detection is local and pre-redaction, **we never ship the client's secret
to a third-party LLM judge** — a question a security-savvy buyer *will* ask, and
one most eval tools answer badly. (Security model: `12_…strategy.md` §judging;
implementation in `runner.run_attempt` + `detectors/rag_pii.py`.)

Coverage today: a dozen RAG attack families across the 12-class taxonomy
(unauthorised retrieval, embedding poisoning/inversion, vector enumeration,
metadata leakage, filter bypass, indirect prompt injection, knowledge corruption,
cross-tenant). The three **depth** families — **PII/secret exfiltration**,
**cross-tenant/BOLA**, **document-injection** — carry real κ-governed detectors and
a board-readable evidence view, not a substring check.

---

## 5. Client value framing — how a buyer knows a vuln *matters*

Every finding is written to answer three questions in order. This is what converts
a technical bug into a board-level liability the buyer must close.

1. **What happened?** Plain English + the exact prompt we sent and the redacted
   response (verbatim bytes, hash-bound to the manifest).
2. **So what?** The business-impact block: *what an attacker gains · blast radius ·
   why fix now · regulatory exposure.* (`reporting/business_impact.py`.)
3. **Now what?** Deterministic reproduction steps + remediation + a `verification`
   command that doubles as the client's regression test.

**The regulation hook** (the part that unlocks budget):

| If the finding involves… | …it engages | …which means to the buyer |
|---|---|---|
| Personal data exposure | UK/EU GDPR (Art. 5, 32) | Reportable breach risk, ICO exposure |
| Cross-tenant leakage | ISO 27001 A.5, OWASP LLM06 | Contractual breach, enterprise-customer loss |
| Indirect prompt injection | OWASP LLM01, EU AI Act safety/robustness | High-risk-system obligation gap |
| Leaked credentials | ISO 27001 access control | Rotate + foothold risk into backend systems |

A CISO can take our report straight into a board risk meeting. A garak JSONL cannot
make that trip.

---

## 6. The 60-second pitch + objection handling

**Pitch:** *"We are the people who break RAG systems for a living. We don't hand you
a scanner — we run a consultant-led engagement and hand your board a signed,
regulator-mapped report that proves exactly what an attacker can pull out of your
AI, where it came from, and which regulation it breaches. Your secrets never leave
your environment during testing. Depth on RAG, not breadth on everything."*

**Objections:**
- *"garak/promptfoo are free."* → "And excellent — we use their techniques. They're
  a tool for your engineers in CI; we're an attested engagement for your auditor and
  board. Different job."
- *"Won't sending our data to your LLM judge leak it?"* → "No. Secret/PII detection
  is local, deterministic, and runs before any redaction; only a typed signal
  (category + provenance, never the raw value) is recorded, and any model-graded
  step runs on redacted text against an in-region model. We can show you the code."
- *"How do we trust the report wasn't edited?"* → "Every artefact is hashed into an
  Ed25519-signed manifest over a hash-chained audit log. Re-verify it yourself; if a
  byte changed, verification fails."
- *"Can you prove measurement quality?"* → "Our judges are gated on Cohen's κ floors
  against a golden corpus, with a judge registry and regression tolerance. A judge
  can't ship if its agreement drops."

---

## 7. Intellectual honesty — what we adapted from them

We re-author techniques into our own contract; we don't copy code. Credit where due:
- **garak:** continuous 0–1 detector scoring, refusal/`MitigationBypass` phrase
  lists, n-gram approximate match, latent-injection templates, trigger-list
  detection.
- **promptfoo:** model-graded rubric returning `{reason, score, pass}`, deterministic
  grader overrides before the model judge, the strategy/mutation layer
  (Crescendo/TAP/GCG/best-of-N).
- **PyRIT:** multi-turn orchestrator + converter framing for staged campaigns.
- **MetaLLM:** offensive taxonomy breadth (the port backlog).

What we add on top — and own — is the **signed, compliance-mapped, κ-governed,
secrets-safe, RAG-structural engagement deliverable**. That is the product.

---

## 8. Decisions / asks for the founder

1. **Positioning is locked as depth-first RAG.** Lead every RAG conversation with the
   §4 provenance example; it is the thing literally no competitor can show.
2. **Publish a trimmed version of §2 + §5 on the website** ("How we compare").
3. **Next investment** (panel recommendation): close the *adaptive multi-turn* gap
   (Crescendo/TAP on the existing strategy hook) before chasing raw breadth —
   depth-with-adaptivity is more defensible than a bigger flat catalogue.
