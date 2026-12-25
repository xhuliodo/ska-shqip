# Albanian Book Translator

Domain vocabulary for the book-translation tool and its quality loop. Definitions describe concepts only; implementation details do not belong here.

## Language

### Translation

**Meaning translation**:
Rendering what a passage says and does — content, tone, voice, irony, rhythm — as naturally written Albanian, rather than its literal English wording. Freedom applies to how something is said, never to what is said.
_Avoid_: literal translation, free translation, localization

**Book voice**:
The distinctive way a book's narrator and author speak — register, rhythm, irony, quirks — which the Albanian text must reproduce.
_Avoid_: style, tone

**Translation brief**:
The reader-approved, per-book statement of how a book's voice will be rendered in Albanian: register, name policy, recurring-term decisions, and a sample paragraph. Fixed before full translation so decisions stay consistent across the book.
_Avoid_: style guide, style sheet, prompt, glossary

**Test story**:
A fixed public-domain English story in the evaluation corpus, with its own translation brief, used for every experiment and regression run. *The Yellow Wallpaper* is the first.
_Avoid_: sample book, fixture, benchmark, test case

### Quality loop

**Fast gates**:
Deterministic pass/fail checks on a translation — structure intact, every paragraph translated once, nothing dropped or invented, markup preserved, no English left behind, brief decisions respected. A failed gate means the output never reaches the reader.
_Avoid_: tests, linters, validators, checks

**Slow judges**:
LLM-based evaluations of fixed passages for fidelity, naturalness, voice match, and consistency, including pairwise comparison against the previous best run. Treated as a smoke detector, not truth.
_Avoid_: LLM judge, critic, grader, evaluator

**Scorecard**:
The stored result of one run: fast-gate outcome, slow-judge scores, comparison with the previous best, flagged passages, and the reader's recorded verdict.
_Avoid_: report, metrics, grade

**Run history**:
The accumulated scorecards across runs; its purpose is making regressions between versions visible.
_Avoid_: dashboard, logs, leaderboard

### Reader feedback

**Reader**:
The person running the tool, who approves the translation brief, reads the finished book, and answers reader's calls.
_Avoid_: user, customer, crowd

**Reader's call**:
A paragraph that the slow judges could not settle, presented to the reader with its surrounding context and candidate translations for a choice.
_Avoid_: tie-breaker, poll, vote, crowd review, human-in-the-loop

**Candidate**:
A complete translation of one paragraph produced for comparison in a reader's call.
_Avoid_: option, variant, version

**Preference record**:
One reader's choice in a reader's call, with source, context, candidates, optional reason, provenance, and model/prompt version. Locally it becomes a permanent preference test; with opt-in it becomes a public dataset record.
_Avoid_: vote, feedback, training example

**Preference test**:
A stored preference record whose human choice is re-checked on every future change so the same mistake cannot silently return.
_Avoid_: golden test, snapshot, benchmark

**Preference dataset**:
The public, openly licensed collection of uploaded preference records, accepting all submissions under notice-and-takedown.
_Avoid_: corpus, training set, translation memory
