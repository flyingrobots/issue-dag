# Decision check for the legacy compatibility cases

**READY** for the upstream contract at signed head `19c5fa43ef18430fc995d543e645688704caeaf7`. The two added normative document cases express the existing declared-format rule. The published legacy corpora still match their recorded digests. [Prior decision check](CHECKER.md)

## Checked delta

This is an informed `SEQUENTIAL_SELF_CHECK` by the prior checker, with no target authorship. Git verified a good signature and a clean checkout. The candidate's parent is the prior READY head `46647d2c9ca0bbd8441bf8ed4da95b51249ee63e`. The base and merge base are `2c5cfec88dcb238d87f9ceffc9574fea2508c948`. The delta contains the two case directories, a corpus README sentence and the two copies of the new digest.

| Obligation | Result |
| --- | --- |
| Declared-format controls | HOLDS. Each case has the three CC2 files and cites I9, L2 and its record rule. In both cases the body and address match the existing /4 rejection case except for the declaration. C8/C9 decode the quoted hold key to the same string, L2 admits it, and M4 and M6 produce the asserted version-specific records with empty warnings and absent optional fields represented as specified. M6 omits the absent `deferred` member. The /4 case fails L5 alone. P1 and I9 ground the document dispatch. I9 supplies context for the controls, which exercise a document judgment. See `formats/issue-dag-2.md:114–135,182,197–214,289–303`, `formats/issue-dag-3.md:7–11`, `formats/issue-dag-4.md:7–15`, `versions.md:71`, `profiles/issue-dag-planning-4.md:5` and [sealed fixture comparison](legacy-controls.stdout). |
| Corpus oracle and integrity | HOLDS. C4C1, CC5, CC8 and the explicit CC4 exclusion retain the F1 repair. CD1 recomputation from 28 successor files gives `sha256:a74119f32143b4e51db95971553c8efa25097c6057943ac1c3b2fdac982361ea`, matching the root and version table. The published /2 and /3 roots and their digests match the base. The original seven /4 fixture groups are byte-identical to the prior READY head. The source navigation probe resolved 43 relative links. [Sealed digest and link output](legacy-sealed.stdout) |
| Unchanged contracts and pinned checks | HOLDS. There is zero delta in the format and profile definitions, typepacks, checker, offline tests or CI workflow. The offline suite passed all 19 tests at the exact head. The supplied pinned Wesley binary checked all three typepacks on that head. `git diff --check` passed. [Unit result](legacy-unit.stderr), [Wesley result](legacy-wesley.stdout) |

_Table 1. The delta adds evidence for the existing compatibility finding._

The [fixture comparison](verify_legacy_controls.py) checks the committed data and a source-derived oracle. The first two local probe attempts stopped at a scratch-script syntax error and an overly strict assertion about optional invalid-case `warnings`. The corrected probe passed. [Setup output](legacy-controls-setup.stderr), [oracle correction evidence](legacy-controls-oracle.stderr)

Replays ran from the sealed checkout under the host sandbox with an empty inherited environment, `LC_ALL=C`, Python 3.9.6 and Git 2.56.1. Commands were `python3 -I -B <checker>/verify_legacy_controls.py`, `python3 -I -B <checker>/verify_legacy_sealed.py`, `python3 -I -B -m unittest discover -s tests` and `python3 -I -B scripts/check_typepack.py --wesley <supplied-binary>`. Each corrected or final command exited 0. The sealed probes bound each Git call to ten seconds. No target writes or external operations were used. [Sealed digest probe](verify_legacy_sealed.py)

Recommend issuing the revised exact-head technical verdict. Production parsing, mixed-version replay, deployed-reader state, review threads and remote CI remain outside this delta check. The decision is valid only for the recorded artefacts, environment and examined scope. Reassess affected claims when these change.
