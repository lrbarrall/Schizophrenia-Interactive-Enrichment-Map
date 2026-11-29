# Public map viewer guide

[Open the 11-map public gallery](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/gallery.html), or use the [original schizophrenia map](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/). No login is required. Each map has a self-contained HTML file. Download and extract the repository ZIP, then open gallery.html for offline use.

## Inspect the results

Use **Evidence view** to switch between FDR-supported results and exploratory context. A nominal exploratory pathway is not corrected support. Click a module heading to focus that group, or click a pathway to open its direct connections. Hover highlights connected pathways. Click blank background, Return to modules or Escape to return to the overview.

Use **Gene labels** to show the full shared-gene lists. Lists wrap according to measured connection length, and spoke labels use staggered radial positions. Dense maps can still have overlapping labels. Search locates a pathway or exact gene identifier.

**Text size (fit-limited)** accepts requested scales from 100% to 800%; pathway icons scale with the text, and background boxes grow to fit. When Auto-fit is selected, it stays selected as text size changes, and the whole current selection is refitted inside the viewing box. Auto-fit may reduce the apparent enlargement to retain the complete view. Turn Auto-fit off or use +/− when you prefer a larger, scrollable view.


## Export and interpret

**Download current view as PDF** exports the scientific diagram with its current selection, visible gene labels, text scaling and enabled analysis layers. It does not include the HTML-only logo or designer credit.

Module colours identify groups within a view; they are not significance or effect-size scales. Module headings are representative pathway names, not summaries of every member. ORA maps use unsigned pathway evidence for marker fill. GSEA maps use signed NES: negative/red indicates enrichment toward lower schizophrenia expression and positive/green toward higher expression. NES is not pathway log₂ fold change or pathway activation. GSEA links use shared leading-edge genes, and its connected display groups are not Louvain stable cores. Shared-gene links show annotation overlap, not fold change, risk direction, physical interaction or independent genetic effects. Optional coassignment layers describe conditional algorithmic stability, not biological probability.

Only the 11 selected viewers in the gallery are publicly hosted. The full SOBP project and unselected maps remain private. These pages provide fixed results presentations, not a new enrichment-analysis backend. The original schizophrenia root URL is preserved for existing abstract links. Numerical, file-identity and syntax checks passed; browser interaction and PDF-export testing of the current interface remain pending.

Module overviews place each frozen group in its own space, following the original schizophrenia GWAS map. Within-module positions use deterministic spring placement; display distance and module shape do not represent biological effect size or independent evidence. Clicking a pathway still opens its circle of connections.

Visible pathway labels, module headings and shared-gene labels use a joint collision guard based on measured screen rectangles, including rotated text. Labels can move outward when space is tight; full text is retained. The guard also runs immediately before PDF capture.

Auto-fit uses the visible diagram bounds with small margins. Separated-module overviews repack their rows and columns to match the panel proportions on resize; focused views keep their connection layout. Manual zoom and the text-size controls remain available.

Hover highlights the pathway, its direct neighbours and their connecting edges while keeping label hit targets and the camera stationary. An enlarged pointer-transparent preview uses the actual rendered pathway-label position; leaving the pathway restores the current selection or overview.

Selecting a dense module opens a label-aware pathway layout sized to the viewing panel. Each pathway icon and its full label have their own space; the arrangement adapts to panel width, text size and spacing. This changes presentation coordinates only, preserving the module, pathways, connections and enrichment results.

Pathways use label-aware elliptical rows matched to the panel, in overview and module focus. The +/− buttons zoom the entire drawing, so text and icons enlarge together; manual zoom holds the fitted bounds fixed. The text-size slider still honours Auto-fit, so fitting a complete dense map can limit apparent text enlargement. Use + for a closer, scrollable view.

The full-map fit takes priority over requested text magnification. The text control separately reports the requested percentage and the measured fitted pathway-label font size in screen pixels; 800% requested does not promise eightfold on-screen enlargement. Auto-fit keeps the entire view inside the panel.
