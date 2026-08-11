# EDA-Schema experiments

Benchmark results and community submissions for the
[EDA-Schema leaderboard](https://github.com/JiwaniZakir/eda-schema-leaderboard).

Data is CC BY 4.0.
The leaderboard site itself is a separate, MIT-licensed repository.

## Layout

```
results/<task>_prediction/<family>/<config>_<PDK>_<STAGE>/<circuit>/version_0/
submissions/<name>/
```

Task identifiers carry the `_prediction` suffix, matching the upstream
`drexel-ice/EDA-schema` vocabulary.
PDK directory names are uppercase (`NG45`, `SKY130`, `IHP130`, `ASAP7`); stage
names contain underscores, so parse them against the registry rather than by
splitting on `_`.

## What belongs here, and what does not

Committed: `eval.log`, `aggregated_eval_metrics.csv`, `hparams.yaml`,
`submission.yaml`, and `.ckpt` checkpoints, which are around 32 KB each.

Not committed:

- **tfevents** - the targets in them are z-scored and 200 to 700 times off. They
  are not an input to anything and must never be ingested.
- **PNGs** - roughly 380 KB each and regenerable. They go to a GitHub Release and
  are referenced by URL.
- **anything over 1 MB** - CI blocks it.

## Ingest contract

The leaderboard reads this tree via `make ingest EXPERIMENTS=<path>`.
Two things it does deliberately, both because the obvious alternative is wrong:

- **`hparams.yaml` is not trusted for architecture.** It reports `in_features: 7`
  where the trained weight is `(64, 41)`, and `params: 0` for every layer.
  Architecture comes from checkpoint tensor shapes.
- **checkpoints are never unpickled.** `weights_only=True` is necessary but not
  sufficient - it rejects all 360 checkpoints here, because Lightning pickled
  `eda_ml.schema.ModelConfig` into each one. The reader walks the zip with a
  restricted unpickler instead, so no submitted code is ever executed.

See `docs/DATA_CONTRACT.md` in the site repository.
