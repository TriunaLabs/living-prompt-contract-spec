# Conformance fixtures

Test cases for anyone building a Living Prompt Contract validator or patch tool. Each suite
holds `valid/` cases that a conforming implementation accepts and `invalid/` cases that it
rejects. Every invalid case below states the layer that rejects it, and the release build
checks each statement against the reference implementation before publishing.

| Suite | What it tests | Schema |
|---|---|---|
| `core-0.5` | 0.5 contracts | `lpc-core-0.5.schema.json` |
| `core` | 0.4 contracts, which 0.5 implementations still accept | `lpc-core-0.4.schema.json` |
| `patch-0.5` | 0.5 patch envelopes | `lpc-patch-0.5.schema.json` |
| `patch` | 0.4 patch envelopes | `lpc-patch-0.2.schema.json` |
| `profile` | Interview profiles | `lpc-profile-0.2.schema.json` |
| `sessions` | Sessions sidecars | `lpc-sessions-0.2.schema.json` |
| `manifest` | Release manifests | `lpc-manifest-0.2.schema.json` |

## Valid cases

A conforming implementation accepts every file in a `valid/` folder:

- contracts pass the schema and break no error rule in section 9 of the specification;
- session indexes pass the schema and the three rules of section 11;
- patches pass the schema and apply cleanly to their base contract (below).

Warnings are allowed in valid cases. Section 9 says which rules are warnings.

The two `core-0.5/valid/` contracts are fictional. `shared-vocabulary.json` exercises every
field added in 0.5: faults, pushback, persistence and in-flight work.

## Invalid cases and what rejects them

"Schema" means the JSON Schema alone rejects the file. "Rule" means the file passes the
schema and is rejected by a semantic rule from the specification, named here by its label.

| Case | Rejected by |
|---|---|
| `core-0.5/invalid/actor-in-0.5-history.json` | Schema, and rule `HIST-NO-ACTOR` |
| `core-0.5/invalid/fault-unknown-cause.json` | Schema: `faults[0].cause` is outside the cause axis (section 8.2) |
| `core-0.5/invalid/pushback-unknown-cause.json` | Schema: `corrections[0].pushback.cause` is outside the cause axis |
| `core-0.5/invalid/verified-without-window.json` | Rule `FAULT-VERIFIED-WITHOUT-WINDOW` only. The schema accepts it. |
| `core/invalid/accepted-artifact-without-verification.json` | Schema, and rule `ART-ACCEPTED-VERIFIED` |
| `core/invalid/assumption-invalid-shape.json` | Schema, and rule `ASSUMPTION-SHAPE` |
| `core/invalid/bad-unknown-priority.json` | Schema, and rule `UNKNOWN-SHAPE` |
| `core/invalid/finding-invalid-confidence.json` | Schema, and rule `FINDING-SHAPE` |
| `core/invalid/missing-project-state.json` | Schema, and rule `CORE-REQUIRED-FIELDS` |
| `core/invalid/requirement-invalid-status.json` | Schema, and rule `REQ-SHAPE` |
| `core/invalid/runtime-overclaim.json` | Schema, and rule `RUNTIME-OVERCLAIM` |
| `core/invalid/task-completed-without-verifier.json` | Schema, and rule `TASK-COMPLETED-EVIDENCED` |
| `patch-0.5/invalid/actor-in-0.5-envelope.json` | Schema: a 0.5 envelope must not carry `actor` (section 6.1) |
| `patch-0.5/invalid/empty-accepted-by.json` | Schema |
| `patch-0.5/invalid/missing-accepted-by.json` | Schema |
| `patch-0.5/invalid/missing-proposed-by.json` | Schema |
| `patch-0.5/invalid/lpc-version-path.json` | Schema: `/lpc_version` is a protected path (section 6.3) |
| `patch-0.5/invalid/protected-history-path.json` | Schema: `/history` is a protected path |
| `patch/invalid/bad-op.json` | Schema: `move` is not a permitted operation (section 6.2) |
| `patch/invalid/missing-actor.json` | Schema: a 0.4 envelope requires `actor` |
| `patch/invalid/protected-path.json` | Schema: `/contract_id` is a protected path |
| `patch/invalid/revision-conflict.json` | The revision guard (section 6.3, item 1). The schema accepts it. |
| `patch/invalid/locked-overwrite.json` | The locked-record guard (section 6.3, item 4). The schema accepts it. |
| `profile/invalid/missing-field-families.json` | Schema |
| `profile/invalid/wrong-inherits.json` | Schema |
| `sessions/invalid/bad-conformance-level.json` | Schema |
| `sessions/invalid/fabricated-integrity.json` | Schema: an integrity value must be a real SHA-256 digest or null |
| `sessions/invalid/live-session-claims-an-end.json` | Schema: a live session has no end revision |
| `sessions/invalid/missing-host.json` | Schema |
| `sessions/invalid/unknown-field.json` | Schema: the sidecar holds no free-text log |
| `sessions/invalid/duplicate-session-id.json` | Section 11 rule: session ids are unique. The schema accepts it. |
| `sessions/invalid/ends-before-it-started.json` | Section 11 rule: `ended_at` is never earlier than `started_at`. The schema accepts it. |
| `sessions/invalid/revision-goes-backwards.json` | Section 11 rule: `end_revision` is never earlier than `base_revision`. The schema accepts it. |
| `manifest/invalid/absolute-path.json` | Schema: a machine-specific path is not portable. The path in it is invented. |
| `manifest/invalid/bad-hash.json` | Schema |

The cases that only a rule rejects are the important ones: a validator that checks the
schema and nothing else accepts them.

## Patch bases

A patch case applies to a contract of its own format:

- `patch/` applies to `core/valid/completed-deliverable.json` (revision 2);
- `patch-0.5/` applies to `core-0.5/valid/provenance-split.json` (revision 1).

## Licence

These files are licensed under the Creative Commons Attribution 4.0 International licence,
like the rest of this repository's examples.
