# Contributing to PT056

Thank you for contributing to the PT056 research project.

## Before making changes

- Coordinate changes with the project team.
- Check the existing README and documentation before adding or changing analysis.
- Keep analysis reproducible and explain the purpose of each substantial change.
- Use clear file names and descriptive commit messages.

## Data protection

- Do not commit restricted datasets, participant-level records, direct identifiers, credentials, access tokens, or confidential material.
- Keep raw and restricted data outside Git.
- Commit only data that the project team is authorised to redistribute.
- Prefer aggregate outputs, and check that tables and figures cannot identify participants before publishing them.

## Code and notebooks

- Use relative paths or clearly documented configuration rather than machine-specific absolute paths.
- Record important preprocessing steps, exclusions, feature selections, model settings, and random seeds.
- Keep notebooks organised, with explanations for key analysis steps.
- Move reusable functionality into Python modules when appropriate.
- Do not report results that cannot be reproduced from the documented workflow.

## Research integrity

- Do not invent variable definitions, sample sizes, statistical results, or methodological details.
- Verify variable meanings against the official codebook.
- Distinguish exploratory findings from confirmatory conclusions.
- Document limitations and unresolved issues.

## Pull requests and review

Before merging a change, review the diff, check that no restricted data or secrets are included, and confirm that the README or methodology documentation is updated when the workflow changes.
