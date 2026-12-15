---
gist: "Read me when: you need the proof that the full test level of this repository is declared and fresh."
---

# Declaration of the full level

runner-commit: 866c80f162ca8697a345dbeb5933a33c8434e8ce
validator: ok
full-level: passed
verdict: fresh

## Commands of the full level

| Command | Time |
| --- | --- |
| `python3 scripts/plan_preflight.py --all` | 0.0 s |
| `python3 -m unittest discover -s tests` | 0.4 s |

`timeout_minutes` is 10 (three times the longest run, at least 10). No command is `ci_only`: the hosted job runs the first command, and the second command also runs locally.

## Proof

- `python3 -I <runner>/lib/levels.py validate test-levels.toml` printed `levels: ok`.
- `python3 -I <runner>/lib/checkpoint.py check . test-levels <scratch>/rt/test-levels 18cf982f60c4 --level full` ended with `CHECK PASSED`.
- `python3 -I <runner>/lib/evidence.py status . test-levels <scratch>/rt/test-levels` printed `verdict fresh`.

## Skipped checks

- `scripts/build_indexes.py` and `scripts/check_context.py` do not exist in this repository. Reason: the repository has no such scripts. Remaining risk: none. Next check: none.
