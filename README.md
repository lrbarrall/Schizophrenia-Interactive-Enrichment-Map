# Schizophrenia Genomics Interactive Enrichment Maps

**[Open the public gallery — 11 interactive maps](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/gallery.html)**

[Original schizophrenia GWAS map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/) · [Viewer guide](VIEWER_GUIDE.md)

A curated gallery of fixed research results from schizophrenia genetic prioritization, bulk brain expression and cell-type expression. Prepared by Lorna Barrall and Consuelo Walss-Bass for the SOBP conference project. No login or analysis installation is required. The full research project and unselected viewers remain private.

## Maps and corrected-pathway counts

Counts below are pathway FDR < 0.05 within each analysis, before the display cap. Each evidence view displays at most 100 pathways.

| Map | Analysis | Full corrected pathways | Displayed corrected pathways |
| --- | --- | ---: | ---: |
| [Schizophrenia GWAS-prioritized genes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/index.html) | ORA | 5 | 5 |
| [Ancestry 2025 PoPS-selected genes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ancestry2025_pops/index.html) | ORA | 236 | 100 |
| [BrainSeq DLPFC](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_brainseq_dlpfc/index.html) | GSEA | 163 | 100 |
| [Ruzicka astrocytes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ast/index.html) | GSEA | 90 | 90 |
| [Ruzicka Ex-L23](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ex-L23/index.html) | GSEA | 63 | 63 |
| [PsychENCODE bulk](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_psychencode_bulk/index.html) | GSEA | 60 | 60 |
| [Ruzicka Ex-L56_CC_NTNG2](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ex-L56_CC_NTNG2/index.html) | GSEA | 58 | 58 |
| [Ruzicka In-PV_Basket](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_In-PV_Basket/index.html) | GSEA | 53 | 53 |
| [BrainSeq caudate](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_brainseq_caudate/index.html) | GSEA | 49 | 49 |
| [Ruzicka Ex-L6b_SEMA3D — higher expression](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ruzicka_Ex-L6b_SEMA3D_higher/index.html) | ORA | 46 | 46 |
| [Ruzicka oligodendrocytes](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Oli/index.html) | GSEA | 45 | 45 |

## Use the maps

Click a public link above to open the live viewer. Maps start on corrected results; Exploratory context includes nominal terms that can fail pathway correction. Click on a pathway to explore its connections, or a module heading to focus a group. Hover highlights links. Gene labels retain complete shared-gene lists; the requested text scale ranges from 100% to 800%. When Auto-fit is selected, changing text size keeps it selected and refits the whole current view inside the viewing box. Turn Auto-fit off or use +/− for manual zoom. Manual zoom, search and current-view PDF export remain available. Blank background, Escape or Return to modules restores the overview.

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

public_maps.json records each published path, full and displayed counts, source checksum and published checksum. The source analysis payloads are unchanged; an HTML-only gallery-navigation strip was added. The original root URL continues to open the schizophrenia GWAS map. Only standalone derived viewers and gallery documentation are published, without private repository history, the manuscript, raw study files or complete pathway libraries. Numerical, syntax and served-file checks are distinct from browser interaction and PDF-export testing; the latter remain pending for this interface revision.

Module overviews place each frozen group in its own space, following the original schizophrenia GWAS map. Within-module positions use deterministic spring placement; display distance and module shape do not represent biological effect size or independent evidence. Clicking a pathway still opens its circle of connections.

Visible pathway labels, module headings and shared-gene labels use a joint collision guard based on measured screen rectangles, including rotated text. Labels can move outward when space is tight; full text is retained. The guard also runs immediately before PDF capture.

Auto-fit uses the visible diagram bounds with small margins. Separated-module overviews repack their rows and columns to match the panel proportions on resize; focused views keep their connection layout. Manual zoom and the text-size controls remain available.

Hover highlights the pathway, its direct neighbours and their connecting edges while keeping label hit targets and the camera stationary. An enlarged pointer-transparent preview uses the actual rendered pathway-label position; leaving the pathway restores the current selection or overview.

Selecting a dense module opens a label-aware pathway layout sized to the viewing panel. Each pathway icon and its full label have their own space; the arrangement adapts to panel width, text size and spacing. This changes presentation coordinates only, preserving the module, pathways, connections and enrichment results.

Pathways use label-aware elliptical rows matched to the panel, in overview and module focus. The +/− buttons zoom the entire drawing, so text and icons enlarge together; manual zoom holds the fitted bounds fixed. The text-size slider still honours Auto-fit, so fitting a complete dense map can limit apparent text enlargement. Use + for a closer, scrollable view.

The full-map fit takes priority over requested text magnification. The text control separately reports the requested percentage and the measured fitted pathway-label font size in screen pixels; 800% requested does not promise eightfold on-screen enlargement. Auto-fit keeps the entire view inside the panel.
