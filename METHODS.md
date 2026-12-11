# How the directory was assembled

This directory is a starting point for people who want to examine research with computational tools. It is curated rather than comprehensive. We did not conduct a systematic review, and the number of entries should not be read as a measure of how much work exists in any area.

## Scope and selection

We began with systems discussed in the accompanying Perspective and searched for their original papers, project websites and developer repositories. We also looked for related work on statistical reporting, image integrity, scientific claims, computational reproduction and benchmarks for evaluating such systems. The first round of curation ended on 22 Nov 2026.

An entry had to have an identifiable source and a clear role in evaluating, verifying, reproducing, synthesizing or improving research. We left candidates out when we could not establish what the named system was or find enough primary documentation to describe it responsibly. Those leads, with reasons for holding them back, are recorded in `data/candidates_reviewed.csv`.

We use six broad categories: statistical and methodological checking; research integrity and publication screening; agentic meta-research; scientific claim and manuscript verification; computational reproducibility and executable research; and evaluation benchmarks. A resource may fit more than one category. The CSV assigns its principal use so that readers can filter the directory. We include a small amount of supporting infrastructure, such as publication-status metadata, when it is directly useful for checking the scientific record. General chatbots, ordinary literature-search platforms and systems concerned only with making new discoveries are outside the present scope.

## What the labels mean

The entries do different kinds of work. A conventional automated tool may recalculate a reported statistic or flag a pattern in an image. An AI-assisted tool produces an assessment for a person to review. We use *agentic* for systems that coordinate several steps or tools in pursuit of a research-evaluation task. Reproduction initiatives organize attempts to check published work; benchmarks provide tasks and scores for testing systems. A benchmark should not be mistaken for a tool that checks a paper on a user's behalf.

These are practical descriptions of current functions, not a ranking of sophistication. In particular, an agentic label does not mean that a system can make reliable, independent judgments across all aspects of a study. The autonomous AI meta-scientist described in the Perspective remains a proposed direction.

## Sources and evidence

For each included entry, we consulted at least one original publication, official project page or developer repository. The dataset gives the relevant links, a short account of evaluation evidence and a limitation that matters for use or interpretation. The `evidence_class` field distinguishes a peer-reviewed paper from a preprint, project documentation or a developer's own description. A peer-reviewed paper about a system is evidence that it was studied; it does not validate every feature or establish that the system is now publicly available. We report commercial capabilities cautiously when the available account comes from the provider.

The date in `last_verified` records when an entry was reviewed for this release. It is not a guarantee that its website, code or access conditions remain unchanged. We did not independently reproduce performance results or complete a live check of every link in this candidate version. Where access or evaluation could not be established, the dataset says so rather than filling the gap by inference.

## Corrections and updates

Please open an issue or pull request if a link fails, an entry is inaccurate, or new evaluation evidence becomes available. Include the entry ID, the proposed correction and a primary source where possible. A maintainer can then check the source, revise the CSV and record the change in `CHANGELOG.md`. Automated link checks may help identify pages that have moved, but they cannot determine whether a scientific claim is sound.

Inclusion in the directory is not an endorsement. A flag from any listed system is a reason to examine the underlying evidence, not a finding of error or misconduct. Consequential judgments require human review and an opportunity to correct or challenge the assessment.
