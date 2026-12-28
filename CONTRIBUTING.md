# Contributing

Keep contributions bounded to a concrete or imminent need that is high-confidence, proportionate, and within the repository's current responsibility, or to a concrete defect. Use [MAINTAINING.md](MAINTAINING.md) for the maintainer review criteria, [NAMING.md](NAMING.md) for template identity and titles, and [CATALOG.md](CATALOG.md) to check current ownership and boundaries.

## Branch names and pull request titles

Use a conventional type prefix that describes the work for new contribution branches and pull request titles. Use the same type for the branch and its pull request:

| Type       | Work                                                         | Branch example                   | Pull request title example               |
| ---------- | ------------------------------------------------------------ | -------------------------------- | ---------------------------------------- |
| `feat`     | New or extended functionality or normative requirements      | `feat/execution-path-rules`      | `feat: extend execution-path rules`      |
| `fix`      | Corrections to defects                                       | `fix/broken-catalog-link`        | `fix: correct broken catalog link`       |
| `docs`     | Documentation and guidance changes                           | `docs/contribution-naming`       | `docs: document contribution naming`     |
| `chore`    | Repository maintenance or configuration                      | `chore/update-validation-config` | `chore: update validation configuration` |
| `refactor` | Restructuring without changing behavior or normative meaning | `refactor/validator-helpers`     | `refactor: simplify validator helpers`   |

Format branch names as `<type>/<short-kebab-case-description>` and pull request titles as `<type>: <concise description>`. Choose the type from the substance of the change; a normative requirement change is not merely documentation work because it is written in Markdown.

Use GitHub issue-closing relationships only when merging the PR completes the
issue's substantive requirements. Use a non-closing reference when material
post-merge obligations remain. Routine synchronization and branch housekeeping
alone do not defer an otherwise complete issue.

When a change could materially affect current guidance on setup, contribution,
validation, security reporting, adoption, or publication, compare the affected
guidance with the candidate. Correct inaccurate instructions, examples, and claims
in the same change where ownership and authority permit. Record the updates and
any material reason for keeping checked guidance as written in the PR. If a
material update belongs elsewhere, identify its owner and any interim limits on
reliance.

## Addition decisions

Apply the repository-wide [addition-decision model](README.md#design-principle) before adding templates, repository structure, metadata, validation, automation, taxonomy, or related machinery.

## New template

```text
identify a concrete or imminent reusable need
    ↓
check whether an existing template already owns the subject
    ↓
apply NAMING.md
    ↓
author against standards-authoring
    ↓
separate external facts from synthesized rules
    ↓
initialize the template README edition at 1.0
    ↓
update CATALOG.md
    ↓
update repository structure snapshot if needed
    ↓
run tests and validation
    ↓
submit a reviewable change
```

A subject does not earn a template merely because an external standards body covers it. General applicability is the default unless the protected consequence genuinely depends on a narrower domain. Do not annex neighboring conceptual territory for completeness. Apply the addition decision model before creating new metadata, taxonomy, validation, automation, or tooling.

Author normative documents against the [`standards-authoring`](templates/standards-authoring/) template and follow the repository structure in [README.md](README.md).

### Catalog entries

Repository validation reads entries from the single `Templates` section in
[CATALOG.md](CATALOG.md). Preserve its subject and suite hierarchy and the
backticked stable-ID headings that identify template entries. Catalog grouping
supports discovery; it does not establish authority, adoption dependencies,
or shared lifecycle.

## Existing template revision

```text
identify concrete defect or need
    ↓
open or reference an issue/proposal when warranted
    ↓
modify the canonical template and assign its next edition in the same PR
    ↓
review scope, boundaries, and normative calibration
    ↓
reverify affected external claims
    ↓
run tests and validation
    ↓
submit for review
```

Keep the change within the template's established responsibility unless the proposal explicitly justifies a scope correction. Reverify any external claim or citation affected by the revision.

## Changelog

[CHANGELOG.md](CHANGELOG.md) summarizes notable repository releases using
[Common Changelog](https://common-changelog.org/) for format. This convention
covers the changelog only; the branch and PR naming rules above still apply.

For each PR, retain a concise proposed changelog summary with supporting
references in its description, or briefly explain why the change is not notable.
Capture material consumer impact while context is fresh. Reviewers check that
this summary describes the final change. Template additions and material content
changes, adoption-support changes, and meaningful validation or release-procedure
changes warrant consideration; routine dependency updates and trivial edits
usually do not. A PR need not produce a changelog entry.

Common Changelog states that changes must reference relevant commits, while its
own examples also show pull-request references. Standards Templates interprets
those examples as permitting a pull request to serve as the durable change
reference when a same-PR change's eventual canonical squash commit does not yet
exist.

When the canonical published commit already exists, cite that commit and include
the associated PR where useful. When the changelog entry ships in the same PR as
the current change, use the PR as the durable reference. That PR reference is
final; do not later supplement or replace it merely because the canonical squash
commit becomes available. Do not cite the pre-squash candidate commit: it will
not belong to canonical `main` history under this repository's squash-only model.

Keep repository release versions distinct from template editions. Where material,
identify normative template changes, editorial clarification, repository
maintenance, and catalog or adoption-support changes using the reviewed evidence.
The changelog is a concise historical interpretation: template READMEs own
editions, [CATALOG.md](CATALOG.md) owns discovery, [ADOPTION.md](ADOPTION.md) owns
adoption guidance, and exact source path/SHA and adoption records retain their
provenance responsibilities. Git, PRs, issues, and GitHub Releases remain the
sources of detailed history, decisions, and publication evidence. Do not add
per-template changelogs or source-pin/adoption ledgers. Publication of this library
does not adopt or update an organization's independently governed standards.

Keep pending summaries in PR descriptions. Changelog and release-note drafts
prepared before selecting the publication date stay undated in PR descriptions
or external preparation records. Do not add an `Unreleased` section, invent a
version or date, or place new work under a published version. Once the dated
release section has been added, include further notable changes to that release
in the same PR that introduces them. Maintainers curate the retained summaries
and verify the whole delta during
[release preparation](MAINTAINING.md#tag-preparation-and-publication).

The initial history from `v1.0.0` through `v1.2.1` was backfilled from retained
release notes, publication timestamps, tags, diffs, and merged PRs; the entries
were not written contemporaneously. These entries describe Standards Templates.
Organizations adopting individual templates retain their own history and adoption
records; they do not inherit this repository's releases as their own history.

## Validation

Install Python 3.12 or later, Git, and Node.js 24.22.1 or a later Node 24 release
(including npm), then set up the validation tools. This Node baseline applies to
repository development tooling, not to organizations adopting the standards:

```sh
npm ci --ignore-scripts
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements-dev.txt
```

Activate the environment, or put its executable directory first on PATH, before
running the checks. The system-language standards, edition and Python test hooks
invoke `python3` from PATH. Confirm `python3 --version` reports Python 3.12 or
later in the shell that runs pre-commit. Invoking the venv's pre-commit by
absolute path does not select the interpreter used by those hooks.

On Windows, create the environment with `py -3.12 -m venv .venv` and use
`.venv\Scripts\python.exe` and `.venv\Scripts\pre-commit.exe` for setup and
invocation. Ensure `python3` on PATH resolves to the supported interpreter
for the system hooks. Initial dependency and hook installation needs network
access. Required link checking is offline. CI runs the same pre-commit
composition, with Python 3.12 on PATH and exactly Node 24.22.1.

Stage intended new files so native hooks include them, then run:

```sh
.venv/bin/pre-commit run --all-files --show-diff-on-failure
git diff --check
```

The standards-specific validator and tests use standard-library Python and can
run independently:

```sh
python3 scripts/validate_local.py
python3 scripts/check_template_editions.py
python3 -m unittest discover -s tests
```

The domain validator checks template structure, stable IDs and edition metadata, catalog membership
and title agreement, declared local requirement schemes and references in
`standard.md` files, and obvious uppercase BCP 14 keyword near misses. Input and
runtime failures prevent success.

Automated checks do not establish normative strength, applicability, conceptual
boundaries, citation correctness, external evidence, legal interpretation, or
prose quality. Requirement references outside template `standard.md` files and
semantic cross-standard dependency correctness remain outside automated domain
validation.

The pre-commit runner is pinned in `requirements-dev.txt`. npm installs the exact
validation dependencies from `package-lock.json` using `npm ci --ignore-scripts`.
The root npm graph owns Markdownlint, ESLint and Prettier for their hooks and tests.
Pre-commit owns pinned Ruff, actionlint, syntax and hygiene hooks;
there is no separate CI-only validation path. Review hook autofixes and rerun.
Neither green checks nor provenance confer permission to merge or publish.

When changing a workflow job/check name, check source, or trigger coverage,
reconcile the corresponding live required-check configuration and host protection
in the same scoped change. Preserve `Repository validation` from GitHub Actions
(app `15368` on github.com), its coverage of every PR without path filters, and
the repository's squash-only publication protection. Verify both successful check
production and the persisted/effective host rules; repository files alone do not
establish enforcement. Use the upstream
[host-protection guidance](https://github.com/jamesreimer/repo-template/blob/f4f5ad18546d5dbcb8574a2ca05ccea55991ce6b/rulesets/README.md)
at its immutable source revision, and retain installed-setting evidence under [reconciliation evidence](MAINTAINING.md#repo-template-reconciliation).
For authorized host changes, preserve additional local protections and stop on
concurrent changes or verification failure. This guidance does not authorize
settings changes or waive separately required review or publication authority.

After intentionally adding, removing, or moving paths, regenerate the reviewed
snapshot before validation:

```sh
node tools/check-repository-policy.mjs --write-snapshot
```

Ordinary validation never writes the snapshot. The inventory contains tracked
and unignored files, including untracked additions, with deterministic ordering.
Missing tracked files fail closed; stage intended removals before regeneration.

The package engine and root `.npmrc` enforce Node `>=24.22.1 <25` during
installation, allowing later compatible Node 24 patches. CI pins Node 24.22.1;
later local execution uses `node` on PATH, so keep a supported version selected
while running checks. No per-invocation runtime guard or separate Markdownlint
Node environment is installed.

The staged Markdown hook and whole-repository Markdown check resolve the same
repository-root `node_modules/markdownlint-cli2` executable. Both use the CLI's
`:filename` literal marker; parent or global packages are not substitutes for
`npm ci --ignore-scripts`. Pre-commit retains staged-file selection, batching,
and unstaged-change stashing. Rule tests use this same root installation.

Inline Markdownlint configuration comments, including enable/disable directives
and rule exceptions, are intentionally ignored with `noInlineConfig: true`.
No existing tracked Markdown depended on these directives when this protection
was adopted. Correct authoring defects or propose a reviewed configuration change
instead of adding inline exceptions. This removes the Markdown comment
configuration parsing route; it does not prevent nested executable CLI2 option
files or all TOML configuration parsing, and does not replace patched packages.

The locked `markdownlint` dependency used by Markdownlint CLI2 matches
`frontMatter` expressions with RE2JS. See [package-lock.json](package-lock.json)
for the exact versions. This narrows the previously supported JavaScript `RegExp`
syntax: custom patterns using lookahead can throw `RE2JSSyntaxException` and need
supported no-lookahead equivalents. Verify custom patterns before updating;
the repository's root defaults do not configure custom `frontMatter`. The
real-CLI regression checks a supported custom opener, skipped metadata, genuine
heading errors outside metadata, and source preservation.

### JavaScript correctness and formatting

ESLint checks JavaScript tooling (`.js`, `.cjs`, `.mjs`). Prettier checks those
files plus JSON/JSONC, YAML/YML and Markdown without writing changes. Both staged
hooks invoke the installed root package binaries directly with a `--` filename
separator, preserving literal names, selection, batching and stash restoration.

Prettier preserves prose wrapping and does not format embedded code. Both
`.prettierignore` and the hook exclusion protect `templates/*/standard.md`;
normative documents remain covered by Markdownlint, link, domain and edition
checks. The lockfile, digest-pinned link contract and YAML stream fixture also
have exact exclusions. Template READMEs and other documentation remain checked.

Resolve formatting findings individually, inspect the diff and verify parsed
AST/value equivalence when changing tooling or structured data. Do not run bulk
write formatting: a formatter can repair an unclosed Markdown fence and hide an
authoring defect. Prettier's generic `--write` suggestion is not permission to
apply it blindly to Markdown; resolve authoring errors, especially unclosed
fences, first. Normative changes require their own authorized edition review.
The root `.prettierrc.json` and `.prettierignore` have exact naming exceptions and
UTF-8/final-newline checks; nested or lookalike configs gain no naming exception.

### Edition validation

Every `standard.md` change requires an exact next edition transition in its README in the same PR. Follow [MAINTAINING.md](MAINTAINING.md#template-editions) for semantic classification, initialization, corrections, and lineage. Declare the transition in the PR for human assessment; README-only and other non-content changes leave editions unchanged.

V1 in `validate_local.py` checks exactly one well-formed edition paragraph immediately after the stable ID. V2 in `check_template_editions.py` checks content/edition transitions, initialization, and exact-content rename carry-over over tracked plus unignored candidate files, including unstaged new templates. Stage intended removals; missing tracked input fails closed. Neither check decides whether changed content is meaning-affecting or editorial.

Local V2 uses the merge-base of `HEAD` and `origin/main`; fetch before validating. An explicit `--base <revision>` is available for reproducing a comparison locally. CI validates its event and checked-out commit: PR merge candidates use the first parent, verified against supplied PR base metadata and the head parent; head checkouts require the supplied base to match their merge-base. Pushes use the valid `before` revision and check each intervening first-parent state, so multiple independently merged transitions do not look like one skipped increment. Missing, shallow, stale, unrelated, or ambiguous base/history context fails closed. CI does not fall back to local base selection.

For a correction, identify the misclassified editorial transition's full commit SHA with this declaration on its own line in a commit message body:

```text
Edition correction: `template-id` at `<full-transition-commit-sha>`
```

Before committing, local validation accepts the same declaration in the `TEMPLATE_EDITION_CORRECTIONS` environment variable. Once committed it reads declarations from the branch commit messages. CI PR validation reads the candidate commit messages between the validated PR base and head; push validation reads the resulting squash commit message. The PR body may explain the correction for reviewers but is not the machine-authoritative declaration. The declaration must survive into the squash commit message; do not remove it when manually editing that message during publication. The declaration is evidence for the bounded correction, not permission to skip any content or numerical rule. Reviewers verify the historical transition was semantically misclassified. No persistent per-template correction metadata is added.

## Validator architecture

[`repo-template`](https://github.com/jamesreimer/repo-template) owns generic
repository mechanics; Standards Templates owns repository-specific policy and
standards-domain semantics. Local adaptations are legitimate and do not transfer
generic ownership. Use [the maintenance procedure](MAINTAINING.md#repo-template-reconciliation)
for deliberate upstream reconciliation and its PR evidence.

| Responsibility                                                                            | Ownership and current surfaces                                                                                                                                                                                                        |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Aggregate local/CI composition                                                            | Generic mechanics from repo-template with local integration in `.pre-commit-config.yaml` and `.github/workflows/validate.yml`                                                                                                         |
| Syntax, hygiene, authoring, links/fragments, workflows; consumer-owned Python/TOML checks | Generic repo-template mechanics with local Ruff/TOML retention for real Python sources; `tools/check-links.mjs`, `tools/link-frontmatter.mjs`, `markdownlint-rules/`, link/authoring regression suites, and native tool configuration |
| JavaScript correctness and check-only formatting                                          | Upstream-owned generic ESLint/Prettier mechanics with local integration in `.pre-commit-config.yaml`, `eslint.config.mjs`, `.prettierrc.json` and quality tests                                                                       |
| Normative template formatting exclusions                                                  | Standards Templates-owned edition protection for `templates/*/standard.md` in `.prettierignore` and the Prettier hook exclusion                                                                                                       |
| Standards-domain structure, IDs, catalog/title agreement, requirements, BCP 14 spelling   | Local standard-library Python `scripts/validate_local.py` and `tests/test_validate_local.py`                                                                                                                                          |
| Template edition transitions and comparison-base evidence                                 | Local standard-library Python `scripts/check_template_editions.py` and its tests                                                                                                                                                      |
| Repository policies lacking an adequate upstream implementation                           | Temporary local `tools/check-repository-policy.mjs` and `tests/repository-policy.test.mjs`                                                                                                                                            |
| Whole-repository Markdown selection, heading and destination policy                       | Temporary local `tools/check-repository-markdown.mjs` and `tests/repository-markdown-selection.test.mjs`, using the maintained AST                                                                                                    |
| Preservation across the aggregate validation composition                                  | Temporary local `tests/validation-composition.test.mjs`                                                                                                                                                                               |

### Temporary controls and retirement

The temporary controls maintain these protected outcomes:

- The policy guard preserves required roots, scoped naming and the README basename
  convention, snapshot integrity, selected UTF-8/final-newline checks, rejection of
  junk and credential-shaped filenames, and metadata-first rejection of all symlinks.
- The Markdown guard preserves tracked plus unignored selection, cross-file
  effects, repository headings, destination containment and inventory membership
  through maintained AST parsing.
- The composition tests preserve aggregate fail-fast ordering and native YAML
  multi-document behavior.

Standards Templates maintains these bounded controls until an upstream/native
replacement satisfies the same protected outcomes, or legitimate authority
explicitly retires a policy. Re-evaluate them during repo-template reconciliation;
compare behavior and positive/injected-defect evidence before retiring a control.
Do not synchronize them automatically, turn them into a generic framework, or
move standards semantics into them. They use the existing tooling stack without
adding a separate runtime or dependency.

Evaluate generic defects at their owning upstream source and deliberately
reconcile qualified corrections. Do not rebuild a generic validator, custom
Markdown parser, fragment resolver, or extension framework. A standards-domain
check belongs in the independent Python validator and must remain testable
without Node or pre-commit.

### Selection and safety

The first hook performs a metadata-only pass over inventory paths and ancestors,
rejecting every symlink before any validation input is read. `fail_fast: true`
prevents later content hooks after that failure. This protects validation input
reads, not pre-commit's bootstrap read of its own configuration. Independent
policy, Markdown, and domain entry points also inspect metadata before content.

Native hooks retain tracked/staged selection. Additional always-run checks read
the full tracked plus unignored inventory, preserving new-document and cross-file
or deletion effects even when a referring document is unchanged. Ignored-only
link targets are not repository destinations. Required root files, scoped names,
UTF-8 and final-newline selection, junk and credential-shaped filenames, and the
snapshot are enforced separately from native syntax and private-key checks.

Repository Markdown requires its first heading to be H1 and exactly one H1 when
headings exist; no-heading documents remain allowed. Local repository-absolute
and escaping destinations are rejected. The maintained AST supplies links,
images and definitions; Linkinator alone checks fragments, with Markdownlint
rule MD051 disabled. Synthetic link-regression
fixtures exercise the generic contract without repository heading policy.

Directory destinations use `tools/check-links.mjs` with native listings enabled.
Existing inventoried directories need no index document; missing ones fail.
Real `index.html` fragments are checked. Generated listings have no native
fragment-validation contract; link explicitly to a Markdown or HTML file when
that validation is required. Successful link validation also requires exact requested initial-file attestation.
Some legal filenames have URL/glob meanings that Linkinator cannot scan literally;
those selections fail closed instead of claiming success. See the
[link regression contract](tests/link-validation/README.md) for the covered limits.
External HTTP/HTTPS is skipped, including redirects
leaving Linkinator's serving origin. YAML streams use the native multi-document
syntax option. Validation preserves source bytes except explicit native hook
formatting/hygiene fixes, which must be reviewed.

### Scoped naming

| Scope                                                      | Convention                          |
| ---------------------------------------------------------- | ----------------------------------- |
| `.github/`, `.githooks/`, `.vscode/`                       | Owning tool conventions             |
| `scripts/*.py`, `tests/*.py`                               | Lowercase snake_case                |
| File basename `README.md` at any depth                     | Conventional documentation basename |
| `templates/*/standard.md`                                  | Fixed template-owned document       |
| Established root documents and explicit tool configuration | Existing named exceptions           |
| Other files and directory components                       | Lowercase kebab-case                |

The README exception does not exempt its ancestors, siblings, or unrelated
uppercase basenames such as nested `NOTES.md`, `CHANGELOG.md`, or `SECURITY.md`.
The fixed policy lives in the temporary policy guard.

### Optional commit hooks

Run `.venv/bin/pre-commit install` to opt in. If an older checkout has a
repository-local `core.hooksPath=.githooks`, inspect
`git config --show-origin --get-all core.hooksPath` and remove only that obsolete
local setting before installation. Preserve unrelated hook owners and
higher-precedence settings. Validation and CI do not change Git configuration.
Commit hooks do not replace the full all-files command before a PR.

### Maintenance and evidence

Dependabot covers Actions, pip, and npm weekly. Update hook revisions with
`.venv/bin/pre-commit autoupdate --freeze`, reviewing revisions and compatibility.
Keep the Markdownlint hook and rule tests on the same root npm graph. Update dependency pins
and lock together; retain the effective-renderer startup probe rather than
assuming a hoisted Marked identity. Run `npm audit` and the complete suite.

When validation changes, exercise valid and injected-invalid cases in isolated
Git repositories. Preserve the domain tests, released link/authoring tests,
repository-policy/selection tests, and composition tests. The composition suite
verifies actual pre-commit fail-fast behavior and native YAML stream handling.
Manually review affected external claims and governing semantics as described in
[MAINTAINING.md](MAINTAINING.md); automated checks do not establish those facts.

### Reviewing Dependabot pull requests

Review open Dependabot PRs when triaging open issues and before preparing a
release. Find them with
`repo:jamesreimer/standards-templates is:pr is:open author:app/dependabot`.

The `routine-tooling` group combines minor and patch npm version updates for
the [explicit package list](.github/dependabot.yml), including Prettier and
selected parsers. Markdownlint CLI2, Linkinator, major updates, security-update
proposals, and unlisted packages remain outside the group. Ordinary version
updates can still contain security fixes.

Apply the repository's normal checks, review, and merge authorization. Routine
updates can be handled in their own PRs, with a brief reason when closing one.
Use an existing issue or open a categorized issue when work needs a durable
record beyond the PR, such as a security finding without a usable fix, a
deliberate deferral, or an update requiring further changes. A security issue
stays open until its own completion criteria are met.
