# Pull Request

## Summary

What changed and why?

If current guidance could be materially affected, summarize its updates and any
material reasons checked guidance still applies. Identify the owner of any
separate material update and any interim limits on reliance.

## Changelog

Propose a concise repository-release changelog summary with supporting references,
or briefly explain why the change is not notable. Follow the
[changelog guidance](../CONTRIBUTING.md#changelog).

## Scope / Boundary Impact

Did this change alter template scope, conceptual boundaries, applicability, or repository structure?

## Template Editions

For each changed `standard.md`, declare `template-id: old → new` and explain the meaning/citable-identity or editorial classification. For new templates declare `1.0`; for renames/moves identify old/current paths and the carried edition. Otherwise confirm editions are unchanged (or identify the initial baseline labeling).

For an edition-only correction, identify the earlier misclassified transition and explain why it was misclassified. Use ``Edition correction: `template-id` at `<full-transition-commit-sha>` `` on its own line in a commit message body. The PR body is reviewer context, not the machine-authoritative declaration. Retain the declaration in the resulting squash commit message, including when manually editing that message; see [CONTRIBUTING.md](../CONTRIBUTING.md#edition-validation).

## External Evidence

Did any cited external claim change? If yes, confirm that the source was reverified.

## Adoption Impact

Adoption impact:

- No
- Yes
- Unclear

If yes or unclear, briefly explain what organizations that adopted an earlier revision should review. This repository does not push or synchronize changes downstream.

## Validation

Confirm that the full pre-commit composition and `git diff --check` passed, that changed validation includes positive and injected-defect evidence, and that any required manual evidence review was completed. For repo-template source/reconciliation work, record the upstream target SHA, dispositions of applicable upstream changes reviewed, correspondence evidence, and applicable installed host-configuration verification under [MAINTAINING.md](../MAINTAINING.md#repo-template-reconciliation). This evidence prompt does not apply to unrelated changes.

For quality-tooling changes, distinguish correctness changes from formatting-only
changes, record AST/value correspondence and verify both normative Prettier
exclusions with unchanged standard bytes and editions.
