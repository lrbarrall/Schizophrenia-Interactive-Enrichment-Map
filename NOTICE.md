# Attribution and third-party notices

Original engine software, viewer adaptations and documentation: copyright 2026 GWAS Pathway Map contributors; MIT license in LICENSE. Project authors: Lorna Barrall and Consuelo Walss-Bass.

These 30 viewers present fixed sets of derived enrichment results. The repository does not distribute the full pathway catalogs, GWAS summary-statistics files, individual-level data or the private project history. Study results and annotation resources retain their original rights and attribution requirements.

- **Trubetskoy et al. (2022).** [Mapping genomic loci implicates genes and synaptic biology in schizophrenia](https://doi.org/10.1038/s41586-022-04434-5). *Nature*. Map label: **Schizophrenia GWAS-prioritized genes**; map identifiers: `schizophrenia_core`.

- **Singh et al. (2022).** [Rare coding variants in ten genes confer substantial risk for schizophrenia](https://doi.org/10.1038/s41586-022-04556-w). *Nature*. Map label: **SCHEMA v2**; map identifiers: `schema_v2`. SCHEMA means Schizophrenia Exome Meta-Analysis. The v2 map uses the separately recorded downloaded release; the paper citation and release provenance are distinct. [SCHEMA release downloads](https://schema.broadinstitute.org/downloads).

- **Dang et al. (2025).** [Gene-level analysis reveals the genetic aetiology and therapeutic targets of schizophrenia](https://doi.org/10.1038/s41562-024-02091-4). *Nature Human Behaviour*. Map label: **Ancestry 2025 PoPS-selected genes**; map identifiers: `ancestry2025_pops`. PoPS means polygenic priority score. The map uses the published PoPS gene selection.

- **Collado-Torres et al. (2019).** [Regional Heterogeneity in Gene Expression, Regulation, and Coherence in the Frontal Cortex and Hippocampus across Development and Schizophrenia](https://doi.org/10.1016/j.neuron.2019.05.013). *Neuron*. Map label: **BrainSeq DLPFC**; map identifiers: `gsea_brainseq_dlpfc`. BrainSeq Phase II; DLPFC means dorsolateral prefrontal cortex.

- **Gandal et al. (2018).** [Transcriptome-wide isoform-level dysregulation in ASD, schizophrenia, and bipolar disorder](https://doi.org/10.1126/science.aat8127). *Science*. Map label: **PsychENCODE bulk**; map identifiers: `gsea_psychencode_bulk`. ASD in the publication title means autism spectrum disorder; the map uses the schizophrenia bulk-expression comparison.

- **Ruzicka et al. (2024).** [Single-cell multi-cohort dissection of the schizophrenia transcriptome](https://doi.org/10.1126/science.adg5136). *Science*. Map label: **Ruzicka cell-type maps**; map identifiers: `ruzicka_*` (ORA), `gsea_ruzicka_*` (GSEA). Identifiers beginning with ruzicka_ denote directional ORA panels; gsea_ruzicka_ denotes ranked GSEA panels. Cell labels retain the source annotations; Ast = astrocytes, Oli = oligodendrocytes, OPC = oligodendrocyte precursor cells, Ex = excitatory neurons, and In = inhibitory neurons.

- **Benjamin et al. (2022).** [Analysis of the caudate nucleus transcriptome in individuals with schizophrenia highlights effects of antipsychotics and new risk genes](https://doi.org/10.1038/s41593-022-01182-7). *Nature Neuroscience*. Map label: **BrainSeq caudate**; map identifiers: `brainseq_caudate`, `gsea_brainseq_caudate`.

- Enrichr: Kuleshov et al., Nucleic Acids Research (2016), https://doi.org/10.1093/nar/gkw377.
- Gene Ontology: https://geneontology.org/docs/go-citation-policy/.
- Reactome: https://reactome.org/license.
- KEGG: copyright Kanehisa Laboratories; https://www.genome.jp/kegg/legal.html. No permission to redistribute a KEGG database or provide an enrichment service is granted by this repository's software license. No KEGG pathway diagrams are reproduced.

The self-contained viewer embeds jsPDF and svg2pdf.js for client-side PDF export. Their bundled license headers are preserved inside the map HTML files. These dependencies retain their own MIT licenses and copyright notices; the project license does not replace them. Requested system fonts are not bundled.

This is a research-results visualization; pathway overlap is not evidence of causal association, effect direction or clinical utility.

## Public engine distribution

The archived engine wheel and matching extracted source are included under `software/`, with their original MIT license. Bundled engine fonts (Noto Sans) retain the SIL Open Font License; font files and license text are preserved together in `software/engine/build_interactive_enrichment_map/assets/vendor/`. jsPDF and svg2pdf.js retain their bundled MIT notices. The public engine package contains no biological pathway catalogue or study dataset. See `software/source_manifest.json` for the wheel and package-file hashes.

## hiPSC-derived neuronal extension — 1 December 2026

Added Stertz et al. (2021), *Convergent genomic and pharmacological evidence of PI3K/GSK3 signaling alterations in neurons from schizophrenia patients* ([DOI](https://doi.org/10.1038/s41386-020-00924-0); GEO GSE182875). Three panels qualify: combined ORA, higher-expression ORA and signed GSEA. These are count-data reanalyses with strong diagnosis/sex confounding and related donors. Read the [study methods and limitations](docs/STERTZ_2021_HIPSC_NEURONS.md). The original article is open access under CC BY 4.0.

## Heart failure GSEA vignette example

The worked example uses derived enrichment results from Ramirez Flores et al. (2021), *Consensus Transcriptional Landscape of Human End-Stage Heart Failure*. The displayed P values, adjusted P values, ES, NES and leading-edge genes come from the ReHeaT author's published results. The processed-data archive is attributed under CC BY 4.0. Gene sets were drawn from MSigDB collections downloaded by the authors in December 2019. The example links to the upstream results and publishes the atlas-filtered interactive display. [Study](https://doi.org/10.1161/JAHA.120.019667) · [ReHeaT source](https://github.com/saezlab/reheat/tree/3af79e23d1ce4245f5fa6c2baf13b1a57d37e0d8/data) · [Processed-data archive](https://doi.org/10.5281/zenodo.3797044) · [MSigDB terms](https://www.gsea-msigdb.org/gsea/msigdb_license_terms.jsp)
