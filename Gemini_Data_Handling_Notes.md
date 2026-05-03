# Gemini Data Handling Notes

This document is a tier-by-tier reference for how the Security Impact Report (SIR) toolkit behaves with respect to Google's data-handling commitments, and where the Step 0 attestation gate should be paired with platform-level controls. Read this before publishing the agent to anyone outside your immediate trusted group.

> **Important:** Google's data-handling policies and product capabilities change. The summaries below were accurate as of 2026-05-02. Verify against the Google Cloud Trust Center (`https://cloud.google.com/security/compliance`), the Gemini for Google Workspace data protection page (`https://workspace.google.com/security/`), and the Gemini API terms (`https://ai.google.dev/gemini-api/terms`) before making governance decisions. If the agent has Google Search grounding enabled, you can ask it to fetch the current policy text directly.

---

## Tier comparison

| Concern | Gemini (free) | Gemini Advanced | Gemini for Workspace | Vertex AI | Gemini API (paid) |
|---|---|---|---|---|---|
| Custom Gems | No | **Yes** | **Yes** | N/A — Vertex agents instead | N/A — programmatic |
| Inputs used to train Google's models | Possibly (consumer terms) | **No by default**; can opt in via Gemini Apps Activity | **No** (contractual under Workspace data protection) | **No** (contractual) | **No** (contractual, paid tier) |
| Data residency commitments | No | No | **Yes** (Workspace data residency add-on for some regions) | **Yes** (per-region GCP) | Limited |
| SSO via tenant identity | N/A | N/A | **Yes** (Workspace) | **Yes** (Cloud Identity / external IdP via Workforce Identity Federation) | N/A (API key auth) |
| Audit logs | No | Limited | **Yes** (Workspace admin / Audit) | **Yes** (Cloud Audit Logs) | Per-account usage logs |
| Customer-Managed Encryption Keys (CMEK) | No | No | Limited | **Yes** | No |
| VPC Service Controls | No | No | No | **Yes** | No |
| BAA-eligible (HIPAA) | No | No | **Yes** (Workspace BAA available) | **Yes** (Cloud BAA available) | **Yes** (with executed BAA) |
| Code Execution | No | No | No (Gem) | **Yes** | **Yes** |
| Google Search grounding | No | **Yes** (when enabled in Gem) | **Yes** (when enabled in Gem) | **Yes** | **Yes** |
| Workspace integration (Drive/Docs/Sheets) | No | Limited | **Yes** | No | No |
| Memory feature | N/A | N/A | N/A | N/A | N/A — Gemini is stateless per session |
| Suitable for SIR with no regulated data | Acceptable | **Recommended** | **Recommended** | **Recommended** | **Recommended** |
| Suitable for SIR with regulated data (PII, PHI, PCI, FTI, SSA, CJIS) | **No** | Cautiously, with org governance | **Yes** with governance | **Yes** with CMEK + VPC SC + BAA + governance | **Yes** with BAA + governance |

The Gemini tiering offers Google's deepest enterprise controls on **Vertex AI** — CMEK, VPC Service Controls, IAM, audit logs, customer-managed organization policies. For state agencies and regulated industries, Vertex AI is the technically strongest deployment surface. For a chat-first analyst experience without engineering overhead, **Gemini for Workspace** is the right choice if your org is already on Workspace.

Like Claude, Gemini is stateless per session — there is no persistent Memory feature equivalent to ChatGPT Memory or M365 Copilot Memory.

---

## What changes per tier

### Gemini (free)

- Limited capabilities; not suitable for any organizational SIR deployment.
- Inputs may be used per consumer terms.
- Out of scope for this toolkit's deployment guidance.

### Gemini Advanced (consumer, $20/month)

- Designed for individuals.
- Supports Gems with knowledge files.
- Inputs are not used to train Google's models by default. The user can opt into Gemini Apps Activity, which may use inputs for service improvement — verify the toggle is **off** for any analyst handling sensitive client data.
- Best for: solo CISOs, individual analysts piloting the toolkit, OSS contributors.
- Not recommended for: organizational deployments touching anything more sensitive than `Public` data.

### Gemini for Google Workspace (Business / Enterprise add-on)

- Inputs are not used to train Google's models — contractual under the Workspace agreement.
- Workspace-level admin controls, audit logs via the Admin Console, SSO.
- Supports Gems with Drive integration. The agent can read from Drive natively (subject to user authorization) and write reports to Docs or Sheets.
- Data residency add-on available for select regions (Workspace Sovereign Data Residency and similar offerings — check current product availability).
- BAA-eligible for HIPAA workloads.
- Best for: organizations standardized on Google Workspace. State agencies that already use Workspace will get the most value from this surface.

### Vertex AI (Google Cloud enterprise)

- The strongest technical isolation Google offers.
- IAM with fine-grained roles, audit logs streaming to Cloud Logging, CMEK, VPC Service Controls.
- BAA for HIPAA workloads.
- All Gemini API features available: Code Execution, Google Search grounding, Function Calling, URL Context, multimodal inputs.
- Best for: state agencies operating on GCP, regulated industries, public-sector adopters that need explicit data-handling controls.

### Gemini API direct (developers, paid tier)

- Same no-training contractual commitment as Vertex AI.
- BAA available for HIPAA workloads.
- Per-token billing with explicit context-caching support — see `Module_Cost_Analysis.md` for the cost methodology.
- Best for: developers integrating SIR-Agent into a broader security platform.

---

## Mapping the Step 0 gate to each tier

The Step 0 gate runs identically regardless of tier. Its **outputs** should be interpreted differently:

| Step 0 Outcome | On Gemini Advanced | On Gemini for Workspace / Vertex AI | On Vertex AI + CMEK + VPC SC |
|---|---|---|---|
| Confidence < 60%: proceed | OK | OK | OK |
| Confidence 60–98%: attestation challenge | Attestation logged; user accepts personal accountability; verify Gemini Apps Activity is off | Attestation logged; pair with org's AI Acceptable Use Policy | Attestation logged; CMEK + VPC SC add strong technical controls on top of the procedural gate |
| Confidence ≥ 99% on FTI/SSA/CJIS: hard stop | Hard stop is the right answer — Gemini Advanced is not appropriate for these categories | Hard stop is *still* the right answer unless your org has formally authorized the agent to receive that category | Hard stop unless deployment has been formally authorized; CMEK + VPC SC make the technical-control side easier but the governance-control side is unchanged |

The gate is a friction point — it slows down accidental misuse and creates an evidentiary record. It is not a substitute for tier-appropriate tenancy or for CMEK + VPC Service Controls + BAA where those are options.

---

## Practical guidance for adopters

### If you are running this Gem on Gemini Advanced

- Verify Gemini Apps Activity is off: open `myactivity.google.com/product/gemini` and confirm activity is paused.
- Treat any regulated-data hard stop as final. Do not rephrase or re-attest your way past it.
- Use the agent only for assessments of `Public` and `Private` data.

### If you are running this Gem on Gemini for Workspace

- Confirm with your Workspace admin that no opt-in to data sharing has been enabled at the organization level.
- Document in your AUP that regulated-data sessions require attestation.
- Pair the Gem with documented governance review: who can publish the Gem to the workspace, who can update the spec/modules, how Session Config blocks are vetted.
- If you handle PHI, execute a BAA with Google before any session that may touch PHI.

### If you are running on Vertex AI (Path 2)

- Configure CMEK and VPC Service Controls if your data sensitivity warrants it.
- Set IAM tightly: only specific groups (`Cybersecurity`, `GRC`) should have `aiplatform.user`.
- Stream Cloud Audit Logs to your SIEM (Chronicle, Splunk, or Sentinel via Pub/Sub).
- Review audit logs monthly for unusual usage patterns.
- Update your AI Acceptable Use Policy to name the agent explicitly and reference the Step 0 gate.

### If you are running via the Gemini API direct (Path 3)

- Use a paid API key, not a free-tier key.
- Execute a BAA if any session may touch PHI.
- Monitor `cached_content_token_count` to confirm the cache is working — if you see all standard-input tokens and no cached, your cache is busting on every call (usually a content mismatch).
- Wrap the API call in your own auth layer (Entra ID, Okta, GCP IAM) — the Google API key is the only credential at the SDK layer.
- Pipe the agent's Session Log entries to your SIEM.

---

## Things the gate cannot do

The Step 0 gate is documented in the spec as a *procedural* control. It cannot:

- Cryptographically verify a Session Review Markdown file's authenticity
- Confirm that the named approver actually signed the document
- Detect a fabricated authorization block that uses the right field names
- Survive a determined bad-faith user
- Substitute for tier-appropriate tenancy, CMEK, VPC SC, or BAA

These are platform-, contract-, and governance-layer concerns. The gate is one layer in a defense-in-depth posture. Your AI Acceptable Use Policy, your contractual tier, your audit cadence, and (for Vertex AI deployments) CMEK + VPC SC + BAA are the others.

---

## Where to verify

- **Google Cloud Trust Center:** `https://cloud.google.com/security/compliance`
- **Gemini for Google Workspace data protection:** `https://workspace.google.com/security/`
- **Gemini API terms:** `https://ai.google.dev/gemini-api/terms`
- **Gemini API pricing:** `https://ai.google.dev/gemini-api/docs/pricing`
- **Vertex AI pricing:** `https://cloud.google.com/vertex-ai/pricing`
- **Workspace pricing:** `https://workspace.google.com/pricing.html`
- **Google Cloud BAA:** `https://cloud.google.com/security/compliance/hipaa`

If the agent has Google Search grounding enabled, you can ask it to pull current policy text from any of these directly. Ask for citations with retrieval dates so the answer is auditable.

---

*Gemini Data Handling Notes — SIR-Agent Toolkit | v1.0 | 2026-05-02*
