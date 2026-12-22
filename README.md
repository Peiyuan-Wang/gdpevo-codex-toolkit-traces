# GDPEVO Codex toolkit execution records

Redacted execution records for the Codex GDPEVO Essential comparison in [penguin-harness-benchmark#29](https://github.com/Prism-Shadow/penguin-harness-benchmark/pull/29). The benchmark revision, methods, evaluation protocol, and limitations are documented in the accompanying pull request.

The paths under `experiments/gdpevo-essential/<experiment-id>/traces/` mirror the original benchmark submission. Append the experiment ID and its `trace_filepath` from an attempt record to find the corresponding test trace.

`reproducibility/training-archives/` contains one compressed directory per available training or recovery job. `reproducibility/excluded-test-records/` contains unsuccessful test records and artifacts recovered from interrupted containers. These records are not included in the test score summaries. Each archive preserves its source job directory as its top-level path.

Five selected-skill source jobs were not present in the archived training directories. Their injected `SKILL.md` text can be recovered from the corresponding test `result.json` records; those records do not by themselves recover a missing training trajectory or other supporting files.

The copied records were checked against locally configured keys and common API token patterns, with matches redacted. Original local files, when still available, are unchanged. Ten compiled Python cache files were omitted from training archives.
