# CFG 2.0 · AGY Paper workbench

[Open the workbench](https://metacircleai.github.io/cfg-baselines-viewer/)

This public repository contains only the viewer. It reads the authorized private corpus directly from the GitHub API using a repository contents read token. The token stays in browser memory for the current page and is sent only to api.github.com. After sign-in the viewer verifies a small search catalogue and the opening configuration. Selecting another entry loads the matching record, with larger graph slices and external implementations fetched on demand. The browser checks the repository identity, release version and file fingerprints. Data is pinned to one corpus revision per session. It stays in page memory and is discarded when the page is closed. Reopen the workbench to use a new release.

Browse complete models, components, factories or supporting files. The author view keeps source, graph, generated Python, token order and CPU evidence together for the selected configuration. Training comparisons, feature checks, cross-framework tolerance results and unavailable dependencies have distinct labels. Archived examples remain available. No model code runs in the browser.

The grammar is maintained under grammars/cfg20 in MetaCircleAI/task-infra.

The left pane displays the compiler's decision tree. L2 opens required structural slots and L3 calls carry only parameters. Open an implementation to inspect its internal graph. The execution pane retains the original edges. The token view uses the stored protocol rows, with no line separator following a closing pop. Visual wrapping and indentation do not consume symbols.

Select a call to inspect its parameters and source lines. The viewer distinguishes exact Motif calls from groups inferred from repeated layers. Where a verified alternative exists, switch between the original and compact forms to compare their symbols, shared definitions and prediction spans. The original source stays available.

The library displays the compiler's current interface level. A closed call is L3 even when its implementation contains branches. The original Context remains available for replay, including any historical labels.
