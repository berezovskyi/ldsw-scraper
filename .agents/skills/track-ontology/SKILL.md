---
name: track-ontology
description: Load when adding, updating, or validating linked-data vocabulary or ontology scraping tasks and their generated RDF archive files.
---

# Track ontology

Use this skill when working with linked-data vocabularies or ontologies in this repository.

- Define each source in `data/tasks.toml` using the existing task types. Choose the task type that matches the source and let the existing scraper generate derived serializations when supported.
- Reuse the existing scraper and RDF handlers. Do not add a vendor-specific client or manually maintain generated serializations.
- The `Scrape latest data` workflow fetches configured tasks and commits changed data back to the current branch. After a pull request is submitted, monitor that workflow and wait for its data commit before considering the archive complete.
- Ask for approval before pushing or submitting a pull request. Do not push automatically.
- Validate the configuration with TOML parsing and the .NET build and tests, then inspect workflow logs and generated files for parse failures or empty output.
