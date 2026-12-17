# CBZ status — work in progress

## Contract discovery outcome guard — 10 November 2026

The original contract workflow at Workspace `5ee815d60d5e11cb590b2a3b274fd13104bd915d`
accepted finite synthetic discoveries containing a skip or an expected failure
in both Python modes. The preserved red experiment executes the exact original
workflow block. Its count check did reject empty discovery and ordinary test
failure. The actual post-merge #78 contract and pin observations each reported
no skips; the adverse result does not change those historical outcomes.

The first candidate at `75e2d53a8cbe9211ec55cc67248a1da6dd039c4b` refused the
skip and expected-failure fixtures, but a later adverse test showed that a
test process exiting zero before reporting a result could still be accepted.
The first candidate's local 272-test discoveries passed in both modes, but
they did not establish completion-guard soundness. Its source, full local
observations and red cases remain retained.

This follow-up runs ordinary `unittest` discovery in a child and requires both
an acceptable result and the child's nonce-bound completion receipt. It refuses
no tests, skips, expected failures, errors, failures, unexpected successes and
an absent or invalid receipt. Local CPython 3.12.14 ran 18 focused controls in
each parent mode; four actual guard removals reopened their corresponding false
accepts. The original workflow, red observations and commands are retained in
`evidence/contract-outcome-20261110/`. Hosted qualification of this candidate
requires observing the exact candidate's checks and original artifacts. A
separate read-only synthetic observation found that the original
pin workflow also accepts a skip and an expected failure in normal mode; its
count-only shell guard is unchanged here, and its future discovery outcome is
not qualified by this change.

```sh
python3 -B -m tools.run_contract_tests
python3 -B -O -m tools.run_contract_tests
python3 -B -m unittest discover -s tests -p test_contract_test_runner.py -v
python3 -B -O -m unittest discover -s tests -p test_contract_test_runner.py -v
```

The runner evaluates the `unittest` result of the suite it actually discovers;
its POSIX pipe receipt distinguishes a premature ordinary process exit, but is
not protected against test code deliberately forging it or falsifying the
in-process result. It is not a complete test census, a hostile-test sandbox,
federation G5 or a scientific assessment. Historical failures and tests remain
intact.

## Source-bound hosted observation — 10 November 2026, 09:11 UTC

For PR #78 head `64b4b360575b482432eb8f052d268ddcfbfca8c4` and base
`344f81f5cb1e7040dfedb2c752b9a3514775b257`, GitHub tested merge
`3ed8493993c18e5752398f5f7f655ff7898ed2f5` with tree
`a92e5876d2366ba06a085506546672be42604069`. Contract run `42787699084`,
job `129732985197`, passed 258 tests per mode without skips on CPython 3.11.
Its original artifact `13750121464`, SHA-256
`fef8bdc1bb7cfd7d71fda34b0fd0b1a150e4d2888d41773ce8781fd4fdd4629c`,
has 212 unique CRC-valid members. Independent verification matched all 13
declared baseline/mutant pairs per mode, their 52 source-bound events,
candidate bytes, stderr hashes and nonces. The PR and push pin jobs also
passed 258 normal-mode tests and their eight public pin checks. These results
are bound to their actual tested sources and do not qualify a later head.

The one-off artifact verifier refused missing evidence, altered source and an
inserted skip in both modes. Two source mutations of that verifier separately
reopened the matching false accepts; the synthetic adverse archives are
explicitly labeled. Original job logs, artifact bytes, verifier source,
controls and local 258-test-per-mode observations are retained in the linked
evidence bundle. None establishes final federation G0–G11 or scientific review.

## Python 3.11 context-exit follow-up — 10 November 2026

The first candidate at Workspace PR #78 head
`0e4162c8f0fc9c61d13ed75c3ef91407c22c236d` passed its bounded local
CPython 3.12.14 controls, but both hosted CPython 3.11.18 jobs failed: their
normal 257-test discoveries each rejected nine intended `assertRaisesRegex`
mutant failures. The contract artifact retained 13 baselines and four admitted
mutants in its summary; the other nine were refused. Optimized hosted discovery
was not reached. The original job logs, artifact and failures remain retained.

An instrumented copy of the exact candidate showed why: in Python 3.11 the
implicit context exit is attributed to the complete `with` statement span;
Python 3.12 attributed it to the assertion-call span. The follow-up source
SHA-256 is `90abecc6c203ce98614938d24b0c2f21f2a8431ff6c784680c5f6ad63c10e95d`.
It permits either observed position only for a single-item `with` whose
context is the selected test's direct `self.assertRaisesRegex` call, while
still requiring the exact selected code identity and supported oracle path.
Unknown positions and source changes fail closed. Local CPython 3.12.14 ran
five focused controls in both parent modes, including both child modes for the
context exit and four adverse origins, plus actual callsite and oracle-path
guard removals. The 13-test mutation module passed locally in normal and optimized modes; all
52 retained baseline/mutant events and their source and stderr hashes were
checked. A source-bound hosted observation is recorded in the 10 November evidence; future heads require their own platform checks. The earlier
257-test local success was for the first candidate source and does not qualify
this new source. No federation-wide gate or scientific acceptance is inferred.

## Vector mutation-origin correction — 10 November 2026

On Workspace source `344f81f5cb1e7040dfedb2c752b9a3514775b257`, the earlier
vector mutation grader's test file SHA-256 was
`e7630a0642101e2070d73f0bcb84b22e301cfbfac5a0ed66847ee7048d23d3a4`.
Four adversarial subject-return cases, each run in normal and optimized child
mode against real fixture tests, produced `AssertionError` from deferred
runtime behavior and were incorrectly classified as selected-oracle kills.
They included mock side effects, a deferred `unittest.case` failure, a
partial bound assertion and equality evaluated during an assertion. These
are deliberately adverse cases, not proof that every historical mutation
result was false. Earlier reports and original outcomes remain preserved;
their selected-body flag alone is insufficient to establish origin against
these cases.

The first candidate had mutation-test file SHA-256
`c88d938ab224140495153305ce8e187cadb158465cdbf74d11d2c2425e08cf3d`.
It uses the live traceback, selected code identity, selected instruction source
position bound back to the compiled selected code, and an exact supported
oracle-code path. Unsupported positions, changed or missing selected source,
and unlisted paths fail closed. The finite supported oracles are the observed
`assertEqual` and `assertRaisesRegex` paths used by the 13 declared controls;
this is not a universal Python assertion-origin proof. Local CPython 3.12.14
ran the mutation-test module in both modes: 12 tests per mode with no skips,
including 13 retained source-mutant/baseline pairs per mode, the four adverse
cases and actual removals of the callsite and oracle-path guards. Each removal
reopened its matching real false kill. The retained local archive contains
original red/green logs, candidates, events and source hashes. These observations
do not replace exact-head hosted qualification or the final federation G6.

[Evidence and scope](evidence/vector-origin-20261110/README.md)

```sh
python3 -B -S -m unittest discover -s tests -p 'test_verify_federation_vector*.py' -v
python3 -B -O -S -m unittest discover -s tests -p 'test_verify_federation_vector*.py' -v
```

The tool verifies finite source-bound mutation outcomes for the structural
federation vector checker. The cited local controls exercise its selected
assertion-origin grading, not all mathematical claims or all repository refs.

The separately observed Workspace base pins Main `02973f3975a1c4cc91b7c51d372f65717c9b3c5c`; these ref reads are not atomic and can become stale. CBZ-0 remains unestablished.

## Main pointer after #806 — 10 November 2026

This candidate refreshes the Main gitlink and `pins.json` from `964390a94c08f00f119dc3b2e0be16180c1544e2` to separately observed default `d291b42801a26252a046d8ca78a6bd62abc448ae`. The seven other gitlinks and manifest entries remain unchanged. Eight old pin objects resolved; at the 06:09:37–06:09:39 UTC observation the seven non-Main pins matched their defaults and the old Main pin was stale. Reads were non-atomic; see [the observation](evidence/cbz-pin-observation-20261110-main806.json). Fresh strict-current, canonical-input and exact-head hosted checks are required. This does not establish final G7, scientific acceptance, successful Pages publication or CBZ-0.

## Main pointer after #805 — 10 November 2026

This candidate refreshes the Main gitlink and `pins.json` from `b6be588c82d2256c917b7d26d901085bc90319fb` to separately observed default `964390a94c08f00f119dc3b2e0be16180c1544e2`. All seven other gitlinks and pin records remain unchanged. Eight old gitlink commits resolved; at the 05:23:47–05:23:48 UTC observation the seven non-Main pins matched their default refs and the old Main pin was stale. Reads were non-atomic; see `evidence/cbz-pin-observation-20261110-main805.json`. Fresh strict-current, canonical-input and exact-head hosted results are required; this is not final G7, scientific acceptance, successful Pages publication or CBZ-0.

## Main pointer after #797 — 10 November 2026

This source cut records the Main gitlink and `pins.json` pointer at `b6be588c82d2256c917b7d26d901085bc90319fb`, replacing `31bc4c1f5b66e92bfbf327366956944ea691289c`. The other seven gitlinks and manifest entries are preserved. At the separately observed cut, all eight old gitlink commits resolved and the seven non-Main pins matched their default refs; the old Main pin was stale. Reads were non-atomic. See `evidence/cbz-pin-observation-20261110-main797.json`. Fresh `--require-current`, canonical-input and exact-head hosted results are required; no full-federation G7, successful Pages publication or CBZ-0 is claimed.


This repository maps the Universal Law federation and its pinned sources.
Clean Baseline Zero is not established. The current discovery is recorded in
`INVENTORY.md` and `INVENTORY.json`; it is incomplete and is not a full proof,
branch-custody, workflow or local-worktree inventory.

Federation coordination and integration are tracked in
[`main#684`](https://github.com/d6g8k5htny-coder/main/issues/684) and
[`main#685`](https://github.com/d6g8k5htny-coder/main/pull/685). This file
records this workspace contribution and does not replace their shared record.

## Verified so far

- A reconstructed snapshot of the pre-change workspace was checked locally:
  its structural map and offline pin checks passed, as did 66 Python tests.
- At the inspected Math- source, the formal-core source identity check and
  244 Python tests passed in each of normal and optimized modes. This is not a
  Lean build, kernel recheck, complete axiom audit or proof acceptance.
- A separate hosted run at Math- `8151f592` completed the formal-core Lean
  build, then failed when its kernel recheck timed out after 900 seconds. The
  subsequent axiom audit, compiled inventory, executable controls and success
  receipt were not produced. This does not establish the formal gate.
- The strict current-tip pin checker candidate passed the complete workspace
  suite of 84 tests in each of normal and optimized Python on the reconstructed
  local candidate. The suite detected all 15 named pin-checker mutations in
  both modes. This is scoped engineering evidence, not a full Layer A audit.
  Current hosted/federation-wide gates must be run against the actual committed
  state before they can be reported green.
- Hosted runs 40918510771 and 40918511097 on Workspace commit `e347db7`
  failed: the published Git tree accidentally contained an extra gitlink
  `repos/Universal-Law-Workspace` absent from the tested local candidate.
  The correction removed that gitlink. The corrected contract run passed;
  its pin run rejected Main drift after Main advanced. See
  `evidence/hosted_validation_20261029.json` for exact run identities.
- The Main gitlink was subsequently refreshed to `81acc060` after that drift.
  On that newer commit `a4b0168`, the contract run passed, while the strict
  pin run rejected a newer meta-framework tip. This candidate refreshes that
  pin and adds canonical-input identity checks; its hosted result must be
  observed on the actual candidate commit.
- Query's seven-row downstream bundle remains pinned to Math- `6c020d6a`;
  the seven recorded files match their declared sizes and SHA-256 hashes and
  have the same Git blob identities at Math- `8151f592`. The commits are
  different, so this observation does not change the historical snapshot or
  prove all transitive pins current. See
  `evidence/query_snapshot_identity_20261029.json`.
- Three other query replay rows also match their recorded byte identities and
  the observed Math blobs; the standalone RN row duplicates one of them.
  Their separate historical commits remain unchanged. See
  `evidence/query_replay_identity_20261029.json`.

## Remaining

The 12 CBZ criteria remain unmet or not yet verified as a single final pass.
Open work includes the complete obligation and branch inventory, verified
Layer A auditor and full-tree audit, full Lean/kernel/axiom checks, complete
regression/mutation runs, all cross-repository control-source consistency,
precise proof quarantine, and cold-start qualification. Current peer work and
existing history have not been disposed of by this status file.

## How to verify this repository

```sh
python3 tools/check_workspace.py
python3 tools/verify_pins.py
python3 tools/verify_pins.py --network
python3 tools/verify_pins.py --require-current
python3 tools/verify_canonical_inputs.py
python3 -m unittest discover -s tests -p 'test_*.py' -v
python3 -O -m unittest discover -s tests -p 'test_*.py' -v
```

Strict pin verification needs network access to the listed public Git remotes.
It tests observed tips sequentially, not an atomic cross-repository snapshot.
The exact scope of these tools and their self-checks is in `GOVERNANCE.md`;
decisions are in `DECISIONS.md`. The canonical mathematical proof inventory
currently remains in `Math-/PROOF_INDEX.md`; no closed/quarantine conversion
has been asserted here. No quarantines were created by this initial stage.

Layer A: no sorry/admit closures, unverified axiom injection, floating-point
certification, weakened mathematical bounds or silently disabled failing
tests; disclose vacuity; report actual verification and auditor limitations.


## Canonical-checker evidence repair

The original canonical-input mutation harness could count a silent checker
crash as a killed mutation. A real hosted adverse control at
`d4ae729871d17332f9adc705cc55e082897bc5ed` demonstrated that defect:
107 tests ran, with exactly that adverse control failing (run 40942797333,
job 123690270511). The repair retains all 13 checker mutants and adds
control-owned, per-run intended-bypass observations plus four classifier
source mutations. Both normal and optimized modes are now in the contract
workflow. At exact source head `8397f29669ba213dcc6e678dd9f8015033f1e5af`, hosted run
40943291131/job 123691959826 passed all 110 tests in both modes, including all
13 canonical source mutants, four classifier source mutants and the retained
15 strict pin mutants. The tested PR merge and head have identical Git trees.
See `evidence/canonical-harness/OBSERVATION.json` and the retained raw logs.
Strict pins failed separately at that head because Main and Math had advanced;
this component success is not current G7 or CBZ-0.


## Strict-pin harness qualification

Follow-on review found the same false-kill class in the older strict-pin
mutation harness. Its fifteen source mutants and all assertions are retained.
A real silent-checker adverse control is preserved at
`0f0f7f4bf5cec63caaaed16894e9196c1e296e9b`. The corresponding hosted run
40945946596/job 123701194251 subsequently ran 111 tests and failed exactly
the silent-checker adverse control. Automatic review 4417369636 also
corroborated that the adverse control fails for the intended reason.

At source head `0ec778db868d2aef9cb172402a67c7ffd6c4d1de`, hosted
run 40949547576/job 123713717737 passed 115 tests in each normal and optimized
mode, including the retained strict-pin mutations and classifier controls.
That is a source-cut component observation, not qualification of the newer
pin candidate. Pin jobs at the prior head failed `--require-current` for
Main and Math; no final cross-repository gate is established.

## Non-atomic candidate pin refresh

At 2026-10-29 21:45:28 UTC, eight public default branches were observed sequentially. The Main
and Math gitlinks, pins.json entries and README table were refreshed to
`1e2be44c69e08e47472041ac329e1b27f7dec793` and `9f8dbb4d18b9f3ebd9ffac6b0caa42df9f343966`, respectively; the other six already matched
their observed tips. These observations are not an atomic federation snapshot.
At the 2026-10-29 21:45:28 UTC observation, this candidate's hosted verification was still pending. The later exact-head results and subsequent default-tip drift are recorded below. Neither the historical pass nor this status update establishes current G7 or CBZ-0.

[Exact observation](evidence/cbz-pin-observation-20261029.json).


## Exact-head hosted qualification and subsequent pin drift (2026-10-30)

The candidate at Workspace PR #31 head `9d4ec7bdc79295f4e67944be352d8643d3cc7bff` was subsequently tested through synthetic merge `0c485d84122440c066e0ff195eba493313e82ea2`; the merge and PR head have the identical tree `31f4d8e7f987981f683e963f976470aac479d93e`.

- Contract run [40960506324](https://github.com/d6g8k5htny-coder/Universal-Law-Workspace/actions/runs/40960506324), job `123751708721`, completed successfully on that exact head. Its contract suite ran 115 tests in normal Python and 115 in optimized Python, both passing.
- Pin run [40960506599](https://github.com/d6g8k5htny-coder/Universal-Law-Workspace/actions/runs/40960506599), job `123751710163`, completed successfully on that exact head. Its log shows `verify_pins.py --network`, `verify_pins.py --require-current`, and `verify_canonical_inputs.py` all succeeded; four canonical inputs were checked, followed by the 115-test suite in the workflow's configured mode. The strict-current result is valid for that run's remote-tip observation only.

At the fresh default-branch readback used for this correction, Main `main` was `11e28815163e15223e8827fe6ff47a1faaf36ebd`, while this candidate pins Main `1e2be44c69e08e47472041ac329e1b27f7dec793`; Math- `main` was `19a55750451b8016b50d1d20be6a18c021807ecb`, while this candidate pins Math- `9f8dbb4d18b9f3ebd9ffac6b0caa42df9f343966`. Both observed default tips differ from the recorded pins. Therefore the successful `--require-current` run is historical to its exact source cut and does not establish current G7. This correction did not remeasure the other six repositories or establish an atomic federation snapshot; no pin, README, gitlink or workflow was changed. No G7 or CBZ-0 completion is claimed.

## Immutable-vector structural candidate — qualification pending

### Later origin correction and structural observation — 9 November 2026

The original vector mutation grader accepted an `AssertionError` from a
subject under a directory named `unittest` as a test-oracle failure. The
recorded earlier campaign remains historical; it does not qualify future
grading. The candidate grader now records the live traceback before unittest
cleanup and requires the actual selected body, dispatch and permitted unittest
code objects by identity. Its supported domain is the selected synchronous
unittest bodies and their standard unittest assertion helpers; it is not a
hostile-code sandbox or a general arbitrary-helper classifier.

At the candidate test source SHA-256
`e7630a0642101e2070d73f0bcb84b22e301cfbfac5a0ed66847ee7048d23d3a4`,
CPython 3.12.14 ran 67 focused vector tests in each mode with no skips or
failures. Each mode ran 13 clean baselines and 13 designated source mutants;
the real spoofed-path control was refused and an actual guard-removal
self-mutation exposed the false kill in both child modes. Full current-source
Workspace and hosted qualification remain to be observed.

The complete pre-pin-refresh candidate suite subsequently ran 254 Workspace
tests in each mode on CPython 3.12.14, with no failures, errors or skips. This
composition now also proposes the Main pin `b0a6c12abe87ae2a43163b3fe6ba4fa14adf389d`,
observed as the Main default after #789 merged; the preceding full-suite
results are not a hosted execution of this pin composition. Fresh pin checks
and exact-head CI remain required.

A sequential twelve-repository offline cut first failed `GIT_READ_FAILED` on
the historical Main blob `fb0e8c2275cf66dc686064f1476e99b7b3653bea`. After
the original blob was recovered and its Git identity verified, a fresh run
passed the selected structural checks: twelve repositories, eight pointers,
four canonical bindings and nine lock packages. It used Main `1902aac1`,
Math `f532c3e2` and Workspace `30a042a8`, among the selected commits. This
is not an atomic or final vector, current-tip test, remote availability,
full working-byte parity, Git hygiene, G7 or CBZ-0. The failed run remains
part of the evidence.

The later network-enabled run of the same cut failed
`NETWORK_REQUIRED_FAILURE`: 20 of 22 exact Git commit requests returned
`FETCHED_COMMIT`; the private custodian-validation and hosted-qualification
repositories returned `FETCH_FAILED` with exit 128. Their API-reconstructed
local objects do not establish authenticated native Git remote availability.

The separately documented [vector verifier](docs/cbz/FEDERATION_VECTOR.md)
checks twelve immutable source relationships, eight pointers, four canonical
byte bindings and nine native locks. It observes requested exact-commit
availability without imposing default-tip equality.

```sh
python3 -B -S tools/verify_federation_vector.py --root /absolute/siblings --vector /outside/vector.json --output /outside/new-offline.json
python3 -B -S tools/verify_federation_vector.py --root /absolute/siblings --vector /outside/vector.json --network --output /outside/new-network.json
python3 -B -S -m unittest discover -s tests -p 'test_verify_federation_vector*.py' -v
python3 -B -O -S -m unittest discover -s tests -p 'test_verify_federation_vector*.py' -v
```

Complete final-source normal/optimized qualification, actual live smoke and
fresh engineering review remain pending. The original sixty-two controls were declared;
they have not all passed on this final source. Local resource-exhausted
attempts receive no pass credit. Six Git-free final-source controls and static
checks completed; the three recovered code/test hashes match the preserved
native manifest. The four accompanying documentation revisions are new
proposals on the current published Workspace base, not byte-exact recovery of
the unreadable original documentation snapshot.

Full working-byte parity and Git hygiene remain unassessed. No full proof
inventory, classification/quarantine reconciliation, final G0–G11 or CBZ
criterion follows. A local unpublished candidate is not remotely available
merely because it passes offline structure. Root owns later publication,
source-bound hosted qualification, review and guarded integration.

Three reviewed counterexamples have since been added, making 65 declared
controls. The initial hosted draft intentionally retains the unchanged tool
until the canonical object-type and noncanonical path cases fail by the
expected test assertions. The tool is not admitted while those gaps remain.

Observed RED at `be512430`: 252 normal Workspace tests, six designated assertion
failures, no errors/skips; optimized not executed. The follow-up source adds
the two guards and strengthens existing descendant/filter controls, with a
thirteenth finite guard mutation. Current-source execution and fix review are
pending; this structural candidate remains unadmitted.

### Vector engineering checks observed; actual final vector outstanding

Published7ee77666c1ed848d236db8d6911ce0a784db4593 passed252normal and
252optimized Workspace tests without failures/errors/skips, including65 vector
controls and the13-mutant finite campaign. Both pin jobs also passed252normal
and their pin/canonical checks. Original printed52events bind13cleanbaselines
and13intended selected-body mutant failures per mode; ZIPmemberbytes were not
independently read. Scoped engineering fix review is complete.

The first retained-source offline attempt failed before Gitversion/repository
observations; a second launch was rejected with process-creation errno11
before execution. No actual current/final12-source vector PASS or globalG7 is
claimed. Integrating the complete self-tested structural tool leaves those
live/source obligations open, preserves both false global flags and changes
no mathematical disposition or CBZ criterion. Exact final-docheadCI must still
be observed before ordinary integration.


### Verify the historical vector contract artifact

```sh
EVIDENCE_DIR="$(mktemp -d)"
python3 -B -S -m zipfile -e evidence/vector-origin-20261110/workspace-vector-hosted-20261110.zip "$EVIDENCE_DIR"
python3 -B -S "$EVIDENCE_DIR/verify_workspace78_contract.py" "$EVIDENCE_DIR/hosted-v2/contract-artifact-13750121464.zip" fef8bdc1bb7cfd7d71fda34b0fd0b1a150e4d2888d41773ce8781fd4fdd4629c "$EVIDENCE_DIR/verification.json"
python3 -B -S "$EVIDENCE_DIR/test_workspace78_contract_verifier.py" "$EVIDENCE_DIR/hosted-v2/contract-artifact-13750121464.zip" fef8bdc1bb7cfd7d71fda34b0fd0b1a150e4d2888d41773ce8781fd4fdd4629c "$EVIDENCE_DIR/new-adverse"
```

This fixed-scope verifier checks the named historical artifact and candidate
source bytes. It does not authenticate future runs, prove mathematical claims or
certify the federation. The adverse test creates explicitly synthetic copies
in the new directory; original files are left intact.


## Current Main and Math- pin refresh candidate — 17 December 2026

At Workspace base `5dacca06beb56671964fa55cb4d7671d27b28990` / tree
`98681f16227265a11f1c33d6a0ee50505f5e5328`, sequential reads of the eight
repository refs declared by this root found two current-tip mismatches: Main
pin `02973f3975a1c4cc91b7c51d372f65717c9b3c5c` versus observed
`a94c8af2182dfccc5549ae92b158b405f4c5de4c`, and Math- pin
`9bdfc54b76173b57912503bfcf901a5f9d43b09c` versus observed
`51b3d124d11452389286e2f0ed7a6740acea089e`. The six other declared pins
matched their sequentially observed `main` refs. Exact read times and all refs
are retained in `evidence/cbz-pin-observation-20261217.json`. Reads were not
atomic; strict-current checks on this candidate and fresh ref checks before
integration are required. This pointer-only candidate changes no mathematical
statement, proof status or scientific acceptance; G7 and CBZ-0 remain open.
