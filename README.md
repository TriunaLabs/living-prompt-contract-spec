# Living Prompt Contract

The Living Prompt Contract (LPC) is an open format for the agreed state of a piece of
AI-assisted work. A contract is one JSON file. It records what was asked, what the work
must achieve, the constraints, decisions, findings and mistakes along the way, and who
proposed and who accepted each change.

People and AI assistants read the contract, propose changes to it as patches, and change
it only when a patch is accepted. The contract keeps agreements out of the conversation,
in a file that can be validated, versioned and audited.

This repository publishes format version 0.5: the specification text and the JSON
Schemas. Format 0.5 was frozen on 2026-10-02.

## What is here

| Path | Contents | Licence |
|---|---|---|
| `LPC-0.5-Specification.md` | The normative specification. Start here. | CC BY 4.0 |
| `CHANGELOG.md` | What each format version changed, and why | CC BY 4.0 |
| `schemas/` | JSON Schemas for the contract, patch, artifact, profile, sessions sidecar and release manifest formats | Apache-2.0 |
| `profiles/` | The application-build interview profile, as data | Apache-2.0 |
| `examples/0.5/` | Valid contracts and a labeled invalid case under `invalid/` | CC BY 4.0 |
| `prompts/activation-prompt.md` | An activation prompt for working with a 0.5 contract | CC BY 4.0 |
| `examples/0.4/` | A 0.4 contract with its checkpoint, a patch receipt and an artifact ledger | CC BY 4.0 |
| `conformance/` | 52 test cases for validators and patch tools, each invalid one labelled with what rejects it | CC BY 4.0 |
| `SHA256SUMS.txt` | A SHA-256 hash for every file above | |

The 0.4 core and 0.2 patch schemas are included so that 0.4 contracts still validate, as
the 0.5 specification promises.

## Validating a contract

The schemas use JSON Schema draft 2020-12. Choose the core schema by the contract's
`lpc_version`: `lpc-core-0.5.schema.json` for "0.5", `lpc-core-0.4.schema.json` for "0.4".

A schema check is necessary but not sufficient. Section 9 of the specification states 94
semantic rules (67 errors and 27 warnings) that a conforming validator applies beyond the
schemas, such as "a completed task names its measure, its result and its verifier". A
contract can pass the schema and still break those rules.

Each schema's `$id` is a URL under `https://triunalabs.com/schemas/`, and
`lpc-core-0.5.schema.json` refers to `lpc-artifact-0.4.schema.json` by that URL. If your
validator does not fetch remote schemas, map each `$id` to the file of the same name in
`schemas/`.

## Try the examples

Open [the fictional library calendar](examples/0.5/shared-vocabulary.lpc.json) with the
[activation prompt](prompts/activation-prompt.md). The library accepted a fix for an
evening event missing from its printout. The history records that verification is pending.

[The invalid example](examples/0.5/invalid/verified-without-window.lpc.json) changes just
one value, `faults[0].remediation.verified`, to `true`. Both examples pass the core JSON
Schema. A semantic validator should accept the first and report
`FAULT-VERIFIED-WITHOUT-WINDOW` for the second (specification section 9.12).

## Conformance levels

A host that maintains a contract reports how it maintained it: `LPC-P` (prompt only, so
silent change is made detectable, not prevented), `LPC-E` (validated, revision-guarded
writes), and `LPC-M` and `LPC-X` (managed runtimes). The level describes how state was
kept, not the quality of the work. Section 12 of the specification defines each one.

## Licences

- The specification text, the changelog, the activation prompt and the examples are licensed under the
  [Creative Commons Attribution 4.0 International licence](LICENSE-text).
- The JSON Schemas and the profile data are licensed under the
  [Apache License 2.0](LICENSE).

Copyright 2026 Triuna Labs, Inc.

## Trademarks

"Living Prompt Contract" and "PromptCharter" are trademarks of Triuna Labs, Inc. The
licences above cover the text and the schemas, not the names. See
[TRADEMARKS.md](TRADEMARKS.md) for how you may refer to the format.
