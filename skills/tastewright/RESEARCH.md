# Research: tastewright

Related: [CHANGELOG.md](CHANGELOG.md), [LEARNINGS.md](LEARNINGS.md), [TESTS.md](TESTS.md).

## Search plan

Four tracks; every refresh runs at least one query on each, limited to the time since the last check (`<year>` is the current one).

Subject (what a person likes, and how to write it down):

- arXiv, newest first: `http://export.arxiv.org/api/query?search_query=abs:aesthetic+AND+abs:preference+AND+abs:personalized&sortBy=submittedDate&sortOrder=descending&max_results=25`
- `preference elicitation pairwise few comparisons images <year>`

Tooling (what already keeps a taste record):

- Commits of `krispuckett/prefer`; `path:SKILL.md taste` on GitHub code search; `https://registry.modelcontextprotocol.io/v0/servers?search=taste`

Practice (people who give an agent their taste):

- `teach AI my design taste examples rejected why <year>`

Testing (does the record predict the next pick):

- Hide the newest picks, predict them from the older ones, count the hits against chance
- `personalized reward model few examples evaluation <year>`

## 2026-11-15 (created)

- Prior art: krispuckett/prefer mines chat transcripts for UI design rules and writes a taste skill; text only, no media picks, no askwright. Not duplicated.
- Siblings: musicwright keeps `verdicts.jsonl` + `taste.md` in its home; artwright keeps `calibration/labels.jsonl` + `taste.md`; askwright sets hold raw picks (`answers.json`); film, sfx and voice had no structured record.
- Baseline (bare model, 3 cases): 1 pass (cross-media read), 2 fail (no home; paraphrased words). Two rules earned; see LEARNINGS L-001 `record-outside-repo`, L-002 `words-verbatim`.

### R-20261218-1 · 2026-12-18 · Characterizing the Aesthetic Defaults of Generative Image Models
- Summary: A sparse autoencoder over CLIP embeddings with ~800 named aesthetic concepts profiles each generator's default look under style-neutral prompts: across 26 models over four years each has a stable signature, all sit closer to lifestyle/editorial photography than to art-historical imagery, and families are converging on one shared look. For tastewright: assume an unstyled prompt yields the generic editorial-photo look and steer away from it explicitly; watch item for a per-model default-aesthetic profile.
- Track: subject
- Sources: https://arxiv.org/abs/2612.07254
- Magnitude: minor
- Applied: none (note from the institutions backfill, technique-harvest candidates/inst-2026-backfill-b1-keepers.json)
