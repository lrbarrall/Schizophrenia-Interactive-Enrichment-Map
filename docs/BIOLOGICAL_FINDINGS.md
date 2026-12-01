# Convergent and divergent schizophrenia pathway findings

The current public maps support functional convergence of schizophrenia genetic risk on synaptic organization and signaling. Expression differences involve related synaptic components in several cortical neuronal populations, alongside translation, mitochondrial RNA processing, stress-response and glial programs that vary by cell type and brain region.

This is a descriptive synthesis of the 30 public panels, revised 30 November 2026. Genetic-risk maps and postmortem expression maps represent different evidence. The comparisons below use pathway q < 0.05 in each original analysis, including the **Other significant pathways** tables. They do not use nominal exploratory pathways as confirmed findings. The [machine-readable evidence](https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map/blob/main/biological_findings_evidence.json) records exact terms, native statistics, map URLs and public HTML hashes.

## Synaptic convergence across genetic inputs

The [GWAS-prioritized map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/) includes Protein-protein Interactions at Synapses (q = 0.003265), Synapse Organization (q = 0.003826) and Glutamatergic Synapse (q = 0.03296). The [SCHEMA v2 map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/schema_v2/index.html) includes Modulation of Chemical Synaptic Transmission (q = 0.0001915), Regulation of Trans-Synaptic Signaling (q = 0.0005984) and Postsynaptic Membrane Organization (q = 0.01758).

These findings support involvement of synaptic assembly, organization and communication. Each genetic map has five corrected terms, but their corrected pathway identifiers have **zero exact overlap**. Related gene families contribute different members: DLGAP2 and NLGN4X in GWAS versus DLGAP3 and NLGN2 in SCHEMA v2. Functional agreement therefore coexists with different molecular contributors. It does not establish identical variant effects, a uniform loss of function or independent replication.

The [PoPS map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ancestry2025_pops/index.html) adds neuronal-development, axon-guidance and postsynaptic annotations. PoPS uses functional annotations in prioritization; its much larger enrichment count is not independent validation or evidence of more biological mechanisms. Development-related annotations do not establish when the observed disease process begins.

## Synaptic convergence with cortical neuronal expression

Postsynaptic Density is corrected in lower-expression ORA panels for six public neuronal annotations: Ex-L2, Ex-L23, Ex-L3, Ex-L45_LRRK1, Ex-L6_CC_SEMA3A and Ex-L6b_SEMA3D. Ex-L2 and Ex-L23 have q = 0.0001528 and q = 0.0002522. Ex-L23 also includes Neurexins and Neuroligins (q = 0.01500) and Protein-protein Interactions at Synapses (q = 0.01845).

This is functional alignment between genetic-risk annotations and decreased expression of synaptic components in selected cortical neuronal populations. It does not directly measure synapse number, physiological signaling or mediation of a genetic effect. [Ex-L2 lower expression](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ruzicka_Ex-L2_lower/index.html) and [Ex-L23 lower expression](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ruzicka_Ex-L23_lower/index.html) retain the underlying gene lists.

## Recurring translation-related expression differences

Corrected negative Translation enrichment occurs in seven public GSEA populations: Ex-L4_MYLK, Ex-L56_CC_NTNG2, Ex-L5b_HTR2C, In-PV_Basket, In-PV_Chandelier, oligodendrocytes and oligodendrocyte precursor cells. In [Ex-L56_CC_NTNG2](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ex-L56_CC_NTNG2/index.html), Cytoplasmic Translation has NES = -2.281 and q = 4.776e-08; the leading Ribosome annotation has NES = -2.298 at the same q. The [oligodendrocyte map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Oli/index.html) shows related negative translation and mitochondrial-membrane expression signatures.

This is a recurring transcript-level pattern across neuronal and glial annotations. Related terms reuse genes, so multiple translation nodes are not separate confirmations. These findings do not measure protein-synthesis rates or establish an inherited translation defect.

## Different programs within the same neuronal annotation

| Cell annotation | Lower-expression corrected findings | Higher-expression corrected findings |
| --- | --- | --- |
| Ex-L23 | Postsynaptic Density; Neurexins and Neuroligins | Mitochondrial RNA processing and stability; FASTK-family annotation q = 1.694e-11 |
| Ex-L6b_SEMA3D | Dendrite; Postsynaptic Density | HSF1 Activation, q = 0.0007987; unfolded-protein response and chaperone-related terms |

Mitochondrial RNA processing is also prominent in Ex-L45_MET higher expression, with the FASTK-family annotation at q = 9.760e-14. The paired results favor selective changes in cellular programs over a uniform direction of molecular change. Compensation, contributing pathology and downstream responses remain possible explanations; none is distinguished experimentally by these maps. See [Ex-L23 higher expression](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ruzicka_Ex-L23_higher/index.html) and [SEMA3D higher expression](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/ruzicka_Ex-L6b_SEMA3D_higher/index.html).

## Regional and glial differences

[Caudate GSEA](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_brainseq_caudate/index.html) includes positive Chemical Synaptic Transmission enrichment (NES = 1.919; q = 9.145e-05) and negative mRNA Splicing - Major Pathway enrichment (NES = -2.009; q = 3.174e-05). Its positive ranked synaptic signal contrasts descriptively with enrichment among decreased cortical neuronal genes. Different tests, cell mixtures, tissue regions and treatment effects prevent interpretation as a formal regional interaction.

[Astrocyte GSEA](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/maps/gsea_ruzicka_Ast/index.html) instead emphasizes GPCR signaling, extracellular matrix, adhesion and inflammatory-response annotations. Signaling by GPCR has NES = 1.816 and q = 0.0002399; Regulation of Inflammatory Response has NES = 1.900 and q = 0.002500. These findings support a distinct glial expression context without establishing that astrocytes initiate disease or that inflammation is uniformly increased across brain tissues.

## Scope of the conclusions

The strongest defensible interpretation is synaptic functional convergence of genetic risk, accompanied by cell- and region-specific expression changes. A gene-set NES describes its position in an expression ranking; it is not pathway activation, physiological excitation or inhibition, or an indication of treatment direction. Disease-named annotations such as Parkinson disease or infection pathways reflect shared gene sets and do not diagnose those diseases.

The 30 public panels were selected because each has at least five full-analysis corrected pathways. They comprise 15 ORA and 15 GSEA panels, with repeated analyses from the same source studies. Correction is within each panel rather than across all studies and cell types. Shared cohorts, correlated gene sets, annotation-informed selection and publication filtering limit claims of replication or comparative strength. Absence from the public gallery is not evidence that a cell type is unaffected. The evidence file covers publicly displayed corrected terms; it does not reconstruct terms omitted solely by the top-100 cap. No formal pathway-overlap significance test, region-by-diagnosis interaction or causal mediation analysis was performed for this synthesis.

The full source titles and map abbreviations are documented in the repository's [study attribution](https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map/blob/main/NOTICE.md). Principal references are Trubetskoy et al., *Mapping genomic loci implicates genes and synaptic biology in schizophrenia* (Nature, 2022); Singh et al., *Rare coding variants in ten genes confer substantial risk for schizophrenia* (Nature, 2022), with the SCHEMA v2 download distinguished from the original paper; Ruzicka et al., *Single-cell multi-cohort dissection of the schizophrenia transcriptome* (Science, 2024); and Benjamin et al., *Analysis of the caudate nucleus transcriptome in individuals with schizophrenia highlights effects of antipsychotics and new risk genes* (Nature Neuroscience, 2022).

## Atlas illustration

<img width="3600" height="3000" alt="image" src="https://github.com/user-attachments/assets/0425fd57-14ce-4c82-9d2f-e3b0cf46b8bd" />

## Subsequent neuronal extension

The synthesis above describes the preceding atlas freeze. Three Stertz hiPSC-derived neuronal reanalysis panels were added on 1 December 2026. They are not incorporated into claims of population-level genetic convergence: diagnosis is strongly confounded with sex and donors are related. See [study methods and limitations](STERTZ_2021_HIPSC_NEURONS.md).
