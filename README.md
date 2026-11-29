# Schizophrenia Interactive Enrichment Map

**Open the interactive map:** https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/

A static, interactive research-results viewer for pathway overrepresentation analysis of schizophrenia GWAS-prioritized genes. Prepared by Lorna Barrall and Consuelo Walss-Bass for the SOBP conference project. This public repository contains the standalone map and its notices. The full research project remains private.

## Use the map

The map opens on five FDR-supported pathways with four shared-gene links. Exploratory context contains 45 displayed pathways and 319 links after the current display rules. Context is not equivalent to corrected support. Each exploratory term has at least two distinct neighbours; a maximum of 100 terms applies after complete statistical testing. The complete research analysis is not recomputed in this viewer.

Click a pathway to open its connection circle, or a module heading to focus that group. Hover highlights connections. Use Gene labels to show full shared-gene lists, Increase text for 100%–800% scaling, and the zoom/Fit controls to adjust the view. Click blank background or Return to modules to restore the overview. Download current view as PDF preserves the visible interactive state. Dense gene labels use measured wrapping and staggered radial positions.

Module colours identify groups within a view and do not represent statistical evidence. Module headings use representative pathway names. Marker fill represents unsigned pathway evidence; shared-gene links encode annotation overlap, not fold change, direction of genetic risk, physical interaction or independent genetic support. This is gene-list ORA, not an LD-aware pathway test or independent validation.

No sign-in or analysis installation is needed to view the public page. You can also download index.html and open it offline. Refresh a previously opened copy to see updates.

## Study and annotation attribution

GWAS source: Trubetskoy et al. (2022), Mapping genomic loci implicates genes and synaptic biology in schizophrenia, Nature. https://doi.org/10.1038/s41586-022-04434-5

Analysis used a frozen Enrichr-delivered snapshot labelled GO Biological Process 2025, GO Cellular Component 2025, GO Molecular Function 2025, Reactome Pathways 2024 and KEGG 2021 Human. Library names describe the delivery snapshot, not necessarily primary database release dates. See NOTICE.md for third-party terms and software attribution.

## Viewer documentation

[Read the viewer guide](VIEWER_GUIDE.md) for navigation, logo and credit placement, and PDF export behavior.

## Public snapshot

Published from the 28 November 2026 interface revision. The map is a fixed results presentation with no enrichment backend, uploads, credentials or complete annotation-library downloads. Source and output checksum information is in public_snapshot.json. Numerical and interface-code checks passed in the private project; live browser interaction and current-view PDF testing for this revision remain pending.

The supplied orange-and-gray UTHealth Houston logo appears in the top-right corner of the HTML Evidence view box. The credit “Designed by Lorna Barrall” appears directly beneath the logo. Both the logo and credit are HTML-only and omitted from map PDFs, static SVGs and browser printing.

The MIT license applies to original viewer adaptations and documentation. It does not relicense biological data, third-party databases or embedded dependencies. Their original terms and notices remain applicable.
