# Module — Cost Analysis and Comparative Assessment (Gemini Edition)
**Module Type:** Required for all assessments
**Parent Document:** `Security_Impact_Report_AI_Instructions.md`
**Module Reference:** SIR-MOD-COST-001

---

## Step 5 — Cost Analysis Methodology

After all analysis and report sections are complete, append Section 9.2 (project resource usage) and Section 9.3 (comparative assessment model). Both are **[REQUIRED]**.

Gemini offers two cost methodologies depending on the deployment surface:

- **Gem (Gemini Advanced / Gemini for Workspace):** subscription-based, per-seat. Use the **wall-clock + analyst-hour + license-allocation** model.
- **Vertex AI / Gemini API direct (programmatic):** pay-per-token, with substantial savings via **explicit context caching**. Use the **token-cost model with cache resources**.

Both methodologies are documented below. Pick the one that matches your deployment.

### 5.1 Subscription / Wall-Clock Model (Gem deployments)

For analysts running this Gem in Gemini Advanced or Gemini for Workspace, the relevant cost is the per-seat license amortized across the analyst's monthly usage:

- **Gemini Advanced:** $20 per user per month (consumer)
- **Gemini Business (Workspace add-on):** $20 per user per month (added to a Workspace plan)
- **Gemini Enterprise (Workspace add-on):** $30 per user per month, includes additional admin controls and data residency commitments
- **Gemini for Google Cloud / Vertex AI:** variable; depends on the underlying GCP project's compute and storage usage plus per-token Gemini API rates

Capture for Section 9.2:

- **Active session duration:** From the user's first message to the final report delivery, in hours and minutes.
- **Analyst review time:** Time the analyst spent providing context, validating output, and making edits.
- **Total elapsed calendar time:** The wall-clock span from kickoff to delivery, in business days.

Allocate a fraction of the analyst's monthly seat cost to each report based on how many reports the seat produces in a typical month. Verify current pricing at `https://gemini.google.com/pricing` (consumer) or `https://workspace.google.com/pricing.html` (Workspace) or `https://cloud.google.com/vertex-ai/pricing` (Vertex AI).

### 5.2 Token-Cost Model with Explicit Context Caching (Vertex AI / Gemini API)

For programmatic deployments via the Gemini API or Vertex AI, **explicit context caching** is the headline cost optimization. Unlike Anthropic's `cache_control` flag (which is implicit per-call), Gemini's caching API creates a **named cache resource** that subsequent calls reference. This is well-suited to the SIR-Agent workload — the spec + 7 modules are stable across reports.

**Cache strategy:**

1. Build the cacheable prefix: `Security_Impact_Report_AI_Instructions.md` + the seven module files.
2. Create a `CachedContent` resource with the prefix as the system instruction. Set TTL to 1 hour (or longer with the extended-cache option if available).
3. In subsequent API calls, reference the cache by name (`cached_content="cached_contents/abc123..."`); the user intake content, tool calls, and conversation turns vary, but the cached prefix does not.
4. Cached input is billed at ~25% of standard input rates on Gemini 2.5 Pro and 2.5 Flash (verify at `https://ai.google.dev/gemini-api/docs/pricing` — rates change).

**Approximate pricing (verify before publishing — these change):**

| Token Type | Approximate Rate (per million, current Gemini 2.5 Pro tier) |
|---|---|
| Standard input | $1.25 (≤200K context) / $2.50 (>200K) |
| Cached input | $0.31 / $0.625 (~25% of standard) |
| Output | $10.00 / $15.00 |
| Cache storage | $4.50 per million tokens per hour |

The spec + seven modules total approximately 60–80K tokens of cacheable content. Storage for one hour at 80K tokens costs roughly $0.36 — negligible compared to the per-call savings on input. After the first session pays the cache-creation cost (which is one-time, not the standard-input rate), every subsequent report in the cache window pays only the cache-read rate — a roughly 75% savings on the spec-corpus portion of input tokens.

**Token estimation pathway:** if Code Execution is in the agent's tool list, you can count input tokens with the Gemini SDK:

```python
from google import genai

client = genai.Client(api_key="...")
spec_and_modules = load_files()  # all module .md files concatenated

response = client.models.count_tokens(
    model="gemini-2.5-pro",
    contents=spec_and_modules,
)
print(f"Cacheable prefix tokens: {response.total_tokens:,}")
```

This is the most accurate path for a billing-grade Section 9.2.

### 5.3 Required Tables in Section 9.2

For Gem subscription deployments:
- **Wall-Clock and Effort Summary**
- **Subscription Cost Allocation**

For Vertex AI / API deployments:
- **Token Usage by Type** (with cache_create vs cache_read vs standard input vs output)
- **Cache Efficiency** (actual cost vs hypothetical no-cache cost, percentage savings)
- **Wall-Clock and Effort Summary** (analyst time still dominates)

Include a paragraph identifying the largest cost driver (almost always analyst time on the subscription path; the cached spec corpus on the API path).

---

## Report Section 9.2 — Project Resource Usage and Cost Analysis [REQUIRED]

This section documents the cost of AI-assisted report generation for transparency and budget accountability. Use the methodology that matches your deployment surface.

**Wall-Clock and Effort Summary:**

| Metric | Value | Notes |
|---|---|---|
| Active session duration | [HH:MM] | Wall-clock from kickoff to report delivery, per analyst |
| Analyst review hours | [N hours] | Time spent providing context, validating, and editing AI output |
| Calendar elapsed | [N business days] | Includes review cycles |
| Total analyst effort | [N hours] | Sum of active + review time |
| Method | Gemini ([surface]) | Gem / Vertex AI Agent / Gemini API direct — see Session Config |

**Subscription Cost Allocation (Gem deployments):**

| Metric | Value | Notes |
|---|---|---|
| Gemini tier | [Advanced / Workspace Business / Workspace Enterprise / Vertex AI] | Per Session Config / user attestation |
| Seat cost (monthly) | $[X] | Verify at gemini.google.com/pricing or workspace.google.com/pricing.html |
| Reports per month per seat | [N] | Adopter estimate |
| Allocated cost per report | $[X.XX] | Seat cost / reports per month |
| Pricing reference date | [YYYY-MM-DD] | Date pricing was confirmed |

**Token Usage with Context Caching (Vertex AI / Gemini API only):**

| Token Type | Count | Unit Price | Cost (USD) | Notes |
|---|---|---|---|---|
| Cache create (spec + modules, first session) | [N] | Standard rate | $[X.XX] | One-time per cache resource |
| Cache read (spec + modules, subsequent sessions) | [N] | $0.31/MTok or $0.625/MTok | $[X.XX] | Per session within cache TTL |
| Cache storage | [N tokens × hours] | $4.50/MTok·hr | $[X.XX] | Storage fee while cache is alive |
| Standard input (user intake + uploads) | [N] | $1.25/MTok or $2.50/MTok | $[X.XX] | Varies per report |
| Output (generated report) | [N] | $10.00/MTok or $15.00/MTok | $[X.XX] | Typically 8–20K tokens |
| **Total** | **[N]** | — | **$[X.XX]** | All token types combined |

**Cache Efficiency (Vertex AI / Gemini API only):**

| Scenario | Total Cost (USD) | Notes |
|---|---|---|
| Actual cost with context caching | $[X.XX] | As billed |
| Hypothetical cost without caching | $[X.XX] | If all input tokens billed at standard rates |
| Savings | $[X.XX] ([XX]% reduction) | Driven by cached spec + modules |

[Include a brief paragraph identifying the largest cost driver. On Gem subscription paths it is almost always analyst time. On Vertex AI / API paths it depends on session volume — for organizations producing >2 reports per cache window, the cached spec corpus dominates and explicit caching produces ~75% savings on the spec-corpus portion of input tokens. Cite the pricing reference date.]

---

## Report Section 9.3 — Comparative Assessment Model — AI-Assisted vs Alternative Delivery [REQUIRED]

This section compares the cost, timeline, and competency profile of the AI-assisted report generation approach against two alternative delivery models: third-party contractor engagement and in-house FTE execution. This data supports executive decision-making and budget justification for the AI-assisted security review program.

**Assumptions and Methodology:**

The comparison below uses the following baseline assumptions. Adjust rates to reflect current {ORGANIZATION} procurement rates and labor agreements when populating the table.

- **AI-Assisted (current model):** The CISO or designated analyst interacts with this Gemini agent (Gem, Vertex AI agent, or programmatic API) to generate the complete Security and Impact Report. The analyst provides subject matter context, reviews AI output, and validates findings. Gemini handles research, NIST mapping, formatting, and report assembly. Total human effort is review and validation time. License or token cost is allocated per Section 9.2.
- **Third-Party Contractor:** An external cybersecurity consulting firm is engaged to perform the equivalent security assessment and produce the report. Assumes SOW scoping, vendor selection, kickoff, delivery, and review cycles. Typical rate range: $175–$350/hour depending on firm tier and clearance requirements.
- **In-House FTE:** An existing {ORGANIZATION} staff member performs the assessment. Assumes the FTE is approximately 50% capable for the scope of work but would need to engage SME contractors for 25–50% of the specialized analysis (NIST 800-53 mapping, FedRAMP assessment, regulated data framework evaluation, WCAG compliance) depending on the complexity of the asset under review.

**Cost and Effort Comparison:**

| Delivery Model | Estimated Hours | Hourly Rate | Estimated Cost | Timeline | Competency Coverage | Key Assumptions |
|---|---|---|---|---|---|---|
| **AI-Assisted** (analyst + Gemini) | [X] hrs analyst review + Gemini generation | Analyst: $[RATE]/hr / Gemini: $[X.XX] (token or seat allocation from 9.2) | **$[TOTAL]** | [X hours / X days] | Full scope — Gemini covers NIST mapping, data framework scan, WCAG, formatting; analyst validates | Analyst provides context and validates; Gemini performs bulk analysis with full tool access on Vertex AI / API surfaces |
| **Third-Party Contractor** | [X–X] hrs | $[175–350]/hr | **$[X,XXX–$X,XXX]** | [X–X weeks] | Full scope with SME depth | Includes SOW, kickoff, analysis, draft, revision, final delivery; assumes contractor has relevant certifications |
| **In-House FTE** | [X–X] hrs FTE + [X–X] hrs SME | FTE: $[RATE]/hr / SME: $[RATE]/hr | **$[X,XXX–$X,XXX]** | [X–X weeks] | FTE: ~50% capable; SME backfill: 25–50% of specialized work | FTE handles general assessment, asset intake, report structure; SMEs engaged for NIST deep-dive, FedRAMP, regulated data frameworks, WCAG |

**Competency Gap Analysis (In-House FTE Model):**

| Assessment Area | FTE Competency | SME Required? | Estimated SME Hours | Notes |
|---|---|---|---|---|
| Asset intake and architecture review | High | No | 0 | FTE familiar with {ORGANIZATION} environment |
| NIST 800-53 Rev 5 control mapping | Medium | Yes — 25–50% | [X–X] hrs | Requires deep familiarity with control applicability and evidence standards |
| Regulated data framework assessment (FTI, SSA, CJIS, HIPAA, PCI) | Low–Medium | Yes — 50% | [X–X] hrs | Requires specialized knowledge of federal data handling agreements and jurisdictional requirements |
| FedRAMP/StateRAMP vendor evaluation | Low | Yes — 50% | [X–X] hrs | Requires familiarity with authorization packages and continuous monitoring |
| WCAG 2.1/2.2 accessibility compliance | Low | Yes — 50% | [X–X] hrs | Requires accessibility testing expertise and WCAG criterion-level knowledge |
| Report formatting and delivery | High | No | 0 | FTE capable with template |
| **Total SME estimate** | — | — | **[X–X] hrs** | Engagement model: hourly contractor or T&M task order |

**Value Summary:**

[One paragraph comparing the three models on cost, speed, consistency, and scalability. Highlight that the AI-assisted Gemini model produces reports at a fraction of the cost and timeline. For Vertex AI / API deployments, explicit context caching of the spec corpus produces an additional ~75% savings on input tokens after the first session — meaning at high report volume the marginal cost approaches output-tokens-only. Note that Gemini for Workspace adds value for organizations standardized on Google Workspace because intake material (Drive shares, Doc references) flows natively without re-uploads. Acknowledge limitations: AI output requires human validation, cannot replace professional judgment for novel or ambiguous findings, and the cost comparison is most favorable for standardized assessments rather than bespoke engagements.]

---

*Module — Cost Analysis (Gemini Edition) | Parent: Security_Impact_Report_AI_Instructions.md*
