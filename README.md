# evidence-audit

## Warning, 23 November 2026: check (d) is not proof acceptance

Check (d), the axiom-policy diff, parses recorded `#print axioms` text. That acceptance method
has a demonstrated weakness. In our own testing, given deliberately forged input, checks of
this kind reported a proof of `False` as accepted. A PASS from check (d) says only that a
capture's text is within policy. It is not evidence that the Lean kernel checked a theorem, and
a theorem whose acceptance rests on it has unknown verification status. This does not show
that any theorem in the case studies is false, and it does not report a general failure of the
Lean kernel. The Kani, loom and `cargo test` analyzers do not use this method.

**How much did a passing concurrency test actually explore?** This repository compares the evidence behind a test verdict. Start with the archived Loom traces. No solver is required to read them.

| Case | Recorded test outcome | Executions explored |
| --- | --- | ---: |
| [B · uninstrumented, lost update](case-studies/03-loom-false-green-governor/output-B-unshimmed-LOSTUPDATE-FALSE-GREEN.txt) | one pass | 9 |
| [C · instrumented, clean](case-studies/03-loom-false-green-governor/output-C-shimmed-clean.txt) | one pass | 54 |

Read the [case design](case-studies/03-loom-false-green-governor/README.md) alongside the [change under test](case-studies/03-loom-false-green-governor/lost-update.patch). Compare A with B before comparing B with C. The latter comparison changes two things. Counting schedules alone cannot identify a defect or prove adequate exploration.

## Reproduce the grading

From a local checkout in an isolated Python 3.10+ environment with the package dependencies available, run

```sh
python -m pip install -e .
evidence-audit case-studies/03-loom-false-green-governor --cohort
```

Compare the ordering against the two logs above. Regenerating the original Rust runs is a separate check. This guide covers the historical concurrency case only. Do not rely on historical proof-checking claims for proof acceptance.

Warren Smith directs the project. AI agents contributed implementation, experiments and writing. The archived runs are project evidence. No external replication is claimed. [Citation](CITATION.cff)

Check (d) is not proof acceptance: printed axiom text can be forged. See the warning at the
top of this README.
