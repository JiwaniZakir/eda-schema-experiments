<!--
Submitting a model? Keep the checklist. Fixing a typo? Delete it.

Nothing is asked of submitters beyond the folder as it came off the cluster.
Every field on the leaderboard is derived - from paths, eval.log, run.log,
hparams.yaml, one checkpoint, and git log. If derivation fails on your folder,
that is a parser bug on our side, not a request for you to add metadata.
-->

## What this changes

## Submission checklist

- [ ] The folder is exactly as it came off the cluster, with nothing added
- [ ] No file exceeds 1 MB (CI blocks it; checkpoints are around 32 KB)
- [ ] No tfevents (`events.out.tfevents*`) - the targets in them are z-scored
- [ ] No PNGs - these belong in a Release and are referenced by URL
- [ ] Directory names follow the documented layout, with uppercase PDK names

## Division

- [ ] **Open** - any training regime
- [ ] **Closed** - the canonical leave-one-circuit-out split, canonical features
      and target

If you are unsure, leave both unchecked. Division is derived from the tree shape
rather than declared, and a per-circuit training set resolves to Open
automatically. You cannot misclassify yourself into Closed.

## For maintainers

- [ ] `schema` and `size` both green, and `schema` reported a non-zero submission count
- [ ] Nothing under `.github/` changed, or the change was reviewed as a
      permissions change
