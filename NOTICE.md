# Attribution and third-party notices

The Interactive Enrichment Map Builder and Schizophrenia Atlas are maintained by **Lorna Barrall and Consuelo Walss-Bass**. The repository includes the map-building software, the **33-panel schizophrenia atlas** (17 over-representation analysis panels and 16 gene set enrichment analysis panels), and two worked examples. The heart failure viewer is part of the vignette. The atlas count refers to the 1 December 2026 schizophrenia snapshot. [Atlas inventory](docs/ATLAS.md) · [Map-building vignette](docs/MAKE_YOUR_OWN_MAP.md) · [Citation guide](docs/CITING.md)

## Software and bundled components

Original engine software, viewer adaptations and documentation are copyright © 2026 GWAS Pathway Map contributors and licensed under MIT. The public distribution includes the archived **build_interactive_enrichment_map 0.3.1a11** wheel and matching source. The atlas and the signed GSEA example use later viewer adaptations. [MIT license](LICENSE) · [Engine distribution](software/) · [Source manifest and checksums](software/source_manifest.json) · [Viewer version notes](docs/VERIFICATION.md)

| Component | Role | License or notice |
| --- | --- | --- |
| jsPDF 4.2.1 and svg2pdf.js 2.9.0 | Client-side PDF export in the standalone HTML viewers. The embedded distributions retain their copyright and license headers. | [jsPDF MIT notice](software/engine/build_interactive_enrichment_map/assets/vendor/jsPDF-LICENSE.txt) · [svg2pdf.js MIT notice](software/engine/build_interactive_enrichment_map/assets/vendor/svg2pdf-LICENSE.txt) |
| Noto Sans Regular and Bold | Font files bundled with the engine. | [SIL Open Font License](software/engine/build_interactive_enrichment_map/assets/vendor/NotoSans-LICENSE.txt) · [Vendor manifest](software/engine/build_interactive_enrichment_map/assets/vendor/vendor_manifest.json) |

## Schizophrenia atlas study sources

The atlas distributes interactive views of derived enrichment results. Original studies and annotation resources retain their own rights and attribution terms. For an individual panel's identifier, analysis type and public URL, use the [map catalog](public_maps.json).

| Atlas maps | Original study and source |
| --- | --- |
| Schizophrenia GWAS-prioritized genes (`schizophrenia_core`) | Trubetskoy et al. (2022), *Nature*. [Mapping genomic loci implicates genes and synaptic biology in schizophrenia](https://doi.org/10.1038/s41586-022-04434-5) |
| Ancestry 2025 PoPS-selected genes (`ancestry2025_pops`) | Uses the published polygenic priority score (PoPS) gene selection. Dang et al. (2025), *Nature Human Behaviour*. [Gene-level analysis reveals the genetic aetiology and therapeutic targets of schizophrenia](https://doi.org/10.1038/s41562-024-02091-4) |
| SCHEMA v2 (`schema_v2`) | The map uses the separately released Schizophrenia Exome Meta-Analysis v2 data. Singh et al. (2022), *Nature*. [Rare coding variants in ten genes confer substantial risk for schizophrenia](https://doi.org/10.1038/s41586-022-04556-w) · [SCHEMA release downloads](https://schema.broadinstitute.org/downloads) |
| BrainSeq DLPFC (`gsea_brainseq_dlpfc`) | BrainSeq Phase II dorsolateral prefrontal cortex. Collado-Torres et al. (2019), *Neuron*. [Regional Heterogeneity in Gene Expression, Regulation, and Coherence in the Frontal Cortex and Schizophrenia](https://doi.org/10.1016/j.neuron.2019.05.013) |
| BrainSeq caudate (`brainseq_caudate`, `gsea_brainseq_caudate`) | Benjamin et al. (2022), *Nature Neuroscience*. [Analysis of the caudate nucleus transcriptome in individuals with schizophrenia highlights effects of antipsychotics and new risk genes](https://doi.org/10.1038/s41593-022-01182-7) |
| PsychENCODE bulk (`gsea_psychencode_bulk`) | Uses the schizophrenia bulk-expression comparison. Gandal et al. (2018), *Science*. [Transcriptome-wide isoform-level dysregulation in ASD, schizophrenia, and bipolar disorder](https://doi.org/10.1126/science.aat8127) |
| Ruzicka cell-type expression (`ruzicka_*` for directional ORA, `gsea_ruzicka_*` for ranked GSEA) | Ruzicka et al. (2024), *Science*. [Single-cell multi-cohort dissection of the schizophrenia transcriptome](https://doi.org/10.1126/science.adg5136) |
| Stertz hiPSC-derived cortical neurons (`stertz2021_hipsc_neurons`, `stertz2021_hipsc_neurons_higher`, `gsea_stertz2021_hipsc_neurons`) | Three panels from a DESeq2 count-data reanalysis. The source article is open access under CC BY 4.0. Stertz et al. (2021), *Neuropsychopharmacology*. [Convergent genomic and pharmacological evidence of PI3K/GSK3 signaling alterations in neurons from schizophrenia patients](https://doi.org/10.1038/s41386-020-00924-0) · [GEO GSE182875](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE182875) · [Reanalysis methods and limitations](docs/STERTZ_2021_HIPSC_NEURONS.md) |

Ruzicka panels retain the source cell annotations. Ast means astrocytes, Oli means oligodendrocytes, OPC means oligodendrocyte precursor cells, Ex means excitatory neurons and In means inhibitory neurons. hiPSC means human induced pluripotent stem cell.

## Vignette examples

- **Artificial ORA.** The starter gene identifiers, pathway memberships and configuration are synthetic teaching inputs provided with the vignette. [Starter files](examples/make_your_own_map/) · [Example verification](examples/make_your_own_map/verification.json)
- **ReHeaT heart failure GSEA.** The example viewer uses published results from Ramirez Flores et al. (2021), *Journal of the American Heart Association*. The converter reformats the published table and the viewer selects pathways for display. The original P values, adjusted P values, ES, NES and leading-edge genes are preserved. The linked Zenodo processed-data archive is licensed under CC BY 4.0. [Consensus Transcriptional Landscape of Human End-Stage Heart Failure](https://doi.org/10.1161/JAHA.120.019667) · [Published ReHeaT results](https://github.com/saezlab/reheat/blob/3af79e23d1ce4245f5fa6c2baf13b1a57d37e0d8/data/GSEA_results.rds) · [Zenodo data archive](https://doi.org/10.5281/zenodo.3797044) · [Walkthrough](docs/MAKE_YOUR_OWN_MAP.md#worked-example-published-heart-failure-gsea) · [Interactive viewer](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/examples/published_gsea/reheat/)

## Pathway and gene-set annotations

| Resource | Use in this repository | Provider citation or terms |
| --- | --- | --- |
| Enrichr | Delivered the frozen human gene-set libraries used by the schizophrenia atlas. | [Kuleshov et al. (2016), Enrichr](https://doi.org/10.1093/nar/gkw377) |
| Gene Ontology (GO) | Atlas library labels GO Biological Process, Cellular Component and Molecular Function 2025. | [GO citation policy and license](https://geneontology.org/docs/go-citation-policy/) |
| Reactome | Atlas library label Reactome Pathways 2024. | [Reactome license](https://reactome.org/license) |
| KEGG | Atlas library label KEGG 2021 Human. KEGG is copyright Kanehisa Laboratories. | [KEGG copyright and terms](https://www.kegg.jp/kegg/legal.html) |
| Molecular Signatures Database (MSigDB) | Source collections used in the published ReHeaT GSEA. The authors downloaded the gene sets in December 2019. “MSigDB Canonical” in the example viewer follows ReHeaT's source grouping. | [MSigDB collections](https://www.gsea-msigdb.org/gsea/msigdb/human/collections.jsp) · [MSigDB license terms](https://www.gsea-msigdb.org/gsea/msigdb_license_terms.jsp) |

The atlas library dates above are Enrichr delivery labels. See the original providers for primary release information. The repository distributes the software, synthetic starter files, derived views and verification records. Complete biological pathway libraries, KEGG pathway diagrams, raw study inputs, individual-level data and GWAS summary-statistics files are obtained separately from their source providers. The project MIT license covers the original software and documentation. Provider terms govern reuse of third-party materials.

## Citing reused maps or results

Cite the map-building software, the relevant study and the annotation providers used. For an atlas figure or result, report the snapshot date, map identifier and analysis type. For a map built with your own data, retain the software version, source versions and saved provenance. The viewer shows shared selected genes or shared leading-edge genes, depending on the analysis. These links describe gene overlap. [Citation guide](docs/CITING.md) · [Viewer guide](docs/VIEWER_GUIDE.md)
