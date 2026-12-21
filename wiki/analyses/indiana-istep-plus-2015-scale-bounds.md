---
title: "ISTEP+ 2015: IDOE's per-grade scale bounds differ from the designated envelope"
type: analysis
created: 2026-12-21
updated: 2026-12-21
status: open
curated: true
scope:
  - assessment-metadata-registry
  - SGPc-foundry (consumer)
sources:
  - metadata/IN/istep-plus/istep-plus-in-2015.json
  - "IDOE, ISTEP+ Spring 2015 Disaggregation Summary: https://www.in.gov/doe/files/accommodations-special-education-and-els.pdf"
  - wiki/decisions/014-source-precedence-and-designated-envelopes.md
tags: [indiana, istep-plus, scale-bounds, filed-not-fixed]
---

IDOE's ISTEP+ Spring 2015 Disaggregation Summary (24 pages, public and non-public
schools, generated 2016-08-10) states, for each grade and subject, the cut scores and
"Lowest/Highest Scale Score". Checked against `istep-plus-in-2015` on 2026-12-21:
all 12 ELA and Mathematics cut pairs, grades 3-8, match. The scale bounds do not:

| | IDOE 2015 lowest-highest | registry `scale_bounds` (designated) |
|---|---|---|
| Mathematics G3 | 185-690 | 140-735 |
| Mathematics G4 | 210-720 | 185-750 |
| Mathematics G5 | 240-750 | 240-775 |
| Mathematics G6 | 270-760 | 270-790 |
| Mathematics G7 | 305-790 | 305-810 |
| Mathematics G8 | 325-800 | 325-830 |
| ELA G3 | 200-800 | 120-800 |
| ELA G4 | 210-850 | 140-850 |
| ELA G5 | 220-890 | 160-847 |
| ELA G6 | 230-900 | 180-850 |
| ELA G7 | 240-910 | 210-910 |
| ELA G8 | 250-940 | 230-940 |

The registry's bounds are the observed LOSS/HOSS of `SCALE_SCORE` in the Indiana
operational LONG for YEAR <= 2018, which pools the pre-2015 ISTEP scale with ISTEP+
2015-2018; the maintainer designated them the values of record for the Indiana
historical copula analysis on 2026-09-02 ([[014-source-precedence-and-designated-envelopes]]).
IDOE's figures are the 2015 test's own obtainable range.

**Decision (maintainer, 2026-12-21):** keep the designated envelope; record IDOE's
2015 bounds as a known difference (this page, and a sentence in the record's `notes`).
Filed, not fixed: whether ISTEP+ 2015-2018 should carry per-era official bounds is left
open. Changing them would move the marginal fits of the copula runs, so it would need
re-runs.
