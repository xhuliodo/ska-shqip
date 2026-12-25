# Shaping — S'ka Shqip

Date: 2026-12-25
Status: shape agreed, no code yet; stack and engine choices deliberately deferred.

## What it is

- Named after the problem it solves: *s'ka shqip* ("there's no Albanian [edition]") becomes *ka* ("there is").
- An open-source, personal-use CLI: a DRM-free English EPUB goes in, an Albanian EPUB comes out with the same structure.
- English → Albanian only, for now.
- Proof of concept, not a product: nothing is published or distributed, and it is not a hosted service — the only server-side piece is a small optional upload endpoint in v3.
- Reusable CLI first; a UI is explicitly later.

## Translation philosophy

- **Meaning translation, not literal**: reproduce content, tone, voice, irony, and effect in genuinely Albanian prose. Freedom applies to *how* something is said, never to *what* is said.
- Nothing is added, dropped, explained, or softened. Cultural specifics are preserved unless purely idiomatic; names and recurring terms are fixed by the book's brief.
- **Per-book translation brief**: voice, register, name policy, recurring-term decisions, one sample paragraph. The reader approves it before the full run; briefs and test stories are data, not code.
- Naturalness and voice are separate checks: "reads as real Albanian" (no calques, no awkward phrasing) and "sounds like this book's narrator consistently" (no flattening, no drift).

## The loop

1. **Fast gates** — deterministic, seconds, pass/fail: structure intact; every paragraph translated once; nothing dropped or invented; italics, headings, footnotes, and markup preserved; no English left behind; brief decisions respected. A failing run never reaches the reader.
2. **Slow judges** — LLM-based, minutes: fixed sample passages scored on fidelity, naturalness, voice match, and terminology/name consistency, plus a pairwise comparison against the previous best run ("better/worse, where?"). Smoke detector, not truth: scores are trusted as trends and anchored by the reader's periodic reads.
3. **Scorecard** — stored per run: gate outcomes, judge scores, delta vs previous best, flagged passages, reader's verdict. **Run history** makes regressions visible before they reach the reader.
4. **Reader checkpoints** — (a) approve the translation brief + sample paragraph before the full run; (b) final read: scorecard, Albanian text, source side by side only at flagged spots. Every complaint becomes a permanent rule or test.

## Test corpus

- First test story: *The Yellow Wallpaper* (Charlotte Perkins Gilman, 1892, ~6,000 words, public domain) — a first-person narrator whose voice shifts as she unravels.
- The corpus is expandable with any public-domain story (e.g. Dickens, Joyce) as data, without code changes; per-story and aggregate scorecards. It stays fixed across experiments: every run happens on the same corpus.

## Roadmap

### v1 — automated demo

One public-domain story EPUB in → valid Albanian EPUB out, same structure; all fast gates pass; scorecard stored; reader reads it and says "this is an Albanian story." No reader's call, no upload.

### v2 — reader's call

- Runs after the full first pass.
- At most 10 items per story; only where slow judges could not separate candidate translations (or contradicted each other).
- Each item shows: source paragraph, previous and next paragraph, candidate A, candidate B, and why it is ambiguous. Spoilers accepted for v1.
- The choice is applied to the book and recorded as a **preference record** (with optional one-line "why this one?"), which becomes a **preference test** and rule for later runs.
- Flow: first pass → gates → judges → reader's call (≤10) → apply choices + share prompt → final EPUB assembled → completion message with book path and scorecard.

### v3 — shared data

- Opt-in upload of preference records from the CLI to a small pi-hosted endpoint.
- Public open preference dataset.
- The CLI shows exactly what would be sent and that it becomes public before anything leaves the machine; the ask appears before the "translation complete / here's your book" message.

## Public dataset policy

- Accept-all uploads under notice-and-takedown, with safeguards:
  - the uploader attests they have the right to share the excerpt; consent is informed and explicit;
  - a public takedown channel, and a removal list re-applied to every future dataset dump;
  - per-record provenance;
  - no blanket license over third-party text: the project licenses only its own labels/annotations (e.g. CC0).
- Record contents: source language; story/author/provenance; paragraph id; context window (prev/next paragraph); source paragraph; candidate A; candidate B; chosen candidate; optional reader reason; judge scores/rationale; model, prompt and brief version; timestamp.
- Honest characterization: preference data over LLM candidates on *ambiguous* paragraphs — a hard-case eval/preference corpus, not gold human translations and not a representative prose sample.
- Known caveats: public dumps cannot be recalled once downloaded; anonymous uploads can include junk/contradictory votes, so provenance is kept and aggregation/filtering is possible; content is removed on request.

## Constraints and non-goals

- DRM-free EPUB input only; EPUB output only (no PDF).
- Personal use; no publishing or distribution of translated books.
- Costs: self-hostable is the ideal; local-first, frontier models allowed as an optional reference/benchmark if local quality is stifled.
- Deferred until after shaping: stack; engine/model choice via research spike; UI; full-novel validation.

## Next steps

1. Engine research spike: local models available on the 16 GB M1 Pro via Ollama (`translategemma:12b`, `qwen3:8b`, `qwen2.5:14b`) against a frontier reference; measured on *The Yellow Wallpaper* with the fast gates, slow judges, and scorecard.
2. v1 implementation plan and walking skeleton.
