# Preflight reuse decision

Measured at `b75528ffb2a3f0a1b00431e76e2da94007d62ab2`, repository root, Python 3.12.3 on WSL2. A scratch in-process `runpy` probe wrapped `Path.read_text` and `parse_step` around the actual `main(['--all'])` call. Eight active step Markdown files were each read exactly once and parsed once (eight reads, eight parses). This counts step contents, not directory traversal or interpreter imports. In-process elapsed time was 0.002538 seconds and is diagnostic instrumentation, not a comparable CLI benchmark. The CLI reads and parses within its own process; no longer-lived cache exists.

Three successive warm wall-clock measurements, with `PYTHONDONTWRITEBYTECODE=1`, all exit 0:

| Command | Seconds |
| --- | --- |
| `python3 -c pass` | 0.010719, 0.010609, 0.011250 |
| `python3 scripts/plan_preflight.py --all` | 0.029926, 0.028219, 0.028631 |
| `python3 -m unittest discover -s tests` | 0.379299, 0.392952, 0.400467 |

The empty interpreter is a startup reference, not an isolated measurement of overhead in either gate. The full local gate comprises the last two commands; times include their respective process starts and test subprocesses. The suite uses multiple subprocesses intentionally to exercise exit codes, diagnostic output, argument combinations, and isolated temporary input. Reusing a parsed snapshot across these boundaries would not preserve those checks. There is no measured repeated step read within the CLI invocation, so no change is justified on this evidence; no production or test files were changed. Baseline pre-change timings and IDs are in [baseline.md](baseline.md).

A scratch copy under `/tmp/lehmer-test-ci-execution/xaml-write-and-run/step02/mutation` replaced the single overlap-finding condition with a false condition. `python3 -m unittest discover -s tests -p test_plan_preflight.py -k overlap -v` then failed `PreflightCliTests.test_overlap_fails_with_gate_of_one_member` because the CLI returned 0 instead of expected 1; `GraphTests.test_segment_overlap` still passed. This demonstrates the retained CLI check catches suppression of findings, not a general proof of all mutation sensitivity. No live source was mutated.

Launcher, generator, templates, build, runtime and GUI paths were outside this verification; no claim is made about their behavior or performance.
