# SIR-Agent Tenant Deployment Guide — Gemini Edition

This guide walks you through deploying the Security Impact Report toolkit on Google Gemini. Three deployment paths are supported.

1. **Path 1 — Gem (Gemini Advanced or Gemini for Workspace)** (primary, user-facing)
   - Closest analogue to a ChatGPT Custom GPT or M365 Copilot declarative agent.
   - User-friendly chat surface. No programmatic tool execution — markdown output only.
2. **Path 2 — Vertex AI Agent Builder** (enterprise programmatic)
   - Full Google Cloud tenancy, IAM, audit logs, CMEK, BAA-eligible.
   - Code Execution and Google Search grounding available.
3. **Path 3 — Gemini API direct** (developers)
   - Programmatic access via the Google AI Studio (`google.genai`) SDK.
   - Full tool support plus **explicit context caching** for substantial cost savings.

The same spec and modules back all three paths.

---

## Prerequisites

- A Google account with one of the following:
  - **Gemini Advanced** ($20/user/month consumer) — supports Gems
  - **Gemini for Google Workspace** (Business / Enterprise add-on) — Drive integration, no-training contractual commitments, admin controls
  - **Google Cloud project with Vertex AI enabled** — for Path 2; requires billing
  - **Google AI Studio API key** — for Path 3
- For Path 2: Google Cloud Console access with appropriate IAM roles (Vertex AI Admin or Project Editor at minimum to set up the agent).
- For Path 3: the Gemini SDK (`pip install google-genai`).
- A copy of this folder (`OSAR v1 - Gemini/`) downloaded locally or pulled from your fork.

## Choosing the right path

| Path | Use when... | Watch out for |
|---|---|---|
| **Path 1 — Gem** | End users are CISOs / GRC analysts who interact with Gemini through the browser. Primary path for non-developer adopters. Best in Workspace where Drive integration adds substantial value. | No programmatic Code Execution / URL Context — the report is markdown only; user runs gzip / contrast / XLSX export themselves. |
| **Path 2 — Vertex AI Agent Builder** | Enterprise programmatic deployment with GCP-native IAM, audit logs, CMEK, VPC Service Controls, BAA-eligible. Right surface for state agencies and regulated industries that already operate on GCP. | Heavier setup: Google Cloud project, IAM, billing. Power-user audience. |
| **Path 3 — Gemini API direct** | Programmatic deployment, batch processing, integration into a broader security platform (e.g., a Sentinel or Chronicle hunt → SIR-Agent pipeline). | Requires development effort. AI Studio API key required. Context-caching configuration is yours to manage. |

For most state CISOs, **Path 1 + Path 2 in parallel** is the right answer: technical analysts get programmatic capability via Vertex AI; non-technical analysts get the Gem on Gemini for Workspace.

---

# Path 1 — Gem (Gemini Advanced or Gemini for Workspace)

## Step 1 — Open the Gem manager

- **Gemini Advanced (consumer):** `https://gemini.google.com/gems`
- **Gemini for Workspace:** click the Gemini icon in any Workspace app (Drive, Gmail, Docs); from the side panel, choose "Manage Gems."

## Step 2 — Create the Gem

1. Click **+ New Gem**.
2. **Name:** `SIR-Agent — Security Impact Report` (or your org's preferred label).
3. **Description:** `Generates decision-grade Security and Impact Reports for applications, vendor SaaS, and source-code releases.`

## Step 3 — Paste the system instructions

1. Open `Gem_Instructions.md` from this folder.
2. Copy the system instructions text (everything below the `## Gem Instructions` heading).
3. Paste into the Gem's **Custom Instructions** field.

## Step 4 — Upload knowledge files

In the Gem's **Knowledge** section, upload these 11 files:

1. `Security_Impact_Report_AI_Instructions.md`
2. `modules/Module_NIST_800-53_Controls.md`
3. `modules/Module_Cost_Analysis.md`
4. `modules/Module_Infrastructure_Impact.md`
5. `modules/Module_POAM.md`
6. `modules/Module_Source_Code_Analysis.md`
7. `modules/Module_Vendor_Compliance.md`
8. `modules/Module_WCAG_Accessibility.md`
9. `assets/Cover_Logo_Base64.txt` *(swap with your tenant logo if desired)*
10. `config.example.yaml`
11. `examples/Example_Report_AcmeStateCyber.md`

> **Knowledge limit:** Gems support up to a limited number of knowledge files (varies by tier — verify in the Gem builder). 11 files should fit comfortably; if your tier limits are tighter, concatenate the modules into a single `Modules.md` file.

## Step 5 — Set conversation starters

The Gem builder has a conversation starters / suggested prompts field. Add these four:

1. `Run a Security Impact Report on a vendor SaaS solution`
2. `Run a Security Impact Report on an internally-developed application`
3. `Run a Security Impact Report on a source-code release I'll upload`
4. `Help me build a Session Config block for my organization`

## Step 6 — Enable Google Search grounding

In the Gem builder, enable **Google Search** as a permitted tool. This lets the Gem cite current FedRAMP / SOC 2 / NIST / WCAG sources during analysis. Citations are returned automatically.

## Step 7 — Validate against the example asset

Smoke test:

1. Open a new conversation in the Gem.
2. When the Gem asks "First-time setup or paste a saved block?" — paste a fictional Session Config or run the configurator.
3. Ask: `Run a Security Impact Report on a fictional internal training app called PhishTrainer 2.`
4. Verify the report is produced with frozen section names.

## Step 8 — Share

- **Gemini Advanced:** the Gem is yours; share by giving people a copy of the system instructions and knowledge files (or a link, if your tier supports Gem sharing).
- **Gemini for Workspace:** publish the Gem to your workspace or a specific group. Workspace admins control who can see it. Gemini for Workspace Gems can also be promoted to all users in the workspace through the admin console.

---

# Path 2 — Vertex AI Agent Builder

For programmatic deployment with full GCP enterprise controls.

## Step 1 — Set up the Google Cloud project

1. In the Google Cloud Console, create or select a project dedicated to SIR-Agent.
2. Enable the Vertex AI API: `gcloud services enable aiplatform.googleapis.com`.
3. (Recommended for regulated workloads) configure **Customer-Managed Encryption Keys (CMEK)**: `https://cloud.google.com/vertex-ai/docs/general/cmek`.
4. (Recommended for regulated workloads) enable **VPC Service Controls** to restrict data egress: `https://cloud.google.com/vpc-service-controls`.
5. Configure IAM: assign `roles/aiplatform.user` (or a tighter custom role) to the analysts who will use the agent.
6. Execute a Google Cloud BAA if your workload may touch PHI: `https://cloud.google.com/security/compliance/hipaa`.

## Step 2 — Create the agent in Vertex AI Agent Builder

1. Go to **Vertex AI > Agent Builder** in the Cloud Console.
2. Create a new **Agent**.
3. **Display name:** `SIR-Agent`.
4. **Goal:** `Generate decision-grade Security and Impact Reports for applications, vendor SaaS, and source-code releases.`
5. **System instructions:** copy the body of `Gem_Instructions.md` (everything below `## Gem Instructions`) and paste into the System Instructions field. Adjust any references to "Gem" to read "agent" if you want strict consistency, but it is not required for behavior.

## Step 3 — Configure tools

In the agent configuration, enable:

- **Google Search Grounding** — for compliance verification.
- **Code Execution** — for file size measurement, contrast checks, POA&M XLSX export, PDF rendering.
- **Function Calling** — define custom tools for any internal systems you want the agent to reach (e.g., a Vertex AI Search datastore query tool, a Qualys API tool, a CrowdStrike Falcon API tool).
- **URL Context** — for fetching specific URLs the user references (vendor trust portals, FedRAMP marketplace entries).

## Step 4 — Add knowledge sources

Upload the spec and modules to a Vertex AI Search datastore (recommended for grounding) or attach them as system instruction context (for smaller deployments):

**Option A: Vertex AI Search datastore (recommended for >50 reports/month):**

1. Create a datastore: `gcloud builds submit ...` or use the Cloud Console.
2. Upload the 11 knowledge files (same list as the Gem path).
3. Connect the datastore to the agent.

**Option B: System instruction context (simpler):**

1. Concatenate the 11 files into the agent's system instructions (Vertex AI agent system instructions can be very long — check current limits).

## Step 5 — Configure observability and audit

1. Enable **Cloud Audit Logs** for Vertex AI: every agent invocation is logged with caller identity, timestamp, and prompt summary.
2. Configure **Cloud Logging** sinks to your SIEM (Chronicle, Splunk, Sentinel via Pub/Sub).
3. Set up **Cloud Monitoring alerts** for unusual usage patterns (volume spikes, off-hours access, etc.).

## Step 6 — Validate

Same smoke test as Path 1, invoked via the agent's chat interface in the Cloud Console.

---

# Path 3 — Gemini API direct (developers)

Programmatic access via Google AI Studio. This is where explicit context caching produces the biggest cost wins.

## Setup

```bash
pip install google-genai
export GOOGLE_API_KEY=AIza...
```

## Reference loading recipe (Python)

```python
"""
Load the SIR-Agent spec into a Gemini API session with explicit context caching.
Run the cache-creation step once per cache window; subsequent reports in the
window reference the cache by name and pay reduced input-token rates.
"""
from google import genai
from pathlib import Path
import datetime as dt

SKILL_ROOT = Path("./OSAR v1 - Gemini")
client = genai.Client()

# Build the cacheable prefix from spec + modules
def load_spec_prefix():
    files = [
        SKILL_ROOT / "Gem_Instructions.md",
        SKILL_ROOT / "Security_Impact_Report_AI_Instructions.md",
        *(SKILL_ROOT / "modules").glob("Module_*.md"),
    ]
    parts = []
    for f in files:
        parts.append(f"--- File: {f.name} ---\n\n{f.read_text()}\n\n")
    return "\n".join(parts)

# Optional: load Session Config
config_path = SKILL_ROOT / "config.yaml"
session_config = config_path.read_text() if config_path.exists() else ""

# Step 1: Create the cache (one-time per cache window)
cache = client.caches.create(
    model="models/gemini-2.5-pro",
    config={
        "system_instruction": load_spec_prefix() + "\n\n" + session_config,
        "ttl": "3600s",  # 1 hour TTL; extend as needed
        "display_name": "sir-agent-spec-cache",
    }
)
print(f"Cache created: {cache.name}")

# Step 2: Use the cache in subsequent generate_content calls
response = client.models.generate_content(
    model="models/gemini-2.5-pro",
    contents="Run a Security Impact Report on a vendor SaaS solution. Here is the SOC 2 report: ...",
    config={
        "cached_content": cache.name,
        "tools": [
            {"google_search": {}},
            {"code_execution": {}},
        ],
    }
)

print(response.text)
print(f"Cached input tokens: {response.usage_metadata.cached_content_token_count}")
print(f"Standard input:      {response.usage_metadata.prompt_token_count - response.usage_metadata.cached_content_token_count}")
print(f"Output:              {response.usage_metadata.candidates_token_count}")
```

## Tool use

The recipe enables Google Search grounding and Code Execution. Add Function Calling tools for custom integrations (Qualys, CrowdStrike, Sentinel/Chronicle/Defender, ServiceNow). Define them as JSON schemas and pass via the `tools` config.

## Cost watching

Track:
- `cached_content_token_count` — paid at ~25% of standard input rates
- `prompt_token_count - cached_content_token_count` — non-cached input
- `candidates_token_count` — output

After the first cache write, cached tokens dominate the input side, and your per-report cost approaches `(intake input × $1.25/MTok) + (cached prefix × $0.31/MTok) + (output × $10.00/MTok)` on Gemini 2.5 Pro at current rates (verify at `https://ai.google.dev/gemini-api/docs/pricing`).

See `modules/Module_Cost_Analysis.md` Section 5.2 for the full pricing methodology and the cost tables that go in Section 9.2 of every report.

## Production deployment

For production deployments wrapping this Skill in a service:

- Use a **Workspace, Vertex AI, or paid Gemini API account**, not a free-tier consumer key
- Configure **CMEK** on Vertex AI if your data sensitivity warrants it
- Execute a BAA if any session may touch PHI
- Log every Step 0 attestation event to your SIEM (the agent writes Session Log entries; pipe them to Cloud Logging or your SIEM)
- Wrap the API call in your own auth layer (Entra ID, Okta, GCP IAM) — the Google API key is the only credential at the SDK layer
- Refresh the cache before TTL expiration (cache resources are deleted after TTL); track `cache.expire_time` and rebuild on schedule

---

## Updating the toolkit across all paths

When you change the spec or any module:

1. Edit the file locally.
2. **Path 1 (Gem):** in the Gem builder, delete the old version and upload the new one. Existing conversations may keep the cached version; new conversations retrieve the updated file.
3. **Path 2 (Vertex AI):** update the agent's system instructions or refresh the Vertex AI Search datastore.
4. **Path 3 (Gemini API):** the next cache-creation invalidates the prior cache (different content → different cache); pay the cache-creation cost once and reads resume.
5. Bump the version in `Security_Impact_Report_AI_Instructions.md` and add a CHANGELOG entry.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Gem can't find the knowledge files | Knowledge upload failed or filename mismatch | Re-upload with exact filenames matching the spec's references |
| Step 0 gate skipped | Small upload's content classifier returned a false negative | Re-share the file and explicitly ask the agent to run the Step 0 gate |
| Cover page renders without the logo | Inline base64 doesn't render in chat surfaces | Ask the Gem to export the report to a Google Doc (Workspace) or use Code Execution PDF render (Vertex / API) |
| Agent produces a control outside the 27 in the NIST module | Spec violation — Rule 6 ignored | Tell the agent to re-read `Module_NIST_800-53_Controls.md` and revise |
| Cache miss on every Vertex / API request | Cache content is varying between requests | Confirm the cached system content is byte-identical between calls; check cache TTL hasn't expired |
| Google Search grounding returns no result | Tool not enabled in agent config, or rate-limited | Re-check the agent / Gem config; or supply the source manually |
| POA&M Sheets export fails (Workspace) | Sheets API permission not granted to the Gem | In the Gem builder, confirm Workspace integration is enabled and the user has authorized Drive/Sheets access |

---

## Where to go from here

- Add custom modules for your org (privacy impact, threat modeling). Drop them into `modules/` and add cross-references in `Security_Impact_Report_AI_Instructions.md` Module Loading Directives.
- Add Function Calling tools for live security telemetry (Qualys, CrowdStrike, Sentinel/Chronicle/Defender, ServiceNow). On Vertex AI / Gemini API, this is straightforward.
- Pre-bake a localized version of the toolkit using `configure.sh` (still works for power users who want to ship a pre-substituted variant).
- Contribute back: see `CONTRIBUTING.md`. Vendor stack examples beyond the Microsoft + CrowdStrike + Qualys pattern, jurisdictional law mappings, additional fully-rendered example reports, and Vertex AI Function Calling recipes are especially welcome.

---

*SIR-Agent Tenant Deployment Guide — Gemini Edition | v1.0 | 2026-05-02*
