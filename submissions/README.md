# Submissions

One directory per submission: `submissions/<name>/`.

This directory is committed rather than left empty on purpose. CI validates
submissions by pointing the leaderboard's validator at this path, and a missing
directory is reported as a failure rather than as "nothing to check" - so the
directory existing is what keeps the guard honest before the first submission
lands.

## What to send

The folder exactly as it came off the cluster. Nothing added.

Every leaderboard field is derived - from the directory path, `eval.log`,
`run.log`, `hparams.yaml`, one checkpoint per architecture, and `git log`. There
is no metadata file to fill in, and adding one will not help. If derivation fails
on your folder, that is a parser bug on our side: open an issue with the
"My submission fails to ingest" template.

Two fields are genuinely underivable. `seed` and raw predictions emit `null` and
set the badges `reproducibility: unverified` and `plots: static`. Neither blocks
a submission.

## What CI enforces

- **`schema`** validates every `.json`, `.yaml` and `.yml` record under this
  directory against the submission schema, and reports how many it examined. A
  pull request that touches `submissions/` and yields zero records fails, because
  "found nothing" must not read as "found nothing wrong".
- **`size`** rejects any file over 1 MB and any `events.out.tfevents*`.

Checkpoints are around 32 KB and belong here. PNGs are roughly 380 KB, are
regenerable, and belong in a Release referenced by URL.

## Two things that bite

**Stage names contain underscores**, so `global_place` and `detailed_place` do
not survive splitting a directory name on `_`. Parsing is anchored against the
registry vocabulary instead.

**PDK directory names are uppercase** - `default_config_ASAP7_cts`, not `asap7`.
Registry IDs are lowercase and parsing normalizes to them.

## Divisions

Division follows from the shape of your tree and is never declared. A
single-circuit-sized training set per leaf directory resolves to `open`, because
the canonical Closed split is leave-one-circuit-out. You cannot misclassify
yourself into Closed.
