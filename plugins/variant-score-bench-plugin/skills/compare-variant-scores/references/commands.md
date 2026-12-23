# Command and output reference

## What the harness does

Each benchmark released with GPN-Star is a Hugging Face dataset repository:

```
test.parquet                        chrom, pos, ref, alt, label, ...
predictions/GPN-Star-V100.parquet   a single `score` column
predictions/CADD.parquet            a single `score` column
...
```

The prediction files hold scores and no keys. Row *i* of a prediction file is
the score for row *i* of `test.parquet`, and every prediction file has exactly
as many rows as the variant table — a variant a model could not score occupies
its row with a null value. The harness attaches each prediction file to the
variant table by position, which gives every score its variant keys, then joins
a candidate's scores on `chrom, pos, ref, alt`.

## Full option list for `compare`

| Option | Meaning |
|---|---|
| `--models A B C` | Published models to compare. Omitted: every model in the benchmark. |
| `--candidate PATH` | Candidate score file, relative to the mounted directory. |
| `--candidate-name NAME` | Label for the candidate's column. Default `candidate`. |
| `--reference MODEL` | Adds `delta_auprc` against this model. Must be among the compared models. |
| `--bootstrap N` | Resamples for standard errors. `0` disables. Default 1000, which is far too slow on full benchmarks. |
| `--policy intersection\|pairwise` | `intersection` (default) evaluates all models on the variants all of them scored. `pairwise` evaluates each on whatever it scored, so `n` differs per model and the numbers are not directly comparable. |
| `--positive VALUE` | Label value denoting the positive class. Only needed when it cannot be inferred. |
| `--label-column NAME` | Label column name. Default `label`. |
| `--revision REV` | Pin the benchmark to a Hugging Face commit, for reproducibility. |
| `--out PATH` | Write the results table to CSV. |
| `--table-out PATH` | Write the full scored table (every variant, every model) to parquet. |
| `--local-dir PATH` | Use a benchmark already on disk instead of fetching. |

## Output columns

| Column | Source |
|---|---|
| `model` | Prediction file name, or `--candidate-name`. |
| `n` | Variants after dropping any missing a score from a compared model. |
| `n_positive`, `n_negative` | Label counts among those variants. |
| `coverage` | Fraction of the whole benchmark that model scored, before the drop. |
| `auprc` | `average_precision_score(label == positive, oriented score)`. |
| `auroc` | `roc_auc_score(...)`, same inputs. |
| `auprc_se`, `auroc_se` | Bootstrap standard errors; `None` when `--bootstrap 0`. |
| `delta_auprc` | AUPRC minus the reference model's, on the same variants. |

Below the table: the evaluated counts, the policy used, and the AUPRC an
uninformative score would achieve, which is the positive-class proportion. A
model at or below that line carries no usable signal.

## Score direction

Published files store **lower = more deleterious**, including CADD and the
conservation tracks, which the authors negate on export. Two columns are
stored the other way and are handled by name: `AlphaMissense` and
`GPN-Star-V100_AF_adjusted`.

Candidate scores are assumed to follow the published convention. A candidate
that scores higher for more deleterious variants must be negated before being
written, or it will produce an AUROC below 0.5.

## Candidate score file contract

A parquet file with exactly these columns:

| Column | Requirement |
|---|---|
| `chrom` | String, bare numeral — `1`, not `chr1` |
| `pos` | 1-based position on hg38 |
| `ref` | Reference allele, uppercase |
| `alt` | Alternate allele, uppercase |
| `score` | Any float; lower = more deleterious |

One row per variant, no duplicate keys — duplicates are rejected rather than
silently multiplying rows. Row order is irrelevant, since the join is on keys.
A subset of the benchmark is allowed; unscored variants appear as reduced
coverage. One file per benchmark, since each benchmark has its own variants.

Genome build is the silent failure: hg19 positions will largely still join and
produce a confidently wrong answer.

## Reproducibility

`--revision` pins the benchmark to a Hugging Face commit. The image tag pins
the code. Quote both when reporting a number that will be compared against
later.

## Benchmarks

| Alias | Repository | Task |
|---|---|---|
| `clinvar` | `songlab/clinvar_vs_benign` | ClinVar pathogenic vs. benign missense |
| `cosmic` | `songlab/cosmic` | Frequent COSMIC vs. common gnomAD missense |
| `omim` | `songlab/omim_traitgym` | OMIM Mendelian regulatory vs. common |
| `ukb_coding` | `songlab/ukb_finemapped_coding` | UK Biobank fine-mapped coding |
| `ukb_nc` | `songlab/ukb_finemapped_nc_traitgym` | UK Biobank fine-mapped non-coding |
| `gnomad` | `songlab/gnomad_balanced` | gnomAD common vs. rare |

Model availability differs per benchmark — ESM-1b appears in the missense
benchmarks, Enformer and Borzoi in the regulatory ones. Run `models <name>`
rather than assuming.

## Known reference values

The paper's ClinVar panel, for checking the harness still reproduces published
results:

| Model | AUROC | AUPRC |
|---|---|---|
| GPN-Star-V100 | 0.927113 | 0.910160 |
| ESM-1b | 0.914333 | 0.905061 |
| CADD | 0.912678 | 0.878416 |
| GPN-MSA | 0.881594 | 0.863798 |

Values within roughly 0.002 are expected; a larger gap suggests the benchmark
has been updated upstream or the attachment is wrong.
