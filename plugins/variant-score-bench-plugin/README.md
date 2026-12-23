# variant-score-bench-plugin

A Claude Code plugin for benchmarking variant scores against the published
GPN-Star results. It drives the
[`variant-score-bench`](https://github.com/edric-tsang/variant-score-bench)
container, so Claude runs the comparison rather than reimplementing it.

## What it adds

**`compare-variant-scores`** — runs comparisons. Triggers on requests to
benchmark or evaluate variant scores, compare against GPN-Star, CADD, ESM-1b or
Evo 2, or report AUPRC and AUROC on a benchmark dataset. Carries the command
syntax, the output columns, the performance caveat on the bootstrap, and the
diagnostic meanings of common failures.

**`prepare-candidate-scores`** — prepares and validates a candidate score file.
Triggers on questions about the required format, converting a CSV or VCF, or
diagnosing a failed join.

## Requirements

- Docker, with the daemon running
- Access to `ghcr.io/edric-tsang/variant-score-bench` (authenticate with a
  token carrying `read:packages` if the package is private)
- Network access to `huggingface.co` on first use of each benchmark

No Python environment is needed; everything runs in the container.

## Install

```
/plugin install variant-score-bench-plugin --marketplace edric-tsang/variant-score-bench-plugin
```

Or, from a shell:

```bash
claude plugin marketplace add edric-tsang/variant-score-bench-plugin
claude plugin install variant-score-bench-plugin@edric-tsang-plugins
```

## Example requests

- "How does my model compare to GPN-Star on ClinVar?"
- "Which models have published scores for OMIM?"
- "My scores are in a CSV with chr-prefixed chromosomes — get them ready for
  benchmarking."
- "Benchmark these scores against everything published for COSMIC."

## Changing the image

The image reference appears in both `SKILL.md` files and in
`skills/compare-variant-scores/references/commands.md`. Change it there to
point at a fork or a pinned tag. Pinning a version tag rather than `latest` is
worth doing once results start being quoted.
