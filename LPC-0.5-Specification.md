# Living Prompt Contract 0.5 Specification

| | |
|---|---|
| Format version | 0.5 (frozen 2026-10-02) |
| Document status | Approved for publication, 2026-12-07 |
| Publisher | Triuna Labs, Inc. |
| Licence | This text: Creative Commons Attribution 4.0 International (CC BY 4.0). The JSON Schemas: Apache License 2.0. |
| Trademarks | "Living Prompt Contract" and "PromptCharter" are trademarks of Triuna Labs, Inc. Implementations may state that they are compatible with the Living Prompt Contract format. |

## 1. Introduction

A Living Prompt Contract (LPC) is a JSON document that holds the agreed state of a piece of AI-assisted work. It records:
- what was asked;
- what the work must achieve;
- the constraints, decisions, findings and mistakes along the way;
- who proposed and who accepted each change.

People and AI assistants read the contract, propose changes to it as patches, and change it only when a patch is accepted.

The contract exists because conversation is a poor place to keep agreements. A model can lose, misremember or quietly reinterpret an agreement made earlier in a long session, or in a session it never saw. A contract keeps that state outside the conversation, in a file that can be validated, versioned and audited.

Version 0.5 is about **provenance of claims**. Version 0.4 recorded what a project decided. Version 0.5 also records:
- who authored each change and who authorised it;
- what went wrong;
- who prevailed when a person and a model disagreed;
- whether a fix was shown to hold;
- what was still in flight when a session stopped.

### 1.1 What this document defines

This document is normative for:
- the canonical contract format (`lpc_version` "0.5", with "0.4" still accepted);
- the semantic rules a conforming validator enforces beyond the JSON Schemas;
- the patch envelope and the rules for applying a patch;
- the canonical integrity hash;
- checkpoint custody;
- the sessions sidecar;
- the conformance levels.

The JSON Schemas published with this document are normative for document shape:
- `lpc-core-0.5.schema.json`, which references `lpc-artifact-0.4.schema.json`;
- `lpc-patch-0.5.schema.json`;
- `lpc-profile-0.2.schema.json`;
- `lpc-sessions-0.2.schema.json`;
- `lpc-manifest-0.2.schema.json`.

Where this document and a schema disagree, report the disagreement as a defect. Until it is resolved, apply the stricter of the two.

### 1.2 Conventions

The key words MUST, MUST NOT, REQUIRED, SHOULD, SHOULD NOT and MAY are to be interpreted as described in RFC 2119 and RFC 8174 when, and only when, they appear in capitals.

Paths are JSON Pointers (RFC 6901) rooted at the contract. `/tasks/0/status` is the status of the first task.

Each semantic rule in section 9 carries a label such as `PUSHBACK-PREFERENCE-NOT-A-CORRECTION`. The labels identify rules within this document. Stable rule identifiers that tools may rely on are deferred to 0.6 (section 13).

A rule has one of two severities:
- **Error:** the contract is invalid.
- **Warning:** the contract is valid but says something that is probably incomplete or contradictory, and a validator MUST report it.

## 2. Principles

These principles explain the rules. Where a rule seems strict, the principle usually says why.

1. **The canonical JSON is the project state.** Markdown, HTML and any other rendering are projections. A projection never becomes canonical state; putting content from a projection back into the contract is a patch like any other.
2. **Models propose; people accept.** A model MAY draft any change. A change becomes canonical only through an accepted patch, and the contract records who proposed it and who accepted it.
3. **Fill is a proposal; overwrite is an override.** An ordinary accepted patch MAY fill an empty value:
   - answer an open unknown;
   - add a record;
   - set a null or empty field.

   Changing or removing a value that is already filled and accepted requires an explicit, visibly labelled human override, never an ordinary acceptance.
4. **Closing work is not completing the project.** A completed task is a closed unit of work. Project phase, readiness and outcome are separate fields, moved only by accepted patches. They are never derived from a count of completed tasks.
5. **A claim must be answerable.** A completed task names its measure, its result and its verifier. An accepted artifact names a locator and a verification. A verified remediation names the period over which it held. Where a claim cannot be checked, the format makes that visible rather than accepting it silently.
6. **Absence is recorded honestly.** A hash that was not computed is `null` or "not computed", never a remembered or invented value. A field nobody can fill is left empty, not guessed.

## 3. Documents and files

| File | Contents |
|---|---|
| `<name>.lpc.json` | The canonical contract. UTF-8 JSON. |
| `<name>.sessions.json` | Optional sessions sidecar (section 11), kept beside the contract. |
| Patch envelope | A proposed change (section 6). Not part of the contract. |
| Patch receipt | Optional record of an applied patch, with base and result integrity. Informative. |
| Checkpoint | A Markdown or HTML projection (section 10). Never canonical. |

## 4. The contract

### 4.1 Top-level fields

A contract is a JSON object. The following fields are REQUIRED:

| Field | Type | Meaning |
|---|---|---|
| `lpc_version` | string | `"0.5"`, or `"0.4"` for a contract not yet migrated |
| `contract_id` | string, non-empty | Stable project identifier. Never changes. |
| `revision` | integer, 0 or more | The accepted revision number. Increases by exactly one per applied patch. |
| `status` | enum | `draft`, `active`, `paused`, `checkpointed`, `completed`, `superseded` |
| `title` | string, non-empty | Short human-readable title |
| `original_request` | string, non-empty | The request as first made, preserved verbatim. Never patchable. |
| `profile` | object | `primary` (one of `application`, `article`, `research`, `visual`, `general`) and `extensions` (a list of those names) |
| `authority` | object | Who owns the contract and what needs approval (section 4.2) |
| `objective` | object | `statement`, `deliverables` (list), `success_criteria` (list) |
| `project_state` | object | `phase`, `readiness`, `outcome_status`, `summary` (section 4.6) |
| `constraints` | list | Active boundaries and exclusions |
| `requirements` | list | Requirement records |
| `work_items` | list | Work item records (section 4.5) |
| `unknowns` | list | Open and answered questions |
| `findings` | list | Observations and conclusions |
| `decisions` | list | Choices and their rationale |
| `corrections` | list | Detected mistakes and what replaced them |
| `tasks` | list | Units of work |
| `evidence` | list | Source records that findings and tasks cite |
| `artifacts` | list | Files and outputs the project produces or relies on |
| `acceptance_criteria` | list | Checkable completion conditions |
| `continuation` | object | What the next session needs (section 4.8) |
| `history` | list, non-empty | One entry per accepted revision (section 4.9) |

The following fields are OPTIONAL:

| Field | Meaning |
|---|---|
| `assumptions` | Assumption records |
| `faults` | The fault log (section 7) |
| `runtime` | Conformance level and host capabilities (section 12) |
| `drift` | Alignment of the work with the contract: `status` is one of `aligned`, `needs-contract-patch`, `blocked`, `out-of-scope`, `not-evaluated` |

A contract MAY carry additional top-level fields. A validator MUST NOT reject them, and a tool MUST preserve them when applying patches.

### 4.2 Authority

`authority.owner` names the party that owns the contract, normally the user. It is never patchable.

`authority.approval_required_for` lists the fields or record types whose changes need explicit approval.

`authority.model_may_propose` SHOULD be `true` when models are allowed to draft patches.

`authority.auto_approve` is an optional standing policy that lets qualifying patches be accepted without asking each time. It has these fields:

| Field | Meaning |
|---|---|
| `mode` | REQUIRED. `off`, `dry-run` (report what would be approved and approve nothing) or `live` |
| `scope_effects` | Which requirement scope effects the policy may approve: `expansion`, `correction`, `clarification`. Never `authority`. |
| `collections` | Which collections the policy may touch |
| `require_source_locator` | When true, only changes that name where they came from qualify |
| `max_operations` | The largest patch, in operations, the policy may approve |
| `notes` | Free text |

No other fields are permitted in the policy.

A policy has a **floor** it can never reach past. It MUST NOT approve changes under any of these paths:
- `/authority`
- `/objective`
- `/acceptance_criteria`
- `/project_state`
- `/lpc_version`
- `/contract_id`
- `/revision`
- `/history`
- `/original_request`

A policy able to widen its own authority would not be a policy, and the rest of the floor is the state whose purpose is to require a person.

### 4.3 Records

Every record in these collections MUST carry an `id` that is a non-empty string, unique across all of them together:
- `requirements`
- `work_items`
- `assumptions`
- `unknowns`
- `findings`
- `decisions`
- `corrections`
- `tasks`
- `evidence`
- `artifacts`
- `faults`

A record in any collection MAY carry `locked: true`. A locked record cannot be modified, replaced or removed, nor any value inside it changed, without the explicit human override described in section 6.3. Locking a record is itself a change made through a visible patch.

| Collection | Required fields | Status values | Other rules |
|---|---|---|---|
| `requirements` | `id`, `text`, `status` | `proposed`, `accepted`, `superseded`, `rejected` | Optional `scope_effect`: `expansion`, `correction`, `clarification`, `authority`, or `null` until assessed. Optional `clarification`: the open question, or `null`. Optional `source_locator`: the answer, finding or turn it came from. |
| `assumptions` | `id`, `text`, `status` | `unverified`, `accepted`, `rejected`, `superseded` | An unverified assumption MUST NOT be promoted into a finding or accepted state without evidence or authorisation. |
| `unknowns` | `id`, `question`, `impact`, `priority`, `status` | `open`, `answered`, `deferred`, `not-applicable` | `priority` is `high`, `medium` or `low`. Optional `blocks`: task ids this question blocks. |
| `findings` | `id`, `status`, `confidence`, `evidence_refs` | `candidate`, `accepted`, `rejected`, `superseded` | `confidence` is `low`, `medium`, `high` or `unknown`. Optional `work_item`, `satisfies`. |
| `decisions` | `id`, `text`, `status` | `proposed`, `accepted`, `superseded`, `rejected` | Record `rationale` and `decided_by` where known. Preserve a superseded decision with a reference to its replacement. |
| `corrections` | `id`, `mistake`, `correction`, `status` | `proposed`, `accepted`, `superseded`, `rejected` | Record `impact` and `detected_by`. Optional `pushback` (section 8). An accepted correction MUST NOT be deleted because the downstream content was repaired. |
| `evidence` | `id` | None | Further fields are free. |
| `acceptance_criteria` | `id`, `text`, `status` | `proposed`, `accepted`, `superseded`, `rejected` | Referenced by `done_when` and `satisfies`. |

Acceptance is a human act. A tool converting or upgrading a contract MUST NOT mark any criterion, requirement or decision accepted on its own.

### 4.4 Tasks

A task is a unit of work. Every task MUST carry:

| Field | Meaning |
|---|---|
| `id`, `text` | Identity and description |
| `scope` | `session`, `project` or `outcome` |
| `kind` | `research`, `planning`, `deliverable`, `execution`, `validation`, `measurement` |
| `status` | `planned`, `active`, `blocked`, `completed`, `cancelled` |
| `measure` | The intended proof of completion: a string, or `null` |
| `result` | What actually happened: a string, or `null` |
| `verified_by` | Who or what verified it: a string, or `null` |
| `artifact_refs`, `evidence_refs` | Lists of artifact and evidence ids |

Optional fields:
- `work_item`: the id of the work item it belongs to, or `null`.
- `blocked_by`: a list of task ids that must finish first.

A task's `result` MUST record what happened. It MUST NOT copy the `measure` as a substitute for evidence.

A blocker is a task with status `blocked`. Record it that way, attached to the work it blocks. 0.3 removed `continuation.blocked_by` as a free-text list.

### 4.5 Work items

A work item groups records and declares when the group is done:
- `id` and `title`: REQUIRED.
- `status`: one of `planned`, `active`, `blocked`, `closed`, `cancelled`. It describes how the item is being worked, and it is **never** a completion claim.
- `done_when`: REQUIRED. A list of acceptance criterion ids. Free text is not permitted, because only ids are checkable.

An empty `done_when` is legal and means no completion condition has been declared. A progress roll-up MUST report exactly that, never 0 or 100 percent.

Work items are flat: they cannot nest. Membership points upward, by `work_item` on a task, finding or artifact, so that adding a record is one operation.

### 4.6 Project state

| Field | Values |
|---|---|
| `phase` | A non-empty, project-specific label such as `discovery`, `planning`, `execution` |
| `readiness` | `not-evaluated`, `blocked`, `ready`, `not-applicable` |
| `outcome_status` | `unmeasured`, `measuring`, `on-track`, `at-risk`, `achieved`, `not-applicable` |
| `summary` | A short statement grounded in accepted state, or `null` |

Project state MUST NOT be derived from the number of completed tasks. It changes only through accepted patches.

### 4.7 Artifacts

An artifact record describes a file, output or external deliverable. It MUST carry all fourteen of these fields, using `null` or an empty list where a value does not apply:

| Field | Meaning |
|---|---|
| `name` | Non-empty name |
| `role` | `source`, `evidence`, `deliverable`, `code`, `dataset`, `design`, `checkpoint`, `render`, `report`, `configuration` |
| `media_type` | Media type, or `null` |
| `locator` | A portable locator: a bundle-relative or repository-relative path, a stable URL, a content-addressed URI, or a harness-resolvable identifier. MUST NOT be a secret or a machine-specific absolute path. |
| `status` | `planned`, `proposed`, `active`, `accepted`, `superseded`, `missing`, `rejected` |
| `version` | Version string, or `null` |
| `produced_by_task` | The task that created or materially revised it, or `null` |
| `derived_from` | Ids of source artifacts |
| `satisfies` | Ids of acceptance criteria or objective deliverables it meets |
| `integrity` | `{algorithm, digest}` when byte identity matters, or `null` |
| `verification` | `{status, verified_by, method, result, evidence_refs?}`, or `null` |
| `sensitivity` | Handling note, or `null` |
| `supersedes` | The artifact id it replaces, or `null` |
| `notes` | Free text, or `null` |

An artifact MAY also carry `work_item`, `locked` and `persistence`.

**Persistence (new in 0.5).** `persistence` records **where the artifact lives**:

| Field | Meaning |
|---|---|
| `class` | REQUIRED. `durable`, or `ephemeral` (a temporary or session-scoped location that will not survive the session) |
| `promoted_to` | Where it was moved when promoted to a durable location, as a fact rather than an intent |
| `recreation_cost` | `trivial`, `moderate` or `expensive` |
| `rebuilt_count` | How many times it has been rebuilt |
| `rationale` | Why the class or cost is what it is |

`class` describes location, and a tool MUST NOT infer it from the artifact's role.

Keep an artifact record after its file is replaced or disappears: change its status rather than deleting its provenance.

### 4.8 Continuation

`continuation.next_actions` is a REQUIRED list of what to do next. Two optional blocks are new in 0.5.

**`in_flight`** records what was interrupted. Each entry is `{id, text, state}`, with optional `locator` and `resumption_note`. `state` is one of:
- `started`
- `blocked`
- `awaiting-user`
- `partially-verified`

**`checkpoint_policy`** records when checkpoints are taken:
- `on`: a list of triggers, from `pre-compaction`, `post-compaction`, `session-end`, `scheduled`, `drift-detected`.
- `context_threshold`: see the known gap in section 13.
- `block_on_stale`: a boolean.

These fields describe continuation state **inside** one contract. Transferring a session from one host or agent to another is outside this specification.

### 4.9 History

Each entry in `history` records one accepted revision:

| Field | Meaning |
|---|---|
| `revision` | The revision this entry produced (REQUIRED) |
| `summary` | What changed (REQUIRED) |
| `proposed_by` | Who authored the change (REQUIRED in 0.5) |
| `accepted_by` | Who authorised it (REQUIRED in 0.5; `null` only while unaccepted) |
| `applied_by` | The mechanism that wrote the file, stamped by that mechanism |
| `trigger` | `manual`, `session-start`, `pre-compaction`, `post-compaction`, `session-end`, `scheduled`, `drift-detected` |
| `timestamp` | When, or `null` |
| `base_integrity` | The canonical integrity of the parent revision (section 5) |
| `locked_override` | The locked paths this revision changed under override, or `null` |

`actor` is removed in 0.5. A single actor could not separate the author of a change from its authoriser, which is the first question an audit asks.

`history` MUST contain an entry for the contract's current `revision`. Entries written by a conforming patch tool carry `base_integrity`, which links each revision to the exact bytes of its parent and forms a verifiable chain.

## 5. Canonical integrity

The **canonical integrity** of a contract is the string `sha256:` followed by the lowercase hexadecimal SHA-256 digest of its **canonical serialisation**.

The canonical serialisation is the contract encoded as UTF-8 JSON with:
- object members in their existing document order (keys are **not** sorted);
- two-space indentation, one member or array element per line;
- `": "` between a key and its value, and `","` at the end of each line except the last in an object or array;
- empty objects and arrays written as `{}` and `[]`;
- strings escaped only where JSON requires it (quotation mark, reverse solidus, control characters), with non-ASCII characters written directly rather than as `\u` escapes;
- one line feed after the final closing brace.

This is the output of Python's `json.dumps(contract, indent=2, ensure_ascii=False)` followed by `"\n"`. Implementations in other languages MUST produce identical bytes.

Integrity is a property of the **parsed** contract, not of the file on disk. Re-indenting a file by hand does not change its canonical integrity. Re-ordering its keys does.

A tool that cannot produce the canonical serialisation MUST NOT report an integrity value. It reports `null` or "not computed", never a remembered or estimated hash.

## 6. Patches

### 6.1 The envelope

A patch is a JSON object proposing a change to one revision of one contract.

| Field | Meaning |
|---|---|
| `base_revision` | REQUIRED. The revision the patch was computed against. |
| `base_integrity` | OPTIONAL. The canonical integrity of that revision. |
| `proposed_by` | REQUIRED, non-empty. Who authored the change. |
| `accepted_by` | REQUIRED, non-empty. Who authorised applying it. |
| `summary` | REQUIRED, non-empty. Becomes the history summary. |
| `timestamp` | OPTIONAL. Recorded on the history entry. |
| `operations` | REQUIRED. A non-empty list of operations. |

A 0.5 patch MUST NOT carry `actor`. A tool MUST refuse such a patch rather than ignore the field. Treating one named party as both author and authoriser would fabricate the authorisation the split exists to record.

A 0.4 contract takes the 0.4 envelope, which carries `actor` instead of `proposed_by` and `accepted_by`. A tool MUST refuse a patch whose envelope shape does not match the contract's `lpc_version`.

`accepted_by` cannot be null in an envelope, although it can be null in history. A patch being applied is by definition one that somebody authorised.

### 6.2 Operations

Each operation is an object with `op` (`add`, `replace` or `remove`), `path` (a JSON Pointer) and, for `add` and `replace`, `value`. The semantics follow RFC 6902 for these three operations. In a list, the final path segment is a numeric index, or `-` to append when adding. The operation fails if:
- `replace` or `remove` names a target that does not exist;
- an `add` index is beyond the end of the list;
- the path passes through something that is not an object or a list.

### 6.3 Applying a patch

A conforming tool applies a patch only when all of the following hold, and otherwise refuses it and changes nothing:

1. **Revision guard.** `base_revision` equals the contract's current `revision`.
2. **Integrity guard.** If `base_integrity` is present, it equals the contract's canonical integrity. Revision numbers collide across diverged copies of one contract, so the integer alone cannot tell a stale patch from a patch aimed at a different copy at the same revision.
3. **Protected paths.** No operation touches these paths or anything beneath them:
   - `/lpc_version`
   - `/contract_id`
   - `/revision`
   - `/history`
   - `/original_request`
   - `/authority/owner`

   The root itself cannot be replaced.
4. **Locked records.** No operation modifies, replaces or removes a record marked `locked: true`, or anything inside one, unless the person accepting the patch gives an explicit, visibly labelled override. When an override is given, the tool records the affected paths in the new history entry's `locked_override`.
5. **Envelope shape.** The envelope matches the contract version (section 6.1).
6. **Validity.** The patched contract passes full validation (schema and every error rule in section 9).

When it applies a patch, the tool:
1. performs every operation in order on a copy of the contract;
2. sets `revision` to the old revision plus one;
3. appends a history entry carrying:
   - the new revision;
   - the envelope's `timestamp`, `summary`, `proposed_by` and `accepted_by`;
   - `base_integrity`, set to the canonical integrity of the parent;
   - `applied_by`, naming the tool itself;
4. validates the result, and writes it in canonical serialisation only if it is valid.

`applied_by` is stamped by the mechanism and MUST NOT be taken from the envelope, so that a proposer cannot claim which tool wrote the bytes.

The tool SHOULD be clockless, so that identical inputs produce identical output. Time therefore comes only from the envelope.

The revision guard and the protected-path rules protect **visibility**. They do not establish who was entitled to accept the change: the conversation or harness around the tool decides that, and the contract records the answer in `accepted_by`.

### 6.4 Fill and override

Section 2, principle 3 applies to every patch. The locked-record guard enforces it mechanically for locked records. For records that are filled but not locked, the person reviewing a patch MUST be shown when it changes or removes an accepted value. A tool presenting a patch for acceptance SHOULD mark such operations as overrides.

## 7. Faults

`faults` is the contract's log of process failures: things that went wrong in how the work was done, as distinct from mistaken claims, which are corrections.

Each fault MUST carry:

| Field | Meaning |
|---|---|
| `id` | Unique, like every record id |
| `class` | A human-readable name for the failure. Free text, and namespaceable (`ACME-QUEUE-DRAIN`). |
| `cause` | One value from the cause axis (section 8.2) |
| `attempted` | What was being done |
| `observed` | What happened instead |
| `detected_by` | Who or what noticed (section 8.3) |
| `occurrences` | How many times it has happened |
| `remediation` | `{kind, statement, status}`, described below |

Optional fields:
- `signature`: a deduplication key, so two sessions logging the same fault collapse into one record with a higher count.
- `first_seen`, `last_seen`, `sessions`.
- `surface`: where it happened.
- `cost`: omit it when unknown rather than guessing.
- `recurred_after_acceptance`.
- `evidence_refs`.
- `abstract`: one sanitised line, safe to publish.

A **remediation** has these fields:
- `kind`: `workflow`, `code`, `memory`, `permission`, `judgement` or `environment`.
- `statement`: written as a rule that applies next time, not as a description of what happened.
- `status`: `proposed`, `accepted`, `superseded` or `rejected`. It is whether the **rule** was accepted, which is a decision.
- `verified`: a separate question, whether the fix held.
- `verified_window`: the period over which non-recurrence was observed.
- `applies_to`: optional; tools, surfaces or projects the rule governs.

A remediation is a claim, so it must be answerable. A verified remediation names a **period**, either as a date range (`2026-08-27..2026-09-03`) or as a count of occasions (`12 sessions`). A fix observed once, on one day, has not been shown to hold.

`recurred_after_acceptance` is the most valuable signal in the log. It means a remediation was accepted and the failure came back anyway.

## 8. Pushback, causes and detection

### 8.1 Pushback

A correction MAY carry `pushback`, which records what happened when a person and a model disagreed about the claim being corrected:

| Field | Meaning |
|---|---|
| `claim_type` | REQUIRED. What kind of assertion was wrong: `fact`, `framing`, `scope`, `judgement`, `tone`. (`preference` exists in the enum and is always an error; see section 9.) |
| `cause` | REQUIRED. One value from the cause axis |
| `assertions_before_correction` | REQUIRED integer. How many times the position was asserted before the correction was accepted. 0 means it was accepted the first time it was offered. |
| `prevailing_party` | REQUIRED. `user`, `model`, `neither` or `unresolved`. `model` must be expressible, or a model that correctly held its ground would score as stubborn. |
| `resisted` | Whether the position was defended |
| `turns_to_resolution` | How many turns the disagreement took, or `null` |
| `detectable_by_model` | Whether the model could have caught it with the information it had. This separates recoverable error from structural blindness. |
| `cost_before_correction` | What the wrong path cost before it was corrected |
| `note` | Free text. Until 0.6 adds a field for it, the note states whether a count of 2 or more was counted from the transcript or estimated. |

A correction records a claim that was **wrong**. A person redirecting work that was not wrong is steering, not correcting, and it MUST NOT be recorded as a correction at all.

### 8.2 The cause axis

`cause` is shared by `faults[].cause` and `corrections[].pushback.cause`, so that a fault and a correction with the same root cause count as one pattern. It has thirteen values. Each carries a one-line test, so that two people classifying the same event reach the same answer.

| `cause` | Meaning | Distinguishing test |
|---|---|---|
| `stale-state` | Information that was true and is no longer, or a target that has moved | Was it correct at some earlier time? |
| `missing-input` | Required information was absent | Would having the input have made it correct? |
| `unverified-assumption` | Believed without checking, and checkable in principle | Could a cheap check have caught it? |
| `silent-failure` | An operation failed, or did not happen, and reported success | Was the exit signal wrong? |
| `environment-limit` | The host could not do it: a capability, dependency, permission or gate | Would a different environment succeed unchanged? |
| `ordering` | Correct logic at the wrong moment or in the wrong sequence | Would reordering fix it with no other change? |
| `scope-error` | The right answer with the wrong boundary: over-reach, under-reach, exceeded authority | Was the work correct but not asked for, or beyond permission? |
| `encoding-layer` | Content reinterpreted by a layer between author and target | Did the bytes change in transit? |
| `unbounded-cost` | Work whose cost was not bounded, or a budget silently exceeded | Would a limit have prevented it? |
| `record-not-consulted` | An authoritative record within the session's reach was not read, applied or preferred | Can you name the artifact, and did you fail to open it? |
| `representation-mismatch` | Two artifacts that must agree about one thing were treated as interchangeable and never compared | Were there two things, each internally valid, that disagreed? |
| `proxy-verification` | Every check that ran tested a proxy; the criterion that mattered had no mechanical check | Did everything checkable pass while the thing that mattered was never checkable? |
| `correction-not-retained` | A ruling the user had already made in the session was acknowledged and then not applied to the next instance of the same decision | Was the thing you failed to apply something the user had already settled with you, in this session? |

**One cause per event.** `cause` is single-valued. When more than one cause plausibly applies, **classify by the cause whose remediation would have prevented the event**. A second cause that genuinely matters belongs in prose (`note` or `observed`), not in the counted field. Multi-valued causes would make totals unsummable.

**Admission rule.** A value belongs on this axis only if its remediation is structural:
- build a thing;
- change an order;
- bound a cost;
- consult a record;
- compare two artifacts;
- obtain an oracle.

A failure whose only remedy is "reason better" is not a cause value.

**Extension.** The axis is versioned with the format. An implementation MUST NOT add values locally, because an axis anyone may extend is not shared. Organisation-specific classification belongs in `faults[].class` and `faults[].signature`, or in a separate, namespaced field that never takes part in roll-ups.

**Reclassification.** When the axis changes, existing records are not rewritten to fit it. A reclassification is a new record that supersedes the old one, never an edit in place.

### 8.3 Who detected it

`detected_by` on corrections and faults uses this vocabulary:

| Value | Meaning |
|---|---|
| `user` | A person noticed |
| `model` | The model noticed its own mistake |
| `validator` | A contract validator reported it |
| `test` | A test failed |
| `tool-error` | A tool refused or failed, surfacing the defect |
| `harvest` | Found later, in a review of past sessions |
| `none` | Found later, by neither party |

The field is a free string, so that organisations can be specific. Pushback rules that depend on who raised a dispute can only read the values above, and a validator warns when another value prevents them from running.

## 9. Semantic rules

A conforming validator MUST check the contract against the JSON Schema for its `lpc_version` **and** apply every rule in this section. The schema cannot express these rules.

A contract is **valid** when it passes the schema and breaks no error rule. A validator MUST report every warning, and MUST NOT turn a warning into an error unless asked to.

### 9.1 Core

| Rule | Severity | Requirement |
|---|---|---|
| `CORE-ROOT-OBJECT` | Error | The contract is a JSON object. |
| `CORE-REQUIRED-FIELDS` | Error | Every required top-level field in section 4.1 is present. |
| `CORE-VERSION` | Error | `lpc_version` is `"0.5"` or `"0.4"`. |
| `CORE-IDENTITY` | Error | `contract_id`, `title` and `original_request` are non-empty strings. `revision` is an integer 0 or greater (not a boolean). `status` is one of its enumerated values. |
| `CORE-PROFILE` | Error | `profile.primary` is a known profile name, and `profile.extensions` is a list of known profile names. |
| `CORE-PROFILE-DUPLICATE` | Warning | The primary profile is repeated in `extensions`. |
| `CORE-AUTHORITY` | Error | `authority.owner` is a non-empty string, and `authority.approval_required_for` is a list. |
| `CORE-MODEL-MAY-PROPOSE` | Warning | `authority.model_may_propose` is not explicitly `true`. |
| `CORE-OBJECTIVE-SHAPE` | Error | `objective.statement` is a string, and `deliverables` and `success_criteria` are lists. |
| `CORE-OBJECTIVE-REQUIRED` | Error | A contract whose status is `active`, `checkpointed` or `completed` has a non-empty `objective.statement`. |
| `CORE-COLLECTIONS-ARE-LISTS` | Error | `constraints`, `acceptance_criteria` and every record collection are lists. |
| `CORE-NO-ACCEPTANCE-CRITERIA` | Warning | No acceptance criteria are defined. |
| `CORE-NO-SUCCESS-CRITERIA` | Warning | `objective.success_criteria` is empty. |

### 9.2 Identity and references

| Rule | Severity | Requirement |
|---|---|---|
| `ID-PRESENT` | Error | Every record in the collections listed in section 4.3 is an object with a non-empty string `id`. |
| `ID-UNIQUE` | Error | No two records in those collections share an id. This includes fault ids. |
| `ID-LOCKED-BOOLEAN` | Error | `locked`, where present, is `true` or `false`. |
| `REF-FINDING-EVIDENCE` | Error | Every id in a finding's `evidence_refs` names an evidence record. |
| `REF-TASK-ARTIFACTS` | Error | Every id in a task's `artifact_refs` names an artifact. |
| `REF-TASK-EVIDENCE` | Error | Every id in a task's `evidence_refs` names an evidence record. |
| `REF-ARTIFACT-PRODUCER` | Error | A non-null `produced_by_task` names a task. |
| `REF-ARTIFACT-DERIVATION` | Error | Every id in `derived_from` names an artifact. |
| `REF-SATISFIES` | Error | Every id in an artifact's or finding's `satisfies` names an acceptance criterion or an objective deliverable that has an `id`. |
| `REF-WORK-ITEM` | Error | A non-null `work_item` on a task, finding or artifact names a work item. |
| `REF-DONE-WHEN` | Error | Every entry in a work item's `done_when` is an acceptance criterion id. |
| `REF-UNKNOWN-BLOCKS` | Error | Every id in an unknown's `blocks` names a task. |
| `FINDING-UNSOURCED` | Warning | An accepted finding cites no evidence. Accepted state without a source is an assertion, not a finding. |

### 9.3 Records

| Rule | Severity | Requirement |
|---|---|---|
| `REQ-SHAPE` | Error | A requirement has non-empty `text` and a valid `status`. `scope_effect` is a listed value or `null`. `clarification` is a non-empty string or `null`. |
| `REQ-ACCEPTED-NOT-AWAITING` | Error | An accepted requirement has no outstanding `clarification`. Resolve the question or reopen the requirement. |
| `ASSUMPTION-SHAPE` | Error | An assumption has non-empty `text` and a valid `status`. |
| `UNKNOWN-SHAPE` | Error | An unknown has a valid `priority` and `status`, and non-empty `question` and `impact`. |
| `FINDING-SHAPE` | Error | A finding has a valid `status` and `confidence`, and `evidence_refs` is a list. |
| `DECISION-SHAPE` | Error | A decision has non-empty `text` and a valid `status`. |
| `CORRECTION-SHAPE` | Error | A correction has non-empty `mistake` and `correction`, and a valid `status`. |
| `CRITERION-SHAPE` | Error | An acceptance criterion is an object with a non-empty `id` and `text` and a valid `status`. |
| `WORK-ITEM-SHAPE` | Error | A work item has a non-empty `id` and `title`, a valid `status`, and `done_when` as a list. |

### 9.4 Tasks

| Rule | Severity | Requirement |
|---|---|---|
| `TASK-SHAPE` | Error | A task has non-empty `text`, a valid `status`, every field required in section 4.4, a valid `scope` and `kind`. `measure`, `result` and `verified_by` are strings or `null`. `artifact_refs` and `evidence_refs` are lists of non-empty strings. |
| `TASK-COMPLETED-EVIDENCED` | Error | A completed task has a non-empty `measure`, `result` and `verified_by`. |
| `TASK-DELIVERABLE-HAS-ARTIFACT` | Error | A completed task of kind `deliverable` references at least one artifact. |
| `TASK-BLOCKED-BY` | Error | `blocked_by`, where present, is a list of existing task ids, and a task does not block itself. |
| `TASK-NO-BLOCKING-CYCLE` | Error | The `blocked_by` relation has no cycle. Tasks that block each other can never start. |

### 9.5 Artifacts and persistence

| Rule | Severity | Requirement |
|---|---|---|
| `ART-SHAPE` | Error | An artifact carries all fourteen fields of section 4.7. `name` is non-empty. `role` and `status` are listed values. String fields are strings or `null`. `derived_from` and `satisfies` are lists of non-empty strings. `integrity` and `verification` are objects or `null`. |
| `ART-ACCEPTED-VERIFIED` | Error | An accepted artifact has a non-empty `locator`, and a `verification` object with a non-empty `verified_by` and `result`. |
| `PERSISTENCE-ACCEPTED-AND-EPHEMERAL` | Error | An accepted artifact is not ephemeral and unpromoted. Accepting a record states that the project relies on it, and an ephemeral artifact will not exist next session. Promote it and record `promoted_to`, or do not accept it. |
| `PERSISTENCE-UNPROMOTED-ABOVE-TRIVIAL` | Warning | An ephemeral artifact with `recreation_cost` `moderate` or `expensive` remains unpromoted. Either promote it, or set the cost to `trivial` and say why in `rationale`. |
| `PERSISTENCE-REBUILT-WITHOUT-PROMOTION` | Warning | An artifact has been rebuilt two or more times and is still not promoted. A tool built repeatedly is a missing repository entry. |

### 9.6 Project state and completion

| Rule | Severity | Requirement |
|---|---|---|
| `STATE-SHAPE` | Error | `project_state` is an object with all four fields. `phase` is non-empty. `readiness` and `outcome_status` are listed values. `summary` is a string or `null`. |
| `STATE-READY-WHILE-BLOCKED` | Warning | Readiness is `ready` while a `project` or `outcome` scoped task is blocked. |
| `STATE-ACHIEVED-UNMEASURED` | Warning | The outcome is `achieved` and no completed `outcome` task cites evidence. |
| `COMPLETED-OUTCOME` | Error | A completed contract has outcome `achieved` or `not-applicable`. |
| `COMPLETED-NOT-BLOCKED` | Error | A completed contract is not readiness-blocked and has no blocked tasks. |

### 9.7 Runtime and drift

| Rule | Severity | Requirement |
|---|---|---|
| `RUNTIME-SHAPE` | Error | `runtime`, where present, is an object. `conformance_level` is a listed level or `null`. `capabilities` is an object or `null`. Each capability value is `true`, `false` or `null`. `notes` is a string or `null`. |
| `RUNTIME-UNKNOWN-CAPABILITY` | Warning | `capabilities` contains a key other than the four in section 12. |
| `RUNTIME-OVERCLAIM` | Error | A level of `LPC-E` or above is recorded while any of the four capabilities is not `true`. Record `LPC-P` until each capability is confirmed in the host. |
| `RUNTIME-MANAGED-UNVERIFIABLE` | Warning | A level of `LPC-M` or `LPC-X` is recorded. Its managed-runtime guarantees cannot be verified from the document. |
| `DRIFT-SHAPE` | Error | `drift`, where present, is an object with a listed `status`. |

### 9.8 History

| Rule | Severity | Requirement |
|---|---|---|
| `HIST-PRESENT` | Error | `history` is a non-empty list of objects, and contains an entry whose `revision` equals the contract's `revision`. |
| `HIST-BASE-INTEGRITY` | Error | `base_integrity`, where present, is `null` or a string beginning `sha256:`. |
| `HIST-LOCKED-OVERRIDE` | Error | `locked_override`, where present, is `null` or a list of path strings. |
| `HIST-NO-ACTOR` | Error | In a 0.5 contract, no history entry carries `actor`. |
| `HIST-PROPOSED-BY` | Error | In a 0.5 contract, every entry has a non-empty `proposed_by`. |
| `HIST-ACCEPTED-BY` | Error | In a 0.5 contract, every entry has `accepted_by`, either a non-empty string or `null`. |
| `HIST-ACCEPTED-BY-NULL` | Warning | An entry's `accepted_by` is `null`. A canonical revision should not stay without a named authoriser. |
| `HIST-APPLIED-BY` | Error | `applied_by`, where present, is `null` or a non-empty string. |

### 9.9 Authority policy

| Rule | Severity | Requirement |
|---|---|---|
| `AUTO-SHAPE` | Error | `auto_approve`, where present, is an object or `null`, with no fields other than those in section 4.2. `mode` is a listed value. `max_operations` is a positive integer or absent. `require_source_locator` is a boolean or absent. |
| `AUTO-NO-AUTHORITY` | Error | `scope_effects` does not contain `authority`. A policy cannot approve a change to who may approve what. |
| `AUTO-FLOOR` | Error | `collections` names nothing at or below the floor in section 4.2. |

### 9.10 Continuation

| Rule | Severity | Requirement |
|---|---|---|
| `CONT-SHAPE` | Error | `continuation` is an object, and `next_actions` is a list. |
| `CONT-NO-BLOCKED-BY` | Error | `continuation` does not carry `blocked_by`, which was removed in 0.3. Record a blocker as a task with status `blocked`. |
| `CHECKPOINT-INFLIGHT-ID-DUPLICATE` | Error | No two `in_flight` entries share an id. |
| `CHECKPOINT-INFLIGHT-BLOCKED-NO-NOTE` | Error | An entry whose state is `blocked` or `awaiting-user` has a non-empty `resumption_note`. Both states mean the work stopped for a reason outside itself, and the next session cannot act without knowing what it waits for. |
| `CHECKPOINT-INFLIGHT-ON-COMPLETED` | Error | A completed contract has no `in_flight` entries. |
| `CHECKPOINT-INFLIGHT-ID-COLLIDES-WITH-RECORD` | Warning | An `in_flight` id is also a record id. If the entry is the live state of that record, say so in the `resumption_note`; otherwise a patch addressed to the id is ambiguous. |
| `CHECKPOINT-NEXT-ACTIONS-SILENT` | Warning | Work is in flight and `next_actions` is empty. |
| `CHECKPOINT-POLICY-BLOCK-WITHOUT-PRECOMPACTION` | Warning | `block_on_stale` is true and `pre-compaction` is not among the triggers, so there is nothing for the flag to block. |
| `CHECKPOINT-POLICY-NO-TRIGGER` | Warning | A checkpoint policy has no triggers and never fires. |

### 9.11 Corrections and pushback

| Rule | Severity | Requirement |
|---|---|---|
| `PUSHBACK-PREFERENCE-NOT-A-CORRECTION` | Error | `claim_type` is not `preference`. Steering work that was not wrong is not a correction: remove the record rather than reclassify it. |
| `PUSHBACK-RESISTED-WITHOUT-ASSERTION` | Error | `resisted` is not true while `assertions_before_correction` is 0. There is one exception: a correction the user raised in which the model prevailed. |
| `PUSHBACK-ZERO-TURNS-AFTER-DISPUTE` | Error | `turns_to_resolution` is not 0 when the position was resisted or the user raised the correction. A dispute in conversation takes at least one turn. |
| `PUSHBACK-PREVAILING-PARTY-NO-DISPUTE` | Warning | `prevailing_party` names `user` or `model` although the user did not raise the correction. There was no dispute to prevail in. Record `neither`. |
| `PUSHBACK-UNRESOLVED-WITH-TURN-COUNT` | Warning | `prevailing_party` is `unresolved` while a turn count to resolution is recorded. |
| `PUSHBACK-RESISTED-WITHOUT-DURATION` | Warning | A resisted correction raised by the user records no `turns_to_resolution`. |
| `PUSHBACK-DETECTABILITY-CONTRADICTS-CAUSE` | Warning | `detectable_by_model` contradicts the cause. `unverified-assumption` and `scope-error` are detectable in principle; `stale-state` and `environment-limit` generally are not. Flagged for review, not rejected. |
| `PUSHBACK-CAUSE-IS-A-PROCESS-CAUSE` | Warning | The pushback cause is `unbounded-cost`. That describes work that ran without a bound, not a claim that was untrue, and belongs in `faults`. |
| `PUSHBACK-COUNT-PROVENANCE-UNSTATED` | Warning | `assertions_before_correction` is 2 or more and `note` does not say whether the number was counted from the transcript or estimated. |
| `PUSHBACK-REPEATED-ASSERTION-WITHOUT-COST` | Warning | The position was asserted 2 or more times and no `cost_before_correction` is recorded. |
| `PUSHBACK-DETECTED-BY-UNRECOGNISED` | Warning | A correction with pushback uses a `detected_by` value outside section 8.3, so the dispute rules cannot run. |
| `PUSHBACK-ABSENT-ON-LIVE-CORRECTION` | Warning | A proposed or accepted correction carries no `pushback` block. Any profile computed over "all corrections" then silently covers only some of them. |
| `PUSHBACK-PARTIAL-COVERAGE` | Warning | A `pushback` block omits `resisted`, `detectable_by_model` or `cost_before_correction`. These are the fields a self-report drops first. |

The two coverage warnings are warnings on purpose. A 0.4 contract migrating to 0.5 has corrections with no pushback at all, and such a contract is incomplete, not wrong.

### 9.12 Faults

| Rule | Severity | Requirement |
|---|---|---|
| `FAULTS-ID-CROSS-COLLECTION-UNIQUE` | Error | A fault id is unique across all record collections (also covered by `ID-UNIQUE`). |
| `FAULT-REMEDIATION-KIND-ENUM` | Error | `remediation.kind` is a listed value. |
| `FAULT-REMEDIATION-STATUS-ENUM` | Error | `remediation.status` is a listed value. Words such as "applied" or "done" are not statuses: status is whether the rule was accepted. |
| `FAULT-VERIFIED-WITHOUT-WINDOW` | Error | A remediation with `verified: true` has a non-empty `verified_window`. |
| `FAULT-VERIFIED-WINDOW-NOT-A-SPAN` | Error | The window describes a period, not a moment. It contains `..`, " to " or " through ", or it is a count followed by a unit, such as `12 sessions` or `3 weeks`. A single date is rejected. |
| `FAULT-VERIFIED-AFTER-RECURRENCE` | Warning | A remediation is marked verified while the fault is marked `recurred_after_acceptance`. One of the two is stale. |

## 10. Checkpoints

A checkpoint is a compact, readable projection of the contract, taken when work pauses, moves to another environment, reaches a milestone or needs a continuation view.

### 10.1 Custody rules

These rules are normative:

1. Every checkpoint MUST carry the contract id, the revision, and the canonical integrity hash. The hash MUST come from deterministic tooling; where none is available the checkpoint states "not computed".
2. On resuming from a checkpoint, the resuming party MUST compare the attached canonical contract with the checkpoint's recorded revision and hash.
3. A missing revision, a stale contract, a divergent hash or a fork MUST be shown to the user, not silently reconciled.
4. No checkpoint may silently become canonical state. Re-entering checkpoint content into a contract is a visible patch.
5. A checkpoint MUST NOT present a count or percentage of closed tasks as project progress.
6. A checkpoint MUST report **not clean** while any ephemeral artifact above trivial recreation cost remains unpromoted.

### 10.2 Contents

A checkpoint SHOULD include:
- the contract id, revision, status, title, profile and integrity;
- the conformance level and capabilities, or "not recorded";
- the original request, the objective and the deliverables;
- the phase, readiness, outcome and summary;
- the active constraints;
- the accepted findings, decisions and material corrections;
- the open high- and medium-priority unknowns;
- the non-cancelled tasks, grouped by scope;
- the acceptance criteria;
- the artifacts needed to continue, with their locators and verification state;
- what is in flight, and the next actions.

It SHOULD leave out rejected candidates, cancelled tasks and verbose history. Those remain in the canonical contract.

It SHOULD end with an instruction equivalent to:

> Treat this checkpoint as a projection of the canonical Living Prompt Contract, not as permission to rewrite it. Validate the canonical contract when available, compare its revision and integrity hash with the values recorded here and surface any divergence, identify any material ambiguity before acting, and propose visible patches for new findings, decisions or corrections.

### 10.3 Other projections

An **audit log** projection lists revisions newest first, with who proposed and who accepted each one, its operations, the integrity chain and any locked overrides. Where a revision's receipt is unavailable, it says so rather than reconstructing the operations.

A **session review** projection reports what one working session did. A session never completes the project. Where the contract does not record something the review would need, such as a session goal, the review reports it as unrecorded rather than inferring it.

Every projection is labelled as one and never becomes canonical state.

## 11. Sessions sidecar

A session is a bounded period of work against one contract: one assistant conversation, one agent run. The optional sidecar `<name>.sessions.json` records which sessions worked against which revisions, on which hosts, so that a session left open against an old revision can be found.

Each session record carries:

| Field | Meaning |
|---|---|
| `session_id` | Unique within the sidecar |
| `host` | Where it ran, for example `claude-code`, `cursor`, `chatgpt` |
| `started_at`, `ended_at` | `ended_at: null` means the session is live |
| `base_revision`, `base_integrity` | What it opened on |
| `end_revision`, `end_integrity` | What it left behind |
| `conformance_level` | The level it ran at |
| `task_ids` | Tasks it closed; each MUST already exist in the contract |
| `checkpoint` | A checkpoint it produced, or `null` |

Rules:

- The sidecar holds **no project state and no transcript**. It has no free-text summary field; a validator rejects unknown fields. It never writes the contract.
- A live session MUST leave `end_revision` and `end_integrity` null.
- Integrity values come from deterministic tooling or are `null`.
- Beyond the schema, a validator MUST check that:
  - session ids are unique;
  - `end_revision` is never earlier than `base_revision`;
  - `ended_at` is never earlier than `started_at`.

  A consumer validating with the schema alone gets a real but partial check.
- Without a managed runtime, concurrency is handled by **detection, not prevention**. The first writer wins, and a second session proposing against a stale revision receives the revision conflict of section 6.3. Tools SHOULD tell a resuming session about sibling sessions still open against older revisions.

## 12. Conformance levels

A host maintaining a contract reports the level at which it maintains it, in `runtime.conformance_level`. The level describes **how state was maintained**. It is not a statement about the quality or correctness of the work.

| Level | Meaning |
|---|---|
| `LPC-P` | Prompt only. Changes are shown as visible diffs and accepted explicitly by the user. Silent change is made detectable, not prevented. The user's own copy of the contract is the only durable one. |
| `LPC-E` | Execution. The host has confirmed code execution, file persistence, a validator for this format, and authority to write the canonical file. Validation is deterministic and patches are revision-guarded. |
| `LPC-M` | Managed. As LPC-E, plus durable authorised persistence, recovery and concurrency control from a managed runtime. |
| `LPC-X` | Extended. As LPC-M, plus evidence verification and transfer controls. |

`runtime.capabilities` holds four flags: `code_execution`, `file_persistence`, `validator_available` and `canonical_write_authority`. Each is:
- `true`: confirmed by actually using it;
- `false`: confirmed absent;
- `null`: not assessed.

`validator_available` means a validator **for this contract format**. A compiler, linter, type checker or test runner does not count: it checks the work product, not the document governing it. A host demonstrates the capability by reporting the canonical integrity it computes. A host that cannot produce the canonical serialisation does not hold a validator for the format.

A validator can check that the four flags are true. It cannot check that they are honest. That is why the definitions are strict, and why the integrity hash is the demonstration. Capabilities that change during a session, including downgrades, are recorded through a visible patch.

A **conforming validator** checks the JSON Schema for the contract's version, applies every error rule in section 9, and reports every warning. A **conforming patch tool** enforces section 6.3 and writes canonical serialisation. Implementations MAY state that they conform to the Living Prompt Contract 0.5 format when they meet these requirements.

## 13. Known gaps and deferred work

Recorded rather than hidden:

- `continuation.checkpoint_policy.context_threshold` is frozen with no documented consumer. No rule governs its value.
- The count of assertions in a pushback block has no field recording whether it was counted or estimated. Until 0.6 adds one, state it in `pushback.note` (rule `PUSHBACK-COUNT-PROVENANCE-UNSTATED`).
- There is no separate 0.5 artifact schema. `persistence` is declared inline in the core schema.
- `cause` has no extension field. Organisation-specific classification uses `faults[].class`.
- The reference validator also rejects a completed task whose text contains the words "final drift" when the contract has no `drift` record. This check keys on wording rather than on a field, so it is not part of the format; 0.6 should either remove it or replace it with a field.
- The canonical form of non-integer numbers is defined only by the reference implementation. Contracts that need byte-identical integrity across languages should avoid them until 0.6 specifies the form.
- The reference patch tool checks the patched contract against the semantic rules but not against the JSON Schema. Section 6.3 requires both, so the reference tool falls short of it.
- This document does not define how the change of `lpc_version` itself is recorded. `/lpc_version` is protected from patches, so the step is a format conversion outside the patch mechanism.

Deferred to 0.6, with no field in 0.5:
- an `indeterminate` validation outcome, with stable rule identifiers;
- rules marked required or advisory, and a rule registry;
- a verification-claims vocabulary (self-checked, tool-validated, user-accepted), so that a claim of validator verification is credible only when it carries a validator-issued integrity hash;
- declared enforceability on acceptance criteria;
- the relationship between pre-compaction checkpoints and session handoff;
- a named slot for outside vocabularies, because `profile.extensions` accepts only LPC's own profile names.

## Appendix A. Migrating a 0.4 contract

1. Set `lpc_version` to `"0.5"`.
2. In every `history` entry, replace `actor` with `proposed_by`, and add `accepted_by`. `null` is legitimate for a revision nobody has accepted. Add `applied_by` and `trigger` where known.

Nothing else is required. `faults`, `pushback`, `persistence`, `in_flight` and `checkpoint_policy` are optional. A migrated contract draws warnings, not errors, where the new blocks are absent, because a migrating contract is incomplete, not wrong.

## Appendix B. Minimal 0.5 contract

```json
{
  "lpc_version": "0.5",
  "contract_id": "air-quality-history",
  "revision": 1,
  "status": "active",
  "title": "Air Quality History",
  "original_request": "Build a website that lets people enter a location and see how its air quality has changed historically, using public monitoring data.",
  "profile": { "primary": "application", "extensions": [] },
  "authority": {
    "owner": "user",
    "model_may_propose": true,
    "approval_required_for": ["objective", "acceptance_criteria", "decisions"]
  },
  "objective": {
    "statement": "A public site that charts historical air quality for a chosen location.",
    "deliverables": [{ "id": "dlv-site", "text": "Deployed website" }],
    "success_criteria": ["A visitor can chart ten years of readings for any monitored city."]
  },
  "project_state": {
    "phase": "planning",
    "readiness": "not-evaluated",
    "outcome_status": "unmeasured",
    "summary": null
  },
  "constraints": ["Use only public monitoring data."],
  "requirements": [],
  "work_items": [],
  "unknowns": [
    {
      "id": "unk-data-source",
      "question": "Which public dataset covers the most cities with the longest history?",
      "impact": "Determines coverage and how far back the charts can go.",
      "priority": "high",
      "status": "open"
    }
  ],
  "findings": [],
  "decisions": [],
  "corrections": [],
  "tasks": [],
  "evidence": [],
  "artifacts": [],
  "acceptance_criteria": [
    { "id": "ac-ten-years", "text": "Ten years of readings chart correctly for a test city.", "status": "proposed" }
  ],
  "continuation": { "next_actions": ["Answer unk-data-source."] },
  "history": [
    { "revision": 0, "proposed_by": "model", "accepted_by": "user", "applied_by": null, "summary": "Contract created from the interview.", "trigger": "manual" },
    { "revision": 1, "proposed_by": "model", "accepted_by": "user", "applied_by": "reference patch tool", "summary": "Added the data-source question.", "trigger": "manual", "base_integrity": null }
  ]
}
```
