# Changelog

Versions here are **contract format** versions: the value of `lpc_version` inside a
`*.lpc.json`. Tools that implement the format carry their own version numbers and move
independently.

The normative text for 0.5 is `LPC-0.5-Specification.md`. This file records what each
version changed and why.

## 0.5 (frozen 2026-10-02)

Theme: **provenance of claims.** 0.4 recorded what a project decided. 0.5 records who
authored it, who authorised it, what went wrong, who prevailed when there was a dispute,
whether a fix was shown to hold, and what was still in flight when the session stopped.

Five changes. The first is breaking; the other four are additive.

### 1. `history[]` provenance split (BREAKING)

`actor` is **removed**. Each history entry now carries:

| Field | Meaning |
| --- | --- |
| `proposed_by` | who authored the change (required) |
| `accepted_by` | who authorised applying it (required, may be null while unaccepted) |
| `applied_by` | the tool that wrote the file, stamped by that tool |
| `trigger` | manual, session-start, pre-compaction, post-compaction, session-end, scheduled, drift-detected |

A single `actor` could not distinguish the author of a change from its authoriser, which
is the question an audit asks first. The reference validator rejects `actor` on a 0.5
contract and requires both `proposed_by` and `accepted_by`.

Patch envelopes follow: a 0.5 patch carries `proposed_by` and `accepted_by` where a 0.4
patch carried `actor`. The two shapes are not interchangeable, and the patch tool refuses
the wrong one rather than ignoring the surplus field: it rejects a 0.5 contract whose patch
carries `actor`, and a 0.4 contract whose patch has no `actor`.

`lpc-patch-0.5.schema.json` carries that envelope. It was missing from the freeze:
`lpc-patch-0.2.schema.json` requires `actor`, so the published patch schema rejected every
valid 0.5 patch while the validator and the tool enforced the new shape. The breaking
change had shipped everywhere except in the schema a patch would be checked against. Seven
fixtures cover it, and each invalid one is rejected by the schema itself rather than only
by the tool.

### 2. `faults[]` at the top level

A fault log inside the contract, with `$defs.fault`, `$defs.remediation` and the shared
`$defs.cause` axis. Required per record: `id`, `class`, `cause`, `attempted`, `observed`,
`detected_by`, `occurrences`, `remediation`. A remediation is `{kind, statement, status}`.

The point is not the list. It is that a remediation is a claim, so the validator now
checks whether the claim is answerable: a `verified` remediation must name a
`verified_window`, and that window must describe a **period** (a range, or a count of
occasions) rather than a single date. A fix observed once on one day is not a fix shown
to hold.

### 3. `corrections[].pushback`

What happened when the human and the model disagreed: `claim_type`, `cause`,
`assertions_before_correction`, `prevailing_party`, plus optional `resisted`,
`turns_to_resolution`, `detectable_by_model`, `cost_before_correction` and `note`.

Three things are now errors rather than style: recording a preference as a correction,
claiming resistance with zero assertions, and a zero turn count on a dispute that
happened in conversation.

### 4. `artifacts[].persistence`

`{class: durable | ephemeral}` with optional `promoted_to`, `recreation_cost`,
`rebuilt_count` and `rationale`. `class` describes **where the artifact lives** and is
never inferred from its role.

Accepting an artifact that is ephemeral and unpromoted is an error: accepting a record
says the project relies on it, and an ephemeral artifact will not exist next session. A
checkpoint additionally reports **not clean** while any ephemeral artifact above trivial
recreation cost remains unpromoted. The cost of an abandoned tool is not that it is
rebuilt, it is that its defects are rebuilt with it.

### 5. `continuation.in_flight` and `continuation.checkpoint_policy`

`in_flight` records what was interrupted: `{id, text, state}` with optional `locator` and
`resumption_note`. States `blocked` and `awaiting-user` require a `resumption_note`,
because both say the work stopped for a reason outside itself.

`checkpoint_policy` records when checkpoints are taken: `on`, `context_threshold`,
`block_on_stale`.

**Boundary with the SessionHandoff Spec, settled here rather than by accident:** these
fields describe continuation state *inside* one contract, which is LPC's business. SHS
describes transfer *between* sessions. Neither forecloses the other, and a pre-compaction
checkpoint emitting an SHS handoff remains open as a 0.6 question.

### Migrating a 0.4 contract

1. Set `lpc_version` to `"0.5"`.
2. In every `history[]` entry, replace `actor` with `proposed_by`, and add `accepted_by`
   (null is legitimate for a revision nobody has accepted yet). Add `applied_by` and
   `trigger` where known.
3. Nothing else is required. All four additive blocks are optional.

A 0.4 contract that has only had step 1 and 2 applied validates as 0.5. It will draw
warnings rather than errors where the new blocks are absent, which is deliberate: a
migrating contract is incomplete, not wrong.

### Known gaps in 0.5, recorded rather than hidden

- `continuation.checkpoint_policy.context_threshold` is frozen with **no documented
  consumer**. Nothing reads it and no rule polices its value. It is a field waiting for
  a harness.
- Whether a pushback block's `assertions_before_correction` was counted from a
  transcript or estimated has **no field** in 0.5. Until 0.6 adds one, state the provenance of
  any count of 2 or more in `pushback.note`; the validator warns when it is missing.
- `lpc-artifact-0.5.schema.json` does not exist. `persistence` is declared inline in the
  core schema.
- The schema `$id` URLs under `https://triunalabs.com/schemas/` do not resolve.

### Deferred to 0.6

Named here because they were planned for 0.5 and are not built. None has a field in the
schema:

- the `indeterminate` validator outcome, with stable rule identifiers
- rules marked `required` or `advisory`
- the verification-claims vocabulary: self-checked, tool-validated, user-accepted, and
  making `verified_by: "LPC validator"` credible only when accompanied by a
  validator-issued integrity hash
- a rule registry, and declared enforceability on acceptance criteria
- a field recording whether an assertion count was counted or estimated
- the SessionHandoff relationship for pre-compaction checkpoints
- a named slot for outside vocabularies (`vocabularies`): `profile.extensions` accepts
  only LPC's own profile names, so a contract cannot say which vocabulary governs its
  extra record fields

## 0.4

Requirements gained `scope_effect` (expansion, correction, clarification, authority, or
null until assessed) and `clarification`. Artifacts became first-class records with
fourteen required fields. `authority.auto_approve` arrived, holding standing permission
to accept qualifying patches in the contract rather than in a tool's settings, with a
floor it cannot reach past. Tasks gained `blocked_by` and unknowns gained `blocks`,
turning a dependency described in prose into an edge.

## 0.3

Replaced 0.2 with no compatibility seam. Nothing was on the old shape, so the format took
the fixes a seam would have deferred.

## 0.2

The first coordinated bundle: specification suite, JSON Schemas, reference validator,
patch tool, checkpoint renderers and conformance fixtures.
