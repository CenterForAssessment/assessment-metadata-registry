---
title: Assessment Metadata Registry — Wiki Index
type: index
created: 2026-07-02
updated: 2026-11-24
---

# Assessment Metadata Registry — Master Index

Master catalog of the registry's knowledge layer. Read `../AGENTS.md` and `../purpose.md`
first. This wiki follows the **SGPc house style** (the same page-type taxonomy as SGPc's wiki).

**Status:** **74 records** across 5 jurisdictions (IN, NAEP `US`, TIMSS/TIMSS-L `INTL`, SC, SD) — **14**
`status: verified`, **43** `status: reviewed`, **17** `status: draft` (the README's census,
2026-11-15). Earlier, at 2026-09-02: 48 records across 3 jurisdictions. v2 implemented and migrated (`amrr` 0.2.0), then refined per ADR-010
(`amrr` 0.3.0): `proficient_from` (replacing the legacy `proficient[]` mask, corpus
folded), `verified_by`, the EOC `"eoc"` cut key, and the compact config view
(`as_config`/`read_config`, `build/config/`, site **Config view** page). `amrr` 0.4.0
added a derived-URL remote (latest build); 0.5.0 added a **reproducible remote** —
`get_metadata(registry = "github://…", ref = <SHA>)` reads canonical sidecars raw-by-SHA,
no checkout (ADR-011) — plus **local auto-discovery** (run R anywhere inside a checkout and
no `registry` argument is needed). `amrr` 0.6.0 (ADR-013, #32, 2026-09-02) added the `design`
block, `amrr_design()` and the NAEP/TIMSS drafts. ADRs 000/004/007/008/009/010/011 accepted
2026-07-06; ADR-013 accepted 2026-08-30 and ADR-014 2026-09-02 (all 13 ADRs accepted).
Pending: SGPc resolver wiring (Phase G); a `read_config()` sidecar writer; real WIDA_IN /
EOC authoring.
WIDA_IN is the v2 dogfood corpus.

---

## Infrastructure

| Page | Summary |
|------|---------|
| `../AGENTS.md` | Canonical operating manual (harness root) |
| `../purpose.md` | Registry thesis, scope, key questions |
| [[log]] | Chronological record of wiki/registry activity |
| [[schema]] | Wiki page-type taxonomy and conventions |

---

## Decisions (ADRs)

| ADR | Status | Summary |
|-----|--------|---------|
| [[000-registry-architecture]] | **accepted** | Founding architecture: JSON canonical, Git-SHA versioning, monorepo `amrr`, static-first consumption, separate accountability records, AI authoring harness |
| [[001-assessment-system-schema]] | **accepted** | `amr.assessment_system.v1` schema: ported SGPc surface + governance fields + legacy alias |
| [[002-accountability-system-record]] | **accepted** | `amr.accountability_system.v1`; relocated achievement targets (ELP exit) out of the assessment record — the worked "what goes where" example |
| [[003-demo-jurisdictions]] | **accepted** | Demo jurisdictions SD + SC from testSGPc; `comparability` schema extension (scale transitions, COVID gap); changelog fix |
| [[004-tooling-language]] | **accepted** | Single-language R tooling: `validate`/`build` become `amrr::validate_registry()`/`build_registry()` (build deps in Suggests), drop Python, semantic parity verified |
| ADR-005 | planned | AI-assisted authoring / scraping pipeline |
| ADR-006 | planned | Governance: authorship, review, promotion to `verified` |
| [[007-pages-catalog]] | **accepted** | Human-readable Pages catalog: a Quarto site (`site/`) renders the derived JSON — `reactable` browse, per-record Display/Explore/Raw, spec + changelog viewers; additive to the published JSON |
| [[008-unified-metadata-taxonomy]] | **accepted** | Greenfield five-domain taxonomy; naming alignment first; registry API via `amrr` as primary consumption (SGPc function-argument pattern); optional `.rda` materialization secondary; colleague spec as SGPstateData analog |
| [[009-v2-implementation]] | **accepted** | v2 implementation: enrollment-grade model (`fixed`/`variable` + `enrolled_grades_tested`), enrolled-grade-keyed `scale_bounds`, type-discriminated extensions, dual-version migration, WIDA_IN dogfood-first delivery |
| [[010-config-view-reconciliation]] | **accepted** | Reconcile the colleague's `amr.assessment_config.v1`: additive v2 refinements (`proficient_from`, `verified_by`, EOC `"eoc"` cut key) + the compact config shape as an `amrr` projection (`as_config`/`read_config`, `build/config/`, site Config view) — not a canonical re-model |
| [[011-remote-sha-pinning]] | **accepted** | Reproducible remote consumption (`amrr` 0.5.0): `get_metadata(registry = "github://owner/repo", ref = <SHA>)` reads canonical Tier A sidecars raw-by-SHA from GitHub (git-trees + raw content, byte-immutable), no checkout — resolves the deferred remote-pinning open item; derived-URL mode remains for convenience/latest only |
| [[012-query-api-mcp-backend]] | **accepted** (rev 3) | Read-only **query contract** + MCP backend (Tier C, `serve/`): host-agnostic contract (immutable `registry.sqlite`, SELECT-only guard, SHA-stamped envelope, dual REST+MCP with 5 read-only tools); Datasette as the local/CI authoring–exploration engine; **serverless-first** deployment tiers. **Tier 1 delivered 2026-07-09** — live at `assessment-metadata-registry.vercel.app` (+ `/mcp`), 22/22 smoke green on-platform, stateless streamable-http MCP proven; `node:sqlite` (no native addon); VPS+Caddy Datasette retained as opt-in Tier 2. Convenience/latest + SHA-stamped, **not** the reproducibility pin; registry = instance #1 of the dataimago data-store pattern (`dataimago.store.v1`), SGPc-ai output store = instance #2. Deploy loop closed by `deploy-vercel.yml`, which asserts `live git_sha == GITHUB_SHA` and a 404 on the store path |
| [[013-national-international-assessments]] | **accepted** (2026-08-30) | National and international sample assessments (NAEP, TIMSS, TIMSS-L): additive v2 widening — `jurisdiction.type` += `nation`/`international`/`benchmarking-entity`, `assessment_type` += `national-sample`/`international-sample`, optional top-level `design` block (sampling, plausible values, weights + replicate scheme, cycle years, longitudinal link), `amrr_design()`, six validator invariants; NAEP / a TIMSS cycle described **once**, sub-jurisdictions carried by SGPc's store (engine ADR-018), never the registry. Draft records (`US/naep/naep-us-{2015,2019}`, `INTL/timss/timss-intl-{2019,2023}`, `INTL/timss-l/timss-l-intl-2024`); MATHEMATICS cuts cited to NCES/IEA (A3.4), human promotes |
| [[014-source-precedence-and-designated-envelopes]] | **accepted** (2026-09-02) | Precedence between two authoritative sources, and the act of designating a scale envelope. D1: a **retrievable, cited agency document outranks `SGPstateData`**, which reverts to a corroborating witness; `SGPstateData` is the source of record only where the documentation is gone. D2: D1 is a rule of order, **not a claim of truth** — cut-score PDFs are boilerplate carried forward, and a vertical scale's tails are unreliable about the floor. D3: the Indiana ISTEP / ISTEP+ / ILEARN loss/hoss values are **designated of record** for historical copula analysis; 126 `scale_bounds` cells `derived` -> `official`, notes retained. Does not promote any record (all stay `draft`), does not assert true extrema, does not edit `SGPstateData` |

---

## Patterns

- [[development-harness]] — the iterative development harness (ported SGPc wisdom)
- [[derivation-pipeline]] — Tier B build: sidecars → index, changelog, bundles, SQLite, manifest
- [[metadata-taxonomy]] — five metadata domains, canonical naming, projection layers (canonical → SGPc / R spec)

---

## Connections (cross-repo contracts)

- [[sgpc-registry-consumption-contract]] — the Tier C boundary with SGPc's
  `resolve_sgpc_metadata()` resolver (adds a `registry` source; re-merges targets;
  records the commit SHA in SGPc outputs).

---

## Sources

| Page | Summary |
|------|---------|
| [[sgpstatedata-operational-provenance]] | SGPstateData is an authoritative citation of record for state cut scores (maintainer attestation 2026-09-02); a missing agency URL is a documentation gap, not a provenance defect. **Yields to a retrievable cited agency document** per ADR-014 |
| [[colleague-assessment-spec-r]] | Colleague's unified `assessment_spec.R`: typed general/alternate/ELP list schema, verification workflow, separated demographics |

---

## Analyses

| Page | Summary |
|------|---------|
| [[indiana-ilearn-scale-bound-conflict]] | Two ILEARN cells (ELA g6 HOSS, MATHEMATICS g3 LOSS) disagree between the cited IDOE PDF and SGPstateData `loss.hoss`, identically across 2019-2025. Rank-based growth is unaffected; the margins layer is not. Filed, not fixed — **resolved 2026-09-02 for the cited PDF** (ADR-014); the divergence persists upstream in SGPstateData |
| [[indiana-istep-plus-2015-scale-bounds]] | IDOE's ISTEP+ 2015 report confirms all 12 ELA and Mathematics cut pairs (grades 3-8) but gives narrower per-grade lowest/highest scale scores than the designated 2009-2018 envelope. Kept as designated (maintainer 2026-12-21); filed, not fixed |
| [[schema-crosswalk]] | Field-level mapping of `amr.*`, SGPc sidecar, and `assessment_spec.R` onto the five-domain taxonomy — conflicts, gaps, reclassifications |
| [[grade-encoding-split]] | `^(PK\|K\|[0-9]{1,2})$` admits both `"K"` and `"0"` for kindergarten; assessment records use one, accountability records and SGPc the other. Validates cleanly, and becomes a silent `NULL` the moment WIDA cut scores are authored. Filed, not fixed |
