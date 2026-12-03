**Running Benchmarks**
* Always pass `--stats --stats-internal` to get per-module statistics; note they
  are written to **stderr**, so capture with `2>&1`.
* Use the option set `--enum-inst --user-pat=strict --no-cbqi --sat-solver=cadical`.
* For comparison with z3, use the options `auto_config=false smt.mbqi=false smt.qi.eager_threshold=100.0 smt.delay_units=true smt.arith.nl=false`
* Zero-valued statistics are omitted; add `--stats-all` to print them explicitly.

**Attempted Optimizations**
* Node-free DIO arithmetic (branch `dio-optimize`, build `buildDioLinear`):
  `DioSolver` uses a new `DioLinearForm`, a sorted vector of (variable id,
  coefficient) pairs, instead of `Polynomial`/`SumPair`; proofs are forms over
  input-constraint indices. Without the `getCoefficient` changes below.
  `make check` and `make regress` pass. On the 107 benchmarks vs. upstream main
  (`build/`): 72 → 79 solved, none lost; on the 72 solved by both, −24% total
  time and −97% DIO solver time.
* Skip non-overlapping substitutions in `dio_solver.cpp`: where an equation is
  reduced by every substitution in `d_subs`, skip those whose variables do not
  overlap the equation's. No significant change in total or DIO solver time.
* Binary search in `Polynomial::getCoefficient` (`normal_form.cpp`, build
  `buildExpr`): `make check` passes; potential minor speedup on the 107
  benchmarks (−1.6% total time, −10% DIO solver time); DIO polynomials have
  ≤ 9 monomials.
* No `parseMonomial` in the `getCoefficient` binary search: probes read only
  the child's VarList via new `Monomial::parseVarListOf`; the coefficient is
  built once, on a match. `make check` passes; vs. the binary search alone,
  −14% total time and −40% DIO solver time
* Prototypes from the 8-benchmark triage sample (`benchProfile/triage8/`;
  patches and reports in `agents/`, measurements in `measure/`). Each is a
  patch on `ac7a5ab4c0` (`buildDioLinear`); time is the geometric mean of the
  total-time ratio vs. `buildDioLinear` on the 7 solved benchmarks, 2 runs
  each. A rebuild of the unchanged source measured +2%, so ±3–5% is noise.
  Unless noted, `make check` passes, answers match, and every non-timer
  statistic is identical to the baseline:
  * `NodeValue` layout: move the reference count out of the 8 bytes that hold
    the id. Copying a `Node` stores to the refcount right before hashing it
    loads the id, and the partly overlapping load can't be forwarded from the
    store; this stall was most of `std::hash<Node>`'s 9% self time. −8%; with
    an inline `std::hash<Node>` (−3% alone) and erase-by-iterator in
    `CDInsertHashMap` (−1%), −13%. Implemented alone on branch
    `nodevalue-rc` (build `buildNodeRC`) and confirmed on 64 other random
    triage benchmarks (`benchProfile/rc64/`): same answers, counters identical
    on all 50 solved by both, −9% geomean and −11% total time; the 14 timeouts
    get through 13% more work in 300 s.
  * Equality engine: flat open-addressing tables for `d_nodeIds` and
    `d_applicationLookup`, and no repeated lookups of the same term in
    `assertEquality`/`merge`. −11%.
  * Instantiation evaluator (`ieval`): pointers between term infos instead of
    `std::map<Node,...>` lookups (each built a temporary `Node`), no
    `std::stringstream` per `notifyQuant`; incremental `TermDb::reset`. −4%.
  * `context::CDTrailMap` for three tables that every backtrack empties and
    refills (`TheoryEngine::d_propagationMap`, `JustifyCache::d_justified`,
    `TermDb::d_has_map`): −7%. Search counters identical; resource accounting
    differs slightly (134 of 3.3M rewrite steps on one benchmark).
  * Skip the last-call model build when the only reason for it is a `distinct`
    over uninterpreted-sort terms in distinct classes (Verus asserts one over
    more than 10 `FuelId` constants): −4%, within noise. Small equality-engine
    count differences (79 terms of 236k) on one benchmark.
  * CaDiCaL: assign unit lemmas at level 0 in place instead of backtracking to
    level 0 (instantiation lemmas `¬Q ∨ body` become unit because `Q` is fixed
    at level 0), and make no CaDiCaL decision while cvc5 has lemmas queued.
    Changes the search: 2–19× fewer decisions, −43% time (5× faster on one
    benchmark, 3× on another), no wrong answers, **but 8 regressions hang**
    (each switch alone hangs some). Not usable until the loops are fixed;
    see "Hangs in the CaDiCaL Unit-Lemma Prototype" below.

**Potential Optimizations**
* Report DIO substitutions to the main solver. Today `d_subs` never leaves the
  DIO solver, and the intended `nextPureSubstitution` API has been a stub
  since 2012. Substitutions generally cannot be applied as rewrites mid-search,
  because the eliminated "variables" are normal-form leaves: on 10 Mariposa
  benchmarks, 85% were UF/selector applications, 12% 0-ary constants and 3%
  nonlinear products. Instead, export them as entailed equalities, explained by
  `proveIndex`, through `ArithCongruenceManager::assertLitToEqualityEngine`.
  Over Z, a consistent system implies the same linear equalities as over Q, so
  the payoff is for the equality engine and theory combination (fewer
  combination splits), not simplex. Caveats:
  * substitutions that restate a single input are redundant (the equality
    engine already gets them via `equalsConstant`), so only those combining
    ≥ 2 inputs add information
  * never export from `dioCutting`, whose speculative inputs are self-justified
  * skip solved forms containing fresh variables (rare: 2 decompositions in 10
    benchmarks)

  Start with `t = c` and `t = u` forms after back-substitution, which create no
  new terms.
* From the triage sample (`benchProfile/triage8/`), not yet measured:
  * Fix the CaDiCaL unit-lemma change above so it terminates; it is by far the
    largest effect found. On the sample, these backtracks are 95% of
    backtracking time, and each one discards the whole trail, so cvc5 re-decides,
    re-asserts and re-propagates.
  * Cache the filtered candidate lists in `CandidateGeneratorQE`: every reset
    copies the term list and every candidate costs two hash lookups
    (`isTermActive`, `hasTermCurrent`). Estimated −3% mean, −11–13% on the
    E-matching-heavy benchmark.
  * Option experiments (both change the search): `--ee-mode=central`, which
    removes the replay of every merge into the master and shared equality
    engines (one datatype equality is merged up to 4 times); `--ieval=off`,
    which removes the evaluator (13.5% mean) but also its pruning of partial
    matches.

**Finding Optimization Targets**

The workflow that found the DIO optimization, for any component of cvc5:
1. Rank components across benchmarks. Run the benchmark list with
   `benchanalysis/runbench.sh` and divide each component's timer by
   `global::totalTime`, as in the triage spreadsheet (e.g.
   `theory::<theory>::checkTime`, `theory::QuantifiersEngine::time_ematching`,
   `prop::CnfStream::cnfConversionTime`,
   `smt::SolverEngine::processAssertionsTime`). Timers nest and leave gaps:
   `theory::arith::checkTime` contains the DIO timers, and work done outside a
   timer's scope (e.g. building the DIO solver's inputs) is not counted.
2. Pick a benchmark where the component takes a large share and that runs for
   5–15 s, plus one where its share is near zero for contrast.
3. Profile both with `perf` (`workdocs/Profiling.md`). Start from the
   component's entry point and use `stacks.py` to descend to the functions
   that dominate. Leaders in self time tell you whether the cost is the
   algorithm or the data representation: for DIO it was `Node` reference
   counting, GMP copies and `getType` lookups, not the elimination itself.
4. Estimate the payoff before writing code: the component's share of total
   time times the reduction you expect. Profile first; the `getCoefficient`
   binary search was written before profiling and gained little.
5. Implement on a separate branch and build directory, then run `make check`
   and `make regress`.
6. Measure against a fresh baseline built from the same base commit, with the
   same benchmark list and options and nothing else running on the machine.
   Compare solved counts, then total and component time on the benchmarks
   both solve. Benchmarks that never use the component are the noise control:
   their work counters (pivots, propagations, conflicts) should be identical.
   A change that creates fewer `Node`s shifts node ids, which can change the
   search elsewhere even when the component behaves identically.

`baseExprCmp.sh` extracts the arithmetic and DIO timers only; for another
component, change the statistic names it reads.

**Hangs in the CaDiCaL Unit-Lemma Prototype**

With the CaDiCaL change from the triage sample (switches `extunitchrono`: unit
lemmas assigned at level 0 in place; `extdecidepending`: no CaDiCaL decision
while cvc5 has lemmas queued), 8 regressions that normally take < 10 s run
past 180 s. To tell bugs from harder search paths
(`benchProfile/triage8/hangs/`):
* **Progress**: compare stats at 5 s and 20 s. A case that keeps creating new
  atoms (`prop::CnfStream::numAtoms`) is working on new terms, not repeating
  a state.
* **Where it spins**: `perf` on cases whose counters don't move.
* **Fragility**: run the unpatched search (both switches off) under harmless
  perturbations: CaDiCaL `seed=1/2` and `phase=0` (set via the prototype's
  `CVC5_CADICAL_SET`), and `--decision=internal`. An input that also hangs
  there can hang under any change in search order.

| regression | hangs with | evidence | verdict |
|---|---|---|---|
| `regress1/nl/proj-issue582-bv-as-int-check-proof-steps` | `extdecidepending` | the search itself ends in ms with `unsat` (π bound, secant/tangent-plane lemmas, simplex conflict) in both runs; `:check-proof-steps` then re-proves trusted transcendental steps in a subsolver (`checkWithSubsolver`), whose refinement over ever larger rationals is where the unpatched run spends its 7–9 s and the patched run hangs; unpatched also times out with `phase=0` | harder path (in proof checking) |
| `regress2/strings/issue6057-replace-re-all-simplified` | both | new atoms; unpatched times out with `--decision=internal` | harder path |
| `regress1/strings/proj-issue331` | `extunitchrono` | new atoms; unpatched times out with `--decision=internal` | harder path |
| `regress0/nl/issue10990-subst-model` | `extdecidepending` | new atoms from nonlinear refinement; unpatched 40× slower with `phase=0` | probably harder path |
| `regress0/ho/issue-ho-elim-fmf-bad-model` | `extunitchrono` | new atoms and instantiations; unpatched ≤ 0.04 s under all perturbations | suspected bug |
| `regress1/strings/issue6337-replace-re` | `extunitchrono` | strings conflicts keep growing while full checks stay at 3; unpatched ≤ 0.03 s | suspected bug |
| `regress0/proofs/project-issue330-eqproof` | both | full checks keep growing; unpatched ≤ 0.11 s | suspected bug |
| `regress1/sygus/repair-const-rl` | `extunitchrono` | stuck in the `SygusRepairConst` subsolver; unpatched ≤ 0.12 s | suspected bug |

The four suspected bugs all need `extunitchrono`. A likely mechanism: a unit
fixed at level 0 while the search is deeper is told to the theories in the
current context; cvc5 pops its context by decision level, so after a later
backtrack the theories may lose a literal that CaDiCaL still treats as fixed.
Root cause not yet confirmed.

**Per-Solver Analysis: Arithmetic and Quantifiers**

32 random triage benchmarks (seed 20261203, excluding the 72 used before;
`benchProfile/solvers32/`), run on `buildNodeRC` (DIO port + `NodeValue`
layout) with `--stats`, 300 s. Share of total time, mean (max):

| solver | mean | max | outliers |
|---|---|---|---|
| quantifier engine | 33.6% | 59.6% | > 10% on 30 of 32; E-matching is 27.7% (57%) |
| arithmetic | 8.7% | 46.3% | 3 benchmarks with 31–46%, all simplex pivoting |
| UF | 8.1% | 18.7% | |
| datatypes | 6.2% | 20.1% | |
| theory combination | 4.6% | 18.7% | mostly the UF care graph |

One agent per module analyzed the two largest; reports are in
`benchProfile/solvers32/agents/{arith,quant}/REPORT.txt`.

* **Arithmetic: expensive pivots.** On the outliers a pivot costs 1–7 ms (vs
  < 0.26 ms elsewhere), growing over the run: on
  `PivotBranchRefinement_v.22` from 0.62 ms (first 60 s) to 6.72 ms (last
  150 s) while the tableau only doubles.
  * Cause: a few entering variables occur in thousands of rows (up to
    5,434). Columns over 1,000 rows are 8.5% of pivots but 75% of pivot time.
    Rows stay short (median 9–14 entries), coefficients tiny (median 2 bits),
    fill-in ≈ 0, and the pivot rule already picks the shortest column in 95%.
  * Origin of the rows: 54–58% are equalities between shared terms that
    theory combination asserts to arithmetic; each becomes a permanent row
    (rows are never removed). 46–69% of rows are idle (basic, unbounded) at
    any time, yet every pivot updates them.
  * Two thirds of `Tableau::pivot` was GMP and `malloc` on tiny integers.
    Prototype: integer fast paths in `Rational`/`DeltaRational` and in-place
    row operations. Pivot time halves (same pivots, identical counters,
    `make check` passes); −13% total on
    `AbstractCrashAwareSystemRefinement_v.32`, −3% geomean on the 26 solved.
  * Detaching idle rows was a net loss (rows re-attached 13–55 times each).
  * Other opportunities: a Node-free DIO cut pipeline (25–30% on one DIO-heavy
    benchmark); skipping literals without nonlinear terms in the nonlinear
    extension's `getUnsatisfiedAssertions` (6–12% on 3 NIA benchmarks);
    building the arithmetic model cache lazily (2–3%).
* **Quantifiers: positional E-matching.** Under the benchmark options the
  engine is E-matching on user patterns: enumerative instantiation produced
  0 instances, conflict-based instantiation is off, and
  `addInstantiation` costs 0.2–3%.
  * `InstMatchGenerator::getMatch` handles arguments left to right: an
    unbound variable is bound (an instantiation-evaluator push, ~1 µs) before
    a later ground argument or nested pattern is checked. Multi-pattern
    triggers join by scanning the operator's whole term list.
  * Triggers that mention Verus' `has_type(x, T)` take 69–92% of trigger
    time. On one benchmark, simple triggers cost 16.3M pushes for 13k
    complete matches (`has_type x BOOL` alone: 119k pushes for 16), and
    multi-trigger joins 232M term scans for 827 matches.
  * Cost per round grows about with terms² while new instances per round
    stay flat (190 → 1,392 ms per round, 1 → 53 ms per new instance).
  * 70–99% of the instances never appear in the final proof.
  * Prototype: a per-round argument index (operator, argument position,
    representative) → term-list positions, used to filter candidates in their
    original order; `--ematch-arg-index=0..3`, default 2. Mode 3 also skips
    pushes that a later argument check would reject. `make check` passes.
* **Measurements** (`benchProfile/solvers32/measure/`; 1 run each, configs
  interleaved, 8 parallel). All configs gave the same answers on all 32 and
  identical counters on the 26 solved (mode 3: except `resource::*`); no
  timeout became solved.

  | config | geomean time (26 solved) | total, solved | quantifier time, solved |
  |---|---|---|---|
  | `buildNodeRC` | 1.000 | 1005 s | 411 s |
  | arithmetic fast path | 0.971 | 995 s | 416 s |
  | argument index, mode 0 (original paths) | 0.966 | 1032 s | 429 s |
  | argument index, mode 2 | 0.893 | 797 s (−21%) | 194 s (−53%) |
  | argument index, mode 3 | 0.811 | 684 s (−32%) | 79 s (−81%) |

  Mode 0 shows the noise level (±3%). Largest mode-3 wins: 234 → 111 s,
  158 → 80 s, 36 → 24 s. Next quantifier targets after the index: the
  per-round rebuild of the term index (`computeUfTerms`, 6–7% of samples),
  `TermDb::reset` (3%), and the remaining evaluator pushes, mostly old terms
  re-matched every round.
