---
name: compare-variant-scores
description: Compare variant scores against the published GPN-Star scores on a benchmark dataset. Use when the user asks to benchmark or evaluate a model's variant scores, compare their scores to GPN-Star, CADD, ESM-1b or Evo 2, asks how their model does on ClinVar, COSMIC, OMIM or the UK Biobank fine-mapped benchmarks, asks which models are available for a benchmark, or asks for AUPRC or AUROC on variant scores.
---

# Compare variant scores

Run the `variant-score-bench` container to compare variant scores against the
scores published with GPN-Star. Never reimplement the comparison in a script:
the container owns the join and the metrics.

## The image

```
ghcr.io/edric-tsang/variant-score-bench:latest
```

Every invocation is `docker run` against that image. The entrypoint is the
harness CLI, so the subcommand follows the image name.

Standard flags:

- `-v "${PWD}:/work"` — mounts the working directory. Candidate score files are
  read from here and results are written here. Required whenever a file path
  is passed or produced.
- `-v vsb-cache:/cache/huggingface` — persists downloaded benchmark files
  between runs. Always include it; without it every run re-downloads.
- `--rm` — discard the container when the command exits.

On Windows PowerShell use `"${PWD}:/work"`; on macOS and Linux use
`"$PWD:/work"`.

## Subcommands

**List the benchmark datasets.**

```bash
docker run --rm ghcr.io/edric-tsang/variant-score-bench:latest list
```

**List the models published for one benchmark.** Downloads nothing.

```bash
docker run --rm ghcr.io/edric-tsang/variant-score-bench:latest models clinvar
```

**Compare.** The central command.

```bash
docker run --rm -v "${PWD}:/work" -v vsb-cache:/cache/huggingface \
  ghcr.io/edric-tsang/variant-score-bench:latest \
  compare clinvar \
    --models GPN-Star-V100 CADD \
    --candidate my_scores.parquet --candidate-name my-model \
    --reference GPN-Star-V100 \
    --bootstrap 0
```

- `clinvar` — benchmark name or alias. Omit `--models` to compare every model
  published for that benchmark.
- `--candidate` — the user's score file, path relative to the mounted
  directory. Omit to compare only published models.
- `--reference` — adds a `delta_auprc` column: each model's AUPRC minus this
  model's, on the same variants.
- `--bootstrap 0` — see the performance note below.
- `--out results.csv` — also write the table to CSV.

Benchmark names and aliases: `clinvar` (`clinvar_vs_benign`), `cosmic`,
`omim` (`omim_traitgym`), `ukb_coding` (`ukb_finemapped_coding`), `ukb_nc`
(`ukb_finemapped_nc_traitgym`), `gnomad` (`gnomad_balanced`).

## Always pass --bootstrap 0 unless asked for error bars

The bootstrap defaults to 1,000 resamples, which on a 50,000-variant benchmark
takes tens of minutes and will appear to hang. Pass `--bootstrap 0` by default.
Only enable it when the user explicitly wants standard errors or a significance
claim, and then restrict `--models` to two or three.

## Reading the output

A table sorted by AUPRC, highest first, then the evaluated counts and the AUPRC
of an uninformative score.

- `n` — variants kept. A variant missing a score from any compared model is
  dropped for all of them, so every model is measured on identical variants.
  `n` below the benchmark's size is expected.
- `coverage` — fraction of the benchmark that model scored. A low value means
  that model is shrinking `n` for everyone.
- `auprc` — the primary metric, and the one the paper reports.
- `auroc` — secondary; insensitive to class balance.
- `delta_auprc` — difference against `--reference`.

Report the candidate's AUPRC against the reference model's, state the evaluated
`n`, and compare the candidate's AUPRC to the printed uninformative baseline.
Do not describe a difference as significant when the bootstrap was disabled.

## When something looks wrong

- **AUROC below 0.5** — the candidate's score direction is inverted. The
  published convention is lower = more deleterious. Tell the user to negate
  their scores.
- **AUROC exactly 0.5 and AUPRC equal to the printed baseline** — the candidate
  carries no signal. Correct behaviour for a constant score; otherwise suspect
  the score column.
- **Coverage well below 1.0** — the candidate is missing variants, which
  shrinks the comparison for every model. Report it rather than ignoring it.
- **`FileNotFoundError` on the candidate** — the file is not in the mounted
  directory. Check the path is relative to it.
- **Cannot connect to the Docker daemon** — Docker Desktop is not running.

Detailed command reference, output columns and the candidate file contract are
in `references/commands.md`.
