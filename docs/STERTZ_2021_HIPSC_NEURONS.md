# Stertz hiPSC-derived cortical neurons

Added 1 December 2026. **These maps are a current-version reanalysis of open counts, not an exact reproduction of the paper’s selected-gene table.**

## Study and open data

Stertz et al. (2021), *Convergent genomic and pharmacological evidence of PI3K/GSK3 signaling alterations in neurons from schizophrenia patients*, Neuropsychopharmacology 46:673–682. [Article](https://doi.org/10.1038/s41386-020-00924-0), [open full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC8027596/), [GEO GSE182875](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE182875). hiPSC means human induced pluripotent stem cell. The neuronal cultures contain immature and mature cells; they are not adult brain tissue.

Only the 11 cortical-neuron samples are fitted: six schizophrenia cases and five healthy controls. The deposited NPC, iPSC and LCL samples are not additional neuron replicates. The source-wide expression filter uses all 32 deposited columns, following the supplementary workflow.

## Reanalysis and map construction

Raw HTSeq counts were filtered to genes with more than five reads in at least one deposited sample; chromosome Y was excluded using Ensembl GRCh38 release 83 annotation. This retained 29,490 modelled genes, differing from the paper’s reported 30,500. DESeq2 1.52.0 fitted `~ phenotype`, with an explicit schizophrenia-minus-control contrast, no beta prior and no automatic count replacement. BH correction and DESeq2 independent filtering used alpha 0.05 before restriction to the atlas’s frozen protein-coding identifiers.

ORA selects gene BH FDR < 0.05 and absolute log2 fold change > log2(1.5). Its eligible background contains 15,240 coding genes with finite gene-adjusted results. The combined query has 346 genes (248 higher, 98 lower). The selected source supplement contains 454 genes, but only 337 match the atlas’s frozen coding identifiers; all 337 are recovered in the reanalysis query, alongside nine additional coding genes. The supplement alone is not a full testing universe or GSEA ranking. Its stored test-statistic signs oppose its fold-change signs; the reanalysis checks that signed Wald statistics agree with the new effects.

Ranked GSEA uses all 16,768 coding genes with finite signed Wald statistics, including independently filtered genes without gene-adjusted P values. There is no DEG prefilter. fgsea 1.38.0 uses seed 178, sampleSize 101, nPermSimple 1000, eps 1e-10 and the standard signed score. About 1.04% of ranking statistics are tied; inputs are ordered by descending statistic then gene identifier. Very small estimated P values can reach the recorded 1e-10 floor.

Both routes use the atlas’s existing five frozen libraries, size limits 10–500 and pooled pathway BH families. ORA gives 17 corrected pathways in the combined query, 36 in the higher-expression query and zero in the lower-expression query. GSEA tests 6,313 pathways and gives 1,099 with pathway BH FDR < 0.05. These overlapping pathway counts are not independent findings or a measure of replication.

The public gallery therefore adds **three panels**: combined ORA, higher-expression ORA and signed GSEA. The lower-expression ORA fails the five-corrected-pathway publication rule. Networks retain the existing 100-term cap, module-only display and separate Other significant pathways table. Counts in the gallery describe the full analyses before display filtering. Elliptical focus, exterior pathway labels, shared-gene links, text controls, Auto-fit and PDF export use the current atlas viewer.

## Interpretation limits

**All five controls are female; five of the six cases are male.** Diagnosis and sex are strongly confounded. Most donors belong to a multiplex family. The diagnosis-only analysis does not adjust for sex or relatedness, so it cannot isolate schizophrenia effects, establish inherited genetic causality or serve as independent population replication. Removing chromosome Y does not remove sex-associated expression differences. Treat this as a neuronal-culture expression comparison with these limitations.

Positive GSEA NES indicates higher ranked expression in the case group; negative NES indicates lower expression. ORA is unsigned. Neither establishes pathway activation, treatment response or a causal genetic mechanism. The paper’s PI3K/GSK3 experiments and its original analysis remain distinct from this atlas reanalysis.

The paper’s abstract/methods and figure legend use inconsistent selection wording; the selected supplement has adjusted P < 0.05 and absolute log2 fold change above log2(1.5). The atlas explicitly records its own thresholds rather than asserting exact reproduction.

## Reproducibility

Source file URLs, SHA-256 checksums, aggregate sample audit, reanalysis parameters and analysis checks are in [the study provenance](../provenance/stertz2021_study_checks.json). The complete reusable map builder and generic inputs are described in [Make your own map](MAKE_YOUR_OWN_MAP.md). Download source counts directly from GEO and cite both the original study and the atlas/tool when reusing this extension. Raw donor-level files are not redistributed here.
