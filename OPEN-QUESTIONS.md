# Open questions

*Decisions already settled are in [docs/shaping.md](docs/shaping.md) and [GLOSSARY.md](GLOSSARY.md). This file lists what is deliberately still open — for anyone brainstorming or helping shape the idea.*

## The three we'd most like help with

1. **Is local-only realistic?** Can models that fit a 16 GB M1 Pro run the context-heavy pipeline well enough for literary Albanian, or is a frontier model required for prose?
2. **Can the quality loop be trusted?** How should fast gates and slow judges be designed so real regressions are caught without drowning the reader in noise?
3. **Is reader's call + the public dataset worth the friction?** What would make readers actually answer the ≤10 prompts, and what should the uploaded record look like to be genuinely useful for Albanian?

## Engine and feasibility

- What is the failure profile of local models (`translategemma:12b`, `qwen3:8b`, `qwen2.5:14b` via Ollama) on book-scale context: voice, glossary adherence, structured output, long chapters?
- Local-first with frontier as benchmark — or hybrid per stage (small model for analysis/summaries, strong model for prose)? Is frontier a dev-only reference or a supported runtime path?
- Are there local setups worth trying beyond Ollama's current pulls (MLX / llama.cpp, larger quantized models, translation-specialised models)?
- **Fine-tune vs prompt:** is the long-term path a fine-tuned open model (LoRA/SFT/DPO) or prompting progressively better general models? Pretraining from scratch is assumed out of scope. If fine-tuning, what evidence from scorecards and preference tests would justify it, which stages would it own (terminology consistency, draft, prose), and what rights-cleared data would it need beyond the v3 preference records?
- What context budget is realistic locally (brief + glossary + summaries + previous tail + current chapter), and what gets dropped first when it doesn't fit?

## Translation brief

- Produced from a model skim of the story, written by hand, or hybrid — and how much editing should approval involve?
- What are the minimum brief contents that actually change output quality?
- How do we include voice-arc context without spoiling a book the reader hasn't read yet?

## Fast gates

- Exact check list, which are blocking vs warnings, and thresholds.
- How to permit legitimate divergence (an idiom expands, a paragraph splits, footnotes move) without opening holes.
- Is EPUB validation (e.g. `epubcheck`) a v1 gate?

## Slow judges

- Rubric, scale, number of fixed passages, absolute vs pairwise only.
- Judge model choice: independent of the translator? local or frontier? What cost ceiling?
- Noise control: A/B swapping, repeats, aggregation; what delta actually means better/worse?
- How to calibrate judge verdicts against the reader's verdicts over time.

## Scorecard and regression tracking

- What exactly is stored, where, and how it ties to prompt/model/brief versions.
- What counts as a release-blocking regression versus normal noise.
- Should scorecard history for test stories live in the repo?

## Reader's call (v2)

- How to generate candidates that differ *meaningfully* — sampling, independent drafts, different context, different models?
- What triggers escalation: judge tie, judge disagreement, deterministic ambiguity flags? How do we avoid asking too much and too little?
- Two candidates or three? How to present the ambiguity without leading the reader?
- What happens to unresolved items beyond the cap of 10?
- How does a choice become a durable rule: brief edit, glossary entry, prompt rule, preference test?

## Public preference dataset and upload endpoint (v3)

- Record schema: minimum fields for research value versus copyright exposure.
- Contributor identity: anonymous or optional handle; provenance and dedup.
- Takedown mechanics: channel, removal-list format, rebuild process for dumps; what "removed" means for already-downloaded copies.
- Licensing: CC0 vs CC-BY for annotations; what do model-output terms say (local models vs frontier providers) before mixing frontier output into the public dataset?
- Junk/poisoning resistance without accounts; multiple votes per item; filtering and aggregation.
- Publication format and cadence: JSONL dumps, Hugging Face dataset, versioning.
- Server as separate repo or monorepo? What runs on the pi?
- Who is the dataset for, what task should it serve first (MT evaluation, preference benchmark, general corpus), and how would we know it is useful?

## EPUB fidelity and edge cases

- What gets translated: body only, TOC, title page, cover text, copyright/publisher boilerplate, footnotes/endnotes, image captions, tables, verse/poetry?
- Handling inline markup (italics, links, footnote refs) and meaningful whitespace.
- Albanian edition metadata conventions (language tag, title, identifiers); keep original cover or add a note?
- Is a clean baseline EPUB part of the test fixture for *The Yellow Wallpaper*?

## Project and process

- Code license for the repo (MIT / Apache / GPL) — dataset license kept separate.
- What is the thinnest v1 slice that produces a readable Albanian EPUB and a scorecard?
- CLI surface: one command? brief approval flow? open artifacts in `$EDITOR`?
- What outcome would make us call the PoC a failure or change direction?
- How is a new test story added (files, metadata, brief, quirks)?
- Repo split: CLI and dataset server together or separate?
