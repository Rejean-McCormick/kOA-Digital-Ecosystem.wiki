# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Coordination/reference descriptors; never replace canonical owner schemas or infer adoption from indexing.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Functional-02-contract-and-receipts) · [Home](Home)

## `docs/inventory/owner-contract-catalog.v1.schema.json`

SHA-256: `f1f7a65f27e960b8cebe381cd53c52045175c9e987ca30724393657c4772df9c`

- `$id`: `"urn:koa:owner-contract-catalog:1"`
- `title`: `"Owner reference catalogue (candidate, not qualification)"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="koa.owner-contract-catalog.v1" |
| `owner` | yes | type="string"; pattern="^[A-Za-z0-9_.-]+/[A-Za-z0-9_.-]+$" |
| `classification` | yes | const="OBSERVED_SNAPSHOT_CANDIDATE" |
| `contracts` | yes | type="array"; minItems=1; maxItems=200; items: type="object" |

## `docs/2-Technical-Reference/30-artifacts/schemas/mandate-bundle.schema.json`

SHA-256: `9ec386d707002938d44ed5767d13606a4626c8ba91993668422f396670c95540`

- `$id`: `"urn:koa:schema:mandate-bundle:1.0.0"`
- `title`: `"Mandate Bundle"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | type="string"; pattern="^[0-9]+\\.[0-9]+\\.[0-9]+$" |
| `kind` | yes | type="string"; const="mandate_bundle" |
| `bundle_id` | yes | type="string" |
| `created_at` | yes | type="string"; format="date-time" |
| `issuer` | yes | type="object"; additionalProperties=false |
| `mandate` | yes | type="object"; additionalProperties=false |
| `policies` | yes | type="array"; minItems=1; items: $ref="#/$defs/policy" |
| `content_hash` | no | $ref="#/$defs/hash" |
| `signatures` | no | type="array"; items: $ref="#/$defs/signature" |
| `labels` | no | type="array"; items: type="string" |
| `links` | no | type="array"; items: $ref="#/$defs/link" |

Named definitions: `hash`, `signature`, `link`, `policy`, `rule`.

## `docs/2-Technical-Reference/30-artifacts/schemas/release-record.schema.json`

SHA-256: `ba31b07b6c99da5bc8fec2f523248092baf0e57aa8ef71116b6a908ef876a981`

- `$id`: `"urn:koa:schema:release-record:2"`
- `title`: `"kOA Release Record v2"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `release_id` | yes | type="string"; minLength=1 |
| `record_version` | yes | const="2.0.0" |
| `created_at` | yes | type="string"; format="date-time" |
| `created_by` | yes | type="string"; minLength=1 |
| `build_ref` | yes | type="string"; minLength=1 |
| `correlation_id` | no | type="string" |
| `artifacts` | yes | type="array"; minItems=1; items: $ref="#/$defs/artifact_ref" |
| `channels` | yes | type="array"; minItems=1; items: type="string" |
| `publication_status` | yes | enum=["DRAFT","ELIGIBILITY_CHECK","READY","PUBLISHING","PUBLISHED","WITHDRAWN","FAILED","CANCELED"] |
| `activation_status` | yes | enum=["NOT_REQUESTED","REQUESTED","STAGING","ACTIVE","PARTIAL","FAILED","ROLLED_BACK","NOT_APPLICABLE"] |
| `activation_owner` | yes | type="string"; minLength=1 |
| `verification_policy_ref` | no | type="string" |
| `activation_policy_ref` | no | type="string" |
| `reader_policy_refs` | no | type="array"; items: type="string" |
| `events` | yes | type="array"; items: $ref="#/$defs/event" |

Named definitions: `artifact_ref`, `event`.
