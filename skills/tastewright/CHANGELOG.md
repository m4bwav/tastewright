# Changelog: tastewright

Related: [SKILL.md](SKILL.md), [RESEARCH.md](RESEARCH.md), [LEARNINGS.md](LEARNINGS.md), [TESTS.md](TESTS.md).

## 0.1.2 (2026-12-22)

- `--help` explains its four commands. A test fails when a command has no such line. Reason: `--help` is what an agent reads first, and it printed bare names there, so what a command does had to be guessed or read from the source.

## 0.1.1 (2026-11-15)

- README banner; first public release.

- Fix: `tw.py import` counts media on options (askwright schema allows both), and uses `prompt` when a question has no `title`. Found by the step F with-skill eval; regression test added.
- Step F: with-skill evals 3/3 (baseline 1/3), worth KEEP.

## 0.1.0 (2026-11-15, unreleased)

- Hub skill, tw.py (where, add, import, show), shared verdict schema, unit and leak tests.
