# Repository agent instructions

## Sources and ontology archiving

- Start from the canonical source and preserve its version and definitions. Do not invent, normalize, or silently correct ontology terms, statements, or punctuation.
- Do not change the C# implementation or the archival principles unless a bug is explicitly identified and approved. Reuse the existing task types and RDF handlers.
- When an ontology is not available at its namespace URL, obtain the most canonical available source. If the source is Markdown or fragmented statements, remove only the source-formatting wrappers and Markdown escapes; use the canonical source to resolve malformed fragments rather than guessing.
- Validate the resulting RDF before archiving it. A parser result alone does not establish that the graph is non-empty or semantically correct.
- Place archived files at the path produced by `GetOutputPath`: `data/<first character of task.path>/<task.path>`. Choose `task.path` to reflect the vocabulary namespace and avoid collisions with other archived vocabularies.
- When an archive should later update from its intended publication URL, add a `conneg` entry in `data/tasks.toml` using that URL without a URI fragment. Existing files are left untouched when fetching fails, the response is HTML, or RDF parsing fails; this is not a substitute for validating the downloaded content.
- Validate TOML, run the .NET tests, and inspect generated files for parse failures or empty graphs. Ask for approval before pushing or submitting a pull request.
