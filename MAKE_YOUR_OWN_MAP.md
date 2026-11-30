# Make your own interactive enrichment map

This vignette builds a small gene-list **over-representation analysis (ORA)** map, then explains how it relates to the [schizophrenia viewer](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/index.html). Start with the [artificial example files](examples/make_your_own_map/), then substitute your own genes and versioned pathway annotations.

## 1. Obtain the build software

The analysis engine is **build_interactive_enrichment_map 0.3.1a11**, a Python package that calls R. It is not an R package installed with `install.packages()`. The public gallery contains finished viewers; cloning it alone does not install the engine or reproduce the latest study interface.

The engine currently requires access to the authors' [private software repository](https://github.com/lrbarrall/Interactive-Genomics-Enrichment-Map) or an author-provided wheel. Authorized study collaborators can find `software/build_interactive_enrichment_map-0.3.1a11-py3-none-any.whl` in the [research project](https://github.com/lrbarrall/SOBP-Schizophrenia-Pathway-Comparison). These links require permission; there is no public package-download link in this gallery. Obtain the wheel before running the example below.

Install Python 3.9 or later and R, with `Rscript` on your PATH. The study used R 4.6.1. Download/extract this public repository, open a terminal in its root folder, and run:

```sh
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell instead: .venv\Scripts\Activate.ps1
python -m pip install /path/to/build_interactive_enrichment_map-0.3.1a11-py3-none-any.whl
Rscript --vanilla examples/make_your_own_map/install_dependencies.R examples/make_your_own_map/dependencies.dcf .Rlib-map
```

Replace `/path/to/…whl` with the wheel's actual location. The R installer restores the study versions of `data.table` (1.18.4), `igraph` (2.3.3), `jsonlite` (2.0.0), and their listed dependencies. It does not install R itself. Alternatively, for a new analysis using current packages, run `install.packages(c("data.table", "igraph", "jsonlite"))` in R and record `sessionInfo()`; this does not reproduce the pinned study environment. See the [official igraph documentation](https://cran.r-project.org/web/packages/igraph/index.html).

## 2. Prepare four input files

| File | Contents |
| --- | --- |
| `query.txt` | Selected genes, one unique identifier per line; no header. |
| `background.txt` | All genes eligible to be selected in the experiment, one per line; no header. Include every query gene. |
| `sets.tsv` | Complete pathway membership table, including nonsignificant/zero-hit pathways. |
| `config.json` | Analysis thresholds, graph rules and random seed. |

Use the same species and identifier namespace throughout; identifiers are case sensitive. Map identifiers and resolve duplicates before building. For expression ORA, the background is the tested eligible genes, not only significant genes. Declare how you selected the query, including direction where relevant. The artificial files use G001–G300 and require no biological data download.

`sets.tsv` has this tab-separated header:

```text
uid	source	term_id	term	source_url	genes
```

Give every pathway a unique `uid`; separate its member genes with semicolons. `source_url` may be blank. Obtain annotations from the appropriate GO, Reactome, KEGG or other provider; record species, release/download date, source URL and file checksum. The gallery used frozen Enrichr-delivered GO BP/CC/MF 2025, Reactome 2024 and KEGG 2021 Human libraries. Those delivery labels do not guarantee primary database release dates. Complete biological libraries are not included here; their reuse terms apply separately.

## 3. Build and inspect the example

With the virtual environment active, run from the repository root:

```sh
python -m build_interactive_enrichment_map build \
  --query examples/make_your_own_map/query.txt \
  --background examples/make_your_own_map/background.txt \
  --sets examples/make_your_own_map/sets.tsv \
  --config examples/make_your_own_map/config.json \
  --r-library .Rlib-map \
  --study "My enrichment map" \
  --out my_map
```

The backslashes continue a command in macOS/Linux shells; in PowerShell put the command on one line. `my_map` must not already exist. Double-click `my_map/index.html` to view the map offline.

The supplied settings test pathways with 10–500 background genes, use pathway BH FDR < 0.05, and select exploratory terms at nominal P < 0.01 with at least three query hits. Edges require at least two shared query genes and hit-set Jaccard ≥ 0.15. Minimum module size is three; within-source redundancy Jaccard is 0.5; source caps are disabled. Repeated clustering uses 500 runs, seed 149 and consensus cutoff 0.8. These are study choices, not universal biological thresholds. ORA uses a one-sided hypergeometric test and pooled BH over all size-eligible pathways, including zero-hit terms.

Check `tables/all_terms.tsv`: the artificial example should contain twelve tests, nine with P ≈ 0.001540236 and q ≈ 0.002053648. Its evidence graphs contain nine links and three three-term groups. Then replace the three data files with your own and choose a fresh output directory. The [recorded example check](examples/make_your_own_map/verification.json) includes input hashes, exact expected values and an offline browser smoke check; it used an existing R library matching the pins, rather than testing a fresh CRAN install.

Keep `inputs/`, `tables/`, `provenance.json`, `analysis.log`, `community.log` and `timings.json` with the viewer. `map_data.json` stores the network; `map.svg` and `context.svg` provide static views. The HTML offers interactive focus, hover and current-view PDF export without an R server.

## 4. Match the current gallery interface

The gallery adds study-specific rendering to the engine output. The wheel alone produces the engine viewer. Exact current-gallery reconstruction also needs these files from the private research project:

| Stage | Study files |
| --- | --- |
| ORA generation | `scripts/build_genetic_maps.py`, `build_expression_maps.py`, `build_ruzicka_directional_maps.py`, `build_caudate_map.py`, `build_pops_map.py`; per-analysis query, background and configuration |
| Display selection | `scripts/apply_display_limit.py`, `display_graph.py`, `module_evidence_views.py` and its JavaScript |
| Layout and interactions | `scripts/module_overview_layout.py`, `module_palette.py`, `gene_label_spacing.py`, `text_size_800.py`, `readable_text_zoom.py` and their local Python/JavaScript dependencies, including the collision, ellipse, Auto-fit and hover helpers |
| Publication | `scripts/prepare_public_gallery.py`, `catalog.json`, `sensitivity_catalog.json` and the generated `display_maps/` |

Use the complete project checkout rather than copying individual helpers: imports and adjacent JavaScript assets are required. Its [atlas reproduction guide](https://github.com/lrbarrall/SOBP-Schizophrenia-Pathway-Comparison/blob/main/docs/reproduce_atlas.md) records the build order. For the existing study atlas, `python scripts/apply_display_limit.py` applies ORA display revisions; `python scripts/prepare_public_gallery.py` prepares the public gallery. These are atlas commands, not commands that automatically discover an arbitrary new `my_map` folder. A new analysis must first be registered in the project catalog and connected to its full analysis output.

Current gallery rules retain at most 100 pathways per network after full testing/correction, show qualifying modules only, and list corrected outsiders under **Other significant pathways**. Exploratory outsiders are omitted. Elliptical focus, lateral placement of larger gene lists, exterior pathway labels, hover bounds and persistent Auto-fit are display features; they do not recalculate enrichment. The [viewer guide](VIEWER_GUIDE.md) describes their operation and limits.

## Optional: ranked GSEA instead of a selected gene list

Use all retained tested genes with a signed ranking statistic (for example, a model t statistic), one unique gene per row. Do not prefilter to significant genes. Install [fgsea through Bioconductor](https://bioconductor.org/packages/release/bioc/html/fgsea.html):

```r
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("fgsea")
```

For the exact study version, use `scripts/install_gsea_dependencies.R` (fgsea 1.38.0, Bioconductor 3.23), `scripts/run_ranked_gsea.R` and `scripts/build_gsea_maps.py` in the research project, with its ranking manifest and complete libraries. Current Bioconductor installation may select a different version. The study saves every tested pathway's P, pooled BH q, ES, NES and leading-edge genes before display selection. Its GSEA renderer preserves native probabilities, uses leading-edge overlap for edges and signed NES colours. The ORA command above does not run GSEA, and the engine's generic import command alone does not add this study-specific NES presentation.

## Share your map

Share the generated HTML, or host `index.html` with GitHub Pages for a public interactive link. Opening HTML in GitHub's file browser displays source; Pages serves the viewer. Retain the input versions, configuration, software versions, full test table and checksums for reproducibility. Attribute the studies and annotation providers used. Shared-gene links represent membership overlap; they do not establish physical interactions, direction or independent genetic effects.
