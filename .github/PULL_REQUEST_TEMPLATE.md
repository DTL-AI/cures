<!--
Thanks for contributing a CURE survey administration to this dataset!
Every checklist item below is enforced by CI (tools/validate_administration.py)
or by the curator review. Please do not delete items.
Questions before you start? https://github.com/DTL-AI/cures/discussions
-->

## Description

<!-- What are you contributing, and what should the reviewer know about how it
was collected? One or two sentences is plenty. Not sure something fits? Say so
here and we will figure it out together. -->

## Contribution type

- [ ] New administration (`data/<source>.csv` + `data/<source>.yaml`)
- [ ] Correction to an existing administration
- [ ] Dictionary / vocabulary change (`dictionary/items.json`, `sources.json`)
- [ ] Tooling / portal / docs

## Schema & validation (required for data contributions)

- [ ] CSV columns are exactly `source, section, item, item_key, measure, value, n, note`
- [ ] `source` equals the CSV filename stem
- [ ] Sibling `<source>.yaml` metadata file added (license, instrument, IRB/exemption basis, respondent counts, scale notes)
- [ ] `python tools/validate_administration.py data/<source>.csv` passes locally
      (it checks the CSV; the sibling YAML's required keys are checked in review)
- [ ] Every `(section, item_key)` pair exists in `dictionary/items.json`; new keys proposed here with the instrument wording
- [ ] `n` is a positive integer on every row; means stay within the instrument's response range
- [ ] Aggregates only — no individual-level rows, no respondent identifiers, no respondent free text

## Publication constraints (required for everything public)

- [ ] No course codes from contributing institutions in file names, labels or notes
- [ ] `note` text states the verified measurement design (matched vs unmatched, scale, administration window) — never guessed
- [ ] License token in metadata is exactly `CC-BY-4.0`
- [ ] Third-party raw instruments not redistributed where their license forbids it (linked instead)

## Registry & portal

- [ ] `dictionary/sources.json` entry added (slug, label, description, respondent counts)
- [ ] Portal regenerated (`python tools/build_portal.py`) or left to the portal-bot workflow

## Reviewer use

- [ ] I confirm I hold the rights / ethical basis to publish these aggregates
- [ ] Suggested citation and DOI for the source study included in the YAML metadata

## Timing

The curator reviews pull requests within two weeks; ping yours if it stalls.
Draft pull requests are welcome whenever you want early feedback on a mapping
or an awkward provenance note, before the files are finished.