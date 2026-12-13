# Safe baseline: plan preflight and Python unittest

- Tested tree: `79d7b6967a6afd0335323c1e75ca45edc8ce6f1f`; working directory: repository root. Baseline written after measurement.
- Host: Linux 6.6.87.2 Microsoft WSL2 x86_64, glibc 2.39; Python 3.12.3. Both commands use the Python standard library. No dependency setup was performed; cold setup was not measured. Runs below are successive warm invocations; elapsed wall time includes process startup. Raw output is in `/tmp/lehmer-test-ci-execution/xaml-write-and-run/` on this host.
- `python3 scripts/plan_preflight.py --all`: 0.029647, 0.030771, 0.029959 seconds; all exit 0, with zero errors and notes for both `plans/adopt-plan-preflight` and `plans/test-ci-coverage`.
- `python3 -m unittest discover -s tests`: 0.500588, 0.395077, 0.417886 seconds; all exit 0, 12 tests, no skips reported. A separate verbose run identified the cases below. Tests invoke preflight subprocesses and use temporary fixture copies; these are included in suite time, not separately timed.

## Exact unittest IDs

All IDs have prefix `test_plan_preflight.`:

- `GraphTests.test_ancestor_of_only_one_member_cannot_witness_a_conflict`
- `GraphTests.test_block_inline_and_quoted_values_parse_the_same`
- `GraphTests.test_dependency_cycle_gets_a_diagnostic`
- `GraphTests.test_done_or_unknown_dependencies_do_not_connect_live_steps`
- `GraphTests.test_segment_overlap`
- `GraphTests.test_transitively_ordered_pairs_are_ignored`
- `PreflightCliTests.test_all_checks_only_active_folders_with_steps`
- `PreflightCliTests.test_bad_input_exits_two`
- `PreflightCliTests.test_clean_and_done_fixtures_pass`
- `PreflightCliTests.test_lane_fails_with_gate_of_independent_step`
- `PreflightCliTests.test_note_is_counted_but_visible_only_on_request`
- `PreflightCliTests.test_overlap_fails_with_gate_of_one_member`

Subtests: clean fixture names `clean`, `done-steps`; invalid arguments empty, `--all` plus clean fixture, and absent fixture; ancestor relation `ancestor`, `descendant`. Segment-overlap has 16 `(a, b, expected)` cases, each also checked in reverse: `docs/issues/**, docs/issues/a-*.md, true`; `src/a.py, src/b.py, false`; `src/**, tests/x.py, false`; `src/*/x.py, src/web/*, true`; `**, src/x.py, true`; `data/x.csv, data/x.csv, true`; `docs/**/index.md, docs/index.md, true`; `docs/**/index.md, docs/one/two/index.md, true`; `docs/**/index.md, docs/one/two/end.md, false`; `src/*.py, src/web/x.py, false`; `src/**/a.py, src/web/**/b.py, false`; `src/**/**/a.py, src/**/a.py, true`; `src/[ab].py, src/a.py, true`; `src/[ab].py, src/c.py, false`; `src/[ab].py, src/[cd].py, true`; `src/example.py, SRC/example.py, false`.

## Scope and limitations

The tracked workflow `.github/workflows/plan-preflight.yml` defines job `preflight` on `ubuntu-latest`, triggered by push and pull request, with checkout pinned to `11d5960a326750d5838078e36cf38b85af677262` and command `python3 scripts/plan_preflight.py --all`. Hosted execution, required branch checks, and hosted stage timings are not established by this local evidence.

Only the independent preflight and unittest gates were run. Runtime, GUI, Windows PowerShell, build, templates, and launcher behavior are outside this verification and are not marked passed. No trace or performance measurements of those paths were undertaken. No duplicate-assertion or optimization conclusion is supported by these measurements. The local Python tests validate plan preflight behavior, not launcher execution.

## Hosted baseline

The exact [main push run](https://github.com/dullroar/xaml-write-and-run/actions/runs/49005800752) checked out baseline `79d7b6967a6afd0335323c1e75ca45edc8ce6f1f` and passed `preflight`. It started approximately 15 seconds after run creation. The job took about three seconds, and the command completed within one second. Workflow `.github/workflows/plan-preflight.yml` runs on pull requests and pushes. It uses `actions/checkout` at pin `11d5960a326750d5838078e36cf38b85af677262`, disables persisted checkout credentials, and has read-only contents permission. The workflow has no artifact or deployment stages. Ruleset `27270340` lists code-owner review without a named required status context. The plan verifies the hosted `preflight` job on that workflow.
