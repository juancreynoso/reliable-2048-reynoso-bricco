# Reliable 2048 — Testing Report

Reynoso–Bricco · Assignments 1 to 5 and the review with the professor · final state: tag `review-defensa`.

The thread through every assignment is **where the oracle comes from**: hand-written asserts (A1), representation invariants (A2), recorded behaviour (Randoop, EvoSuite), a checked property during fuzzing (A3), inferred invariants (Daikon, A4), and refined assertions (A5). The first section gives the final results; the rest goes assignment by assignment.

---

# Final results

## Tests

| Suite | Tests |
|---|---:|
| Manual (`BoardTest` 86, `CellTest` 30, `MainCLITest` 3) | 119 |
| Randoop (`Cell` 538, `Board` 541) | 1,079 |
| EvoSuite (`Cell_ESTest` 23, `Board_ESTest` 56) | 79 |
| **Total** (`./mvn8 clean test`, 0 failures, same on repeated runs) | **1,277** |

## Coverage and mutation of each technique

Each technique measured on its own, on the final code. Mutation = detected / all mutants (`Board` 192, `Cell` 39); PIT runs with `-ea` (as `mvn test`).

| Technique | `Board` instr. | `Board` branches | `Board` mutation | `Cell` instr. | `Cell` branches | `Cell` mutation |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| Manual | 95% | 89% | **93%** | 98% | 92% | **95%** |
| Randoop | 75% | 67% | 65% | 93% | 92% | 92% |
| EvoSuite | 84% | 76% | 72% | 97% | 89% | 92% |
| All together | 95% | 91% | — | 98% | 92% | — |

- **The manual tests win on both measures**, with 119 tests against 1,079 of Randoop.
- **What no suite covers is unreachable:** the `return false` branches of `repOk()` and the failing side of each `assert repOk()` (no object can be invalid). Of the 16 mutants the manual tests do not kill, 12 are in `repOk()` and 4 are equivalent (a padding cell never read, the unused result of `addRandomTile()`, `< 0.9` → `<= 0.9`).
- **Randoop and EvoSuite are low on `Board` because they never reach** merges, lost boards or `fromString` (50 and 33 mutants without coverage). Where they reach the code they detect 87% of the mutants (manual: 97%).
- **The `assert repOk()` inside `Board` are an oracle:** without `-ea`, Randoop drops from 65% to 54% on `Board` and from 92% to 72% on `Cell`.
- **Both measures found missing manual tests:** coverage, four rejections of `fromString` (`null`, no closing `]`, 96, 262144); mutation, the 90/10 rule of new tiles (`aboutOneNewTileInTenIsA4`).
- PIT with all the suites together could not run (its coverage step fails), so mutation is given per technique.

## Bugs found

| Bug | Minimal input | Found by | Fix | Regression test |
|---|---|---|---|---|
| `isLosingBoard` ignores the last right neighbour (`c + 1 < size - 1`) | full board, only merge in the last column | Manual tests (A1) | `c + 1 < size` | `isNotLosingBoardAndCanMergeWithRightNeighbor` |
| `moveDown` ignores the top row (`row > 0`) | tile in row 0, move down | Manual tests (A1) | `row >= 0` | `moveACellDownAndAppearsInTheCorrectPosition` |
| `new Cell(97)` accepted | `new Cell(97)` | Writing `repOk()` (A2); Randoop + `@CheckRep` | Constructor checks powers of two | `constructorRejectsNonPowerOfTwo` |
| `new Cell(1)` accepted (breaks `repOk()`) | `new Cell(1)` | Daikon (A4); Randoop + `@CheckRep` | Constructor rejects 1 | `constructorRejectsOne` |
| NPE in `canMergeWith(null)`, `mergeWith(null)`, `new Board(null)` | `Cell.EMPTY.mergeWith(null)` | Randoop (A2), EvoSuite contracts | `false` / documented `IllegalArgumentException` | `canMergeWithNullIsFalse`, `mergeWithNullIsRejected`, `copyOfNullBoardIsRejected` |
| Invalid boards accepted (15 values, `00`, no brackets, `1`, trailing comma) | `[0,0,...,0,]` | Board mutator (A5) | Full validation in `fromString` | one test per case |
| Tile overflow: 2^30 + 2^30 crashes, leaving `move()` half applied | two `Cell(2^30)` in a row, move left | Grammar fuzzer (A5) | `Cell.MAX_VALUE` tiles do not merge | `largestCellsCannotMerge`, `largestTilesDoNotMerge...` |
| Score overflows to a negative `int` | four 2^29 tiles in a row, move left | `assert repOk()` (A5) | `score` is a `long` | `scoreDoesNotOverflow` |
| `new Board(131072)` never finishes | `new Board(131072)` | Randoop, EvoSuite | `Board.MAX_SIZE = 16` | `boardLargerThanMaxSizeIsRejected` |
| Crash when the input ends without `q` | empty input | Fuzzing with many games | End of input quits | `theGameEndsNormallyWhenTheInputEndsWithoutQ` |
| `isWinningBoard()` false with 4096 | `[4096,0,...,0]` | Fuzzing with the model, manual test | A tile `>= 2048` wins | `aBoardWithATileAbove2048IsStillWinning` |
| Win message repeated every turn | `[1024,1024,0,...]`, keys `a d a d` | Fuzzing with the model, manual test | Shown once | `theWinMessageIsShownOnlyOnce` |
| Tiles of 6+ digits break the grid | `[131072,2,0,...]` | Fuzzing with the model, manual test | Columns as wide as the largest tile | `theRowsOfThePrintedBoard...WithLargeTiles` |
| `new Position(-1, 0)` accepted | `new Board.Position(-1, 0)` | Manual test | `IllegalArgumentException` | `aPositionCannotBeNegative` |

**Lesson.** Randoop and EvoSuite only found crashes and states that break `repOk()`. The bugs of behaviour on a valid board (win state, win message, grid) were found only by oracles that know the rules: the manual tests and the game model of the fuzzer.

## How to reproduce

```bash
./mvn8 clean test                         # 1,277 tests (JDK 8)
./mvn8 clean test jacoco:report -Dtest='BoardTest,CellTest,MainCLITest'           # coverage of one technique
./mvn8 pitest:mutationCoverage -DtargetTests=ar.edu.unrc.game2048.BoardTest,...   # mutation of one technique
./runRandoop.sh ; ./runEvosuite.sh        # regenerate the generated suites (fixed seed)
./runDaikon.sh                            # Daikon with every source, 1000 games of 2x2 to 8x8 (~30 min, Java 11+)
python3 fuzzer.py --games 10000           # fuzzing with the game model, boards of 1x1 to 16x16 (~11 min)
python3 boardFuzzer.py 5000 ; python3 boardMutator.py 10000                       # A5, Exercise 1
python3 -m unittest oasis/test_oasis.py   # A5, Exercise 2 without an LLM
```

---

# Assignment 1 — Manual tests and refactoring

One test per public method of `Cell` and `Board`. Two tests failed, each showing an off-by-one bug fixed with one line (first two rows of the bug table). The fix went in through PR #4 of the course repository.

**Design problem and refactoring.** The four moves had the merge logic copied four times, which is where the bugs came from. It was unified in `collapseLine` + `finalizeMove` (−146 / +58 lines), with the suite green before and after. After the review, the four `moveX()` delegate to one `move(Direction)`.

**Later finding.** "One test per method" meant mostly happy cases: each move test moved one tile on an empty board, and only one test had a merge. The rule tests added after the review (pairs, no double merge, which pair wins, columns, score, win/lose borders, display) found four more bugs.

---

# Assignment 2 — Coverage, mutation, Randoop and `repOk()`

## Coverage and mutation of the manual suite

| | Instructions | Branches | Lines | Mutation `Board` | Mutation `Cell` | Tests |
|---|:---:|:---:|:---:|:---:|:---:|---:|
| Baseline | 77% | 69% | 73% | 61% (95/155) | 78% (18/23) | — |
| Improved | 96% | 96% | 98% | 94% (145/155) | 100% (23/23) | 70 |

Tests were added where JaCoCo and PIT showed gaps. `MainCLI` is excluded from JaCoCo and PIT (console entry point).

## Randoop

Feedback-directed random generation: it builds call sequences at random, drops those that throw unexpected exceptions, reuses the good ones, and records what it observes as assertions (regression oracle).

| Run | `Cell` | `Board` |
|---|---|---|
| First (10 s) | 409 tests, all pass | 74 tests, **17 fail on re-run** (flaky) |
| After `repOk()` and the `Cell(97)` fix | 585 tests, all pass | 197 tests, still flaky |
| Final (seed 42, `@CheckRep`) | 538 tests | 541 tests, all pass |

- **Bug:** `canMergeWith(null)` / `mergeWith(null)` throw an undocumented `NullPointerException`.
- **Flaky:** `Board.addRandomTile()` used `Math.random()` without a seed, so tests that recorded tile positions failed on re-run. They were first excluded from the build (which only hid the problem); the cause was fixed later with a seeded `Random` (see "Flaky tests and reproducibility").

## `repOk()`

- `Cell`: `value == 0 || (value >= 2 && (value & (value - 1)) == 0)` (the `>= 2` was added in A4).
- `Board`: non-null square grid, rows of the right length, non-null valid cells, `score >= 0` (strengthened after the review).

**Bug found while writing it:** the `Cell` constructor only rejected negatives, so `new Cell(97)` was accepted although the Javadoc promised a power of two. Randoop had said "all pass": **without an oracle, a generator only detects crashes.**

---

# Assignment 3 — EvoSuite and fuzzing

## EvoSuite

A genetic algorithm: it evolves test suites towards more coverage (lines, branches, exceptions, weak mutation), minimises them and writes regression assertions.

- **Inputs:** reasonable ones (`new Cell(2)`) and extreme ones (`new Board(2048)`, negative positions, `new Board(null)`). `2048` shows up everywhere because EvoSuite seeds constants from the bytecode (`WINNING_VALUE`).
- **Assertions:** regression assertions by construction. A test that expects `IllegalArgumentException` for `new Cell(196)` looks meaningful, but it was recorded the same way: with a bug, EvoSuite would record the bug.
- **Fragile tests:** a whole `toString()` as a string literal; a test that assumes where a random tile fell. They did not flake because EvoSuite's runner mocked `Math.random()`.
- **Final setup:** fixed seed, budget in statements, `check_contracts`, and plain JUnit tests (no runner, no mocks; see the review section).

## Coverage and mutation at the time of A3

| Class | Technique | Instr. | Branches | Mutation |
|---|---|:---:|:---:|:---:|
| `Cell` | Manual | 100% | 100% | 74% (26/35) |
| `Cell` | Randoop | 92% | 100% | 83% (29/35) |
| `Cell` | EvoSuite | 98% | 94% | 69% (24/35) |
| `Board` | Manual | 100% | 96% | 83% (145/175) |
| `Board` | Randoop | 87% | 80% | not measured (excluded) |
| `Board` | EvoSuite | 96% | 89% | 85% (149/175) |

The manual mutation score dropped from A2 (94% / 100%) without touching the tests: `repOk()` added mutants and no manual test called it (`NO_COVERAGE`). The final figures are in "Final results".

## EvoSuite vs. Randoop

| | Randoop | EvoSuite |
|---|---|---|
| Strategy | Feedback-directed random exploration | Genetic search towards coverage |
| Tests | Many (1,079 final) | Few, each one justified (79 final) |
| Oracle | Regression assertions | Regression assertions |
| Reproducible | Byte for byte (seed, `--deterministic`, limit by count) | Same search (seed, budget in statements); assertion order may change |
| Non-determinism of the code | Not handled: `Board` needed a seed | Can mock it; not needed any more |
| Bugs found | NPE with `null`; `Cell(97)`/`Cell(1)` with `@CheckRep` | NPE with `null` (contracts) |
| Weakness | Never reaches merges or lost boards | Same, a bit better |

## Fuzzing

`fuzzer.py` was given by the course with the Fuzzing Book structure: a `Runner` (`CLIRunner` runs `MainCLI` and classifies `PASS`, `FAIL` = exit ≠ 0 or stderr, `UNRESOLVED` = timeout) and a `Fuzzer`. We implemented **`RandomFuzzer.fuzz()`**: a random length between `min_length` and `max_length`, that many keys chosen uniformly from `a s w d`, one per line, ending with `q`.

| Run | Result |
|---|---|
| 20 games, 10–50 moves, no `-ea` | 20/20 pass |
| 20 games with `assert board.repOk()` and `-ea` | 20/20 pass |
| 300 games, 10–200 moves, `-ea` | 300/300 pass |

Through the keyboard the fuzzer can never pass `null`, so it could not find the NPE, and its oracle ("no crash" + `repOk()`) could not see a move that does the wrong thing. **After the review** the same file plays for a fixed time and uses a **model of the game as its oracle**, which found four bugs (see the review section).

## Reflections

- **Coverage:** the manual suite wins: it is the only one that builds merges, full and lost boards on purpose.
- **Mutation:** at the time the generators "won" on the code nobody tested (`repOk()`); today, with the rule tests, the manual suite wins on both classes.
- **Bugs:** Randoop and EvoSuite found the same NPE; the fuzzer found nothing until it got a real oracle.
- None of them replaces the manual tests: generators are good at breadth and bad at intent, because their oracles record the current behaviour.

---

# Assignment 4 — Daikon

## Commands

```bash
./mvn8 clean test-compile
mvn dependency:build-classpath -q -DforceStdout -Dmdep.outputFile=/tmp/cp.txt
java -cp "lib/daikon.jar:target/classes:target/test-classes:$(cat /tmp/cp.txt)" daikon.Chicory \
     --ppt-select-pattern="ar.edu.unrc.game2048.Board|ar.edu.unrc.game2048.Cell" \
     --output-dir=daikon-traces org.junit.runner.JUnitCore ar.edu.unrc.game2048.BoardTest ar.edu.unrc.game2048.CellTest
java -cp lib/daikon.jar daikon.Daikon daikon-traces/JUnitCore.dtrace.gz > daikon-output.txt
python3 generateFuzzTraces.py 40 daikon-traces/fuzzer   # + 40 fuzzed games → daikon-output-fuzzer.txt
./runDaikon.sh                                          # final: every source together → daikon-output-all.txt
```

Chicory runs tests through `JUnitCore`, so `BoardTest` and `CellTest` were converted to JUnit 4. `ENTER` = precondition, `EXIT` = postcondition, `OBJECT` = class invariant.

## Effect of adding the fuzzer (40 games)

| Invariant | Tests | + fuzzer | Result |
|---|:---:|:---:|---|
| `Board`: `score one of {0, 4}`, `size >= score`; `moveUp` ENTER: `score == 0` | ✓ | ✗ | Spurious, eliminated |
| `Board`: `score >= 0` | ✗ | ✓ | New and correct (`repOk()` clause) |
| `Board`: `size one of {2, 4, 5}`, `WINNING_VALUE > size` | ✓ | ✓ | Spurious, survives (the fuzzer always plays 4×4) |
| `Board`: `score % DEFAULT_SIZE == 0` | ✗ | ✓ | New (it is `score % 4 == 0`, a real invariant) |
| `repOk()` EXIT: `grid == orig(grid)`, `score == orig(score)` | — | ✓ | New and useful: `repOk()` has no side effects |
| `Cell`: value is a power of two | ✗ | ✗ | Not inferred |

More data only removes what the new source varies: the fuzzer varies the score, not the size.

## Classification of the inferred invariants

**`Cell`**

| # | Point | Invariant | Class | Why |
|---|---|---|---|---|
| 1 | OBJECT | `value >= 0` | Correct, useful | `repOk()` clause |
| 2 | `isEmpty` EXIT | `(value == 0) <==> return` | Correct, useful | The whole specification |
| 3 | `mergeWith` EXIT | `2 * this.value - return.value == 0` | Correct, useful | The real postcondition |
| 4 | `mergeWith` ENTER | equal values, `>= 2`, power of 2 | Correct, useful | The real precondition |
| 5 | `canMergeWith` EXIT | `return ==>` equal values, `>= 2` | Correct but weak | Only one direction of the ⇔ |
| 6 | `getValue` EXIT | `value == return` | Correct, trivial | Restates the getter |
| 7 | `hashCode` ENTER | `value one of {0, 2, 4}` | Spurious | Only those values were hashed |
| 8 | `equals` EXIT | `return ==> value ∈ {2, 4, 2048}` | Too strong | Over-fitted to the tests (`Cell(8).equals(Cell(8))`) |
| 9 | OBJECT | value is a power of 2 | Not inferred | 0 is valid and is not a power of 2 |

**`Board`**

| # | Point | Invariant | Class | Why |
|---|---|---|---|---|
| 1 | OBJECT | `score >= 0` | Correct, useful | `repOk()` clause; needed the fuzzer |
| 2 | OBJECT | `size == size(grid[])` | Correct, useful | `repOk()` clause |
| 3 | OBJECT | `grid != null`, elements `!= null` | Correct, trivial | A null would crash anyway |
| 4 | OBJECT | `size one of {2, 4, 5}` | Spurious | Only the sizes the tests built |
| 5 | OBJECT | `WINNING_VALUE > size` | Spurious | Unrelated constants |
| 6 | OBJECT | `score % size == 0` | Too strong | A 5×5 board with one merge has score 4 |
| 7 | OBJECT | `score % DEFAULT_SIZE == 0` | Correct | Each merge adds `2·v` with `v >= 2`; now a `repOk()` clause |
| 8 | `collapseLine` EXIT | `score >= orig(score)` | Correct, useful | Relates two states: `repOk()` cannot say it |
| 9 | `addRandomTile` EXIT | `score == orig(score)` | Correct, useful | A new tile never changes the score |
| 10 | `repOk` EXIT | `grid == orig(grid)`, `score == orig(score)` | Correct, useful | `repOk()` has no side effects |

## Daikon vs. `repOk()`

- **Rediscovered:** `value >= 0`, `grid != null`, `grid.length == size`, `score >= 0`, non-null cells.
- **Missed:** "0 or a power of two" (Daikon does not build that disjunction at OBJECT), properties of every row of the 2-D grid, and `size > 0` (it saw only a few sizes).
- **Found what `repOk()` lacked:** `value >= 2` for every non-empty cell. `repOk()` accepted `Cell(1)` (1 = 2⁰), and two cells of 1 gave a score of 2 with `repOk()` true. **Update:** `Cell.repOk()` requires `value >= 2`; six Randoop assertions that had recorded `Cell(1).repOk() == true` were corrected. After the review the constructor also rejects 1.

## Which oracle was most useful (4.2)

| Source | Strength | Weakness |
|---|---|---|
| Manual asserts | Precise, express intent | Only what we thought of |
| `repOk()` | Reusable; checked at every step | Only what we thought of (the `Cell(1)` gap) |
| Randoop / EvoSuite | Automatic, massive | Record the current behaviour |
| Daikon | Generalises; proposes rules nobody wrote | Spurious invariants; needs a person to filter |

`repOk()` with the fuzzer gave the most useful oracles; Daikon is the best at **suggesting** them (it pointed at the `value >= 2` gap and at `score % 4 == 0`). Best use: Daikon proposes, a person decides what goes into `repOk()`, and the fuzzer enforces it.

## Final run: every source together

`runDaikon.sh` traces the manual tests (119), Randoop (1,079), EvoSuite (79) and **1,000 fuzzed games**, half of them from 4×4 grammar boards and half on boards of **2×2 to 8×8** (`MainCLI -Dsize=N`), and runs **one** inference (`daikon-output-all.txt`; ~30 min, ~1.7 GB of traces, not in git). Larger fuzzed boards would make the traces too big, because Chicory records the whole grid on every call; boards up to 16×16 still reach the trace through the generated tests.

| Point | Invariant | Class |
|---|---|---|
| `Cell` OBJECT | `value >= 0`, `value <= Cell.MAX_VALUE` | Useful (`repOk()`) |
| `Cell.mergeWith` | precondition and `2 * this.value - return.value == 0` | Useful |
| `Cell.canMergeWith` EXIT | `return ==>` equal values, `>= 2`, `< MAX_VALUE` | Weak (one direction) |
| `Board` OBJECT | `size == size(grid[])`, `size <= MAX_SIZE`, `score >= 0`, `random != null`, `score % 4 == 0` | Useful (`repOk()`) |
| `move` / `collapseLine` EXIT | `score >= orig(score)` | Useful |
| `Board` OBJECT | `WINNING_VALUE > size`, `size < DEFAULT_SEED` | Spurious: comparisons with unrelated constants (true only because `MAX_SIZE` is 16) |
| `isLosingBoard` EXIT | `return == false ==> size >= 2` | Correct (a 1×1 board is always lost) |
| `addRandomTile` EXIT | `return == false ==> size < DEFAULT_SIZE` | Spurious: only small boards were seen full |
| `setCell` ENTER | `size one of {2, 4, 16}`, `score one of {0, 4}` | Spurious: only the tests call `setCell` |
| `Cell` OBJECT | 0 or a power of two `>= 2` | Not inferred |

Each source alone is biased (few sizes, odd boards, always 4×4); together they removed `size one of {2, 4, 5}` and the over-fitted `value ∈ {2, 4, 2048}` of `equals`. **Fuzzed games on boards other than 4×4** removed the spurious invariants about the size: `move` ENTER `score % size == 0` and `isLosingBoard` `return == true ==> size one of {1, 2, 4}` are gone, and `addRandomTile` `return == false ==> size == 1` became weaker. What is still spurious belongs to methods that few executions reach (`setCell` is only called by the tests).

---

# Assignment 5 — Initial boards and oracle refinement

## Exercise 1: fuzzing initial boards

`Board.fromString("[0,0,0,0,4,2,0,0,0,0,0,0,2,2,2,2]")` builds an exact 4×4 board and `MainCLI` accepts it as its argument (an invalid board prints `Invalid board: ...` and exits with code 2).

**1a — Grammar fuzzer (`boardFuzzer.py`).** A grammar of valid boards: 16 cells, each `0` or a power of two up to 2^17 (small tiles three times more likely, so tiles merge). Each board is played for 5–30 moves with `-ea`; the game must not crash, must show the input board and must start with score 0.

| Run | Boards | Failures |
|---|---:|---:|
| Tiles up to 2^30 | 5,000 | 8 (tile and score overflow) |
| Tiles up to 2^17 | 5,000 | 0 |

**1b — Mutation fuzzer (`boardMutator.py`).** One to three random edits (insert, replace or delete a character) on grammar boards. The oracle decides on its own whether the text still belongs to the grammar, **without the Java parser** (otherwise they could never disagree). Valid boards must load; invalid ones must be rejected with a message, no exception.

| Run | Mutants | Crashes | Invalid accepted |
|---|---:|---:|---:|
| First `fromString` | 2,000 | 1,888 | 84 |
| After the fix | 10,000 | 0 | 0 |

Accepted invalid formats: fewer than 16 values, leading zeros, no brackets, value 1, trailing comma; and every rejection was an uncaught exception. **Fix:** `fromString` validates everything (`split(",", -1)`, canonical decimals, the 2^17 bound) and `MainCLI` catches the error. The overflows were first avoided with the 2^17 bound and, after the review, fixed at their cause.

## Exercise 2: OASIs (`oasis/refiner.py`)

Given a Java method and an assertion, the tool helps decide whether the assertion is **too strong** (the LLM proposes valid inputs that may violate it; the tool runs them) or **too weak** (the LLM proposes mutants; the tool reports those that differ from the original but still satisfy it). The LLM then suggests better assertions; **the user decides**. Everything reported is checked by compiling and running Java. One file of about 180 lines: `ask_llm`, `run`, `classify`, `analyse`.

| Case (from Daikon) | Assertion | Result |
|---|---|---|
| `canMergeWith` | `!result \|\| (a == b && a >= 2)` | Too weak: 5 surviving mutants; suggested `result == (a == b && a >= 2)` |
| `equals` | `!result \|\| a == 2 \|\| a == 4 \|\| a == 2048` | Too strong: (0,0), (8,8)… violate it; suggested `result == (a == b)` |
| `mergeWith` | `(long) result == 2L * a` | Too strong: (2^30, 2^30) returns −2147483648 — the overflow of Exercise 1 |

- The executed evidence is reliable; the LLM's reading is not: on `mergeWith` it said the method "correctly implements doubling with overflow".
- It confirms A4: Daikon proposes one-directional implications (weak) and over-fits to the tested values (strong).
- Limits: depends on what the LLM proposes, not deterministic, static `int` methods only. The case reports (`oasis/report-*.md`, model `nvidia/nemotron-3-ultra-550b-a55b:free`) were generated with an earlier version of the tool (same algorithm).

---

# After the first review 

| He pointed out | What we did | Result |
|---|---|---|
| Few manual tests, no merges | Tests of the rules; then the gaps shown by coverage and mutation | 119 manual tests; 4 failed when written (bugs) |
| `repOk()` weak and unused by Randoop | Stronger `Board.repOk()`; `@CheckRep`; `assert repOk()` inside `Board` | Randoop finds `Cell(97)` and `Cell(1)` on the old versions in seconds |
| EvoSuite found no bugs | `-Dcheck_contracts=true` | The NPE with `null` (3 cases) |
| Daikon should get every tool's tests | `runDaikon.sh`: four sources, 1,000 games, one run | Classified table above |
| Which generated tests are good or bad | Statistics and examples | Below |
| 40 fuzzed games are too few | `fuzzer.py` with many games, boards of every size and a game model as oracle | 4 bugs; final run 10,000 games on boards of 1×1 to 16×16, 0 failures |

## Stronger `repOk()`

`Board.repOk()` now also requires `1 <= size <= MAX_SIZE`, **`score % 4 == 0`** (each merge adds `2·v` with `v >= 2`), **rows that are distinct arrays** (no aliasing) and a non-null random generator. Randoop calls it after every generated call (`@CheckRep`, run **without** `-ea`, otherwise the `assert` throws first and Randoop takes it as an expected exception), and `Board` asserts it at the end of its constructors, `setCell` and `move`.

## Fuzzing with a game model

Each game starts from a random board of **1×1 to 16×16** (`MainCLI -Dsize=N`) or a 4×4 grammar board and gets 50–2000 keys (moves, uppercase, invalid keys, 40% without a final `q`). **The oracle is a model of the rules** (`slide`, `move`, ~30 lines of Python): after every key the printed board must be the model's board plus exactly one new tile (2 or 4), and the score must grow by the merged values; the win message must appear once, "Game Over" only on a dead board, and all rows must have the same width. The model never disagreed with a move or a score: the merge logic is right, and the bugs were in what the player sees.

**Final run:** `python3 fuzzer.py --games 10000`: 10,000 games on boards of 1×1 to 16×16 in 11 minutes, 0 failures (`fuzz-results/summary.md`). An earlier 10-minute run on 4×4 boards only played 20,112 games, also without failures. Each game starts a new JVM, which is what takes most of the time.

## Good and bad generated tests

| | Good | Bad |
|---|---|---|
| Randoop | Tests that expect `"Cannot merge cells: . and ."` (a documented rule); `board.RegressionTest0.test120` plays four moves and checks the score | `cell.RegressionTest0.test002` tests `java.lang.Object.getClass()`; `board.RegressionTest0.test030` checks nothing (22 tests without asserts); 93 compare a whole `toString()` |
| EvoSuite | `Board_ESTest.test29` rejects a negative `Position`; `Cell_ESTest.test21`: 2 and 2^30 do not merge; `test05` checks the score after three moves | `test05` repeats the five constants of `Board` after every call (`assertion_strategy=ALL`); `test28` compares a whole `toString()` |

Their assertions record what the code did; what made them find bugs is the oracle we added (`@CheckRep`, `assert repOk()`, contracts).

## Flaky tests and reproducibility

| | Randoop | EvoSuite |
|---|---|---|
| Same tests on every run | `--randomseed`, `--deterministic`, limit by count: byte-identical | `-seed`, budget in statements (a time budget stops elsewhere each run): same search |
| Non-determinism of the code | Not handled: `Board` got a per-board seeded `Random` (not static, so tests do not depend on order) | Its runner could mock it; with a deterministic `Board` the tests are generated as **plain JUnit** (`no_runtime_dependency`, no mocks) |
| Filter of flaky tests | Re-runs what it writes; `--flaky-test-behavior=HALT` stops on a failure | "Compiling and checking tests" removes unstable tests |

Plain JUnit was also needed for PIT: EvoSuite's runner changes `Cell` and `Board` to mock them, and PIT cannot insert mutants into classes changed that way (every mutant ended in `RUN_ERROR`).

