# ARD Data Model — `ai-catalog.json` capability manifest

The authoritative machine-readable schema is bundled at
`assets/ai-catalog.schema.json` (JSON Schema Draft 2020-12). This file explains it in
prose. When prose and schema disagree, **the schema wins** — and the bundled validator
enforces the schema.

## Table of contents
- [Mental model: identity vs location](#mental-model-identity-vs-location)
- [Manifest structure](#manifest-structure)
- [Catalog entry](#catalog-entry)
- [The URN identifier](#the-urn-identifier)
- [Media types (the `type` field)](#media-types-the-type-field)
- [Strict Value-or-Reference](#strict-value-or-reference)
- [Trust manifest](#trust-manifest)
- [Known doc inconsistencies](#known-doc-inconsistencies)

## Mental model: identity vs location
ARD separates **what a resource *is*** (its permanent logical identity, the `identifier`
URN) from **where it *lives*** (its physical endpoint, `url` or inline `data`). The URN is
a stable contract; the endpoint can move freely without breaking discovery, indexing, or
orchestration. Keep this split in mind for every decision: never bake a hostname into a URN,
never treat a URL as an identity.

## Manifest structure
A publisher hosts one JSON document, conventionally at
`https://<domain>/.well-known/ard.json` (ARD v0.91+ primary path; the predecessor
`/.well-known/ai-catalog.json` remains a consumer fallback).

| Field | Required | Notes |
| :-- | :-- | :-- |
| `specVersion` | no¹ | When present, must be the string `"1.0"`. |
| `host` | no | Describes the operator (see below). |
| `entries` | yes | Array of catalog entries. The spec expects at least one (the validator warns on empty). |

¹ ARD v0.91 `ArdManifest` requires only `entries`; any other top-level members are
transport-defined and ignored by ARD. The older `ai-catalog.schema.json` still requires
`specVersion`; `"1.0"` remains the correct value when it is present.

`host` object: `displayName` (required when `host` is present), optional `identifier`
(a verifiable id such as `did:web:acme.com`), `documentationUrl`, `logoUrl`, `trustManifest`.
`additionalProperties` is **false** at the manifest and host levels — unknown keys fail validation.

## Catalog entry
Each entry advertises one agentic resource (an MCP server, A2A agent, skill, dataset, API,
sub-catalog, or registry).

Required: `identifier`, `displayName`, `type`, **and exactly one of** `url` or `data`.

Optional: `description`, `tags` (array), `capabilities` (array of skill/tool names for fast
filtering), `representativeQueries` (2–5 natural-language samples used to build semantic search
ranking — RECOMMENDED; absence is a conformance **WARN** in v0.91, not an error), `version`,
`updatedAt` (ISO 8601 date-time), `metadata` (map of scalar values), `trustManifest`.
Optional JSON-LD fields: `@context` (IRI, object, or array) to declare additional namespaces
whose prefixed terms become filterable dimensions; `@id` (same resource as `identifier`).

`representativeQueries` is the single highest-leverage optional field for discoverability:
registries embed these 2–5 phrases to match user intent. Add them to anything you want found.

Entries MAY use **Schema.org vocabulary** in descriptive fields. Any Schema.org property used
in an entry becomes a filterable dimension in the search API — pricing, geographic coverage,
supported languages, certifications, etc. — without requiring any spec change. See
`references/registry-api.md` for filter key syntax.

## The URN identifier
Format (RFC 8141, AI Catalog grammar): `urn:air:<publisher>:<name>[:<kind>]`

- `urn:air:` — fixed prefix. The NID is **`air`** (Agentic Resource discovery), not `ai`.
- `<publisher>` — a verifiable FQDN (e.g. `acme.com`, `github.com`, `hf.co`). This is the
  trust anchor: registries extract it and cross-check it against `trustManifest.identity`.
- `<name>` — publisher-defined structure; use `/` (not `:`) to group, e.g. `finance/tax-agent`.
  Colons separate only the publisher, the name, and the optional kind.
- `<kind>` — optional single trailing segment (e.g. `assistant`). Identifiers compare as whole
  strings, kind included; the publisher is everything before the next colon.

Schema pattern (name/kind admit RFC 8141 NSS characters, including `/`):
`^urn:air:[a-zA-Z0-9.-]+:(?:[a-zA-Z0-9._~!$&'()*+,;=@/-]|%[0-9a-fA-F]{2})+(:(?:[a-zA-Z0-9._~!$&'()*+,;=@/-]|%[0-9a-fA-F]{2})+)?$`

Older drafts used `urn:air:<publisher>:<namespace?>:<agent-name>` with colon-separated
namespaces. Under the current grammar a colon-separated segment after the name is the `<kind>`,
so move namespaces into the name with `/` (`acme.com:finance:tax` → `acme.com:finance/tax`).

Publisher guidance by context (see `urn-naming-guide` in the spec for full rationale):
- **Enterprise / own domain** → use the real FQDN everywhere (`urn:air:acme.com:finance/tax`),
  even locally; only the `url` changes between dev and prod.
- **Solo dev, public** → anchor to a namespace you control: `hf.co:you/tool` (HuggingFace),
  `github.com:you/tool`, `gitlab.com:you/tool`, `npmjs.com:you/tool`, `pypi.org:you/tool`,
  `you.github.io:tool`, `you.vercel.app:tool`, `you.netlify.app:tool`.
- **Local / private only** → use a reserved placeholder FQDN: `agent.localhost` or
  `example.com`. Never use bare `localhost` as the publisher — it is not globally unique or
  verifiable and breaks federation.

## Media types (the `type` field)
ARD is an envelope; `type` is an IANA media type naming the wrapped artifact. Common values:

| `type` | Resource |
| :-- | :-- |
| `application/mcp-server-card+json` | MCP server (card form, used in the spec/schema) |
| `application/a2a-agent-card+json` | A2A agent card |
| `application/ai-skill` (or `+md`) | A skill |
| `application/ai-catalog+json` | A nested sub-catalog (inline `data` or referenced `url`) |
| `application/ai-registry+json` | A dynamic registry search endpoint |
| `application/parquet`, etc. | Any other artifact (datasets, files) |

The validator only warns when `type` is not a media type (no `/`); it does not hard-code an
allow-list, because the envelope is deliberately open. Per spec §3.3, the de-facto types
`application/a2a-agent-card+json` and `application/mcp-server-card+json` are still tracking
toward formal IANA registration and their exact form may change, so intermediaries are advised
not to strictly verify them — another reason the validator warns rather than rejects.

## Strict Value-or-Reference
An entry MUST carry **exactly one** of:
- `url` — an HTTPS reference to fetch the artifact document, or
- `data` — the full artifact document inline as a JSON object.

Both present, or neither present, is invalid. Use `url` for live/large artifacts; use `data`
to inline a small, self-contained card or a nested `application/ai-catalog+json` bundle.

## Trust manifest
Optional per-entry (and per-host) object carrying verifiable identity and compliance signals.
ARD *communicates* trust evidence; it never confers trust — clients verify independently.

| Field | Required | Notes |
| :-- | :-- | :-- |
| `identity` | yes | Cryptographic principal: SPIFFE ID, `did:web`, or HTTPS URI. Its domain SHOULD align with the URN publisher. |
| `identityType` | no | Free string hint: `spiffe` / `did` / `https` / `other`. |
| `trustSchema` | no | Describes the trust framework applied: requires `identifier` (URN of the framework) and `version`; optional `governanceUri` and `verificationMethods[]`. |
| `attestations[]` | no | Each requires `type` and `uri`; `mediaType` is **optional** in v0.91 (was required in ai-catalog.schema.json); optional `digest` (sha256). |
| `provenance[]` | no | Each requires `relation` (`derivedFrom`/`publishedFrom`/`copiedFrom`) and `sourceId`; optional `sourceDigest`. |
| `signature` | no | Detached JWS over the trust manifest. |

Note: The `ard-entry.schema.json` (v0.91) uses `additionalProperties: true` on TrustManifest —
any framework-specific fields are structurally valid. The `ai-catalog.schema.json` remains the
stricter reference for manifest-level validation.

## Known doc inconsistencies
Two schemas now exist: `ai-catalog.schema.json` (manifest-level, stricter) and
`ard-entry.schema.json` (entry-level, more permissive — the v0.91 canonical form). When the
two disagree, the **ard-entry.schema.json + ard.md spec** is authoritative for new authoring;
`ai-catalog.schema.json` remains the reference for manifests that use `specVersion: "1.0"`.

- URN NID: spec/schema use `urn:air:`; some website pages show `urn:ai:`. Use **`urn:air:`**.
- MCP type: spec/schema show `application/mcp-server-card+json`; some pages show
  `application/mcp-server+json`. Both appear in the wild; the validator accepts any media type
  but the templates use the spec form.
