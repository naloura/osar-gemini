# Security Impact Report (SIR) — Gemini Edition

An open-source, organization-agnostic toolkit for producing decision-grade **security and impact reports** on technology assets — applications, vendor SaaS, infrastructure changes, source-code releases — deployed on Google Gemini. Three deployment paths are supported: Gem (Gemini Advanced or Gemini for Workspace), Vertex AI Agent Builder, and Gemini API direct.

This is the Google-Gemini-tailored fork of the model-agnostic SIR toolkit. The architecture is the same hub-and-spoke prompt system: a Main Instructions file orchestrates the report and seven specialized analysis modules cover cost, infrastructure impact, NIST 800-53 control inheritance, plan-of-action-and-milestones (POA&M), source-code analysis, vendor compliance, and WCAG accessibility. The output is a defensible, decision-grade report suitable for security review boards, change-advisory boards, and risk committees.

## What's different in the Gemini Edition

- **Three Gemini deployment paths** documented end-to-end in `Tenant_Deployment_Guide.md`: Gem (user-facing primary), Vertex AI Agent Builder (enterprise programmatic), Gemini API direct (developers).
- **Explicit context caching** as the headline cost optimization — Gemini's caching API creates a named cache resource that subsequent calls reference. Cached input bills at ~25% of standard rates. Documented end-to-end in `Module_Cost_Analysis.md` Section 5.2.
- **Long context** (1M-2M tokens on Gemini 2.5 Pro) means the entire spec + 7 modules + uploaded documents fit comfortably — no retrieval chunking needed.
- **Native tool affordances** on Vertex AI / Gemini API: Google Search grounding (with auto-citations), Code Execution (sandboxed Python for gzip / contrast / POA&M XLSX / PDF), Function Calling (custom tool integrations), URL Context (fetch specific URLs).
- **Workspace integration** (Gemini for Workspace only): Drive shares as native intake, exports to Google Docs / Sheets, Sensitivity Labels propagation if your tenant uses Workspace Information Protection.
- **Tier-aware data handling** including Vertex AI's enterprise controls: CMEK, VPC Service Controls, IAM, Cloud Audit Logs, BAA-eligibility for HIPAA workloads.
- **No Memory protocol.** Gemini is stateless per session — there is no persistent Memory feature equivalent to ChatGPT Memory or M365 Copilot Memory. The Step 0 attestation gate is correspondingly simpler.

The model-agnostic v1 baseline of the toolkit lives in the sibling `OSAR v1/` folder.

## Who this is for

CISOs, GRC teams, and security platform engineers operating on Google Gemini. The Gem path serves analysts who interact with Gemini through the chat web app, especially organizations on Gemini for Workspace. The Vertex AI path serves enterprise teams deploying programmatically with full GCP enterprise controls. The Gemini API path serves developers integrating SIR-Agent into a broader security platform.

## What's in the box

```
OSAR v1 - Gemini/
├── Gem_Instructions.md                        # ready-to-paste Gem custom instructions
├── Tenant_Deployment_Guide.md                 # all three deployment paths (Gem / Vertex AI / Gemini API)
├── Gemini_Data_Handling_Notes.md              # tier-by-tier data handling reference
├── Security_Impact_Report_AI_Instructions.md  # the spec — uploaded as Gem knowledge
├── modules/
│   ├── Module_Cost_Analysis.md
│   ├── Module_Infrastructure_Impact.md
│   ├── Module_NIST_800-53_Controls.md
│   ├── Module_POAM.md
│   ├── Module_Source_Code_Analysis.md
│   ├── Module_Vendor_Compliance.md
│   └── Module_WCAG_Accessibility.md
├── assets/
│   └── Cover_Logo_Base64.txt                  # neutral placeholder — replace with your own
├── examples/
│   ├── Example_Report_AcmeStateCyber.md       # fully-rendered sample using a fictional org
│   └── Example_Report_AcmeStateCyber.pdf      # styled PDF render of the same
├── config.example.yaml                        # full token list — copy to config.yaml and edit
├── configure.sh                               # power-user tool for pre-baking tokens (optional)
├── LICENSE                                    # Apache-2.0
├── SECURITY.md                                # vulnerability disclosure
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── CHANGELOG.md
```

## How it works

1. The user invokes the Gem (or Vertex agent / Gemini API endpoint) with a request to produce a Security Impact Report.
2. The agent looks for a Session Config: a Drive doc on Workspace, a pasted markdown block, or runs the in-chat configurator.
3. The user provides source material on the asset under review — a SOC 2 report, an architecture diagram, a vendor questionnaire, source code, etc. Materials can come from Drive shares (Workspace), direct uploads, or programmatic file references (API).
4. The agent runs Step 0 (sensitive-data gate), Step 1 (intake), Step 2 (analysis tasks A–G), then writes the full report in Step 3.
5. After delivery, the agent offers seven follow-ups: styled PDF render (Vertex / API), Google Doc export (Workspace), Google Sheet POA&M (Workspace), exec brief, NIST checklist, cost summary, re-run.

## Quick start

1. Read `Tenant_Deployment_Guide.md` end-to-end — it's the canonical install instructions for all three paths.
2. Pick your primary path (Gem recommended for analyst-facing deployments; Vertex AI recommended for enterprise programmatic).
3. **Path 1 (Gem):** open the Gem builder, paste `Gem_Instructions.md` Custom Instructions, upload spec + modules + assets + example as Gem Knowledge.
4. **Path 2 (Vertex AI):** create a project, enable Vertex AI, configure IAM/CMEK/VPC SC as appropriate, create the agent in Agent Builder.
5. **Path 3 (Gemini API):** see the loading recipe in `Tenant_Deployment_Guide.md` Path 3 — uses explicit context caching for ~75% input-token savings on the spec corpus.
6. Run the in-chat configurator on first invocation, OR pre-bake your Session Config via `configure.sh`.
7. Smoke-test with the example asset.

## Configuration tokens

The source files use curly-brace tokens for every value an adopter is expected to localize. The full list lives in `config.example.yaml`. Selected examples:

| Token | What it replaces |
|---|---|
| `{ORGANIZATION}` | Full agency or company name |
| `{ORG_SHORT}` | Short label used in headers, footers, IDs |
| `{DIVISION}` | Sub-org (e.g., "Cyber Security Division") |
| `{MAINTAINER_NAME}`, `{MAINTAINER_TITLE}`, `{MAINTAINER_EMAIL}` | Document maintainer metadata |
| `{IR_CONTACT_EMAIL}` | Incident-response inbox |
| `{POLICY_REF:<topic>}` | Your internal policy number for that topic |
| `{STANDARD_REF:<topic>}` | Your internal standard number |
| `{IDP}`, `{MDM}`, `{EDR}`, `{VULN_SCANNER}`, `{TENANCY}`, `{HOSTING_ENV}` | Your security-tool stack |
| `{STATE_PRIVACY_LAW}`, `{STATE_ACCESSIBILITY_LAW}`, `{STATE_PUBLIC_RECORDS_LAW}` | Applicable jurisdictional statutes |
| `{VENDOR_SECURITY_ADDENDUM}` | Your procurement security exhibit |
| `{COLOR_PRIMARY}`, `{COLOR_ACCENT}` | Your brand colors |

Three paths to apply these:

- **Recommended for Workspace deployments:** save your filled-in values as `SIR_Session_Config.md` in the user's Drive at a known path. The Gem reads it via Drive integration at session start.
- **Recommended for Vertex / API deployments:** include the Session Config in the cached system content (it gets the same caching benefit as the spec).
- **Power-user path:** edit `config.yaml` locally and run `configure.sh` to produce a pre-substituted copy of the source files.

## Important security notes for adopters

The spec includes a **Step 0 attestation gate** that asks the agent to refuse processing of regulated data unless the user uploads a signed authorization block. This is a **procedural control, not authentication**. Pair the gate with:

- Tier-appropriate Gemini tenancy (Workspace / Vertex AI for any organizational deployment)
- CMEK + VPC Service Controls on Vertex AI for the strongest technical isolation
- BAA executed with Google for HIPAA workloads
- An AI Acceptable Use Policy that names this agent by reference
- Audit logs (Workspace Admin Console / Cloud Audit Logs)

The default behavior on a *disputed* regulated-data finding is **refuse-and-escalate**, not proceed. Adjust this default only if your organization's governance explicitly permits.

See `Gemini_Data_Handling_Notes.md` for the full tier-by-tier breakdown.

## Origin and design philosophy

This toolkit was extracted from a working public-sector CISO program and generalized for the open-source community. The hub-and-spoke structure is deliberate: it lets you adopt the modules you need, swap in your own, and keep the orchestrator stable across reports. The Gemini Edition is a tailored fork of the model-agnostic baseline — every change here is in service of Gemini's deployment surfaces, native tool model, explicit context caching, and Workspace integration story.

## Contributing

See `CONTRIBUTING.md`. New analysis modules, jurisdictional law mappings, additional fully-rendered example reports, Vertex AI Function Calling recipes (Qualys, CrowdStrike, Sentinel/Chronicle/Defender), and Workspace integration improvements are especially welcome.

## License

Apache-2.0 — see `LICENSE`.
