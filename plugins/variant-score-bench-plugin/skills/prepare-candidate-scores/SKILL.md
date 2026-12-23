---
name: prepare-candidate-scores
description: Prepare or validate a candidate model's variant score file for benchmarking. Use when the user asks what format their variant scores need to be in, has scores in a CSV, VCF or TSV that need converting to the benchmark format, asks why their scores will not join or why coverage is low, or wants placeholder scores to test the benchmarking setup before their model exists.
---

# Prepare candidate scores

Produce a parquet file the benchmark harness can join to a benchmark's variant
table.

## The contract

| Column | Requirement |
|---|---|
| `chrom` | String, bare numeral — `1`, not `chr1` |
| `pos` | 1-based position on **hg38**, matching the benchmark's variant table |
| `ref` | Reference allele, uppercase |
| `alt` | Alternate allele, uppercase |
| `score` | Float; **lower = more deleterious** |

One file per benchmark, since each benchmark has its own variants. One row per
variant, no duplicate keys. Row order is irrelevant — the join is on the keys.
A subset of the benchmark is allowed.

## Converting existing scores

Read the user's file, rename columns to the five above, then check each of
these before writing:

1. **Chromosome format.** Strip a `chr` prefix if present; store as string, so
   that `X` and `1` coexist.
2. **Coordinates.** Confirm 1-based. A BED-derived file is 0-based and needs
   `pos + 1`.
3. **Genome build.** If the scores are on hg19, they must be lifted over to
   hg38 first. Do not proceed without establishing the build — hg19 positions
   mostly still join and yield a confidently wrong result.
4. **Direction.** If the model scores higher for more deleterious variants,
   negate before writing.
5. **Duplicates.** Drop or resolve duplicate `(chrom, pos, ref, alt)` keys.

Write with `to_parquet(path, index=False)`.

## Checking the keys against a benchmark

Fetch the benchmark's variant table and compare directly rather than guessing:

```bash
docker run --rm -v "${PWD}:/work" -v vsb-cache:/cache/huggingface \
  ghcr.io/edric-tsang/variant-score-bench:latest fetch clinvar --models
```

Then read the printed `test.parquet` path and compare its `chrom`, `pos`, `ref`
and `alt` columns against the candidate's. Report the overlap as a count. A
near-zero overlap means a format mismatch — usually build, prefix, or
coordinate base — not a modelling problem.

## Placeholder scores

To test the setup before a model exists, generate scores for the real benchmark
variants:

```bash
docker run --rm -v "${PWD}:/work" -v vsb-cache:/cache/huggingface \
  --entrypoint python ghcr.io/edric-tsang/variant-score-bench:latest \
  /app/models/dummy/generate_scores.py --dataset clinvar --out dummy_clinvar.parquet
```

`--all-datasets --out-dir dummy_scores` writes one file per benchmark instead.

Modes: `constant` (default, every score 0), `random`, `partial`. A constant
score must produce AUROC exactly 0.5 and an AUPRC equal to the positive-class
proportion — if a comparison reports anything else, the setup is wrong, not the
scores.

## Interpreting a failed join

- **Coverage near 0** — format mismatch in the keys. Work through the five
  checks above.
- **Coverage well below 1 but not near 0** — the model genuinely did not score
  those variants. Legitimate, but it shrinks the evaluated set for every model
  in the comparison, so report it.
- **Duplicate key error** — the same variant appears twice in the candidate
  file.
