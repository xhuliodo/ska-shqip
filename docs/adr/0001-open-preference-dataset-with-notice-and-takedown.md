# Open preference dataset accepts all uploads under notice-and-takedown

Date: 2026-12-25
Status: accepted

## Context

The v3 shared dataset is meant to be an open resource for Albanian language work, built from readers' calls. Most books users translate will be copyrighted, and publishing source excerpts plus selected translations reproduces protected expression and distributes a derivative work; notice-and-takedown does not make that lawful, and once a public dump is downloaded, a takedown cannot recall it. The alternative was to publish only public-domain or rights-cleared records.

## Decision

Accept every opted-in upload, with three safeguards built into the record schema from day one:

1. The uploader attests they have the right to share the excerpt, and consent is informed and explicit.
2. A public takedown channel removes records, and a removal list is re-applied to every future dataset dump.
3. Provenance is stored per record, and the project licenses only its own labels/annotations (e.g. CC0) — no blanket license over third-party text.

## Consequences

The dataset grows faster and covers modern Albanian literary text, and the operator carries the legal and moderation burden of a notice-and-takedown service. Public-domain test stories supply most early data, keeping practical exposure low. Rights-holder requests must be handled promptly, and published dumps already in the wild cannot be recalled.
