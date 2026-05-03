# Changelog

All notable changes to this toolkit will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [5.0.0-gemini] — 2026-05-02

### Added

- **Gemini Edition fork** of the model-agnostic v1 toolkit, tailored for Google Gemini across three surfaces — Gem (Gemini Advanced and Gemini for Workspace), Vertex AI Agent Builder, and direct Gemini API.
- `Gem_Instructions.md` — ready-to-paste system instructions for the Gem builder. Covers both consumer Gemini Advanced Gems and Gemini for Workspace Gems, with Drive integration and Workspace export callouts.
- `Tenant_Deployment_Guide.md` — end-to-end deployment guide for all three paths: Gem (Path 1, primary), Vertex AI Agent Builder (Path 2, enterprise programmatic with IAM/CMEK/VPC SC), Gemini API direct (Path 3, programmatic with explicit context caching). Includes the Python loading recipe with `client.caches.create(...)`.
- `Gemini_Data_Handling_Notes.md` — tier-by-tier reference (Free / Advanced / Workspace / Vertex AI / API) mapping the Step 0 attestation gate to Google's no-training commitments, CMEK, VPC Service Controls, and BAA-eligibility for HIPAA workloads.
- Explicit context-caching cost methodology in `Module_Cost_Analysis.md` — Gemini's caching API creates a named cache resource (different from Anthropic's per-call `cache_control` flag); cached input bills at ~25% of standard input rates with a small per-hour storage fee.
- Code Execution affordances reintroduced via the Gemini API's built-in tool: file-size and gzip measurement (Module_Source_Code_Analysis), contrast-ratio checks (Module_WCAG_Accessibility), POA&M XLSX export (Module_POAM), cover-page PDF rendering (Step 3 of the spec).
- Google Search grounding affordance callouts in NIST Controls (revision currency at csrc.nist.gov), Vendor Compliance (FedRAMP marketplace + vendor trust portals + Google Cloud Compliance), WCAG (w3.org version check), and Cost Analysis (Google pricing pages).
- Workspace integration affordance callouts for Drive intake, Google Docs report export, Google Sheets POA&M export — exclusive to Gemini for Workspace Gems.

### Changed

- `Security_Impact_Report_AI_Instructions.md` rewritten for Gemini (v15.0): three-surface tool affordance matrix (Gem vs Vertex AI vs API); explicit context-caching cost note in Step 5; long-context model means no retrieval chunking needed; Memory protocol section *removed* (Gemini is stateless); Workspace integration callouts in Step 1 intake and Step 6 delivery.
- `Module_Cost_Analysis.md` — added a full explicit-context-caching cost methodology with Gemini-specific pricing (cache create / cache read / cache storage / standard input / output) and per-tier subscription allocation. Reintroduced token-level cost tracking for Vertex AI / API surfaces.
- `Module_Source_Code_Analysis.md`, `Module_POAM.md`, `Module_WCAG_Accessibility.md` — re-added programmatic execution recipes using Gemini's Code Execution tool. Added Workspace integration patterns for POA&M export to Sheets.
- `Module_Vendor_Compliance.md`, `Module_NIST_800-53_Controls.md` — added Google Search grounding source verification callouts. Added Google Cloud Compliance as a source for Google-supplied vendor compliance docs.
- `Module_Infrastructure_Impact.md` — parent-reference updated.
- All seven module files updated to reference the parent spec by exact filename.
- `README.md` rewritten to lead with the Gemini deployment surfaces; sibling model-agnostic folder (`OSAR v1/`) called out for adopters who prefer the model-agnostic baseline.

### Security

- Step 0 attestation gate language updated for Gemini's tenancy model and Vertex AI's CMEK / VPC Service Controls option.
- Default behavior on disputed regulated-data findings remains **refuse-and-escalate**.
- `Gemini_Data_Handling_Notes.md` documents BAA-eligibility for HIPAA workloads on Workspace / Vertex AI / API tiers — relevant for state Medicaid agencies and any healthcare-adjacent adopter.

## [1.0.0] — 2026-05-02

### Added

- Initial open-source release.
- Main AI Instructions file (`Security_Impact_Report_AI_Instructions.md`) — orchestrates a hub-and-spoke prompt system that produces a decision-grade security and impact report.
- Six analysis modules under `modules/`:
  - Cost Analysis
  - Infrastructure Impact
  - NIST 800-53 Controls (with control inheritance worked example)
  - Plan of Action and Milestones (POA&M)
  - Source Code Analysis
  - Vendor Compliance
  - WCAG Accessibility
- Configuration token system (`config.example.yaml`) so adopters can localize organization name, policy library, vendor stack, applicable laws, and brand assets without editing source files.
- Helper script (`configure.sh`) that applies a `config.yaml` to a working copy of the source files.
- Neutral placeholder cover-page logo (`assets/Cover_Logo_Base64.txt`).
- Fully-rendered example report (`examples/Example_Report_AcmeStateCyber.md`) against a fictional organization, plus a styled PDF rendering (`examples/Example_Report_AcmeStateCyber.pdf`) so adopters can see the finished output without configuring the toolkit.
- OSS hygiene files: `LICENSE` (Apache-2.0), `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.

### Security

- Step 0 attestation gate documented as a *procedural* control, not authentication. Adopters are explicitly warned that the model cannot cryptographically verify the attestation block and that the gate must be paired with their own governance.
- Default behavior on disputed regulated-data findings is **refuse-and-escalate**, not proceed.
