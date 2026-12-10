# Interactive Enrichment Map Builder & Schizophrenia Atlas

Build an interactive map from a selected gene list or existing gene set enrichment analysis (GSEA) results. The repository also hosts a schizophrenia pathway atlas and a worked example using published human heart-failure data. By **Lorna Barrall and Consuelo Walss-Bass**.

| Start here | What you can do |
| --- | --- |
| **[Explore the schizophrenia atlas](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/gallery.html)** | Browse 33 public panels across genetic prioritization, bulk brain expression, cell-type expression and hiPSC-derived cortical neurons. |
| **[Open the ReHeaT heart-failure map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/examples/published_gsea/reheat/)** | Explore a signed GSEA map built from published results. |
| **[Make your own map](docs/MAKE_YOUR_OWN_MAP.md)** | Prepare your inputs, generate a standalone `index.html`, and publish a shareable link with GitHub Pages. |
| [Use the viewer](docs/VIEWER_GUIDE.md) · [Cite the project](docs/CITING.md) | Learn the controls and find software, study and annotation citations. |

## Build with your own data

| Workflow | What you supply | Where to start |
| --- | --- | --- |
| **Over-representation analysis (ORA)** | A selected gene list, the eligible background, full pathway memberships and a configuration file. | [Artificial ORA example and build commands](docs/MAKE_YOUR_OWN_MAP.md#1-obtain-the-build-software) · [Starter files](examples/make_your_own_map/) |
| **Published or precomputed GSEA** | A results table with original probabilities, the correction method and scope, signed ES and NES, set sizes and leading-edge genes. | [ReHeaT walkthrough and TSV specifications](docs/MAKE_YOUR_OWN_MAP.md#worked-example-published-heart-failure-gsea) · [Converter and signed viewer builder](examples/published_gsea/) |

Both workflows use Python 3.9+ and the included **build_interactive_enrichment_map 0.3.1a11** wheel. The ORA workflow uses R and its analysis packages. The ReHeaT example uses base R to convert the published RDS file to TSV. The signed builder reads the prepared TSV using Python and the included atlas viewer code. [Install the public engine](docs/MAKE_YOUR_OWN_MAP.md#1-obtain-the-build-software) · [Wheel and editable source](software/) · [Viewer version and verification notes](docs/VERIFICATION.md)

Open the generated `index.html` locally or upload it to your site's publishing folder. Keep the original results or inputs, settings and saved provenance alongside it. [Publish and share the HTML](docs/MAKE_YOUR_OWN_MAP.md#4-upload-the-html-and-share-a-link)

## Public maps

### Schizophrenia atlas

The **1 December 2026** snapshot contains **33 panels** (17 ORA and 16 GSEA). Atlas inclusion requires at least five pathways at within-analysis BH FDR < 0.05 in the full results. Each network displays up to 100 module-connected terms. The **Other significant pathways** tab lists corrected pathways outside qualifying modules. [Atlas inventory and counts](docs/ATLAS.md) · [Biological findings](docs/BIOLOGICAL_FINDINGS.md) · [Study and annotation attribution](NOTICE.md)

### ReHeaT heart-failure example

The worked example preserves the published GSEA statistics and leading-edge genes. It opens in **Exploratory context** with **74 pathways, 185 links and nine groups**. Zero pathways passed pooled BH q < 0.05 across 5,998 tests. Search for `NABA_CORE_MATRISOME` to inspect its signed score and shared genes. [Open the example](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/examples/published_gsea/reheat/) · [Build provenance](examples/published_gsea/reheat/provenance.json) · [Original study](https://doi.org/10.1161/JAHA.120.019667)

### Viewer features

Select a module or pathway to focus it, hover to highlight connections, search for pathways or genes, and adjust label size and zoom. Toggle shared-gene labels, download the current view as a PDF, or export the **Other significant pathways** table as TSV. To browse the atlas offline, extract the repository ZIP and open `gallery.html`. [Viewer guide](docs/VIEWER_GUIDE.md) · [Download repository ZIP](https://github.com/lrbarrall/Schizophrenia-Interactive-Enrichment-Map/archive/refs/heads/main.zip)

## Repository contents

| Location | Contents |
| --- | --- |
| [`docs/`](docs/) | Build walkthroughs, atlas inventory, viewer guide, findings, study methods and verification notes. |
| [`maps/`](maps/), [`index.html`](index.html), [`gallery.html`](gallery.html) | Standalone schizophrenia atlas viewers and gallery. |
| [`software/`](software/) | Public wheel, editable engine source, release checks and bundled component notices. |
| [`examples/`](examples/) | Artificial ORA inputs and R dependency setup, plus the ReHeaT converter, signed builder and example HTML. |
| [`provenance/`](provenance/), [`public_maps.json`](public_maps.json) | Atlas snapshot records, verification and the machine-readable map catalog. |
| [`NOTICE.md`](NOTICE.md), [`LICENSE`](LICENSE), [`CITATION.cff`](CITATION.cff) | Software licensing, third-party attribution and citation metadata. |

## Cite and reuse

Barrall, L., & Walss-Bass, C. (2026). *build_interactive_enrichment_map* (Version 0.3.1a11) [Computer software]. Cite the relevant source studies, gene-set providers and analysis packages when reusing results. Original software is MIT licensed. Third-party resources retain their own terms. [Citation instructions and BibTeX](docs/CITING.md) · [Attribution and third-party notices](NOTICE.md)
