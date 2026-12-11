# Contributing to the directory

The first version of this directory was curated by Yefeng Yang. We hope it will become a community-driven resource, and we invite everyone interested in improving scientific research to contribute. You can suggest tools we have missed, correct an entry, report a changed access route, or share new evidence about how well a system works. Small corrections are just as valuable as new entries.

## Suggest a resource

Please open a GitHub issue and include the resource's name, its official website or repository, and an original paper or technical description if one exists. Briefly explain what it does for the evaluation, verification, reproduction, synthesis or improvement of research. It also helps to tell us who can use it, whether the code or service is available, and what is known about its accuracy or limitations. A tool does not need to be open source to be considered, but its purpose and source must be clear enough for us to describe it responsibly.

If a resource is still at the proposal stage, or we cannot establish its identity or function, we may add it to `data/candidates_reviewed.csv` while seeking further information.

## Correct an entry

For a factual correction, please give the entry ID from `data/tools.csv`, identify the field that needs changing, and link to the source supporting the new wording. We also welcome reports of broken links, changed access conditions, discontinued projects and newly published evaluations. A short explanation is enough; you do not need to rewrite the whole entry.

## Submit a pull request

If you prefer to make the change yourself, edit `data/tools.csv` and explain your sources in the pull request. Please keep descriptions concise, distinguish demonstrated results from developer claims, and include a meaningful limitation. For a new entry, choose a stable ID and complete the required fields described in `CODEBOOK.md`. You can record a lead that needs more checking in `data/candidates_reviewed.csv`.

From the repository's top-level folder, run `Rscript R/render_site.R` to validate the CSV and build the website. The rendered pages in `docs/` are generated from the source files; please edit `site/*.Rmd` for page text rather than changing the HTML directly. A maintainer will review the evidence, make any needed edits and record accepted changes in `CHANGELOG.md`.

## A note on research integrity

Listing a screening tool does not endorse every finding it produces. Automated flags can be false or depend on context. Please do not use an issue or pull request to accuse a named researcher of misconduct. Questions about a particular paper should be handled through an appropriate editorial or institutional process, with human review and an opportunity to respond.
