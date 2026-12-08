# Living Prompt Contract Checkpoint

- Contract: `accessible-product-site`
- LPC version: `0.2`
- Revision: `2`
- Status: `checkpointed`
- Canonical integrity: `sha256:17e80fab0c1678b598aaa106cd9f445d5c7d2920bfc0606cbb551317b0f4a0c5`
- Title: Accessible one-page product site
- Profile: application
- Schema validation: valid with 0 warning(s)

## Runtime and conformance

- Active conformance level: LPC-E
- Detected capabilities: Code execution: yes, File persistence: yes, Validator available: yes, Canonical write authority: yes
- The conformance level describes how this contract state was maintained (detection-only at LPC-P; validated and revision-guarded at LPC-E or above). It is not a quality or correctness guarantee.
- Notes: Skill host with local script execution

## Project state

- Phase: discovery
- Readiness: blocked
- Outcome status: unmeasured
- Summary: The contract and checkpoints are prepared. Site implementation and publication are blocked until product content, brand direction, and a deployment target are supplied or explicitly delegated.

## Original request

Build and publish an accessible one-page product site, with a verified HTML deliverable and a downloadable source bundle.

## Current objective

Design, implement, verify, package, and publish a single-page product website that is accessible to keyboard and assistive-technology users.

Deliverables:
- A self-contained, verified one-page HTML product site with any local supporting assets.
- A downloadable source bundle containing the complete editable site source and run or deployment instructions.
- A publicly reachable deployment of the verified site with a working source-bundle download.

Success criteria:
- A visitor can understand the product, follow the primary call to action, and download the source bundle from one page.
- The delivered page passes the agreed automated checks and a documented keyboard and semantic-structure review.
- The published URL and bundle download are independently re-opened and verified after deployment.

## Active constraints

- The product experience must be contained in one page.
- Accessibility must be verified with both automated checks and documented human review; automated results alone are not certification.
- The published page must expose a downloadable source bundle that corresponds to the verified deliverable.
- Deployment credentials and secrets must not be embedded in the site, bundle, contract, or checkpoints.
- Do not invent consequential product claims, pricing, legal terms, testimonials, or brand assets without user approval.

## Accepted findings

- finding-explicit-deliverables: The request explicitly requires a one-page product site, publication, a verified HTML deliverable, and a downloadable source bundle. (confidence: high)
- finding-material-inputs-missing: The request does not identify the product, brand assets, target audience, deployment environment, domain, or browser support matrix. (confidence: high)

## Accepted decisions

- decision-application-profile: Use the application profile as the primary LPC profile. The requested deliverable is a website with implementation, verification, packaging, and deployment concerns.
- decision-preserve-publication-boundary: Treat site creation, artifact verification, bundle packaging, and publication verification as distinct work units. Completing a local file does not prove that deployment or the downloadable bundle works after publication.
- decision-accessibility-evidence: Require automated checks plus documented keyboard and semantic-structure review before accepting the HTML deliverable. Automated audits do not establish accessibility by themselves.

## Accepted corrections

None recorded.

## Open material questions

- [high] unknown-product-brief: What product, audience, value proposition, proof points, call to action, and required legal copy should the page present?
- [high] unknown-brand-assets: Which brand system, logo, imagery, voice, and reference sites should govern the page?
- [high] unknown-deployment-target: Where should the site be published, under which domain, and who authorizes deployment?
- [medium] unknown-compatibility: Which browsers, devices, viewport ranges, and assistive technologies require explicit support?
- [medium] unknown-bundle-license: What archive format, license, and third-party asset policy should apply to the source bundle?

## Recorded work by scope

### Session work units

Statuses below apply to individual work units; they do not establish phase, project, readiness, or outcome state.

- [completed] [deliverable] task-lpc-checkpoint: Create and validate the canonical LPC plus compact Markdown and reader-facing HTML checkpoints. Measure: Canonical JSON validates with no errors, the Markdown renderer completes, and the bundled HTML structural and contrast audit passes. · Result: Created the canonical LPC 0.2 JSON and both checkpoint projections; canonical validation completed without errors or warnings and the HTML audit passed all bundled checks. · Verified by: validate_lpc.py, create_checkpoint.py, and audit_checkpoint_html.py · Artifacts: artifact-contract-json, artifact-checkpoint-md, artifact-checkpoint-html
- [completed] [validation] task-drift-check: Run the final drift check for this checkpoint delivery. Measure: Compare the checkpoint artifacts with the original request, objective, constraints, accepted decisions, unknowns, acceptance criteria, and required evidence boundaries. · Result: Aligned: the contract preserves the requested deliverables, leaves material product and deployment choices open, and does not claim that the site has been built or published. · Verified by: contract review against revision 1 · Artifacts: artifact-contract-json, artifact-checkpoint-md, artifact-checkpoint-html · Evidence: evidence-user-request

### Phase work units

Statuses below apply to individual work units; they do not establish phase, project, readiness, or outcome state.

- [blocked] [planning] task-requirements: Resolve the product brief, brand inputs, support matrix, accessibility target, bundle policy, and publication target. Measure: All high-priority unknowns are answered and acceptance criteria are accepted or visibly patched.

### Project work units

Statuses below apply to individual work units; they do not establish phase, project, readiness, or outcome state.

- [blocked] [deliverable] task-build-site: Implement the one-page product site from the accepted brief. Measure: A local HTML deliverable implements the accepted content and design, loads without missing local assets, and exposes the required primary flow. · Artifacts: artifact-site-html
- [planned] [validation] task-validate-site: Validate HTML, responsive behavior, keyboard operation, semantic structure, accessible names, visible focus, and agreed automated accessibility checks. Measure: Recorded validators and review steps pass against the exact bytes of the release candidate, with limitations disclosed. · Artifacts: artifact-site-html, artifact-site-validation-report
- [planned] [deliverable] task-package-source: Create the downloadable source bundle from the verified release candidate. Measure: The archive extracts cleanly, contains the complete editable source and instructions, excludes secrets and transient files, and reproduces the verified site. · Artifacts: artifact-source-bundle
- [blocked] [execution] task-publish-site: Publish the verified site and source bundle to the authorized deployment target. Measure: The production URL returns the intended page and the bundle URL downloads the accepted archive over HTTPS. · Artifacts: artifact-live-site

### Outcome measurements

Statuses below apply to individual work units; they do not establish phase, project, readiness, or outcome state.

- [planned] [measurement] task-release-verification: Independently re-open the live page, exercise the primary flow, and download and inspect the published source bundle. Measure: A release verification record shows the public page and source download work from a fresh session and match the accepted release artifacts. · Artifacts: artifact-release-report


## Acceptance criteria

- The canonical LPC 0.2 JSON passes the bundled validator with zero errors.
- The compact Markdown checkpoint is generated deterministically from the validated canonical JSON.
- The reader-facing checkpoint HTML passes the bundled structural, safety, theme-control, and contrast audit, with no claim of accessibility certification.
- The release-candidate HTML has no unresolved validation errors, missing local assets, console-blocking errors, or broken primary links.
- The exact release candidate passes the agreed automated accessibility checks and a documented review of keyboard operation, focus visibility, landmarks, heading order, labels, names, alternatives, motion, and contrast; limitations are disclosed.
- The downloadable bundle extracts cleanly, excludes secrets and transient files, contains complete editable source plus instructions and licensing notes, and reproduces the accepted page.
- An authorized HTTPS production URL serves the accepted site, and a fresh-session test confirms that the source-bundle link downloads the accepted archive.

## Artifacts

- [accepted] [configuration] artifact-contract-json: Canonical Living Prompt Contract, Version: revision-1 · Locator: product-site.lpc.json · Produced by: task-lpc-checkpoint · Verification: Valid with 0 errors and 0 warnings. · Verified by: validate_lpc.py
- [accepted] [checkpoint] artifact-checkpoint-md: Compact Markdown checkpoint, Version: revision-1 · Locator: product-site.checkpoint.md · Produced by: task-lpc-checkpoint · Derived from: artifact-contract-json · Verification: Generated successfully from revision 1 with 0 validator warnings. · Verified by: create_checkpoint.py
- [accepted] [render] artifact-checkpoint-html: Reader-facing HTML checkpoint, Version: revision-1 · Locator: product-site.checkpoint.html · Produced by: task-lpc-checkpoint · Derived from: artifact-contract-json · Verification: Audit passed; this is a conformance aid, not accessibility certification. · Verified by: audit_checkpoint_html.py
- [planned] [deliverable] artifact-site-html: Verified one-page product site, Version: release-candidate-1 · Locator: dist/index.html · Produced by: task-build-site · Verification: not-run
- [planned] [report] artifact-site-validation-report: Site validation and accessibility review report, Version: release-candidate-1 · Locator: reports/site-validation.md · Produced by: task-validate-site · Derived from: artifact-site-html
- [planned] [deliverable] artifact-source-bundle: Downloadable product-site source bundle, Version: release-1 · Locator: dist/product-site-source.zip · Produced by: task-package-source · Derived from: artifact-site-html · Verification: not-run
- [planned] [deliverable] artifact-live-site: Published product site, Version: release-1 · Produced by: task-publish-site · Derived from: artifact-site-html, artifact-source-bundle · Verification: not-run
- [planned] [report] artifact-release-report: Post-publication release verification report, Version: release-1 · Locator: reports/release-verification.md · Produced by: task-release-verification · Derived from: artifact-live-site, artifact-source-bundle

## Continuation

Next actions:
- Ask the user to resolve the product brief, brand inputs, deployment target, support matrix, and source-bundle policy.
- Propose a visible revision patch that answers the material unknowns and accepts the detailed accessibility and release criteria.
- After acceptance, implement the page, validate the exact release candidate, package source, publish to the authorized target, and run a fresh-session release check.

Blocked by:
- Missing product, audience, brand, content, and primary-call-to-action brief.
- Missing authorized deployment target, domain, and access path.
- Unaccepted support matrix, accessibility target, and source-bundle policy.

## Continuation instruction

Treat this checkpoint as a projection of the canonical Living Prompt Contract, not as permission to rewrite it. A checkpoint never becomes canonical state. Validate the canonical contract when available, identify material ambiguity before acting, and propose visible patches for new findings, decisions, or corrections.

At resume, compare the attached canonical contract's revision and integrity hash with the values recorded above. Surface a missing revision, stale contract, divergent hash, or fork condition to the user before continuing; do not silently adopt either side.
