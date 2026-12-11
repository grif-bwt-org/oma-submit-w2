# Night audit B: second half of /solved/open (1547 entries, oeis-a224144 .. tarski-finite-basis-semigroups)

Files:
- `night-solved-audit-B.tsv`: one verdict per problem (CONFIRMED / DOUBTFUL / WRONG) with evidence.
- `crosscheck-A-by-B.tsv`: B's independent CI/credit/hygiene check of half A.
- `unchecked_proofs_for_audit.txt`: proof files (both halves) credited as "open problem solved" whose credited PR
  has no successful check-proof run on its head commit, and which are not in tools/audit_solved.txt (the last
  audit-solved run, 2026-11-28T09:48Z, predates their merge). Suggest a maintainer adds them to an audit-solved run.

Method (read-only; no PR code was run):
1. Hygiene scan of every proof file (comments stripped): no sorry/admit/axiom/native_decide/extern/implemented_by/
   unsafe/macro/elab/run_cmd; every proof targets `type_of% @OMA.S_<id>.main`. All 1547 B proofs and all 1546 A proofs are clean.
2. GitHub: credited PR merged, author == credited handle, `check` run conclusion on the PR head.
3. All 77 disproofs in B: statement vs. OEIS/OPG text, and the counterexample recomputed independently
   where feasible (Python/C, my own code).
4. Notable or caveated proofs: read the statement against the source and the maintainer review note.
5. Earlier merged PRs whose title has the id: checked their files for an earlier proof of the same problem.
