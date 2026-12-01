# Assignment 3 Report — Automated Test Generation and Fuzzing

## Phase 1: EvoSuite

### Coverage and mutation scores

**JaCoCo coverage**:

| Class | Technique | Instruction | Branch | Line | Method |
|---|---|:---:|:---:|:---:|:---:|
| Cell  | Manual (Assignment 1)   | 100% | 100% | 100% | 100% |
| Cell  | Randoop (Assignment 2)  | 92%  | 100% | 95%  | 89%  |
| Cell  | EvoSuite (Assignment 3) | 98%  | 94%  | 96%  | 100% |
| Board | Manual (Assignment 1)   | 100% | 96%  | 99%  | 100% |
| Board | Randoop (Assignment 2)  | 87%  | 80%  | 90%  | 92%  |
| Board | EvoSuite (Assignment 3) | 96%  | 89%  | 95%  | 100% |


**PITest mutation score**, measured with `mvn pitest:mutationCoverage -DtargetTests=<technique's test classes>`:

| Class | Manual | Randoop | EvoSuite |
|---|:---:|:---:|:---:|
| Board | 83% (145/175) | not reported (excluded) | **85% (149/175)** |
| Cell  | 74% (26/35)   | **83% (29/35)**         | 69% (24/35)    |

Note that:

- They are not directly comparable to the Phase 2 figures in `TESTING-RESULTS.md` (Board 94%, Cell 100%). Those were measured before `repOK()` existed, so the classes now have more mutable code: 175 mutants on `Board` instead of 155, and 35 on `Cell` instead of 23.
- The whole drop in the manual column is `repOK()`: 21 of `Board`'s mutants and 8 of `Cell`'s come back as `NO_COVERAGE`, because no hand-written test ever calls `repOk()`. The generated suites call it constantly — 3,534 references across Randoop's `Cell` suite, 26 across EvoSuite's. That's why EvoSuite edges past the manual suite on `Board` despite being clearly behind it in branch coverage.

Randoop's `Board` score isn't in the table above because, when it was measured, that suite was excluded in `pom.xml`: its non-determinism (Phase 3.1) broke the build. That exclusion no longer exists: once `Board` got a seeded `Random` (Phase 3.3 of `TESTING-RESULTS.md`), the Randoop suite of `Board` was regenerated and is part of the build and of PIT.

**Re-measured on the final code (2026-12-01)**, with the same method (`-DtargetTests=<technique's test classes>`, with `-ea`; `Board` has 192 mutants and `Cell` 39 now): Manual `Board` 93% (178/192), `Cell` 95% (37/39); Randoop `Board` 65% (124/192), `Cell` 92% (36/39); EvoSuite `Board` 72% (139/192), `Cell` 92% (36/39). The full set of figures is in the last section of `TESTING-RESULTS.md`.

### EvoSuite vs. Randoop comparison

| | Randoop | EvoSuite |
|---|---|---|
| Strategy | Feedback-directed **random** exploration — builds call sequences at random, guided only by what compiles/executes without error | **Search-based** (genetic algorithm) — evolves a population of candidate test suites against a fitness function (coverage) |
| Goal | None explicit — accumulate as many valid sequences as the time budget allows | Explicit — maximize coverage (line/branch/exception/weak-mutation/...) |
| Test count, same-ish budget | Hundreds (409 `Cell` / 74 `Board` in 10s) | Far fewer, but each one earns its place (24 `Cell` / 49 `Board` in 60s) |
| Determinism | None — plain JUnit; `Board`'s suite is genuinely flaky on rerun (`Math.random()`) | Mocks `Math.random()` (`mockJVMNonDeterminism`) through its own runner/classloader — tests replay deterministically as generated |
| Oracles | Regression assertions from observed behavior | Also regression assertions from observed behavior — same fundamental limitation |
| Readability | Straightforward, one call per line, easy to follow | Mixed — some clean, some fragile or confusing |
| Bugs found | Undocumented `NullPointerException` in `Cell.canMergeWith(null)`/`mergeWith(null)` | Same `NullPointerException`, found independently |


### Bugs found

- **`Cell.canMergeWith(null)` / `Cell.mergeWith(null)` throw an undocumented `NullPointerException`:**
  ```java
  Cell cell = Cell.EMPTY;
  cell.mergeWith(null); // NullPointerException — not documented in the Javadoc
  ```
  Found independently by Randoop (Phase 3.1) and EvoSuite (`Cell_ESTest.test04`/`test05`). Not fixed yet — `Board` never calls these
  with a null argument, so it doesn't affect gameplay, but the contract should either be documented (`@throws NullPointerException`) or defended against explicitly.
- `Cell`'s constructor didn't validate "power of two", only non-negativity — caught while implementing `repOK()`. See `TESTING-RESULTS.md`, Phase 3.2. *(Fixed in Assignment 2, listed here for completeness)*

## Phase 2: Fuzzing

### How the fuzzer works

*This describes the Assignment 3 version. After the professor's review the same file got a model of the game as its oracle and a time budget; see the last section.*

`fuzzer.py` follows the Fuzzing Book's `Runner`/`Fuzzer` split:

- `CLIRunner` launches `ar.edu.unrc.game2048.MainCLI` as a subprocess, feeds it a string on stdin, and classifies the outcome as `PASS` (clean exit, no stderr), `FAIL` (non-zero exit code or stderr output — including an `AssertionError`), or `UNRESOLVED` (10s timeout).
- `RandomFuzzer.fuzz()` (implemented as part of this assignment) picks a random sequence length `n` uniformly between `min_length` and `max_length`, then builds the input by choosing `n` keys uniformly at random from `['a', 's', 'w', 'd']` (all four moves equally likely — there's no a priori reason to bias towards one direction), joins them one per line, and appends `q` to quit gracefully. E.g. for `n = 3`: `'w\na\nd\nq\n'`.

### Running without assertions (2.3)

20 trials, `min_length=10, max_length=50`: **20/20 PASS**, no crashes, no non-zero exits, no stderr output.

### Enhancing with `repOK()` (2.4)

`Board.repOk()` and `Cell.repOk()` (from Assignment 2) were reused as-is. Added one defensive check in `MainCLI.play()`, right after every move is applied:

```java
assert board.repOk() : "Board invariant violated after move " + input;
```

Updated `CLIRunner.COMMAND` to run with `-ea` so the assertion is actually enabled (verified independently: a throwaway `assert false` class 
confirms the JVM enforces assertions under `-ea` and reports `AssertionError` with a non-zero exit, which `CLIRunner` correctly classifies as `FAIL`).

Re-ran the fuzzer with `-ea`:
- 20 trials, `min_length=10, max_length=50` (same budget as 2.3): **20/20 PASS**.
- A larger batch, run separately for more confidence: 300 trials,
  `min_length=10, max_length=200`: **300/300 PASS**.

### Results

No crashes and no `repOK()` assertion failures were found in ~320 fuzzing trials across sequence lengths from 10 to 200 moves. `Board`'s 
invariant (non-null square grid, valid cells, non-negative score) held after every move exercised by the fuzzer — consistent with the fact 
that `Board`'s move methods already went through targeted manual tests, Randoop, and EvoSuite in the previous assignments, so the state space 
the fuzzer can reach through valid W/A/S/D/Q input alone doesn't overlap with the known undocumented-NPE bug (`canMergeWith(null)`), which 
requires an argument the CLI never constructs.

### Fuzzer vs. EvoSuite vs. Randoop

| | Randoop | EvoSuite | Fuzzer |
|---|---|---|---|
| Interface exercised | Java API (direct method calls) | Java API (direct method calls) | External — CLI stdin/stdout, as a real player would use it |
| Input generation | Feedback-directed random method sequences | Genetic search, guided by a coverage fitness function | Uninformed random move sequences (no feedback, no coverage guidance) |
| Oracle | Regression assertions (recorded behavior) | Regression assertions (recorded behavior) | Only a crash/non-zero-exit/stderr, unless invariants are wired in explicitly |
| Sensitivity to logic bugs | High — can call any public method directly, including edge-case argument combinations (e.g. `null`) | High — same reason | Low by default; increases only as far as `repOK()` assertions are actually placed in the code path the CLI exercises |
| Bug found here | `canMergeWith(null)` NPE | Same `canMergeWith(null)` NPE (independently) | None — the CLI's input space never reaches that code path |

The fuzzer is the weakest of the three at finding bugs *in this project*, precisely because it only reaches the program through the same narrow
interface a human player would use (four move keys + quit) — it can't construct the malformed arguments (like `null`) that Randoop and EvoSuite
found by calling methods directly. Its value is different: it validates that the *whole program*, not just individual methods, holds its 
invariants under long, unplanned sequences of real gameplay input — and `repOK()` is what turns "did it crash" into "did it become 
inconsistent," which is a strictly stronger check. For this program, wiring `repOK()` into `MainCLI` mattered more for *what the fuzzer could detect* than anything about the fuzzer's generation strategy itself.

## Reflections

**Which technique was most effective for this program?** We separate the meaning of effective in the following three items:

- **Coverage**: the hand-written suite still wins (100%/96% instruction/branch on `Board`, vs EvoSuite's 96%/89% and Randoop's 87%/80%). It's the only one that builds the specific board states (merges, losing boards, full boards) that Evosuite or Randoop rarely do.
- **Mutation score**: the generators win. EvoSuite takes `Board` (85% vs 83%) and Randoop takes `Cell` (83% vs 74%), both beating the manual suite on exactly the code the humans forgot to test. We wrote `repOK()` and never wrote a single test for it; the generators exercised it thousands of times for free, just by calling every public method they could reach. That's the most useful thing we got out of this assignment: not a bug, but proof of a blind spot in our own suite.
- **Bug finding**: Randoop and EvoSuite tie — both independently found the undocumented `NullPointerException` in `canMergeWith(null)`/`mergeWith(null)`. The fuzzer found nothing, and structurally couldn't: the CLI only accepts four move keys, so it can never
hand a `null` to anything.

As automated bug-finders we would rank them **1) EvoSuite, 2) Randoop 3) Fuzzing**, but none of them replaces the manual suite, they complement it and they are different also between them. 
The generators are good at breadth (every public method, odd arguments, boundary values) and bad at intent: every oracle they produce is a recording of current behavior, so they catch *regressions* and *crashes*, never "this answer is wrong".

The exception is the fuzzer with `repOK()` enabled, the only setup where an automated tool checked a property we specified ourselves. It never fired here, but fuzzing as random input in addition to hand-written invariant can find bugs that we are not looking for.


# Assignment 4 Report — Oracle Generation with Daikon

## Commands executed

Chicory runs tests through `org.junit.runner.JUnitCore`, so `BoardTest` and `CellTest` were converted to JUnit 4.

Trace from the manual test suite:
```bash
./mvn8 -o clean test-compile
mvn -o dependency:build-classpath -q -DforceStdout -Dmdep.outputFile=/tmp/cp.txt
java -cp "lib/daikon.jar:target/classes:target/test-classes:$(cat /tmp/cp.txt)" daikon.Chicory \
     --ppt-select-pattern="ar.edu.unrc.game2048.Board|ar.edu.unrc.game2048.Cell" \
     --output-dir=daikon-traces \
     org.junit.runner.JUnitCore ar.edu.unrc.game2048.BoardTest ar.edu.unrc.game2048.CellTest
java -cp "lib/daikon.jar:target/classes" daikon.Daikon \
     -o daikon-traces/JUnitCore.inv.gz daikon-traces/JUnitCore.dtrace.gz > daikon-output.txt
```

Broadened trace (Phase 3.3), adding 40 fuzzed games of `MainCLI`:
```bash
python3 generateFuzzTraces.py
java -Xmx4g -cp "lib/daikon.jar:target/classes" daikon.Daikon \
     -o daikon-traces/JUnitCoreAndFuzzer.inv.gz \
     daikon-traces/JUnitCore.dtrace.gz daikon-traces/fuzzer/*.dtrace.gz > daikon-output-fuzzer.txt
```

## Phase 3.3: Broadening the trace with the fuzzer

`generateFuzzTraces.py` reuses `RandomFuzzer` from Assignment 3 (seed 42, 50–400 moves per game) and plays 40 games of `MainCLI` under Chicory, one trace file per game. It sets `JAVA_TOOL_OPTIONS=-ea` so the `assert board.repOk()` in `MainCLI` runs, which puts `repOk()` in the trace for the first time (no manual test calls it). All 40 games finished without violating `repOk()`, with final scores between 300 and 2240.

| Invariant | Tests only | Tests + fuzzer | Result |
|---|:---:|:---:|---|
| `Board`: `score one of { 0, 4 }` | ok | x | Spurious, eliminated |
| `Board`: `DEFAULT_SIZE >= score` | ok | x | Spurious, eliminated |
| `Board`: `size >= score` | ok | x | Spurious, eliminated |
| `moveUp()` ENTER: `score == 0` | ok | x | Spurious precondition, eliminated |
| `Board`: `score >= 0` | x | ok | New and correct — the `score >= 0` clause of our `repOK()` |
| `Board`: `size one of { 2, 4, 5 }` | ok | ok | Spurious, survives |
| `Board`: `WINNING_VALUE > size` | ok | ok | Spurious, survives |
| `Board`: `score % DEFAULT_SIZE == 0` | x | ok | New, too strong |
| `Cell`: value is a power of two | x | x | Still not inferred |
| `repOk()` EXIT: `grid == orig(grid)`, `score == orig(score)` | — | ok | New and useful: `repOk()` has no side effects |

Broadening the trace only removed the spurious invariants about what the new source of executions varies. The fuzzer plays long games, so the score-related ones went away, but `MainCLI` always builds a 4x4 board, so the size-related ones survived. The `Cell` case shows that more data doesn't help when the property can't be expressed with Daikon's templates.

`score % DEFAULT_SIZE == 0` (score is a multiple of 4) holds in every real game, since tiles spawn as 2 or 4 and every merge adds a power of two that is at least 4. But with the original `Cell.repOk()` it was not a valid class invariant: `new Cell(1)` passed `repOK()` (1 = 2⁰), and merging two of them through the public API gave a score of 2 with `repOk()` still true. That gap is what led to the `Cell.repOk()` change described in Phase 4.1.

## Phase 3.2: Classification of inferred invariants

All invariants below come from `daikon-output-fuzzer.txt` (tests + 40 fuzzed games), the richest of the two runs. "Spurious" means true for the observed runs but not a property of the program.

### `Cell`

| # | Program point | Invariant | Classification | Reasoning |
|---|---|---|---|---|
| 1 | `OBJECT` | `this.value >= 0` | Correct and useful | First clause of `repOk()`. A negative value would be a real bug (the constructor rejects it). |
| 2 | `isEmpty()` EXIT | `(this.value == 0) <==> (return == true)` | Correct and useful | The complete specification of `isEmpty()`, as a biconditional. Violating it would be a real bug. |
| 3 | `mergeWith()` EXIT | `2 * this.value - return.value == 0` | Correct and useful | The actual postcondition of a merge: the result is double the operand. Daikon found it without being told. |
| 4 | `mergeWith()` ENTER | `this.value == other.value`, `this.value >= 2`, `this.value is a power of 2` | Correct and useful | The real precondition, and it matches `canMergeWith()`. It also shows that merged cells are never empty. |
| 5 | `canMergeWith()` EXIT | `(return == true) ==> this.value == other.value`, `this.value >= 2` | Correct and useful | Soundness half of the spec: it never says "mergeable" for different or empty cells. The converse is not at the method-level EXIT because two empty cells are equal but not mergeable. |
| 6 | `getValue()` EXIT | `this.value == return`, `return >= 0` | Correct but trivial | Restates the getter's body. |
| 7 | `hashCode()` ENTER | `this.value one of { 0, 2, 4 }` | Too strong / spurious | Only those values were hashed in the traces. Any power of two is valid. |
| 8 | `equals()` EXIT | `(return == true) ==> this.value one of { 2, 4, 2048 }` | Too strong / spurious | Artefact of the few values compared in tests. `Cell(8).equals(Cell(8))` is true. |
| 9 | `OBJECT` | *(missing)* `value is a power of 2` | Not inferred | It appears at the `EXIT` of many methods, but never as a class invariant (see 4.1). |

### `Board`

| # | Program point | Invariant | Classification | Reasoning |
|---|---|---|---|---|
| 1 | `OBJECT` | `this.score >= 0` | Correct and useful | `score` clause of `repOk()`. Only inferred after adding the fuzzer (the tests never produce a score other than 0 or 4). |
| 2 | `OBJECT` | `this.size == size(this.grid[])` | Correct and useful | `grid.length == size` clause of `repOk()`. |
| 3 | `OBJECT` | `this.grid != null`, `this.grid[] elements != null` | Correct but trivial | Both are clauses of `repOk()`, but a null row or grid would crash on the first access anyway. |
| 4 | `OBJECT` | `this.size one of { 2, 4, 5 }` | Too strong / spurious | Only the sizes that the tests build. `Board(int)` accepts other sizes, and the fuzzer always uses 4. |
| 5 | `OBJECT` | `WINNING_VALUE > this.size` | Too strong / spurious | Compares two unrelated constants. It holds only for the sizes that were tried. |
| 6 | `OBJECT` | `this.score % this.size == 0` | Too strong / spurious | Holds only because every size-2 or size-5 board in the traces has score 0. A 5x5 board with score 4 (one merge of two 2s) violates it. |
| 7 | `OBJECT` | `this.score % DEFAULT_SIZE == 0` | Correct in practice, but accidental | Every merge adds a value ≥ 4 that is a power of two, so the score is a multiple of 4. It only held for *valid* cells after the `Cell.repOk()` fix (with `Cell(1)` it did not). The link to `DEFAULT_SIZE` is a coincidence of the number 4, so it is not worth encoding as a spec. |
| 8 | `collapseLine()` EXIT | `this.score >= orig(this.score)` | Correct and useful | The score never decreases. This is a property of the program that `repOk()` cannot express, because it relates two states. |
| 9 | `addRandomTile()` EXIT | `this.score == orig(this.score)`, `this.grid == orig(this.grid)` | Correct and useful | Spawning a tile never changes the score. |
| 10 | `repOk()` EXIT | `grid == orig(grid)`, `score == orig(score)` | Correct and useful | `repOk()` has no side effects, which is what an oracle needs. |

## Phase 4.1: Daikon vs. `repOk()`

**What Daikon rediscovered.** Of the `repOk()` clauses:

| `repOk()` clause | Daikon |
|---|---|
| `Cell`: `value >= 0` | Inferred (`Cell:::OBJECT`) |
| `Board`: `grid != null` | Inferred |
| `Board`: `grid.length == size` | Inferred (`this.size == size(this.grid[])`) |
| `Board`: `score >= 0` | Inferred, only with the fuzzer |
| `Board`: cells are not null | Inferred (`this.grid[] elements != null`) |
| `Board`: `size > 0` | Not exactly: the traces only give `size one of { 2, 4, 5 }`, which implies it but is spurious |

**What Daikon missed, and why.**
- *`value` is a power of two as a class invariant.* Daikon has a `is a power of 2` template and finds it at many method exits, but at `OBJECT` the traces contain `0`, which is not a power of two. The only expression that holds at all points is the disjunction `value == 0 || value is a power of 2`, and Daikon did not report it at `OBJECT` in our output (it only reports a disjunction when a single template covers it). `repOk()` states it directly.
- *`grid[r].length == size` for every row, and `every cell satisfies repOk()`.* They are universally quantified over a two-dimensional array. The only array properties in the output are one-dimensional ones (`elements != null`, `size(...)`), so it did not state them.
- *`size > 0`* and bounds in general: Daikon only reports what the traces show, and it saw a few sizes.

**What Daikon found that `repOk()` lacked.** In the `EXIT` of `isEmpty()`, `canMergeWith()`, `mergeWith()` and `equals()`, Daikon reports `this.value >= 2` for every non-empty cell, which is more than `repOk()` required: the old check accepted `Cell(1)` (1 = 2⁰, so `(1 & 0) == 0`). That gap is real: with `setCell(r, c, new Cell(1))`, merging two such cells gave a score of 2, so a score that is not a multiple of 4 was possible while `repOk()` still returned true. The same gap made `score % DEFAULT_SIZE == 0` look "too strong", although it was true for every sensible game.

**Update made to `repOk()`.** `Cell.repOk()` now requires `value == 0 || (value >= 2 && (value & (value - 1)) == 0)`:
- `CellTest` gets two tests: one for the accepted values (`0`, `2`, `2048`) and one asserting that `new Cell(1)` is rejected (it first checked `new Cell(1).repOk()` is `false`; see the last point).
- The Randoop regression tests record behaviour, so six assertions that recorded `Cell(1).repOk() == true` (four in `randoopTests/cell/RegressionTest0.java`, two in `RegressionTest1.java`) now expect `false`. Those assertions were recording the gap, not a requirement.
- `Board.repOk()` is unchanged, since it already delegates to `Cell.repOk()` for every cell.
- At first the `Cell(int)` constructor still accepted 1, so a cell that violates its own `repOk()` could be built. Before the defense we closed that gap: the constructor now throws `IllegalArgumentException` for 1, and the Randoop and EvoSuite suites were regenerated.

The traces do not contain any `Cell(1)`, so this change does not alter Daikon's output for the existing traces.

## Phase 4.2: Daikon vs. manual and automated oracles

| Source | What it gave us on 2048 |
|---|---|
| Manual assertions (`CellTest`, `BoardTest`) | Precise and readable (they tell what the game should do), but they cover only the cases we thought of. |
| `repOk()` | The most valuable single oracle: it is checked at every step of every fuzzed game (`assert board.repOk()` in `MainCLI`), and writing it exposed what a valid state is. Its limit is the same as the manual tests: it only contains what we thought of (the `Cell(1)` gap). |
| Randoop assertions | Thousands of assertions, almost all recording the current output. They pass by construction, and when `Cell.repOk()` changed, six of them had to be edited because they had recorded the old behaviour. Good for regression, not for finding errors. |
| EvoSuite assertions | Same nature as Randoop, with better coverage but not more meaning. |
| Daikon invariants | They generalise over many runs and found properties that nobody wrote: the score never decreases, `addRandomTile` and `repOk` do not change the score, `mergeWith` doubles the value, the exact precondition of `mergeWith`. Many are spurious or trivial and need a human to filter them. |

**Which was most useful?** For this program, `repOk()` combined with the fuzzer produced the most useful oracles, because it expresses intent, it is cheap to run on any state, and an automated tool did exercise it on 40 long games. Daikon comes second, and it is the best at *suggesting* oracles: it pointed at the `value >= 2` gap in `repOk()`, which none of the other three sources revealed. Its output is only as good as its traces: with the unit tests alone, it inferred sizes and scores that the tests happened to use, and broadening the traces removed only those that the new runs varied. The most effective use is the combination: Daikon proposes, a person decides which proposals become part of `repOk()`, and the fuzzer then enforces them.

## Phase 5 (added before the defense): Randoop executions as Daikon input

The traces above came from the manual tests and the fuzzer only. Randoop's suites exercise `Cell` and `Board` with values and call sequences that neither of them uses, so they are a natural extra input for Daikon. This needed the Randoop suite for `Board` to be deterministic first (`Board` now takes its random tiles from a seeded `Random`, see TESTING-RESULTS.md).

Because `Board` and `Cell` changed (seeded `Random`, `Cell(1)` rejected), the manual and fuzzer traces were regenerated too, in `daikon-traces/seeded/`. The Assignment 4 traces and outputs above are kept as they were. `MainCLI` accepts `-Dseed=N`, so the 40 fuzzed games are now reproducible (two runs give the same traces).

```bash
python3 generateFuzzTraces.py                       # daikon-traces/seeded/fuzzer
java -cp "lib/daikon.jar:target/classes:target/test-classes:$(cat /tmp/cp.txt)" daikon.Chicory \
     --ppt-select-pattern="ar.edu.unrc.game2048.Board|ar.edu.unrc.game2048.Cell" \
     --output-dir=daikon-traces/randoop --dtrace-file=RandoopCell.dtrace.gz \
     org.junit.runner.JUnitCore randoopTests.cell.RegressionTest0 randoopTests.cell.RegressionTest1
java -cp "..." daikon.Chicory --ppt-select-pattern="..." --sample-start=100 \
     --output-dir=daikon-traces/randoop --dtrace-file=RandoopBoard.dtrace.gz \
     org.junit.runner.JUnitCore randoopTests.board.RegressionTest0 randoopTests.board.RegressionTest1
java -Xmx4g -cp "lib/daikon.jar:target/classes" daikon.Daikon \
     daikon-traces/seeded/JUnitCore.dtrace.gz daikon-traces/seeded/fuzzer/*.dtrace.gz > daikon-output-seeded.txt
java -Xmx4g -cp "lib/daikon.jar:target/classes" daikon.Daikon \
     daikon-traces/seeded/JUnitCore.dtrace.gz daikon-traces/seeded/fuzzer/*.dtrace.gz \
     daikon-traces/randoop/*.dtrace.gz > daikon-output-randoop.txt
```

The `Board` suite is traced with `--sample-start=100` (every call is recorded until a method has been seen 100 times, then a sample): Randoop builds boards of up to 100×100 (most of them 97×97, from `(int) 'a'`), and recording the whole grid on every call produced a 1.4 GB trace.

Adding Randoop removed 193 invariants and added 352 in the program points both runs share (most of them in `Board`), plus 6 new program points (for example `addRandomTile()` returning `false` on a full board, which the other inputs never reach).

| Invariant | Tests + fuzzer | + Randoop | Result |
|---|:---:|:---:|---|
| `Cell.equals`: `(return == true) ==> this.value one of { 2, 4, 2048 }` | ok | x | Over-fitted, eliminated (the same invariant is the `cell_equals` case of Exercise 2 of Assignment 5) |
| `Cell.equals`: `(return == true) ==> this.value >= 2` | ok | x | Wrong, eliminated: `Cell.EMPTY.equals(Cell.EMPTY)` is true |
| `Board`: `this.size one of { 2, 4, 5 }` | ok | x | Spurious, eliminated |
| `Board`: `this.score % this.size == 0` | ok | x | Spurious, eliminated |
| `setCell()` ENTER: `this.score == 0`, `this.size one of { 2, 4 }`, `DEFAULT_SIZE > row` | ok | x | Spurious preconditions, eliminated |
| `getCell()` ENTER: `this.size one of { 4, 97 }` | x | ok | New and spurious: almost every board Randoop builds has size 97 (`(int) 'a'`), and `getCell()` was only called on sizes 4 and 97 |
| `setCell()` ENTER: `this.score one of { 0, 4, 16 }` | x | ok | New and spurious: Randoop's games are short |
| `Board`: comparisons with `DEFAULT_SEED` and `MAX_INITIAL_TILE` | x | ok | New and meaningless: Daikon compares fields with any constant |
| `Board`: `score % DEFAULT_SIZE == 0` | ok | ok | Survives (correct in practice, see Phase 4) |
| `Cell`: value is 0 or a power of two ≥ 2 | x | x | Still not inferred as a class invariant |

**Conclusion.** Randoop's executions do make the invariants stronger in the sense that matters: they falsify over-fitted and wrong ones that the tests and the fuzzer let through, the clearest being the `{ 2, 4, 2048 }` postcondition of `Cell.equals`. They also bring their own bias (mostly 97×97 boards, short games) and new spurious invariants, so the best input is the combination of the three sources, not Randoop alone.

# Assignment 5 Report — Fuzzing Initial Boards and Oracle Refinement

## Exercise 1: Fuzzing initial boards

`Board.fromString(s)` builds a 4x4 board from a string listing its cells row by row, e.g. `[0,0,0,0,4,2,0,0,0,0,0,0,2,2,2,2]`, and `MainCLI` accepts it as its argument:

```bash
./mvn8 -o clean compile
java -cp target/classes ar.edu.unrc.game2048.MainCLI "[0,0,0,0,4,2,0,0,0,0,0,0,2,2,2,2]"
python3 boardFuzzer.py 5000    # Exercise 1a
python3 boardMutator.py 10000  # Exercise 1b
```

The first version of `fromString` only handled valid input (split by commas, parse each value, set the cell). Validation of invalid input was left on purpose for 1b, so the mutation fuzzer would have something to find.

### 1a: Grammar-based fuzzer

`boardFuzzer.py` generates boards from a grammar in the Fuzzing Book style: four rows of four cells, each cell `0` or a power of two. Small tiles (2–2048) are weighted three times more than large ones, because boards made only of large, all-different tiles almost never merge.

The harness runs `MainCLI` with each board, plays 5–30 random moves (`RandomFuzzer` from Assignment 3) with `-ea`, and checks that the game exits normally (exit code 0, no stderr, so no `repOk()` assertion failure), that the first printed board is exactly the input, and that the initial score is 0.

| Run | Boards | Failures |
|---|:---:|:---:|
| Grammar up to 2^30 | 5000 | 8 |
| Grammar up to 2^17, after the fix | 5000 | 0 |

**Bugs found.**

1. *Tile overflow* (found by the fuzzer). Merging two 2^30 tiles gives 2^31, which doesn't fit in an `int`: `Cell.mergeWith()` calls `new Cell(-2147483648)`, and the game crashes with `IllegalArgumentException: Cell value cannot be negative`. Minimal input: `[1073741824,1073741824,0,0,0,0,0,0,0,0,0,0,0,0,0,0]` and the move `a`.
2. *Score overflow* (found while analysing the first one). Four 2^29 tiles in a row add 2^30 twice to the score in one move, which wraps around to a negative number; the `assert board.repOk()` in `MainCLI` catches it. Minimal input: `[536870912,536870912,536870912,536870912,0,0,0,0,0,0,0,0,0,0,0,0]` and the move `a`.

**Fix.** An initial board can only contain tiles up to `Board.MAX_INITIAL_TILE = 131072` (2^17), the largest tile of a real 4x4 game. With that bound the sum of all tiles is at most 16 · 2^17 = 2^21, so neither tiles nor score get near 2^31. The grammar now generates tiles up to 2^17.

### 1b: Mutation-based fuzzer

`boardMutator.py` takes boards from the 1a grammar and applies 1 to 3 random mutations: insert, replace or delete a character. New characters come half the time from the board alphabet (`0-9`, `,`, `[`, `]`) and half from any printable ASCII, so that "almost valid" inputs like an extra digit show up often.

Some mutants stay valid by chance (e.g. a `0` replaced by a `2`), so the harness classifies each one with an oracle independent of the Java code: a board is valid iff it belongs to the language of the grammar. Valid mutants must load exactly as in 1a. Invalid ones must be rejected with a message and a non-zero exit code, without a stack trace. A failure is an invalid board accepted, a crash, or a valid board rejected.

| Run | Mutants | Still valid | Crashes | Invalid accepted |
|---|:---:|:---:|:---:|:---:|
| First version of `fromString` | 2000 | 28 | 1888 | 84 |
| After the fix | 2000 | 28 | 0 | 0 |
| After the fix, new batch | 10000 | 128 | 0 | 0 |

No valid mutant was ever rejected. **Bugs found:**

| Bug | Example | Cause |
|---|---|---|
| Fewer than 16 values accepted | `[0,0,0,512,16384,16384,0,0,32,16,0,0,0,0,0]` | No count check; the missing cells kept the random tiles of `new Board()` |
| Leading zeros accepted | `...,0,00,0,...` | `Integer.parseInt` accepts them |
| Missing brackets accepted | `40,0,0,128,...` | `substring(1, len-1)` dropped the first and last characters without checking them |
| Value 1 accepted | `...,128,1,4096,...` | The `Cell` constructor accepts 1 (Assignment 4) |
| Trailing comma accepted | `[...,65536,32,]` | `String.split(",")` drops trailing empty values |
| Invalid boards crash the game | `[...,P0,...]` | Every rejection was an uncaught exception (`NumberFormatException` or `IllegalArgumentException`) |

The most common accepted case (42 of 84) combined the first two: deleting a comma glues two values together (`0,32768` → `032768`), leaving 15 values.

**Fix.** `fromString` now validates the whole string before building the board: brackets, exactly 16 values (`split(",", -1)` keeps trailing empty values), and each value written as a canonical decimal (no sign, spaces or leading zeros) that is 0 or a power of two from 2 up to `MAX_INITIAL_TILE`. Every problem is reported as an `IllegalArgumentException`, and `MainCLI` catches it, prints `Invalid board: <reason>` and exits with code 2. Loading a board rejects 1 even though the `Cell` constructor still accepts it, so every loaded board satisfies `repOk()`.

`BoardTest` has one regression test per bug found in 1a and 1b.

## Exercise 2: Assertion refinement with an LLM (OASIs-style tool)

`oasis/refiner.py` helps decide whether an assertion on a Java method is too strong or too weak. The LLM only proposes; everything the tool reports is checked by compiling and running real Java code. It is written in Python with the standard library only; the LLM is reached through an OpenAI-compatible API (OpenRouter, key in `OPENROUTER_API_KEY`).

```bash
export OPENROUTER_API_KEY=...
python3 oasis/refiner.py oasis/cases/can_merge/case.json --report oasis/report-can_merge.md
python3 oasis/refiner.py oasis/cases/can_merge/case.json --assertion "result == (a == b && a >= 2)"
python3 -m unittest oasis/test_oasis.py   # offline, scripted LLM
```

**How it works.** A case gives the method (`Subject.java`), its precondition and the assertion under review (`case.json`). The tool is one file of about 180 lines: `ask_llm` (the API call), `run` (generates `Harness.java`, compiles and runs it), `classify` (is a mutant killed, surviving or equivalent?) and `analyse` (the three steps below).

1. *Too strong?* The LLM proposes inputs that satisfy the precondition and may violate the assertion. The tool generates a `Harness.java`, compiles it with the method and runs it. Inputs that violate the assertion are reported as a possible false positive.
2. *Too weak?* The LLM proposes mutants of the method. Each one is compiled and run on the same inputs. A mutant that still satisfies the assertion but returns a different result than the original on some input survives: the assertion cannot tell it apart from the real method (possible false negative). Mutants that never differ are discarded as possibly equivalent.
3. *Feedback.* The LLM reads that evidence and explains what is wrong and suggests new assertions. The tool never changes the assertion by itself: the user decides, and `--assertion` repeats the cycle with the assertion the user types.

**Case studies.** They come from the invariants Daikon inferred in Assignment 4. Model: `nvidia/nemotron-3-ultra-550b-a55b:free`.

| Case | Assertion | Result |
|---|---|---|
| `Cell.canMergeWith` | `!result \|\| (a == b && a >= 2)` | Too weak: 5 surviving mutants (not merging 2,2, 4,4, 8,8 or 16,16; requiring a value >= 4; always `false`). Suggested `result == (a == b && a >= 2)`. |
| `Cell.equals` | `!result \|\| a == 2 \|\| a == 4 \|\| a == 2048` | Too strong: 15 inputs such as (0,0), (8,8), (16,16) violate it. Also too weak: 5 mutants survive (e.g. `true` only for 2, 4 and 2048), all differing from the original at (0,0). Suggested `result == (a == b)`. |
| `Cell.mergeWith` | `(long) result == 2L * a` | Too strong: (2^30, 2^30) returns -2147483648 and violates it. 3 mutants are detected; 2 are discarded as equivalent (they only add a static counter or flag). |

Full output: `oasis/report-can_merge.md`, `oasis/report-cell_equals.md`, `oasis/report-merge_value.md`.

**What we learned.**

- The evidence is reliable because it is executed, but the LLM's reading of it is not. In `Cell.mergeWith` the tool found the right input (2^30), and the LLM concluded that the method "correctly implements doubling with int overflow". That is the same overflow bug that the fuzzer of Exercise 1 found: the merged cell would be negative and the `Cell` constructor throws.
- An assertion only sees what its own method does. The suggestion for `canMergeWith` is consistent with the code, but `canMergeWith(2^30, 2^30)` returns `true` and only `mergeWith` fails. The problem shows up when reviewing an assertion on `mergeWith`.
- The first two cases confirm what Assignment 4 found by hand: Daikon proposes one-directional implications (too weak) and over-fits to the values the tests used (too strong).

**Limitations.**

- A mutant that behaves like the original on every input tried is discarded as possibly equivalent. It may be a real mutant that no input tells apart (2 mutants in `Cell.mergeWith` were discarded this way, and both really are equivalent: they only add a side effect). A mutant whose result differs from the original is never discarded, even where the original already violates the assertion; a review found that the first version of the classifier did discard those, so it was fixed and the reports were regenerated.
- Detection is limited by what the LLM proposes: in one run for `Cell.canMergeWith` it gave no usable input and only the 4 inputs that came with the mutants were executed. Another model or run gives different inputs and mutants.
- Only static methods with simple parameters and a simple return value, without object state. The `Cell` methods were ported to static functions with the same logic.
- The free model has usage limits; some runs take minutes because of retries.

# Improvements after the review with the professor

The professor reviewed the assignments with us. His points: the manual tests were few and did not test the rules of the game (merges); the `repOk()` methods were weak and Randoop did not use them (`@CheckRep`); EvoSuite found no bugs; Daikon should get the tests of every tool at once, and its invariants should be classified; we should say which generated tests are good or bad; and a few dozen fuzzed games are far too few, which is why the fuzzer never broke anything. This section describes the current state for each point and the bugs found. The scripts were also rewritten to be short and readable (section 8).

## 1. Manual tests for the rules of the game

`BoardTest` had one test per method, mostly the happy case: each move test moved a single tile on an empty board, and only one test had a merge. We added 16 tests of the rules and a `MainCLITest`. They build a board with `boardWith(...)` and check it with `assertBoardAfterMove(...)`: the board must be the expected one plus exactly one new tile (2 or 4) in an empty cell.

| Rule | Test |
|---|---|
| `[2,2,2,2]` left → `[4,4,0,0]`, score 8 | `fourEqualTilesMergeInPairs` |
| `[2,2,4,0]` → `[4,4,0,0]`: a merged tile does not merge again | `aMergedTileDoesNotMergeAgainInTheSameMove` |
| `[2,0,2,0]` → `[4,0,0,0]` | `tilesSlideOverEmptyCellsAndThenMerge` |
| `[2,2,2,0]`: left `[4,2,0,0]`, right `[0,0,2,4]` | `whenThreeTilesAreEqualThePairNearestToTheEdgeMerges` |
| columns merge up and down | `moveUpMergesEachColumnTowardsTheTop`, `moveDownMergesEachColumnTowardsTheBottom` |
| the score adds every merge of the move | `theScoreAddsEveryMergeOfTheMove` |
| a move that changes nothing returns `false` and adds no tile | `aMoveThatChangesNothingReturnsFalseAndAddsNoTile` |
| win by merging; lose only without merges (corner and border cases) | `mergingTwo1024TilesWinsTheGame`, `aFullBoardWith...` |
| the CLI: one win message, end of input, invalid keys | `MainCLITest` |

Four of these tests failed on the code: they found bugs of section 5. Measuring coverage and mutation (section 9) found five more missing manual tests: four rejections of `fromString` and the 90/10 rule of new tiles. There are 119 manual tests now.

## 2. Stronger `repOk()`, checked by Randoop (`@CheckRep`)

`Cell.repOk()` and `Board.repOk()` are annotated with `@randoop.CheckRep`: Randoop calls them after every generated call, and a `false` result becomes an error-revealing test. Randoop runs **without** `-ea`: with assertions on, the `assert repOk()` inside `Board` would throw first and Randoop would take it as an expected exception.

`Board.repOk()` requires:

- `1 <= size <= MAX_SIZE`, a square grid of that size, and every cell non-null and valid (`Cell.repOk()`: 0 or a power of two `>= 2`);
- **`score % 4 == 0`**: the score only changes by merges, and each merge adds `2 * v` with `v >= 2`. Daikon infers it (`score % DEFAULT_SIZE == 0`, section 6);
- **every row is its own array**: if two rows shared one, a change in one row would appear in another;
- `score >= 0` and a non-null random generator.

`repOk()` is also checked inside `Board` (`assert repOk()` at the end of the constructors, `setCell` and `move`), so every test of `mvn test` checks it after each operation. On the current code neither Randoop nor EvoSuite breaks it.

## 3. EvoSuite finds bugs (`-Dcheck_contracts=true`)

EvoSuite's assertions are regression assertions, so by itself it never reports a bug. With `-Dcheck_contracts=true` it also checks general contracts (an `AssertionError` from our `assert repOk()`, undeclared exceptions, `NullPointerException`, `equals`/`hashCode`), and every violation becomes a failing test. It found the undocumented `NullPointerException` of `canMergeWith(null)`, `mergeWith(null)` and `new Board((Board) null)`, now fixed. On the current code it reports only false positives: documented exceptions that EvoSuite 1.0.6 flags anyway, and loops on 16×16 boards that EvoSuite's own runtime stops after 10,000 iterations. `runEvosuite.sh` moves those failing tests out of `src/test` so that `mvn test` stays green.

The generated tests are **plain JUnit** (`-Dno_runtime_dependency=true -Dreplace_calls=false`): no `EvoRunner`, no scaffolding, no mocks. The mocks were only needed while `Board` used `Math.random()`. Without EvoSuite's runner, PIT can measure these tests (the runner changes `Cell` and `Board` to mock them, and PIT cannot insert mutants into classes changed that way) and Daikon can trace them like any other test.

## 4. Fuzzing with a model of the game as the oracle

The fuzzer of Assignment 3 played 20 to 300 games with valid keys, always ending with `q`, and its oracle was only "no crash". `fuzzer.py` now plays for a fixed time (`--minutes`, `--workers`, `--seed`):

- each game starts from a random board or from a grammar board of Assignment 5, and gets 50 to 2000 keys: moves, uppercase moves, invalid keys, and 40% of the time no final `q`;
- **the oracle is a model of the rules written in Python** (`slide`, `move`, about 30 lines): after every key, the next printed board must be exactly the model's board plus one new tile (2 or 4), and the score must grow by the merged values. It also checks that the win message appears once, that "Game Over" appears only on a dead board, and that every row of the printed board has the same width.

It found four bugs (section 5): the crash when the input ends without `q`, and three in what the player sees. The model never disagreed with a move or a score: the move logic is right. **Current run (10 minutes, seed 42): 20,112 games, 0 failures** (`fuzz-results/summary.md`).

## 5. Bugs found and fixed

| Bug | Found by | Fix | Regression test |
|---|---|---|---|
| The game crashes when the input ends without `q` (`NoSuchElementException`) | Fuzzing | End of input quits the game | `MainCLITest.theGameEndsNormallyWhenTheInputEndsWithoutQ` |
| After 2048 + 2048 = 4096, `isWinningBoard()` is `false` again | Fuzzing (model), manual test | A tile `>= 2048` wins | `BoardTest.aBoardWithATileAbove2048IsStillWinning` |
| The win message is printed again on every turn | Fuzzing (model), manual test | Shown once | `MainCLITest.theWinMessageIsShownOnlyOnce` |
| Tiles of 6+ digits break the printed grid | Fuzzing (model), manual test | Columns as wide as the largest tile | `BoardTest.theRowsOfThePrintedBoardHaveTheSameWidthWithLargeTiles` |
| `new Board.Position(-1, 0)` is accepted | Manual test | `IllegalArgumentException` | `BoardTest.aPositionCannotBeNegative` |
| `canMergeWith(null)`, `mergeWith(null)`, `new Board(null)` throw an undocumented NPE | EvoSuite contracts (and Randoop in Assignment 2) | `false` / documented `IllegalArgumentException` | `CellTest.canMergeWithNullIsFalse`, `mergeWithNullIsRejected`, `BoardTest.copyOfNullBoardIsRejected` |
| Two 2^30 tiles: `mergeWith` crashes in the middle of `move()`, leaving it half applied | Board fuzzer of Assignment 5 | `Cell.MAX_VALUE` tiles do not merge | `CellTest.largestCellsCannotMerge`, `BoardTest.largestTilesDoNotMergeAndTheMoveIsNotHalfApplied` |
| The score wraps around to a negative `int` | `assert repOk()` in `move()` | `score` is a `long` | `BoardTest.scoreDoesNotOverflow` |
| `new Board(131072)` never finishes | Randoop and EvoSuite | `Board.MAX_SIZE = 16` | `boardLargerThanMaxSizeIsRejected`, `boardOfMaxSizeIsValid` |

## 6. Daikon with all the tests of all the tools

`runDaikon.sh` traces, in one run: the manual tests (119), Randoop (1,079), EvoSuite (79) and **1,000** fuzzed games of 50–1000 moves (half from grammar boards). Then it runs **one** Daikon inference over everything (`daikon-output-all.txt`). The traces are not kept in git (about 360 MB, 14 minutes to generate); the script regenerates them.

Classification of the main invariants:

| Program point | Invariant | Class |
|---|---|---|
| `Cell` OBJECT | `value >= 0`, `value <= Cell.MAX_VALUE` | Correct and useful (`repOk()` clauses) |
| `Cell.isEmpty` EXIT | `(value == 0) <==> return` | Correct and useful: the whole specification |
| `Cell.mergeWith` ENTER | `this.value == other.value`, `value >= 2`, power of 2, `value < MAX_VALUE`, `other != null` | Correct and useful: the real precondition |
| `Cell.mergeWith` EXIT | `2 * this.value - return.value == 0` | Correct and useful: the real postcondition |
| `Cell.canMergeWith` EXIT | `return ==> equal values, >= 2, < MAX_VALUE` | Correct but too weak: one direction of the ⇔ (the `can_merge` case of OASIs) |
| `Cell.equals` EXIT | `return ==> o != null && o is a Cell` | Correct but trivial |
| `Board` OBJECT | `size == size(grid[])`, `size <= MAX_SIZE`, `score >= 0`, `random != null` | Correct and useful (`repOk()` clauses) |
| `Board` OBJECT | `score % DEFAULT_SIZE == 0` | Correct and useful: it is `score % 4 == 0`, a `repOk()` clause |
| `Board` OBJECT | `grid != null`, `grid[] elements != null` | Correct but trivial |
| `Board` OBJECT | `WINNING_VALUE > size`, `size < DEFAULT_SEED`, `score != DEFAULT_SEED` | Spurious: comparisons with unrelated constants |
| `move` / `collapseLine` EXIT | `score >= orig(score)` | Correct and useful: relates two states, which `repOk()` cannot express |
| `addRandomTile` EXIT | `score == orig(score)` | Correct and useful |
| `fromString` EXIT | `return.score == 0`, `return.size == 4` | Correct and useful |
| `move` ENTER | `score % size == 0` | Spurious: a 3×3 board with one merge has score 4 |
| `addRandomTile` EXIT | `return == false ==> size == 1` | Spurious: only 1×1 boards were seen full when a tile was added |
| `isLosingBoard` EXIT | `return == true ==> size one of {1, 2, 4}` | Spurious: few sizes lost |
| `setCell` ENTER | `size one of {2, 4, 16}`, `score one of {0, 4}` | Spurious: few calls to `setCell` |
| `Cell` OBJECT | value is 0 or a power of two `>= 2` | Not inferred: Daikon does not build that disjunction |

Each source alone is biased (the tests use few sizes, Randoop builds odd boards, the fuzzer always plays 4×4), so together they remove each other's spurious invariants. What is still spurious belongs to methods that few executions reach (`setCell`, full boards).

## 7. Good and bad generated tests

**Randoop** (1,079 tests). Of the `Cell` tests, 161 call `getClass()` and 152 expect an exception; of the `Board` tests, 167 expect an exception, 93 compare a whole `toString()` and 22 have no assertion.

- Good: the `cell` tests that merge two empty cells and expect `IllegalArgumentException("Cannot merge cells: . and .")`, a documented rule. `board.RegressionTest0.test120` plays four moves and checks the score (8): it fails if a move or the score changes.
- Bad: `cell.RegressionTest0.test002` only tests `java.lang.Object.getClass()`, which is not our code. `board.RegressionTest0.test030` builds a `Position` and checks nothing. The 93 tests that compare a whole `toString()` break on any change of format, even when the game is still right.

**EvoSuite** (79 tests).

- Good: `Board_ESTest.test29` checks that a negative `Position` is rejected; `Cell_ESTest.test21` checks that 2 and 2^30 cannot merge. `Board_ESTest.test05` plays three moves and checks the score (4) and that the third move changes nothing.
- Bad: the same `test05` asserts the five constants of `Board` (`MAX_SIZE`, `DEFAULT_SEED`, ...) after every call. That is the price of `assertion_strategy=ALL`, which keeps every assertion so that the generation is reproducible. `Board_ESTest.test28` compares a whole `toString()`.

In both tools the assertions record what the code did, so their value depends on the oracle we add: `@CheckRep`, `assert repOk()` and contract checking are what make them find bugs.

## 8. Simpler code

Each script can be read and explained in a few minutes:

| File | Lines | What it is |
|---|---:|---|
| `fuzzer.py` (A3) | 234 | the Fuzzing Book structure given by the course, the model of the rules (30 lines), the oracle and the time-based run |
| `boardFuzzer.py` (A5 1a) | 73 | the grammar, `random_board()` and the check of one game |
| `boardMutator.py` (A5 1b) | 65 | one `mutate()` (insert, replace or delete) and the grammar-membership oracle |
| `oasis/refiner.py` (A5 2) | 181 | the whole OASIs tool in one file: `ask_llm`, `run`, `classify`, `analyse` |
| `runRandoop.sh`, `runEvosuite.sh`, `runDaikon.sh` | 114 | one command per tool, one comment line per decision |

The four `moveX` methods of `Board` delegate to one `move(Direction)`.

## 9. Coverage and mutation of each technique

Measured on the final code, each technique on its own (details and commands in the last section of `TESTING-RESULTS.md`):

| Technique | Tests | `Board` instr. / branches | `Cell` instr. / branches | Mutation `Board` | Mutation `Cell` |
|---|---:|:---:|:---:|:---:|:---:|
| Manual | 119 | 95% / 89% | 98% / 92% | 93% | 95% |
| Randoop | 1,079 | 75% / 67% | 93% / 92% | 65% | 92% |
| EvoSuite | 79 | 84% / 76% | 97% / 89% | 72% | 92% |
| All together | 1,277 | 95% / 91% | 98% / 92% | — | — |

- The manual tests are the best on both measures, with the fewest tests per covered line.
- What no suite covers is unreachable: the `return false` branches of `repOk()` and the failing side of each `assert repOk()`.
- Where Randoop and EvoSuite reach the code they detect almost as many mutants as the manual tests (87% of the covered mutants, against 97%): their low `Board` scores come from code they never reach (merges, lost boards, `fromString`).
- The `assert repOk()` inside `Board` work as an oracle for the generated tests: without `-ea`, Randoop's score on `Board` drops from 65% to 54%.
- Both measures found missing manual tests: coverage, four rejections of `fromString`; mutation, the 90/10 rule of new tiles (`aboutOneNewTileInTenIsA4`).

**Final state:** `./mvn8 clean test` runs **1277 tests** (119 manual + 1,079 Randoop + 79 EvoSuite), 0 failures, the same on repeated runs.
