# Changelog

## [1.6.3] - 2026-12-28

### Changed

- **Breaking for copied Dependabot configurations:** Replace `eslint-tooling` with `routine-tooling`, narrow `@eslint/*` to `@eslint/js`, and group eligible Prettier and selected parser version updates. Review open Dependabot proposals during issue triage and before release preparation ([#225](https://github.com/jamesreimer/standards-templates/pull/225)).
- Update Marked from 18.4.1 to 18.4.4 for repository link validation ([`ea6ec62`](https://github.com/jamesreimer/standards-templates/commit/ea6ec62a31dd6a58b9f966959a2ce74609a65fc7), [#215](https://github.com/jamesreimer/standards-templates/pull/215)).
- Update Prettier from 3.10.2 to 3.10.3 for formatting checks ([`bb4cec1`](https://github.com/jamesreimer/standards-templates/commit/bb4cec1200f1f512d704a8241d652cd6834185ab), [#214](https://github.com/jamesreimer/standards-templates/pull/214)).
- Update Markdownlint CLI2 from 0.24.2 to 0.25.0 and its locked js-yaml from 5.5.0 to 5.5.1 ([`5078dd8`](https://github.com/jamesreimer/standards-templates/commit/5078dd81409a2a56591d9a269d67e5a3416503f8), [#216](https://github.com/jamesreimer/standards-templates/pull/216)).

## [1.6.2] - 2026-12-27

### Changed

- Add informative guidance for examining the intended durable state under Architectural Reasoning edition 5.0, and clarify how the Web Experience Baseline's existing six-companion conformance condition applies alongside independent adoption ([`fe7c443`](https://github.com/jamesreimer/standards-templates/commit/fe7c44306dd1d0a724fd8921d6b8ef89c915ddbf), [#222](https://github.com/jamesreimer/standards-templates/pull/222)).
- Check materially affected documentation through the existing contribution, review, and exact-release qualification procedures ([`fe7c443`](https://github.com/jamesreimer/standards-templates/commit/fe7c44306dd1d0a724fd8921d6b8ef89c915ddbf)).

### Fixed

- Point contributors to the npm lockfile for the exact Markdownlint versions ([`fe7c443`](https://github.com/jamesreimer/standards-templates/commit/fe7c44306dd1d0a724fd8921d6b8ef89c915ddbf)).

## [1.6.1] - 2026-12-27

_The corrected [GHSA-c6wh-w8c3-cv3g](https://github.com/advisories/GHSA-c6wh-w8c3-cv3g) affected range excludes the unchanged `glob@13.0.7`._

### Fixed

- Resolve [GHSA-wp8c-jm64-5g84](https://github.com/advisories/GHSA-wp8c-jm64-5g84) in repository validation by refreshing the locked parser dependencies to use `parse5@8.1.1` ([#218](https://github.com/jamesreimer/standards-templates/pull/218)).
- Resolve the six Domutils advisories in repository validation by updating to `domutils@4.1.0` ([#220](https://github.com/jamesreimer/standards-templates/pull/220)).

## [1.6.0] - 2026-12-21

### Changed

- **Breaking:** Require Python 3.12+ on PATH for repository system hooks and pre-commit 4.7.0, and update the shared Markdown, formatting, and CI tooling ([`53f3e43`](https://github.com/jamesreimer/standards-templates/commit/53f3e43dfbe9103ec3af9f4f2cd5add7543277dd), [#209](https://github.com/jamesreimer/standards-templates/pull/209))
- Advance Architectural Reasoning from edition `3.0` to `4.0`. Judge whether an architecture fully satisfies identified requirements against the Architectural Unit’s responsibility and objectives. An established solution that meets those requirements does not, by itself, make investigating a potentially meaningful advance unwarranted. A justified investigation does not, by itself, justify adoption. ([`63d0dfe`](https://github.com/jamesreimer/standards-templates/commit/63d0dfe69cf13768cd11d9e8bdab5f7fe7437c33), [#205](https://github.com/jamesreimer/standards-templates/pull/205))
- Advance Architectural Reasoning from edition `4.0` to `5.0`. Where architecture materially affects whether, at what cost, or how promptly evidence of requirement satisfaction can be obtained, the reasoning SHOULD consider that dependence when evaluating alternatives, including effects in other Architectural Units or later lifecycle stages. This consideration does not permit reducing evidence required by applicable requirements. The provision prescribes no technique, metric, tool, or record. ([`fd9955b`](https://github.com/jamesreimer/standards-templates/commit/fd9955b958bf1b870bc7d6bcc5ed5a937eaad4ce), [#207](https://github.com/jamesreimer/standards-templates/pull/207))
- Apply physical containment checks to link validation while keeping both Markdown selection routes, exact-file attestation, and the repository symlink policy ([`53f3e43`](https://github.com/jamesreimer/standards-templates/commit/53f3e43dfbe9103ec3af9f4f2cd5add7543277dd), [#209](https://github.com/jamesreimer/standards-templates/pull/209))
- Run scoped Dependabot version updates weekly and keep security and major updates separate ([`384304d`](https://github.com/jamesreimer/standards-templates/commit/384304d7328394a654b121f47022b3eefb7cb712), [#196](https://github.com/jamesreimer/standards-templates/pull/196))
- Select the earliest feasible UTC publication date when finalizing the changelog and require explicit recovery authorization if a planned GitHub Release slips past that date after tag push ([#213](https://github.com/jamesreimer/standards-templates/pull/213)).

### Fixed

- Update ESLint to 10.17.0 and Markdownlint CLI2 to 0.24.2 with supported dependency resolutions for repository validation advisories ([`8b83f2e`](https://github.com/jamesreimer/standards-templates/commit/8b83f2eb765f7058d522316910893540c8a22cf5), [#208](https://github.com/jamesreimer/standards-templates/pull/208))

## [1.5.0] - 2026-10-24

### Changed

- **Breaking:** Require Node `>=24.22.1 <25` for repository tooling and update Markdownlint CLI2 to `0.24.0`; disable inline configuration comments and require supported RE2JS syntax for custom `frontMatter` expressions ([`d3e350c`](https://github.com/jamesreimer/standards-templates/commit/d3e350c6f1c54af1e3e03b06fa60e962dae50032), [#184](https://github.com/jamesreimer/standards-templates/pull/184))
- Advance Architectural Reasoning from edition `2.0` to `3.0` with normative target-architecture re-evaluation when materially changed requirements, assumptions, constraints or evidence call the selected model into question ([`1d71bc8`](https://github.com/jamesreimer/standards-templates/commit/1d71bc86140a126f895e057741d07c00a35746f9), [#185](https://github.com/jamesreimer/standards-templates/pull/185))
- Advance Operational Execution Contract from edition `1.0` to `2.0` with normative validation of material producer-consumer interface expectations during consequential execution, including proportionate actual-exchange evidence and explicit unresolved limitations ([`1d71bc8`](https://github.com/jamesreimer/standards-templates/commit/1d71bc86140a126f895e057741d07c00a35746f9), [#185](https://github.com/jamesreimer/standards-templates/pull/185))

### Fixed

- Resolve Undici to supported `8.12.3` within Linkinator's existing range to address EventSource memory exhaustion, SRI token handling and excessive content-encoding denial of service ([`5e4b121`](https://github.com/jamesreimer/standards-templates/commit/5e4b121ca713b3dd7720db349f55ac47195fa0d4), [#187](https://github.com/jamesreimer/standards-templates/pull/187))
- Patch smol-toml and markdown-it vulnerabilities through the supported Markdownlint dependency graph, using `1.9.1` and `15.0.3` respectively ([`d3e350c`](https://github.com/jamesreimer/standards-templates/commit/d3e350c6f1c54af1e3e03b06fa60e962dae50032), [#184](https://github.com/jamesreimer/standards-templates/pull/184))

## [1.4.2] - 2026-10-19

### Changed

- Require Node 24.21.0 and root-installed Markdownlint with literal filename selection; reject link-validation success when Linkinator cannot attest the exact requested files ([`bcaf548`](https://github.com/jamesreimer/standards-templates/commit/bcaf5483878642e468990446e04ddf0ce7695f71), [#176](https://github.com/jamesreimer/standards-templates/pull/176))
- Clarify same-PR changelog preparation and canonical published-commit references while preserving independent release verification ([`d5d0740`](https://github.com/jamesreimer/standards-templates/commit/d5d07407cf827b9972471ca292d6fcdd3cee39b3), [#170](https://github.com/jamesreimer/standards-templates/pull/170))
- Update Marked from 18.0.14 to 18.1.0 with no observed change in the repository's maintained link-validation behavior ([`295a11a`](https://github.com/jamesreimer/standards-templates/commit/295a11a4c0a71b3cbe53df70c8ec0b0093d5d249), [#157](https://github.com/jamesreimer/standards-templates/pull/157))

### Added

- Add ESLint, check-only Prettier and deterministic filename/batch regression coverage; preserve normative-standard formatting exclusions and authoring diagnostics before formatting checks ([`034aa8f`](https://github.com/jamesreimer/standards-templates/commit/034aa8fd24af58817112f63ca767c1e5a3f5403e), [#177](https://github.com/jamesreimer/standards-templates/pull/177))

## [1.4.1] - 2026-10-04

### Added

- Add non-normative Purpose-Specific Review Guidance for existing-state and change / implementation reviews, with later-reliance guidance and README discovery ([`8935309`](https://github.com/jamesreimer/standards-templates/commit/8935309d0561529f2b344c52b4f399fbf342f8ed), [#166](https://github.com/jamesreimer/standards-templates/pull/166))

## [1.4.0] - 2026-10-02

### Changed

- Clarify that actor-neutral reusable templates remain usable without AI agents, with stricter agent guidance layered above rather than redefining their governance; preserve inherently actor-dependent subjects ([`bbe980f`](https://github.com/jamesreimer/standards-templates/commit/bbe980f68ee214c7314e8887b60127d0776c6a90), [#162](https://github.com/jamesreimer/standards-templates/pull/162))

### Added

- Add the Review Integrity Standard (`review-integrity`) at edition `1.0` for truthful correspondence between Review conclusions and their scope, reviewed state, evidence, method capability, limitations, and findings; preserve bounded, partial, and undetermined Reviews and separate Review completion from work readiness and action authority ([`bbe980f`](https://github.com/jamesreimer/standards-templates/commit/bbe980f68ee214c7314e8887b60127d0776c6a90), [#162](https://github.com/jamesreimer/standards-templates/pull/162))

## [1.3.0] - 2026-10-02

### Changed

- Strengthen Architectural Reasoning from edition `1.0` to `2.0` with proportionate testing of material architectural conclusions, explicit treatment of assumptions and contrary evidence, practical reversibility, and bounded validation sufficiency ([`46e3c55`](https://github.com/jamesreimer/standards-templates/commit/46e3c55b689e2a2222e63cb85f3285bd61c14694), [#159](https://github.com/jamesreimer/standards-templates/pull/159))

### Added

- Add repository release history with supported historical backfill through `v1.2.1` and retain notable-change summaries through contribution and release preparation ([`51dd2b6`](https://github.com/jamesreimer/standards-templates/commit/51dd2b6a3441597d3c08818469b7a9196f089687), [#156](https://github.com/jamesreimer/standards-templates/pull/156))

## [1.2.1] - 2026-09-28

### Changed

- Require successful local and hosted validation before implementation handoff, and align agent routing and release-planning discovery checks with publication integrity ([`903a97d`](https://github.com/jamesreimer/standards-templates/commit/903a97d44b1123793859cbbefe9ec35122b11a55), [#153](https://github.com/jamesreimer/standards-templates/pull/153))

## [1.2.0] - 2026-09-24

### Added

- Add the Publication and Release Integrity template at edition `1.0`, with adoption guidance and catalog discovery for publication correspondence, identity, verification, and correction ([`debd509`](https://github.com/jamesreimer/standards-templates/commit/debd50926ea45c371a7b10237ef9aba1b3b04304), [#152](https://github.com/jamesreimer/standards-templates/pull/152))
- Add README links showing validation status, the latest repository release, and licensing ([`cd45b81`](https://github.com/jamesreimer/standards-templates/commit/cd45b8153d856857831bacefc2ac443fb9887b90), [#151](https://github.com/jamesreimer/standards-templates/pull/151))

## [1.1.2] - 2026-09-24

### Changed

- Retain repo-template source and correspondence evidence in reconciliation PRs, replacing permanent provenance bookkeeping while preserving upstream ownership and temporary validation safeguards ([`2f05e28`](https://github.com/jamesreimer/standards-templates/commit/2f05e289fe4352c0c5a877b4731049e7964e5889), [#150](https://github.com/jamesreimer/standards-templates/pull/150))

## [1.1.1] - 2026-09-23

### Changed

- Use the complete version tag as the GitHub Release title and verify it after publication ([`df73ad3`](https://github.com/jamesreimer/standards-templates/commit/df73ad31cdbb15210ad9670d669d3c567a79a1d3), [#148](https://github.com/jamesreimer/standards-templates/pull/148))

## [1.1.0] - 2026-09-23

### Changed

- Verify exact release candidates, remote annotated tags, and partial publication state, and coordinate workflow changes with live required checks ([`a59651f`](https://github.com/jamesreimer/standards-templates/commit/a59651fc21019ee8e364627e695bded1dcf6bad5), [#146](https://github.com/jamesreimer/standards-templates/pull/146))
- Clarify in maintainer and agent guidance that reusable standards remain actor-neutral unless their subject inherently depends on a particular actor class ([`9992060`](https://github.com/jamesreimer/standards-templates/commit/99920606585d62171557a69a434c10f3eb314354), [#144](https://github.com/jamesreimer/standards-templates/pull/144))

### Added

- Introduce template editions, edition-aware adoption comparisons, and transition validation; initialize all 17 existing templates at `1.0` without changing their standard content ([`b85d2e2`](https://github.com/jamesreimer/standards-templates/commit/b85d2e2d0c1ec97630671e452eaefb7a39ffa65a), [#143](https://github.com/jamesreimer/standards-templates/pull/143))
- Define library release numbering and release-note classifications while preserving independent template identity and downstream adoption authority ([`272067b`](https://github.com/jamesreimer/standards-templates/commit/272067bd14fa9561dccbe30fd403e343f3779d0e), [#138](https://github.com/jamesreimer/standards-templates/pull/138), [`8caef60`](https://github.com/jamesreimer/standards-templates/commit/8caef60638fa632edbd460e44b154e0a6ba80596), [#139](https://github.com/jamesreimer/standards-templates/pull/139))

### Fixed

- Reject arbitrary root Markdown names even when the repository structure snapshot includes them ([`5ac1853`](https://github.com/jamesreimer/standards-templates/commit/5ac1853afcbf6a2fb493311dd77de1cb0a885942), [#145](https://github.com/jamesreimer/standards-templates/pull/145))

## [1.0.1] - 2026-09-22

### Fixed

- Point agent setup and Python version guidance to the contributor validation instructions ([`20cae71`](https://github.com/jamesreimer/standards-templates/commit/20cae71189ae84937b02817b475ee5032531262b), [#136](https://github.com/jamesreimer/standards-templates/pull/136))

## [1.0.0] - 2026-09-22

_First stable release of the reusable standards and policy template library._

[1.6.3]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.6.3
[1.6.2]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.6.2
[1.6.1]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.6.1
[1.6.0]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.6.0
[1.5.0]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.5.0
[1.4.2]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.4.2
[1.4.1]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.4.1
[1.4.0]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.4.0
[1.3.0]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.3.0
[1.2.1]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.2.1
[1.2.0]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.2.0
[1.1.2]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.1.2
[1.1.1]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.1.1
[1.1.0]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.1.0
[1.0.1]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.0.1
[1.0.0]: https://github.com/jamesreimer/standards-templates/releases/tag/v1.0.0
