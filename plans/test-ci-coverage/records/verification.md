# Verification

Compared baseline `79d7b6967a6afd0335323c1e75ca45edc8ce6f1f` and guidance candidate `99771fb2b9249acc8084757ac2986272e02a101d` in separate clean detached clones. The two independent local commands were `python3 scripts/plan_preflight.py --all` and `python3 -m unittest discover -s tests -v`. Both used Python 3.12.3 on Linux WSL2. One uncounted warmup ran on each side. Pair 2 reversed the order.

| Pair | Baseline | Candidate |
| --- | ---: | ---: |
| 1 | 0.497 s | 0.472 s |
| 2 | 0.482 s | 0.482 s |
| 3 | 0.467 s | 0.477 s |
| Median | 0.482 s | 0.477 s |

The ranges overlap, and the paired differences have mixed signs. Every local run passed the same 12 tests with zero skips. A separate result logger verified 23 matching subtests and normalized only the detached checkout prefixes. The [scratch regression](reuse.md) demonstrated that the existing CLI test catches suppressed overlap findings.

The workflow retains one job named `preflight` for pull requests and pushes. Local unittest discovery is supplemental. The gate scripts, fixtures, workflow settings, launcher, generator and runtime files match the baseline. This verification covers independent plan preflight and the Python fixtures. Manual GUI, launcher and runtime behavior remain outside the recorded result.

## Hosted implementation candidate

[PR #11](https://github.com/dullroar/xaml-write-and-run/pull/11) had base `79d7b6967a6afd0335323c1e75ca45edc8ce6f1f`, implementation head `75d7d65414e411b3ecd649e3f07c064ace66dbf9` and synthetic candidate `3ae3d6461d70f5d500fda7b9721f24f419dac156`. The candidate had the recorded base and head parents and its tree matched the head tree.

- `.github/workflows/plan-preflight.yml` attempt 1 completed with `preflight` (success). The job log confirms checkout `3ae3d6461d70f5d500fda7b9721f24f419dac156`. [Actions run](https://github.com/dullroar/xaml-write-and-run/actions/runs/49045836540)

The archive update requires an independent exact-head run before merge. The PR keeps that final hosted result and merge record.
