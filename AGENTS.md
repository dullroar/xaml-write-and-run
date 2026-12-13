# Repository guidance

<!-- BEGIN SHARED IMPLEMENTATION RULE -->
## Implementation rule

Before planning or changing code, confirm the need and trace the callers and data. Choose a solution in this order: existing repository code, standard library or platform features, installed dependencies, then a small complete implementation. Justify each new dependency, abstraction or option with a current requirement. Remove obsolete code when the contract permits it. Preserve security, accessibility, validation, error handling, correctness and effective tests.
<!-- END SHARED IMPLEMENTATION RULE -->

## Test maintenance

Load and validate unchanged fixture metadata once per check process when its context is the same. Keep mutable state local to each test. Before adding a test, identify the existing owner of the invariant, input and boundary. Retain distinct positive, negative and boundary checks. When retiring an assertion, update links from every covered requirement and gate and verify the retained owner.

From the repository root, run the independent plan-preflight checks:

```sh
python3 scripts/plan_preflight.py --all
python3 -m unittest discover -s tests
```

Record the exact candidate commit, working tree state, commands and results. These checks validate plan preflight; they do not validate launch, runtime, GUI or build behavior. The hosted `preflight` job runs the first command and checks out its workflow candidate. Verify the exact hosted head SHA and successful job conclusion for that candidate. Missing, stale, skipped, neutral and failed checks are not successful evidence; report them distinctly. Do not treat a checkout step or another revision's passing run as proof that the candidate passed.
