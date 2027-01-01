# Threat model: WCAG documentation fork
<!-- threat-model-format: 1 -->

Owner-review draft, 2026-12-31, based on main `1c963c2e30c429e04071ce0d4d564f2382642d29`. This file describes the fork's build and publication security boundaries, not an upstream W3C policy or a statement of official standards ownership.

## System
This repository is a fork of the Web Content Accessibility Guidelines documentation. An Eleventy/TypeScript build processes local HTML, templates, examples, bibliography and external standards resources. GitHub Actions checks pull requests and publishes an editor build on main. Whether this fork actually publishes Pages and has a configured publication identity is unverified (assumed). Examples are documentation and may deliberately demonstrate inaccessible or unsafe patterns; they are not an application backend.

## Principals
- P1 Documentation reader: controls navigation and ordinary browser inputs. Trusted for: public document access.
- P2 Source contributor: controls proposed documentation, markup, code, templates and PR content. Trusted for: contributions, not publication credentials.
- P3 Maintainer: controls approved source changes and release configuration. Trusted for: reviewed publication.
- P4 External resource or dependency provider: controls fetched build input and browser resources. Trusted for: specifically configured data/assets (assumed).
- P5 CI/release operator: controls runners, credentials and publication targets. Trusted for: authorized build and publishing.

## Assets
- A1 Integrity and provenance of guidelines, techniques and generated documentation.
- A2 Runner, build identity, repository and publication credentials.
- A3 Reader privacy, safe rendering and example isolation.
- A4 Build availability and local filesystem confidentiality.

## Wanted
- W1 Untrusted contribution causing unauthorized access to build credentials or write access. Where: S1, S2, S4. Why: protect CI and publication (assumed).
- W2 Build input exposing files outside the intended documentation tree. Where: S2. Why: protect runner data (assumed).
- W3 Untrusted external resource corrupting generated output or executing unintended code. Where: S2, S3, S4. Why: supply-chain integrity (assumed).
- W4 Unreviewed or misleading changes to published content. Where: S3, S4. Why: documentation integrity (assumed).

## Not wanted
No owner-approved exclusions documented. Distinguish intentionally illustrative examples from actual effects on readers or the build.

## Validation
- V1 Identify actor, input path, build or browser entry point, affected asset and control. Demonstrate only in an isolated fixture with synthetic files and dummy credentials.
- V2 Use `npm run check` and `npm run build` in a sandbox with external requests mocked as appropriate. Review generated output; do not use upstream or fork publishing credentials or run live publication.
- V3 Do not infer Pages activation, token scope, upstream settings or vulnerability impact from a workflow alone.

## Surfaces
### S1 Pull request checks
- paths: `.github/workflows/check-files.yaml`, `.github/workflows/pr-build.yaml`, `.github/workflows/cspell.yml`
- reached by: P2, P3, P5
- input: Proposed source changes and PR metadata.
- invariants:
  - I1 PR build/check workflows are triggered by pull_request rather than the privileged publication job. Enforced: workflow on declarations.
- sinks: Runner commands, dependency installation and checks.

### S2 Build, templates and file processing
- paths: `11ty/**`, `eleventy.config.ts`, `biblio.js`, `package.json`, `package-lock.json`, `_includes/**`
- reached by: P2, P3, P4, P5
- input: Source markup, bibliography data, include names, template variables and dependencies.
- invariants:
  - I2 Bibliography reference tokens are matched against a constrained word/hyphen pattern before lookup and an explicitly named external bibliography service is queried. Enforced: `11ty/biblio.ts` biblioPattern and getBiblio.
- sinks: Local file reads, network requests, template execution and generated documents.

### S3 Browser-facing documents and examples
- paths: `guidelines/**`, `understanding/**`, `techniques/**`, `working-examples/**`, `script/**`, `css/**`, `_includes/**`
- reached by: P1, P2, P3, P4
- input: Approved documentation content, example code, linked/embedded resources and reader navigation.
- invariants:
  - I3 Shared external script in the WAI include uses HTTPS. Enforced: `_includes/waiscript.html`.
- sinks: Browser HTML/script execution, external resource requests and interpretation of standards text.

### S4 Publication
- paths: `.github/workflows/11ty-publish.yaml`, `11ty/cp-cvs.ts`, `11ty/generate-techniques-changelog-data.ts`, `eleventy.config.ts`, `.nvmrc`
- reached by: P3, P4, P5
- input: Main commit, configured publication credential, build resources and generated files.
- invariants:
  - I4 Automatic publication is restricted to a push to main. Enforced: `.github/workflows/11ty-publish.yaml` on.push.branches.
  - I5 The workflow identifies its destination as a distinct gh-pages branch and uses an explicit publication identity. Enforced: `.github/workflows/11ty-publish.yaml` checkout and push steps.
- sinks: Repository and Pages writes, remote specification generation and published artifacts.

## Global invariants
- G1 PR checking and main publication have distinct workflow triggers. Enforced: `.github/workflows/pr-build.yaml` and `.github/workflows/11ty-publish.yaml`.
- G2 Treat contributors, build inputs and third-party content as untrusted until reviewed; no live credentials or external publication tests in a source review.
