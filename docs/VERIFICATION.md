# Current version and verification

The public atlas snapshot is dated **1 December 2026** and contains 33 qualified maps. Its catalog, complete map-file hashes and counts are in [public_maps.json](../public_maps.json). The [snapshot manifest](../provenance/public_snapshot.json) records current scope. Existing map URLs remain unchanged.

## Files retained for the current atlas

| Record | Scope |
| --- | --- |
| [Publication policy](../provenance/publication_policy.json) | At least five full-analysis BH-FDR-supported pathways, evaluated separately for ORA/GSEA panels. |
| [30-map release checks](../provenance/public_release_checks.json) | Both network counts, pathway focus, complete gene lists, lateral ordering, text bounds, Auto-fit, third-view counts and native PDF export. |
| [Module-label checks](../provenance/module_label_priority_checks.json) | Largest corrected module in each map; additional SCHEMA text-size, portrait and PDF states. |
| [Hover-label checks](../provenance/hover_label_bounds_checks.json) | Real-pointer hover in overview, module and pathway views, with additional dense-text, narrow-panel and manual-zoom states. |
| [Biological findings evidence](../provenance/biological_findings_evidence.json) | Corrected public-map terms supporting the descriptive findings guide. |

These records describe the tested states, not exhaustive usability or biological validation. Dense gene/gene collisions remain possible; pathway focus reduces visible connections. Earlier 11-map browser reports and superseded layout reports have been removed from the current tree; repository history retains prior revisions.

## Public map-building software

The installable engine is **0.3.1a11**, with [editable source](../software/engine/), [wheel/package hashes](../software/source_manifest.json) and [release checks](../software/release_checks.json). The archived wheel, extracted package source and source-built wheel have identical package files. Fresh Python environments produced the expected artificial ORA results and offline viewers. The R environment matched the pinned dependency versions; fresh CRAN dependency downloads were not repeated.

The atlas uses later study-specific viewer adaptations. The public engine creates its own complete interactive viewer; its interface is not identical to every detail of the current atlas. Use [the vignette](MAKE_YOUR_OWN_MAP.md) to build with your own data. Record the engine version and repository commit separately from the atlas snapshot date.

The [repository-organization check](../provenance/repository_checks.json) validates local documentation links, citation metadata, the 30-row inventory, gallery navigation and unchanged map bytes after this cleanup.

The [PI-credit header check](../provenance/pi_credit_checks.json) covers the current two-line attribution at desktop and narrow widths; this header-only revision leaves embedded map payloads unchanged.

## Stertz neuronal extension — 1 December 2026

The preceding 30-map reports retain their original dated scope. Three new qualifying maps use the same viewer. [Independent statistics and regression checks](../provenance/stertz2021_independent_checks.json) recompute gene BH and all three ORA hypergeometric/BH families, confirm full coding ranks and effect signs, and compare all previous 30 analysis bundles with the preceding commit. [GSEA checks](../provenance/stertz2021_gsea_checks.json) independently verify all 6,313 hypotheses, pooled BH, weighted ES and leading-edge graph semantics. [Hover tests](../provenance/stertz2021_hover_checks.json) exercise real pointer hover in both evidence views and corrected module/pathway focus on all three new maps. Focus-layout reports are linked from the [snapshot manifest](../provenance/public_snapshot.json); they check complete gene lists, collision bounds, lateral ordering, resize, Auto-fit, manual zoom and native PDF export. The study limitations are described in [the study notes](STERTZ_2021_HIPSC_NEURONS.md).

[Gene-effect presentation](../provenance/stertz2021_effect_labels.json) confirms the reanalysis heading and explicit “Not estimated” values for missing gene BH FDR. These missing values do not exclude a finite statistic from ranked GSEA.
