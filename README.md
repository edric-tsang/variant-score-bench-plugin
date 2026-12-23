# variant-score-bench-plugin

A Claude Code marketplace containing one plugin: **variant-score-bench-plugin**,
which compares a model's variant scores against the published GPN-Star scores on
benchmark datasets.

It drives the
[`variant-score-bench`](https://github.com/edric-tsang/variant-score-bench)
container, so Claude runs the comparison rather than reimplementing it.

## Install

```bash
claude plugin marketplace add edric-tsang/variant-score-bench-plugin
claude plugin install variant-score-bench-plugin@edric-tsang-plugins
```

Confirm it loaded:

```bash
claude plugin list
claude plugin details variant-score-bench-plugin
```

The component inventory should read `Skills (2)`.

To try it without installing, from the repository root:

```bash
claude --plugin-dir ./plugins/variant-score-bench-plugin
```

## What the plugin adds

**`compare-variant-scores`** — runs comparisons. Triggers on requests to
benchmark or evaluate variant scores, compare against GPN-Star, CADD, ESM-1b or
Evo 2, or report AUPRC and AUROC on a benchmark dataset.

**`prepare-candidate-scores`** — prepares and validates a candidate score file.
Triggers on questions about the required format, converting a CSV or VCF, or
diagnosing a failed join.

## Requirements

- Docker, with the daemon running
- Access to `ghcr.io/edric-tsang/variant-score-bench` (authenticate with a
  token carrying `read:packages` if the package is private)
- Network access to `huggingface.co` on first use of each benchmark

No Python environment is needed; everything runs in the container.

## Layout

```
.claude-plugin/marketplace.json          the catalogue
plugins/variant-score-bench-plugin/      the plugin itself
```

Claude Code installs from a marketplace, not from a bare plugin directory,
which is why the plugin sits one level down.

## Example requests

- "How does my model compare to GPN-Star on ClinVar?"
- "Which models have published scores for OMIM?"
- "My scores are in a CSV with chr-prefixed chromosomes — get them ready for
  benchmarking."
