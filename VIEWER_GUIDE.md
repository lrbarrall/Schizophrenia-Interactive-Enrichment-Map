# Viewer guide

Open [the public gallery](https://lrbarrall.github.io/Schizophrenia-Interactive-Enrichment-Map/gallery.html) and choose a study. The original schizophrenia map keeps its original public URL.

## Choose an evidence view

**FDR-supported results** shows corrected pathways in connected modules of at least three terms. **Exploratory context** shows nominally selected terms that belong to qualifying modules; each retained term has at least two connections within its module. Neither network displays more than 100 pathways. Empty networks are valid outputs.

**Other significant pathways** lists corrected terms outside the displayed modules. These can be isolated terms or small groups below the module minimum. This is a display category, not evidence of statistical independence. Full corrected pathways beyond the network cap are not automatically included in this table if they belong to larger modules in the full analysis.

Use the third view's search box to find a pathway or gene. Expand a Genes cell to see the complete list. Download table (TSV) exports all its rows with nominal P, adjusted P/q, hits, genes, native NES when available, and the exclusion reason. No exploratory-only terms appear in this view.

## Explore pathways and modules

Click on a pathway to explore its connections. Click a module heading to isolate its members and internal connections. Hover highlights a pathway, its direct neighbours and their connecting edges; hit targets and the camera stay fixed. Blank background, Escape or Return to modules restores the overview. Module colours identify membership; module-heading leader lines are omitted.

## Text, fit and zoom

The **Label size** slider grows labels relative to fixed gaps; icons and headings grow more moderately. Its readout gives the fitted pathway-label font size in pixels. Auto-fit stays selected during slider changes and keeps the complete current view inside the viewing box. Dense maps impose a maximum readable size; the control no longer promises an eightfold on-screen enlargement.

The **+** button enlarges the drawing and text together, switching to manual zoom without recalculating the fit away. Use Fit or select Auto-fit to return to the complete view. The layout adapts elliptical pathway rows to the panel proportions.

## Genes and optional analysis overlays

Use Gene labels or the G shortcut to display complete shared-gene lists. Search finds pathways or exact gene identifiers. Optional analysis overlays remain off until selected and provide short explanations. Stability frequencies describe the specified analysis rather than biological probabilities.

## Export and offline use

Download current view as PDF captures the current network view, including module, pathway and gene-focused interactions. The third evidence view exports a TSV table. Download the repository ZIP and open gallery.html to browse offline, or open an individual extracted map HTML. No login or internet connection is required for the self-contained files; external pathway-record links require internet access.

## Interpret the evidence

ORA displays selected-gene overlap; GSEA displays native signed NES and leading-edge overlap. NES is not pathway fold change or activation. Connections do not establish independent genetic effects. Display filtering does not change the underlying enrichment P values, correction family or source gene statistics. Library, cohort and selection differences prevent a power ranking from corrected-pathway counts.

Numerical tests, handler simulations and syntax checks are reported separately from browser interaction and PDF-export testing. The expanded 30-map release checks both network-view counts, pathway focus, complete gene labels, lateral ordering, measured text overlap, Auto-fit, the Other significant pathways table and native PDF export. See public_release_checks.json for the tested files and states. Earlier interface reports separately cover hover, resizing, manual zoom and label-size limits. These checks do not establish biological validation or exhaustive usability. The full research project, raw inputs and unselected viewers remain private.

## Elliptical pathway focus

Click a pathway to explore its connections in an ellipse that follows the viewing panel proportions. Gene labels wrap complete names along their own connections; the layout reserves space around the central pathway and outer labels. Labels no longer move into detached blocks outside the network. Auto-fit stays selected during label-size changes; the displayed pixel readout reflects the space available. Manual zoom enlarges the drawing. Resizing replans the ellipse, hover keeps the camera fixed, and PDF export uses the same layout. Analysis statistics and the three evidence views are unchanged.

### Gene lists on lateral spokes

Pathway focus assigns neighbours with the most shared genes to the most lateral spokes of the ellipse. Gene counts refer to the shared genes actually listed on each connection to the selected pathway. Ties use gene-list text length and a stable pathway identifier. Placement stays consistent when gene labels are toggled. This is a readability rule, not a measure of significance or biological distance.

## Public inclusion threshold

The public gallery includes every active ORA and GSEA panel with at least five pathways at within-analysis BH FDR < 0.05 in its full results. Selection precedes the display cap and module filtering. There are 30 public panels: 15 ORA and 15 GSEA. The 56 active panels below this cutoff, the full manuscript, raw inputs and archived sensitivity panels remain private. The original schizophrenia URL is preserved. ORA and GSEA, including directional expression panels, qualify separately. A map can qualify with five full corrected pathways while displaying fewer than five module terms.


## Exterior pathway labels in module views

Pathway-name boxes are repelled beyond their own module hull, with leaders back to their pathway markers. Complete shared-gene lists take placement priority and stay on their own connections. The planner tries several positions along each connection and jointly resolves crossings in small modules. Small focused modules use an ellipse matched to the viewing panel. Auto-fit and current-view PDF export include the exterior labels. Dense modules can still have collisions between gene lists; selecting a pathway reduces the visible connections. Analysis membership and statistics are unchanged.

The 30 November module-label check covers the largest corrected module in each public viewer, with additional SCHEMA text-size, portrait and PDF checks. See `module_label_priority_checks.json` in the public repository or `provenance/module_label_priority_checks.json` in the research project for exact scope and remaining dense gene-label conflicts.


For biological interpretation of the corrected map results, see [convergent and divergent findings](BIOLOGICAL_FINDINGS.md). Layout checks and biological evidence are evaluated separately.


## Hover label visibility

Auto-fit reserves room for the 30% hover enlargement. A hover preview is scaled down only when required to show its complete name, then kept inside the visible map during collision handling, including manual zoom and panning. The camera, pathway positions and hover targets remain stationary during highlighting. Exact tested states are recorded in hover_label_bounds_checks.json in the public repository, or provenance/hover_label_bounds_checks.json in the research project.

## Make your own map

See the [short construction vignette](MAKE_YOUR_OWN_MAP.md) to install the publicly included engine wheel or editable source and build a map from your own data. It covers required inputs, Python/R setup, a tested artificial example, ORA/GSEA differences and study-specific gallery rendering.
