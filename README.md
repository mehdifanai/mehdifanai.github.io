<p align="center">
  <img src="og-card.png" alt="Mehdi Fanai, MD — Neurology, Diagnostic Safety & Open Source" width="100%" />
</p>

# mehdifanai.github.io

Personal portfolio, peer-reviewed research index, and open-source software hub for **Mehdi Fanai, MD**.

- **Live Site:** [mehdifanai.github.io](https://mehdifanai.github.io/)
- **Pure-Blood `0.0.28` Ecosystem (12 Repos · 42 Engines · MIT, all `0`-import browser WASM, HOL Blood Scan Grade A):**
  39 zero-capability (`caps: []`) libraries (3 standalone `v0.9.1` engines + 36 suite packages across 6 `v0.1.0`–`v0.2.0` workspaces) and 3 capability-scoped `v0.9.1` protocol SDKs. All compiled `.wasm` modules are built fresh from source in CI/Pages/Releases (zero committed binaries) and run client-side with zero host imports.
- **Profiles:** [GitHub](https://github.com/mehdifanai) · [X (@drmehdifanai)](https://x.com/drmehdifanai) · [Google Scholar](https://scholar.google.com/citations?user=ZflLUcwAAAAJ&hl=en)

## Pure-Blood Ecosystem (12 Repos · 42 Engines)

### Standalone Flagships (`v0.9.1` · 6 Repos · HOL Grade A)

| Repository | WASM (Brotli) | Capabilities | Summary | Live / Release | Blood Scan |
| --- | --- | --- | --- | --- | --- |
| [blood-acp](https://github.com/mehdifanai/blood-acp) | `48.7 KiB` | `caps: [.Stdio]` | ACP v1 SDK with `PathJail` & `TerminalPolicy` sandboxing | [Edge](https://blood-acp.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-acp/) | [![Blood Scan](https://github.com/mehdifanai/blood-acp/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-acp/actions/workflows/blood-scan.yml) |
| [blood-a2a](https://github.com/mehdifanai/blood-a2a) | `69.2 KiB` | `caps: [.Stdio, .Env]` | Agent2Agent (A2A `v0.1.0`) SDK & SSE streaming | [Edge](https://blood-a2a.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-a2a/) | [![Blood Scan](https://github.com/mehdifanai/blood-a2a/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-a2a/actions/workflows/blood-scan.yml) |
| [blood-lsp](https://github.com/mehdifanai/blood-lsp) | `43.7 KiB` | `caps: [.Stdio]` | LSP 3.17 framing & UTF-16 ↔ UTF-8 incremental sync | [Edge](https://blood-lsp.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-lsp/) | [![Blood Scan](https://github.com/mehdifanai/blood-lsp/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-lsp/actions/workflows/blood-scan.yml) |
| [blood-policy](https://github.com/mehdifanai/blood-policy) | `46.1 KiB` | `caps: []` | Cedar-style policy-as-code engine & static linter | [Edge](https://blood-policy.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-policy/) | [![Blood Scan](https://github.com/mehdifanai/blood-policy/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-policy/actions/workflows/blood-scan.yml) |
| [blood-fhir](https://github.com/mehdifanai/blood-fhir) | `110.6 KiB` | `caps: []` | HL7 FHIR R4 validator & HIPAA Safe Harbor engine | [Edge](https://blood-fhir.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-fhir/) | [![Blood Scan](https://github.com/mehdifanai/blood-fhir/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-fhir/actions/workflows/blood-scan.yml) |
| [blood-edf](https://github.com/mehdifanai/blood-edf) | `38.6 KiB` | `caps: []` | EDF/EDF+/BDF-24 parser & Welch PSD engine | [Edge](https://blood-edf.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-edf/) | [![Blood Scan](https://github.com/mehdifanai/blood-edf/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-edf/actions/workflows/blood-scan.yml) |

### Multi-Package Workspace Suites (`v0.1.0`–`v0.2.0` · 6 Repos · 36 `caps: []` Packages · HOL Grade A)

| Repository | WASM (Brotli) | Packages (`caps: []`) | Live / Release | Blood Scan |
| --- | --- | --- | --- | --- |
| [blood-agent-suite](https://github.com/mehdifanai/blood-agent-suite) | `153.1 KiB` | `blood_dap`, `blood_agui`, `blood_ucan`, `blood_statechart`, `blood_intoto`, `blood_agent_mesh` | [Edge](https://blood-agent-suite.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-agent-suite/) · [v0.2.0](https://github.com/mehdifanai/blood-agent-suite/releases/tag/v0.2.0) | [![Blood Scan](https://github.com/mehdifanai/blood-agent-suite/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-agent-suite/actions/workflows/blood-scan.yml) |
| [blood-dev-engines](https://github.com/mehdifanai/blood-dev-engines) | `114.1 KiB` | `blood_dagre`, `blood_gha`, `blood_redos`, `blood_pubgrub`, `blood_wasm_audit`, `blood_doctor` | [Edge](https://blood-dev-engines.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-dev-engines/) · [v0.1.2](https://github.com/mehdifanai/blood-dev-engines/releases/tag/v0.1.2) | [![Blood Scan](https://github.com/mehdifanai/blood-dev-engines/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-dev-engines/actions/workflows/blood-scan.yml) |
| [blood-biosignals](https://github.com/mehdifanai/blood-biosignals) | `119.9 KiB` | `blood_sdc`, `blood_biostat`, `blood_bids`, `blood_wfdb`, `blood_xdf`, `blood_c3d` | [Edge](https://blood-biosignals.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-biosignals/) · [v0.1.0](https://github.com/mehdifanai/blood-biosignals/releases/tag/v0.1.0) | [![Blood Scan](https://github.com/mehdifanai/blood-biosignals/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-biosignals/actions/workflows/blood-scan.yml) |
| [blood-science-kit](https://github.com/mehdifanai/blood-science-kit) | `130.4 KiB` | `blood_mol`, `blood_hgvs`, `blood_cdisc`, `blood_csl`, `blood_mavlink`, `blood_medunits` | [Edge](https://blood-science-kit.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-science-kit/) · [v0.1.0](https://github.com/mehdifanai/blood-science-kit/releases/tag/v0.1.0) | [![Blood Scan](https://github.com/mehdifanai/blood-science-kit/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-science-kit/actions/workflows/blood-scan.yml) |
| [blood-formal-specs](https://github.com/mehdifanai/blood-formal-specs) | `125.6 KiB` | `blood_datalog`, `blood_petri`, `blood_jmespath`, `blood_openfeature`, `blood_cvss4`, `blood_oscal` | [Edge](https://blood-formal-specs.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-formal-specs/) · [v0.1.0](https://github.com/mehdifanai/blood-formal-specs/releases/tag/v0.1.0) | [![Blood Scan](https://github.com/mehdifanai/blood-formal-specs/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-formal-specs/actions/workflows/blood-scan.yml) |
| [blood-clinical-neuro](https://github.com/mehdifanai/blood-clinical-neuro) | `84.9 KiB` | `blood_nifti`, `blood_hl7v2`, `blood_tremor`, `blood_calib`, `blood_pkpd`, `blood_seqqc` | [Edge](https://blood-clinical-neuro.pages.dev/) · [Pages](https://mehdifanai.github.io/blood-clinical-neuro/) · [v0.1.0](https://github.com/mehdifanai/blood-clinical-neuro/releases/tag/v0.1.0) | [![Blood Scan](https://github.com/mehdifanai/blood-clinical-neuro/actions/workflows/blood-scan.yml/badge.svg?branch=main)](https://github.com/mehdifanai/blood-clinical-neuro/actions/workflows/blood-scan.yml) |

*Note: Workspace suite CLI wrappers declare `caps: [.Stdio, .Fs, .Env]` (`.Stdio` for stdin/stdout, `.Fs` for file inputs, and `.Env` solely for `std.os.args()`); all 36 library packages under `pkg/*` and all six WASM bridge modules remain `caps: []`. `blood-agent-suite` `v0.2.0` adds opt-in pure-Blood RFC 8032 Ed25519 verifiers via pre-alpha/unaudited `std.crypto`, while default `StructuralSigCap` and `StructuralLogCap` checks remain structural-only. `blood_sdc` Laplace noise uses non-CSPRNG SplitMix64, `blood-formal-specs` is strictly defensive/compliance tooling, and biomedical/clinical/neuro/avionics modules are 100% synthetic, non-diagnostic reference implementations.*

## Site Preview

<p align="center">
  <img src="assets/banner.png" alt="Sculpted obsidian and gold identity banner" width="100%" />
</p>

<p align="center">
  <img src="assets/blood_acp_preview.png" alt="Featured blood-acp live WebAssembly playground preview" width="800" />
</p>

## Structure

- `index.html` & `styles.css`: zero-dependency static site with Light & Dark themes and WCAG AA contrast.
- `assets/`: visual identity emblem (`emblem.png`, `favicon.png`), header banner (`banner.png`), and featured project previews.
- `.github/workflows/pages.yml`: automated GitHub Pages deployment on every push to `main`.

## Disclaimer

Views, research commentary, and open-source code linked here are strictly my own and do not represent any employer or affiliated institution. Nothing on this site constitutes medical advice, diagnosis, or treatment.
