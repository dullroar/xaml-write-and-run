# Assertion review: independent plan preflight

No assertions were removed or consolidated. Each existing test remains its own retained test; all are consumed by `python3 -m unittest discover -s tests` (local gate), while the hosted `preflight` job directly runs the CLI rather than the unittest suite. Exact test IDs and parameter cases are in [baseline.md](baseline.md).

| Existing and retained test ID / assertion | Invariant and boundary | Evidence |
| --- | --- | --- |
| `test_plan_preflight.GraphTests.test_segment_overlap` | Symmetric path matching, including exact, glob, recursive and negative cases; direct function boundary | 16 cases in both directions passed; retained independently of CLI test |
| `test_plan_preflight.PreflightCliTests.test_overlap_fails_with_gate_of_one_member` | An actionable latent touch overlap produces exit 1 and the expected diagnostic; fixture and subprocess CLI boundary | Unmodified suite passed; scratch mutation suppressing overlap findings failed this test with exit 0 instead of 1 |
| `test_plan_preflight.PreflightCliTests.test_clean_and_done_fixtures_pass` | Clean and completed-step cases succeed; fixture and subprocess boundary | Both subtests passed |
| `test_plan_preflight.PreflightCliTests.test_lane_fails_with_gate_of_independent_step` | Independent gate sees a shared-lane conflict and produces expected diagnostic | Passed |
| `test_plan_preflight.PreflightCliTests.test_note_is_counted_but_visible_only_on_request` | Note count persists while details are controlled by `--notes` | Passed; two CLI invocations exercise distinct output modes |
| `test_plan_preflight.PreflightCliTests.test_all_checks_only_active_folders_with_steps` | `--all` discovers active plans in order, excluding archive and empty folders | Passed using isolated temporary tree |
| `test_plan_preflight.PreflightCliTests.test_bad_input_exits_two` | Invalid invocation and invalid plan content return exit 2 with diagnostic | All argument cases plus missing metadata and unreadable file passed |
| Other `GraphTests` listed in baseline | Parsing equivalence, ordering, dependency graph and cycle diagnostics at direct-function boundary | All passed in full suite |

The direct overlap and CLI overlap assertions cover related logic but differ in input, observable effect and execution boundary, so they are not equivalent. Other test cases and CLI invocations similarly exercise distinct modes or errors. No assertion-removal claim is made.
