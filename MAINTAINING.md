# Maintaining the Template Library

## Purpose

This document describes how this repository is maintained. It records the maintainer review path for new templates and material changes. [CONTRIBUTING.md](CONTRIBUTING.md) defines the contributor path and refers here for maintenance standards.

## Maintenance principles

Maintain a coherent library whose growth is justified by demonstrated need rather than constrained by size or driven by speculative expansion.

Apply the repository-wide [addition-decision model](README.md#design-principle) when considering templates, repository structure, metadata, validation, automation, taxonomy, or related machinery.

Reusable documents may acknowledge domain-specific implementations or sibling standards, but do not present one domain's answer as the universal answer.

Reusable standards should remain actor-neutral unless the governed subject itself inherently depends on a particular class of actor. Unless the governed subject inherently depends on a particular class of actor, a reusable template must remain fully usable by an organization that uses no AI agents. Agent-specific guidance may layer stricter or more detailed behavior above that human-usable baseline, but must not redefine the template's underlying governance or make agent-specific mechanics a condition of conformance unless the governed subject inherently depends on that actor class. Agent-specific behavior, assignments, product/model mappings, and workflow mechanics belong in that agent-oriented layer when the underlying requirement remains meaningful without them.

Repository work state belongs in Issues. Settled repository guidance belongs in the appropriate canonical document. Reusable normative requirements belong in a template only after the subject and its boundary have been justified.

## Evaluating a proposed template

Before creating a template:

1. identify the concrete problem and the consequence a normative document would protect against;
2. determine whether the problem belongs in an existing template or repository-level guidance;
3. test whether the proposed subject has a coherent center of consequence;
4. check whether the proposal would split one subject by noun or annex a neighboring subject;
5. confirm that the need is concrete or imminent, confidence is high, and a reusable template is a proportionate response rather than an Issue, example, named trigger, or deferred question.

Do not create a template merely because an external framework has a standard on the subject, a mature project commonly has one, or prior practice makes expansion convenient.

## Naming and authoring

For a justified template:

1. choose the stable template ID and human-facing title using [NAMING.md](NAMING.md);
2. author and calibrate the normative document against [`standards-authoring`](templates/standards-authoring/);
3. distinguish external facts from conventions synthesized by the template;
4. preserve boundaries with sibling templates and use cross-references without duplicating their requirements;
5. keep the adjacent template `README.md` focused on purpose, adoption considerations, and boundaries;
6. retain a bounded subject-specific adoption review in the adjacent `README.md` that defers to root [ADOPTION.md](ADOPTION.md) for the universal review and adds only authority, conflict, migration, and validation questions peculiar to the subject;
7. keep that subject-specific review distinct from likely organization-specific review points, which identify legitimate adaptation choices rather than pre-adoption safety checks;
8. initialize its README template edition at `1.0`, following the edition rules below;
9. add the completed template to [CATALOG.md](CATALOG.md) only when it exists.

## External claims

For each load-bearing external claim:

1. prefer a current primary or authoritative source;
2. verify that the source establishes the fact actually stated;
3. distinguish the external fact from the template's standards decision;
4. avoid presenting platform-specific behavior as universal;
5. re-check facts that are likely to change when materially revising the template.

Do not add citations merely for appearance or copy external text when a precise paraphrase and source link are sufficient.

## Review before merging

Before merging a material change:

1. regenerate `repository-structure.txt` when repository paths changed intentionally;
2. run the authoritative pre-commit composition, including the independent standards-domain tests and validator, documented in [CONTRIBUTING.md](CONTRIBUTING.md#validation);
3. when a change adds or alters validation behavior, confirm ownership using [CONTRIBUTING.md](CONTRIBUTING.md#validator-architecture): generic repository mechanics belong upstream in `repo-template`, standards-domain checks remain local, and temporary controls retain their protected outcomes and retirement conditions. For source reconciliation, retain the evidence required by [the maintenance procedure below](#repo-template-reconciliation);
4. review requirement strength using the A/B/C calibration test in `standards-authoring`;
5. confirm that examples remain informative and do not silently change the rule;
6. check documents for unintended domain-specific assumptions or unnecessary workflow prescriptions;
7. update `README.md`, `ADOPTION.md`, `NAMING.md`, or `CATALOG.md` only when their repository-level responsibilities are affected;
8. verify internal links and manually re-check affected external claims. Compare
   material current guidance with the candidate and authoritative sources,
   including relevant unchanged files. Verify any material rationale for keeping
   affected guidance as written;
9. review each proposed template edition transition against the content diff, including correction evidence and rename lineage;
10. confirm squash-only repository merge settings and the default-branch ruleset remain in force;
11. inspect the complete diff for unintended scope, authority, naming, licensing, or lifecycle changes.

## Repo-template reconciliation

Generic repository mechanics remain owned by
[`repo-template`](https://github.com/jamesreimer/repo-template). Normally correct
generic defects at that owner rather than silently forking them here. Deliberately
review applicable upstream improvements against actual current downstream state,
preserving legitimate local adaptations and this repository's independent authority.

For each reconciliation, retain reviewable evidence in its PR of:

1. the verified source repository and exact upstream target commit SHA;
2. the disposition of each applicable upstream change reviewed, including the
   rationale for adaptations, rejection, or deferral;
3. correspondence evidence for inherited files and surfaces that remain identical
   or otherwise correspond after reconciliation: compare against Git objects at
   the target SHA, identify intentional differences, and record the downstream
   candidate and verification results;
4. verification of applicable installed host configuration, including effective
   default-branch rules and required-check production where relevant. Read back
   installed settings independently; copied files do not establish enforcement.
   Record justified non-applicability when no installed surface is affected.

Reassess the [temporary controls](CONTRIBUTING.md#temporary-controls-and-retirement)
and run the complete validation composition, with positive and injected-defect
cases for changed validation. Unresolved source identity, correspondence, or
applicable host-verification gaps prevent a successful reconciliation claim.
This implements [shared-asset-provenance](templates/shared-asset-provenance/standard.md)
through evidence retained at reconciliation time.

The reviewed reconciliation PR is the durable event record; Git, PRs, and releases
retain history. Current repository files define current behavior. Do not maintain
a last-reconciled basis, permanent correspondence inventories, or a reconciliation
ledger in repository files. Future review uses actual upstream changes and current
downstream state. Discovery links do not prove immutable consumption. This
procedure neither prescribes automatic propagation nor grants upstream continuing
authority or permission to publish or change host settings.

## Repository releases

A repository release labels a coherent published library state. Stable template IDs identify subjects; the exact source commit and template path remain the binding adoption provenance described in [ADOPTION.md](ADOPTION.md). A release label does not replace that provenance, imply a template edition, or govern the authority, versions, or lifecycle of independently adopted downstream standards.

### Version meaning

Use `vMAJOR.MINOR.PATCH` release tags with these repository-level meanings:

| Increment | Meaning                                                                                                                                                                  |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **MAJOR** | An incompatible change to the published library contract, such as removing or renaming a published template or materially changing the adoption/source-path contract.    |
| **MINOR** | A library expansion or any template edition-number increase, including an edition correction or citable-identity change; adding a template also requires at least MINOR. |
| **PATCH** | Editorial-update-only template changes, README-only, tooling, maintenance, or other changes that alter neither normative meaning nor the published library contract.     |

The published library contract means template identity, template paths, and the adoption/source-path contract. Normative content changes are MINOR even when they can change downstream conformance or adoption conclusions. The release-note `normative` classification signals the need for downstream review; the repository version increment does not substitute for that classification. Use the highest applicable increment across the release's changes.

### Tag preparation and publication

Before preparing a release,
[review open Dependabot PRs](CONTRIBUTING.md#reviewing-dependabot-pull-requests).
Reviewed proposals may remain open and outside the release scope.

For each future release:

1. confirm that `origin` identifies `jamesreimer/standards-templates`, fetch current canonical `main` and tags, and require a clean working tree;
2. choose an unused version under the repository version rules, checking local and remote tags and all GitHub Releases, including drafts. Define the release scope and review every change since the previous release against [summaries retained in PR descriptions](CONTRIBUTING.md#changelog), including carried-forward summaries. Verify that all notable changes are represented and resolve missing or unclear summaries from authors and retained evidence;

   Changelog entries and release notes may be drafted before selecting the date.
   Keep those drafts undated in PR descriptions or external preparation records.
   Use any draft entries, detailed Git history, PRs, and issues to summarize the
   release delta, including adoption and consumer impact as needed. Complete
   substantive review and preliminary qualification using applicable PR checks
   and other validation evidence before selecting the date.

   The release section may ship in the same PR as a release-bearing change when
   it can be finalized and reviewed in that PR before merge. Complete the
   release-delta verification in that PR. Under the
   [squash-only durable-reference guidance](CONTRIBUTING.md#changelog), earlier
   already-canonical changes may cite canonical commits while the current same-PR
   change cites the PR. Mixed reference forms are acceptable when they accurately
   reflect publication state.

   Use a separate reviewed changelog-preparation PR if the substantive PR will
   merge or has already merged without the release section, or if correction
   is needed after merge. Either path can prepare several changes together and
   keep the date unset until finalization;

3. select the intended UTC publication date immediately before finalizing the
   release section in [CHANGELOG.md](CHANGELOG.md). Use the earliest feasible
   date unless intentional scheduling calls for a later date. Consider when
   publication authorization is expected and when the owner can be available.
   Allow time for protected merge, exact merged commit qualification, and
   authorized publication and verification. For a deliberately scheduled
   release, finalize as close to publication as practicable while leaving time
   for these steps. Finalize and review the dated section through the ordinary
   PR workflow before selecting the final candidate;
4. identify the full commit SHA of the exact merged revision intended for release, and verify its membership in current canonical `main` history and the merge/review evidence; when the merge method produces a different commit from the reviewed candidate, verify that the merged commit and reviewed candidate have identical tree object IDs before release;
5. confirm repository CI passed for that revision, check it out, and run the complete validation in [CONTRIBUTING.md](CONTRIBUTING.md#validation); require passing checks and a clean working tree. If checks change files or a defect requires correction, submit the correction through the contribution workflow and select and validate the resulting merged revision before proceeding;

   Verify that affected public guidance and adoption instructions describe that
   exact merged revision. Check that the source tree intended for the tag and
   other promised distribution paths supply their stated contents. Reuse review
   evidence where its relevant inputs still match. Check unverified claims or
   contents and resolve material discrepancies before tagging.

6. recheck that the selected release version remains unused in local tags, remote tags, and existing GitHub Releases, including drafts. A failed availability check does not establish that a version is unused. Recheck the date's feasibility and stop if the planned window is no longer feasible. Finalize the release notes described below against the qualified changelog and keep the publication copy outside the checkout;
7. create an annotated Git tag targeting that exact commit;
8. before pushing, verify that the tag ref identifies a tag object, inspect its annotation, and confirm that its target resolves to the intended full commit SHA;
9. with release publication authorization, push only the verified release tag without force on the UTC date in the changelog heading. Immediately before pushing, confirm the date matches and enough time remains for remote tag verification and any planned GitHub Release publication and verification. Wait if the scheduled date is still ahead. If the planned window is no longer feasible, stop and use the reviewed correction procedure below before pushing.

Use [Common Changelog](https://common-changelog.org/) for the release section:
version without `v`, a `YYYY-MM-DD` date, newest versions first, and applicable
`Changed`, `Added`, `Removed`, and `Fixed` groups in that order. Write concise
imperative entries with supporting commit/PR links and mark breaking changes.
Link the version heading to its GitHub Release when using GitHub Releases;
otherwise link to the verified release tag. Keep the reviewed template-edition
classification and the repository version rules above.

Prepare the heading with the intended UTC publication date. When using GitHub
Releases, its date is the UTC calendar date of the actual `publishedAt` timestamp;
for a tag-only release, use the UTC calendar date of the first successful remote
verification after the authorized tag push. That verification must establish that
the remote annotated tag object equals the locally verified tag object and the
remote peeled commit equals the intended release commit.

Before relying on a tag-only publication date, identify the existing named durable
release work record selected for that release: for example, its governing release
issue or publication record, or retained release notes when those already serve
as the governed durable record. Publication must capture the UTC verification
timestamp contemporaneously when that first successful verification occurs and
retain it, the verified remote tag object SHA, and the verified peeled/intended
release commit SHA in that selected record. Do not create a new ledger.

Annotated-tag tagger time records tag creation, not remote publication. A successful
push without successful remote verification is insufficient evidence. Git refs do
not record when a tag was pushed, and a later observation that the tag exists
cannot reconstruct the original publication date.

Before tagging, verify the candidate's changelog version, date, links, and coverage
against the planned release. If the intended date, version, scope, or entries
change while the release-bearing PR remains open, correct them in that same PR
with proportionate re-review under the ordinary review process. This includes
crossing UTC midnight when the intended publication day changes.

If correction is required after merge but before pushing the tag, correct the section
through a reviewed PR and select and fully validate the resulting merged candidate
again, preserving step 4's reviewed-candidate / published-tree correspondence.
If a tag exists locally for the superseded candidate, confirm it is absent from
the remote before replacing it. If the tag has been pushed, use the applicable
publication or recovery procedure below.
After publication, use the reviewed successor-PR correction path below, including
its publication-date verification. A prepared section does not authorize
publication.

For example, after the target and validation checks, replace the placeholder with the verified full SHA:

```sh
git tag -a v1.2.0 <verified-full-commit-sha> -m "Release v1.2.0"
git cat-file -t refs/tags/v1.2.0
git show refs/tags/v1.2.0
git rev-parse 'refs/tags/v1.2.0^{commit}'
```

The object-type check must report `tag`, and the resolved commit must match the verified release target. These commands illustrate the checks; they do not confer publication authority.

After pushing, compare the remote tag ref with the verified local tag object's full SHA and require the remote peeled ref to equal the intended canonical commit. For example, set `tag` and `release_commit` to the verified values, then run:

```sh
verify_remote_tag() {
  local_tag_object=$(git rev-parse "refs/tags/$tag") &&
    remote_tag=$(git ls-remote --exit-code origin "refs/tags/$tag") &&
    remote_commit=$(git ls-remote --exit-code origin "refs/tags/$tag^{}") &&
    test "$remote_tag" = "$(printf '%s\t%s' "$local_tag_object" "refs/tags/$tag")" &&
    test "$remote_commit" = "$(printf '%s\t%s' "$release_commit" "refs/tags/$tag^{}")"
}
verify_remote_tag
```

Require exit status zero. Equality with the locally verified tag object establishes the remote annotated object; the peeled entry establishes its commit. A missing ref (including the peeled entry), a different object or commit, or a Git/network error fails verification. Local verification or a successful push alone is insufficient.

Stop on any preparation, publication, or verification failure. Inspect the remote tag and any GitHub Release state before retrying a partially completed publication; do not claim completion while verification is unresolved, or move/delete/recreate a published tag to recover.

Published release tags are immutable: do not move, delete, or recreate them to identify different content. Correct a published release through a new release version. Preserving published tags provides durable reachability for their revisions; this does not prohibit legitimate repository-history maintenance that preserves that boundary.

The Git tag identifies the release. Optional GitHub Release metadata may present notes and other release information for that tag; it does not replace the tag or its target verification. Use the complete tag as the GitHub Release title, for example `v1.1.1`, following the upstream default display convention. Semantic Versioning governs version numbers, not release titles.

When using GitHub Release metadata, create it only after remote tag verification and require the intended existing tag (for example, `gh release create` with `--verify-tag`, `--title "$tag"`, and the explicit repository). That option prevents implicit tag creation; it does not verify tag type or target. Immediately before creating the GitHub Release, confirm the current UTC date matches the changelog heading. If the dates differ after the push, stop, inspect the remote tag and Release state, and preserve the pushed tag. To complete a still-unpublished GitHub Release on a different UTC date, obtain explicit recovery authorization for that date. Reverify the same remote tag object and target, confirm the Release is still unpublished, and check the current UTC date against that authorization before completing publication. Afterward, record the actual date and correct the changelog through the reviewed successor PR process below.

Read back the release and confirm that it is published, not a draft or prerelease, that its tag and title both equal the intended complete tag, that its notes are correct, and that its page and source archives are available. Recheck the remote tag object and peeled commit against the same verified SHAs after publication. Apply the same stop-and-inspect rule if creation or verification fails; preserve the already-published tag.

After publication, verify the changelog date against the actual GitHub Release
`publishedAt` UTC date. For a tag-only release, compare the heading date with the
UTC calendar date of the contemporaneously retained first-successful-verification
timestamp in the selected durable release work record. Record any discrepancy and
correct the changelog through a
reviewed successor PR. Preserve the published tag and its tree; a successor
release still requires separate publication authorization.

The existing published `v1.0.0` and `v1.0.1` tags are lightweight tags and must remain unchanged. The annotated-tag and release-note requirements apply prospectively beginning with the next release; do not rewrite the existing tags to satisfy them retroactively.

### Release notes

Provide release notes for every future release, whether or not GitHub Release metadata is used. Use the curated changelog and detailed Git/PR/issue evidence as inputs, keeping notable changes consistent while retaining the edition detail and release-specific adoption information required here. For every changed template, identify its stable ID and compare the README editions at the previous release and the release candidate. The reviewed edition transition is the source of truth for semantic classification; do not independently reclassify the content at release time.

| Transition or change                   | Release-note entry                                                                                               |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Edition number increased               | Start → end editions, `normative`, for example `1.0 → 3.0`.                                                      |
| Only editorial update number increased | Start → end editions, `editorial`, for example `2.0 → 2.2`.                                                      |
| README-only                            | `README-only (edition unchanged)`.                                                                               |
| Added template                         | `added at 1.0`.                                                                                                  |
| Removed template                       | Last edition and last path.                                                                                      |
| Renamed/moved template                 | Previous/current ID and path, with the carried edition.                                                          |
| Edition-only correction                | Start → end editions, `edition correction, content unchanged`, identifying the earlier misclassified transition. |

When multiple transitions occur between releases, report the start and end editions. Consult intermediate history for corrections and structural changes; a correction must not be presented as new normative content in its correction PR. Combine rename/move information with any content transitions in the same release. Unchanged templates need not be listed. Initializing the existing library at `1.0` labels unchanged baseline content; it does not introduce normative changes.

Use the highest applicable repository release class: an edition-number increase (including a correction) or added template requires at least MINOR; an identity/path-contract removal, rename, or move requires MAJOR; editorial-update-only, README-only, and other non-normative/non-library-contract changes require PATCH. Repository release numbering remains separate and never implies a template edition.

Notes support later-source-change review under [ADOPTION.md](ADOPTION.md); they do not authorize downstream updates. Exact SHA/path remains binding provenance. Do not create per-template tags, changelogs, or digest tables for this purpose.

## Template editions

Every template README contains exactly one declaration as the next metadata paragraph after its stable template ID, separated by blank lines:

```text
Stable template ID: `example-template`

Template edition: `1.0`
```

The whole `N.M` is the **template edition**; `N` is the **edition number** and `M` is the **editorial update number**, not a revision. Use decimal integers with `N >= 1`, `M >= 0`, and no leading zeros. The edition covers only the adjacent `standard.md`. Do not add it to `standard.md` or [CATALOG.md](CATALOG.md), or treat it as a repository release version or downstream standard version.

### Content transitions

Increment the edition number when a `standard.md` change could cause a reasonable reader to reach a different requirement, applicability determination, conformance conclusion, adoption comparison, or citable identity. When uncertain, increment the edition number. This includes:

- tightening, loosening, adding, or removing requirements;
- changing BCP 14 strength, including correcting lowercase or misspelled keywords when normative force changes;
- changing scope, definitions, or dependencies;
- materially changing the external authority or source relied on;
- changing examples in a way that affects interpretation;
- adding, removing, renumbering, or changing requirement IDs;
- changing section numbers where sections are the citable anchors.

Increment only the editorial update number for content changes that preserve meaning, applicability, conformance/adoption conclusions, and citable identity. Examples include citation URL/title corrections with unchanged fact and authority, true typo/wording corrections with unchanged defined terms and normative strength, and restructuring that preserves meaning and every citable ID or section number.

Only exact next steps are allowed:

```text
N.M → N.(M+1)
N.M → (N+1).0
```

A mixed change uses only the edition-number increase, resetting the editorial update number to zero. README-only, catalog, tooling, test, and other non-`standard.md` changes do not change the edition, except for the bounded correction below. Semantic classification remains a human review judgment; validation checks the transition, not its meaning.

### Cadence and initialization

Every authoritative `standard.md` state merged to `main` receives its edition in the same PR. Authoritative states are on `main`'s first-parent history. Do not batch edition changes at release time: adoptions can occur between releases.

An edition label never identifies more than one `standard.md` content state within its template lineage.

The 17 templates existing at migration initialize at `1.0`, corresponding to their byte-identical `v1.0.0` content at `76382fb84cb9d43340c508145b83c2c1dbdff8c4`. Bootstrap validation requires base and candidate content to equal that immutable baseline. Earlier history stays unassigned. New templates start at `1.0`.

Standards Templates permits squash merging only, both in repository settings and the protected default-branch ruleset. Each reviewed PR therefore produces one authoritative state and at most one transition per affected template. Rebase merging can introduce intermediate unlabeled states; merge commits expose branch states adopters might mistake for authoritative revisions. The loss of individual PR commits on `main` is accepted. This repository-specific edition requirement is not a universal merge-method preference.

### Renames and moves

The edition follows the template lineage. Automatic carry-over requires the moved template's own `standard.md` to remain byte-identical. Pair removed and added paths by exact content identity, never Git similarity scoring. Ambiguous pairings require review rather than arbitrary selection. Other templates referencing the moved template may change in the same PR, with their own appropriate transitions.

A move requiring changes inside the moved `standard.md` is outside automatic carry-over and requires ordinary edition treatment and appropriate review. The validator fails closed for unmatched simultaneous removals/additions rather than silently treating a changed move as a new lineage. Such a restructure needs reviewed lineage handling before proceeding.

Never reuse a removed template ID for a new lineage. A legitimate return must continue its existing lineage or receive separate architectural review; the validator rejects historical ID reuse for that review. Historical `source_path` remains correct at its recorded SHA. Identity/path-contract changes still require a repository MAJOR release.

### Edition corrections

An edition-only upward correction is allowed only when `standard.md` is unchanged, the current editorial update number is at least `1`, and the target is exactly `(N+1).0`. The PR must explicitly identify the earlier transition that was misclassified. No other edition-only mutation is permitted.

Place the correction declaration on its own line in a commit message body as described in [CONTRIBUTING.md](CONTRIBUTING.md#edition-validation). Reviewers assess the claimed misclassification; automation verifies its historical editorial transition and the numerical/content bounds. The PR body may explain the correction but is not machine-authoritative evidence. Retain the declaration in the resulting squash commit message so push validation has the same evidence; do not remove it during manual squash-message editing. Release notes identify unchanged-content corrections explicitly.

## Contribution relationship

[CONTRIBUTING.md](CONTRIBUTING.md) describes how to prepare new templates and revisions for review. Maintainers apply the principles and review criteria in this document when evaluating those contributions.
