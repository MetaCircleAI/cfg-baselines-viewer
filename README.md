# CFG 2.0 · AGY Paper

[Open the workbench](https://metacircleai.github.io/cfg-baselines-viewer/)

This public site contains the renderer alone. The model library, code and receipts stay in MetaCircleAI/cfg-baselines-1197. An authorized viewer needs a GitHub token with read access to the private repository contents. The page sends it only to api.github.com and does not persist it.

The browser checks the payload against the private manifest and displays compiler-exported graphs, source ranges, Context manifests and token streams. Runtime examples, comparisons with author code and archived records have separate labels. No model executes in the browser.

The author view switches between a baseline and a tested edit. The JSON view displays both sides of each compiler-exported change, with line numbers. Selecting an affected node also shows the relevant change below the diagram. Each variant carries its own CPU evidence. The import view places generated candidates alongside the original source and links them to their Context. Model-specific names and code come only from the authenticated dataset.

The grammar is maintained under grammars/cfg20 in MetaCircleAI/task-infra.

A statically extracted fixed input check is shown separately from the candidate when available. Both files can be copied individually. The private data bundle binds each file to its own SHA-256.
