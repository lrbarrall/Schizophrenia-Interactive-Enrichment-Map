# Interactive Enrichment Map Builder & Schizophrenia Atlas

Create interactive enrichment maps from a gene list or existing GSEA results, or explore the current schizophrenia pathway atlas. By **Lorna Barrall and Consuelo Walss-Bass**.

| Start here | What you can do |
| --- | --- |
| **[Explore the atlas](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/gallery.html)** | Browse 33 public maps: 17 ORA and 16 GSEA panels. No installation required. |
| **[Make your own map](docs/MAKE_YOUR_OWN_MAP.md)** | Build the artificial ORA example or follow the worked heart failure GSEA example. |
| [Use the viewer](docs/VIEWER_GUIDE.md) | Explore modules, connections and genes; adjust text/zoom; export PDF or TSV. |
| [Cite the tool](docs/CITING.md) | Software citation, BibTeX and atlas/data attribution. |

## Build with your own data

The MIT-licensed **build_interactive_enrichment_map 0.3.1a11** engine and editable source are included. Python 3.9+ and R are required; no private repository access is needed.

```sh
python -m venv .venv
# macOS/Linux; Windows PowerShell: .venv\Scripts\Activate.ps1
source .venv/bin/activate
python -m pip install software/build_interactive_enrichment_map-0.3.1a11-py3-none-any.whl
```

Continue with the [vignette](docs/MAKE_YOUR_OWN_MAP.md) to install R packages, prepare selected genes, eligible background and pathway memberships, and run the build. [Artificial starter files](examples/make_your_own_map/) and [editable source](software/engine/) are provided. The output is a self-contained interactive HTML map, with SVG, full results and provenance. The archived engine and the dated atlas have different interface revisions; see [version notes](docs/VERIFICATION.md).

## Current atlas

The **1 December 2026** snapshot includes all qualifying panels with at least five full-analysis pathways at within-analysis BH FDR < 0.05. Each network shows at most 100 module-connected terms; corrected outsiders have a separate table. Publication and display filtering do not alter enrichment statistics.

[Map inventory and counts](docs/ATLAS.md) · [Convergent and divergent findings](docs/BIOLOGICAL_FINDINGS.md) · [Study and annotation attribution](NOTICE.md) · [Verification](docs/VERIFICATION.md)

[Download the repository ZIP](https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map/archive/refs/heads/main.zip), extract it and open `gallery.html` to browse offline. Existing map URLs remain valid.

## Cite

Barrall, L., & Walss-Bass, C. (2026). *build_interactive_enrichment_map* (Version 0.3.1a11) [Computer software]. https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map

Use **Cite this repository** or [citation instructions](docs/CITING.md). Also cite the original studies, pathway databases and analysis packages used.

## Repository contents

- `docs/` — atlas inventory, viewer guide, findings, construction vignette and citation instructions.
- `maps/`, `index.html`, `gallery.html` — current standalone atlas viewers and gallery.
- `software/` — installable engine, editable source, licenses, hashes and release checks.
- `examples/` — artificial inputs, configuration and pinned R dependency setup.
- `provenance/`, `public_maps.json` — current atlas evidence, verification and map catalog.

Original software is [MIT licensed](LICENSE); bundled dependencies and study/annotation resources retain their [own notices](NOTICE.md). Full biological libraries, raw study inputs, the manuscript and private repository history are not distributed here.

## hiPSC-derived neuronal extension — 1 December 2026

Added Stertz et al. (2021), *Convergent genomic and pharmacological evidence of PI3K/GSK3 signaling alterations in neurons from schizophrenia patients* ([DOI](https://doi.org/10.1038/s41386-020-00924-0); GEO GSE182875). Three panels qualify: combined ORA, higher-expression ORA and signed GSEA. These are count-data reanalyses with strong diagnosis/sex confounding and related donors. Read the [study methods and limitations](docs/STERTZ_2021_HIPSC_NEURONS.md). The original article is open access under CC BY 4.0.
