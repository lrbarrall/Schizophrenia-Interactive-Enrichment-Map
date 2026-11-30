# Citing the tool and atlas

## Map-building software

If you use the software to construct, explore or export a map, please cite:

> Barrall, L., & Walss-Bass, C. (2026). *build_interactive_enrichment_map* (Version 0.3.1a11) [Computer software]. https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map

```bibtex
@software{Barrall_WalssBass_2026_EnrichmentMap,
  author = {Barrall, Lorna and Walss-Bass, Consuelo},
  title = {build_interactive_enrichment_map},
  version = {0.3.1a11},
  year = {2026},
  url = {https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map}
}
```

Use the repository's **Cite this repository** control for machine-generated citation formats. The metadata is in [CITATION.cff](../CITATION.cff). This is a software citation; no journal publication or DOI is asserted.

In Methods, report the engine version, repository commit, selected-gene rule, eligible background, identifier namespace, library versions, full correction family, graph thresholds and random-seed settings. The saved configuration and provenance should accompany the results. For example:

> Interactive enrichment maps were generated with build_interactive_enrichment_map v0.3.1a11 (Barrall and Walss-Bass, 2026). Analysis inputs, pathway-library versions, parameters and software provenance were retained with each map.

Replace or extend this sentence to describe the analysis actually performed. Engine defaults and study choices are not interchangeable.

## Schizophrenia atlas

If you reuse the published atlas, its results or figures, also identify the **Schizophrenia Genomics Interactive Enrichment Map Atlas, snapshot 30 November 2026**, by Lorna Barrall and Consuelo Walss-Bass, link to the [public gallery](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/gallery.html), and report the map identifier(s), analysis type and repository commit/access date. The atlas snapshot includes display adaptations beyond the archived engine version.

Cite the original studies that supplied the reused evidence and the GO, Reactome, KEGG/Enrichr or other annotations used. Full study titles, map abbreviations and provider notices are in [NOTICE.md](../NOTICE.md). Cite `fgsea` or other analysis packages when used; R's `citation("fgsea")` and `citation("igraph")` provide package citations for the installed versions. Software attribution does not replace data-source attribution or grant database redistribution rights.

Original software remains MIT licensed. Citation is requested as scholarly attribution; the MIT license terms remain in [LICENSE](../LICENSE).
