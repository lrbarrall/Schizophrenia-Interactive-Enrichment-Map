# Schizophrenia Genomics Interactive Enrichment Maps

**[Open the public gallery — 11 interactive maps](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/gallery.html)**

[Original schizophrenia GWAS map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/) · [Viewer guide](VIEWER_GUIDE.md)

A curated gallery of fixed research results from schizophrenia genetic prioritization, bulk brain expression and cell-type expression. Prepared by Lorna Barrall and Consuelo Walss-Bass for the SOBP conference project. No login or analysis installation is required. The full research project and unselected viewers remain private.

## Maps and corrected-pathway counts

Counts below are pathway FDR < 0.05 within each analysis, before the display cap. Each evidence view displays at most 100 pathways.

| Map | Analysis | Full corrected pathways | In network modules | Other significant pathways |
| --- | --- | ---: | ---: | ---: |
| [Schizophrenia GWAS-prioritized genes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/index.html) | ORA | 5 | 3 | 2 |
| [Ancestry 2025 PoPS-selected genes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ancestry2025_pops/index.html) | ORA | 236 | 98 | 8 |
| [BrainSeq DLPFC](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_brainseq_dlpfc/index.html) | GSEA | 163 | 74 | 47 |
| [Ruzicka astrocytes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ast/index.html) | GSEA | 90 | 63 | 27 |
| [Ruzicka Ex-L23](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ex-L23/index.html) | GSEA | 63 | 58 | 5 |
| [PsychENCODE bulk](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_psychencode_bulk/index.html) | GSEA | 60 | 25 | 35 |
| [Ruzicka Ex-L56_CC_NTNG2](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ex-L56_CC_NTNG2/index.html) | GSEA | 58 | 53 | 5 |
| [Ruzicka In-PV_Basket](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_In-PV_Basket/index.html) | GSEA | 53 | 40 | 13 |
| [BrainSeq caudate](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_brainseq_caudate/index.html) | GSEA | 49 | 34 | 15 |
| [Ruzicka Ex-L6b_SEMA3D — higher expression](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ruzicka_Ex-L6b_SEMA3D_higher/index.html) | ORA | 46 | 46 | 0 |
| [Ruzicka oligodendrocytes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Oli/index.html) | GSEA | 45 | 38 | 7 |

## Use the maps

The evidence selector has three views:

- **FDR-supported results:** corrected pathways that form connected modules with at least three displayed terms.
- **Exploratory context:** nominally selected pathways retained in connected modules, with at least two connections within the retained module.
- **Other significant pathways:** corrected pathways outside the displayed modules, including isolated terms and groups below the module minimum. Search pathways or genes, expand complete gene lists, or download the table as TSV. This label does not imply statistical independence.

Each network contains at most 100 pathways. Fewer are shown when fewer terms form qualifying modules. Corrected terms excluded solely by the display cap can remain part of larger modules in the full analysis; the third tab is not a list of every term beyond the cap. Full tests and corrected P values are retained unchanged. Exploratory terms outside modules are excluded from the displayed viewer.

Click on a pathway to explore its connections, or a module heading to focus the group. Hover highlights direct connections without moving the camera. Gene labels retain complete lists. **Label size** grows text relative to fixed gaps, then refits the complete map; its readout shows the fitted font size in pixels. Available space limits enlargement. The +/− buttons provide manual zoom. Blank background, Escape or Return to modules restores the overview. Dashed module-heading leader lines are omitted because colours identify membership.

[Download this repository as a ZIP](https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map/archive/refs/heads/main.zip), extract it and open gallery.html for offline use. Each individual map HTML is also self-contained. GitHub raw HTML URLs display source text rather than hosting the viewer.

## What the analyses represent

- **ORA:** selected gene lists with unsigned pathway evidence. The PoPS map uses annotation-informed prioritized genes; its enrichment is not independent validation of those annotations. The Ruzicka Ex-L6b_SEMA3D higher-expression ORA query applies source gene FDR < 0.05 and log₂ fold change > 0.1.
- **GSEA:** full retained coding-gene rankings using native t/meta-t statistics, without a DEG prefilter. Signed NES colours use red for negative/lower and green for positive/higher schizophrenia expression. NES is not pathway log₂ fold change or pathway activation. GSEA edges use shared leading-edge genes.

These selected examples are not a performance benchmark or independent validation. Source cohorts may overlap, and selection rules, backgrounds and null hypotheses differ. Corrected-pathway counts do not establish a power or accuracy ranking. The source atlas contains 86 active panels; 48 have at least one corrected pathway and 38 have none under their recorded settings. The 25 historical FDR-only panels remain archived outside active navigation. Only the 11 listed viewers are public.

## Study and annotation attribution

- Trubetskoy et al., schizophrenia GWAS (Nature, 2022): https://doi.org/10.1038/s41586-022-04434-5.
- Gene-level analysis reveals the genetic aetiology and therapeutic targets of schizophrenia (Nature Human Behaviour, 2025), published PoPS selection: https://doi.org/10.1038/s41562-024-02091-4.
- Collado-Torres et al., BrainSeq Phase II DLPFC (Neuron, 2019): https://doi.org/10.1016/j.neuron.2019.05.013.
- Gandal et al., PsychENCODE bulk (Science, 2018): https://doi.org/10.1126/science.aat8127.
- Ruzicka et al., cell-type meta-analysis (Science, 2024): https://doi.org/10.1126/science.adg5136.
- Analysis of the caudate nucleus transcriptome in individuals with schizophrenia highlights effects of antipsychotics and new risk genes (Nature Neuroscience, 2022): https://doi.org/10.1038/s41593-022-01182-7.

The common frozen Enrichr-delivered snapshot is labelled GO Biological Process 2025, GO Cellular Component 2025, GO Molecular Function 2025, Reactome Pathways 2024 and KEGG 2021 Human. Delivery labels do not necessarily match primary database release dates. See NOTICE.md for source notices.

## Verification and provenance

public_maps.json records each published path, full and displayed counts, source checksum and published checksum. The source enrichment statistics are unchanged; the module-only selection and separate significant-pathway table are display rules. The original root URL continues to open the schizophrenia GWAS map. Only standalone derived viewers and gallery documentation are published, without private repository history, the manuscript, raw study files or complete pathway libraries. Browser checks on 29 November 2026 passed for all 11 public viewers: both network views, hover highlighting, pathway and module selection, text growth with Auto-fit retained, hidden module-title leaders, significant-pathway table counts and native PDF downloads. These checks cover the exercised states and do not establish biological validation or exhaustive usability testing. See browser_checks.json for the recorded results.

Pathway focus now uses an ellipse matched to the panel. Complete gene labels remain along their connections; rotated text bounds are planned jointly with pathway labels and markers. Resizing, Auto-fit, stable hover and native PDF export are checked in browser_checks.json.

Pathways with larger shared-gene lists now occupy the left and right sides of pathway focus. Shorter lists occupy more vertical spokes. Layout checks are recorded in lateral_placement_checks.json; statistical results are unchanged.
