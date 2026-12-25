# S'ka Shqip

> *"S'ka shqip"* — Albanian for "there's no Albanian [edition]": the answer readers get when they look for a book in their own language. This project exists to turn it into *"ka"* — "there is."

An open-source CLI that translates DRM-free English EPUBs into Albanian EPUBs — context-aware at book scale, built as a proof of concept.

**Status: shaping complete, no code yet.** The agreed shape lives in [docs/shaping.md](docs/shaping.md); canonical vocabulary is in [GLOSSARY.md](GLOSSARY.md); decisions with real trade-offs are recorded in [docs/adr/](docs/adr/); what is deliberately still open for brainstormers is in [OPEN-QUESTIONS.md](OPEN-QUESTIONS.md).

## The idea in brief

- **EPUB in, EPUB out**: same structure, translated text, valid Albanian edition.
- **Meaning translation** in natural literary Albanian — each book gets a reader-approved *translation brief* so its voice stays consistent across the whole book.
- **Quality like code quality**: *fast gates* and *slow judges* run automatically and produce a *scorecard*; every run is compared with previous ones to catch regressions; the reader reviews only what passes.
- **First test story**: *The Yellow Wallpaper* (Gilman, 1892, public domain, ~6,000 words); the corpus is expandable with more public-domain stories.
- **Roadmap**: v1 automated loop → v2 reader's call (at most 10 context-rich choices, saved as preference tests) → v3 opt-in upload to a public open preference dataset.

## Out of scope for now

PDF, DRM removal, publishing translated books, a hosted service (beyond the small v3 dataset endpoint), a UI, and stack/engine choices (pending an engine research spike).
