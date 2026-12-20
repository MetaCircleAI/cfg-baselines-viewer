# CFG 2.0 · AGY Paper workbench

[Open the workbench](https://metacircleai.github.io/cfg-baselines-viewer/)

This public repository contains only the viewer. It reads the authorized private corpus directly from the GitHub API using a repository contents read token. The token stays in browser memory for the current page and is sent only to api.github.com. Requests use one pinned commit with no credential forwarding. The viewer checks the index, selected shards and source fingerprints before display.

Browse complete models, components, factories or supporting files. The author view keeps source, graph, generated Python, token order and CPU evidence together for the selected configuration. Training comparisons, feature checks, cross-framework tolerance results and unavailable dependencies have distinct labels. Archived examples remain available. No model code runs in the browser.

The grammar is maintained under grammars/cfg20 in MetaCircleAI/task-infra.
