# Night audit B: final report (06:00 UTC, 11 Dec 2026)

Scope: the second half of /solved/open, 1547 problems (oeis-a224144 .. tarski-finite-basis-semigroups).

Counts: CONFIRMED 1501, DOUBTFUL 46, WRONG 0.

## SERIOUS: CI/credit integrity
- 68 credited proofs (40 in B's half, 28 in A's half) were merged by the merge bot although the credited PR has no successful check-proof run on its head. The runs were cancelled (mass cancellation around 08:22 UTC Nov 28) or failed (e.g. #16646 'no Lean statement yet'). audit-solved never re-checked them: its last run was 46132194182 at 09:48 UTC Nov 28, and none of these files is in tools/audit_solved.txt. List: audit/unchecked_proofs_for_audit.txt.
- 6 PrimordialAA credits point to PRs that return 404: #33127 oeis-a317023, #38429 oeis-a334386, #31264 oeis-a357583, plus mo-472052, oeis-a001764, oeis-a083020 (A's half).
- Hygiene scan of all 3093 proofs: no sorry, admit, axiom, native_decide or other bypass. No proof is known to be wrong, but these 68 are unverified by CI.
- Suggested fix (owner's call; I made no change): add the 68 paths to tools/audit_solved.txt and run audit-solved; make the merger require check=success on the head SHA.

## Content DOUBTFUL
- oeis-a303540: an OEIS comment (Golfier, Nov 27 2026) gives the same counterexample 210107364447 before the credited PR #35593 (opened Nov 28), so it was not open, or there is a priority issue.
- oeis-a346784: the disproof depends on A346784's data omitting r^2=3; this is a data/definition quibble, not a mathematical open problem.
- oeis-a261594: main is conditional on an integer sqrt existing (vacuous otherwise), so the statement may be weaker than the source.

## First-proof credit check
I searched the files of earlier merged PRs for ~1150 of 1547 ids. No earlier proof was found. The only near-miss is oeis-a250882 (#37991 by kernl added only a reduction file, 8 min before the credited #36579); the credit is fine.

## Cross-check with A
No list was received from A, and no A branch exists. B's own check of A's half (CI and hygiene) is in audit/crosscheck-A-by-B.tsv.

## All DOUBTFUL rows

- oeis-a249963: no successful check-proof run found for credited PR #22779 head a3ce9f1dda (check=cancelled); merged by github-actions[bot] 2026-11-28T11:52:19Z; recommend audit-solved re-check of proofs/oeis-a249963.lean (hygiene scan clean)
- oeis-a250084: no successful check-proof run found for credited PR #22457 head 49f30595b0 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:49:41Z; recommend audit-solved re-check of proofs/oeis-a250084.lean (hygiene scan clean)
- oeis-a254702: no successful check-proof run found for credited PR #22221 head 8e031b36ec (check=cancelled); merged by github-actions[bot] 2026-11-28T11:48:50Z; recommend audit-solved re-check of proofs/oeis-a254702.lean (hygiene scan clean)
- oeis-a259056: no successful check-proof run found for credited PR #22451 head 610b2cd2bb (check=cancelled); merged by github-actions[bot] 2026-11-28T13:39:30Z; recommend audit-solved re-check of proofs/oeis-a259056.lean (hygiene scan clean)
- oeis-a259057: no successful check-proof run found for credited PR #20943 head 6001ad9701 (check=cancelled); merged by github-actions[bot] 2026-11-28T13:00:08Z; recommend audit-solved re-check of proofs/oeis-a259057.lean (hygiene scan clean)
- oeis-a261594: statements/oeis-a261594.lean main is conditional: 'forall A : Z[[x]], A(0)=1 -> A^2=F -> ...'; integrality of sqrt(F) is only asserted (A135756), so the result is vacuous unless an integer root exists (reviewer caveat); weaker than Hanna's claim
- oeis-a269729: no successful check-proof run found for credited PR #23328 head 68eb226510 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:01:32Z; recommend audit-solved re-check of proofs/oeis-a269729.lean (hygiene scan clean)
- oeis-a270530: no successful check-proof run found for credited PR #21996 head 66a808bc75 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:48:50Z; recommend audit-solved re-check of proofs/oeis-a270530.lean (hygiene scan clean)
- oeis-a273384: no successful check-proof run found for credited PR #16646 head 465573748b (check=failure); merged by github-actions[bot] 2026-11-28T12:39:20Z; recommend audit-solved re-check of proofs/oeis-a273384.lean (hygiene scan clean)
- oeis-a273743: no successful check-proof run found for credited PR #16645 head 8ab63ac16b (check=failure); merged by github-actions[bot] 2026-11-28T13:54:57Z; recommend audit-solved re-check of proofs/oeis-a273743.lean (hygiene scan clean)
- oeis-a273789: no successful check-proof run found for credited PR #16648 head af4c0ff632 (check=failure); merged by github-actions[bot] 2026-11-28T15:28:57Z; recommend audit-solved re-check of proofs/oeis-a273789.lean (hygiene scan clean)
- oeis-a277926: no successful check-proof run found for credited PR #23107 head 2e4d581942 (check=cancelled); merged by github-actions[bot] 2026-11-28T10:58:38Z; recommend audit-solved re-check of proofs/oeis-a277926.lean (hygiene scan clean)
- oeis-a277927: no successful check-proof run found for credited PR #23199 head de7660c066 (check=cancelled); merged by github-actions[bot] 2026-11-28T10:59:45Z; recommend audit-solved re-check of proofs/oeis-a277927.lean (hygiene scan clean)
- oeis-a277928: no successful check-proof run found for credited PR #22908 head 020f9faee7 (check=cancelled); merged by github-actions[bot] 2026-11-28T10:57:09Z; recommend audit-solved re-check of proofs/oeis-a277928.lean (hygiene scan clean)
- oeis-a277929: no successful check-proof run found for credited PR #22867 head 8cc966107b (check=cancelled); merged by github-actions[bot] 2026-11-28T10:56:43Z; recommend audit-solved re-check of proofs/oeis-a277929.lean (hygiene scan clean)
- oeis-a277936: no successful check-proof run found for credited PR #23298 head 5a447c1d5b (check=cancelled); merged by github-actions[bot] 2026-11-28T11:01:13Z; recommend audit-solved re-check of proofs/oeis-a277936.lean (hygiene scan clean)
- oeis-a283604: no successful check-proof run found for credited PR #25962 head a0dcaae1fb (check=None); merged by github-actions[bot] 2026-11-28T12:50:23Z; recommend audit-solved re-check of proofs/oeis-a283604.lean (hygiene scan clean)
- oeis-a284540: no successful check-proof run found for credited PR #18773 head 1ef5e0f5b0 (check=failure); merged by github-actions[bot] 2026-11-28T13:56:38Z; recommend audit-solved re-check of proofs/oeis-a284540.lean (hygiene scan clean)
- oeis-a285052: no successful check-proof run found for credited PR #22601 head 6c91c712f6 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:49:59Z; recommend audit-solved re-check of proofs/oeis-a285052.lean (hygiene scan clean)
- oeis-a285473: no successful check-proof run found for credited PR #22849 head d8ab0644c3 (check=cancelled); merged by github-actions[bot] 2026-11-28T10:56:37Z; recommend audit-solved re-check of proofs/oeis-a285473.lean (hygiene scan clean)
- oeis-a285474: no successful check-proof run found for credited PR #22858 head 69baa11459 (check=cancelled); merged by github-actions[bot] 2026-11-28T10:56:37Z; recommend audit-solved re-check of proofs/oeis-a285474.lean (hygiene scan clean)
- oeis-a286050: no successful check-proof run found for credited PR #22978 head c4c9d876d9 (check=cancelled); merged by github-actions[bot] 2026-11-28T10:57:48Z; recommend audit-solved re-check of proofs/oeis-a286050.lean (hygiene scan clean)
- oeis-a289246: no successful check-proof run found for credited PR #23613 head 60528773d2 (check=cancelled); merged by github-actions[bot] 2026-11-28T12:56:05Z; recommend audit-solved re-check of proofs/oeis-a289246.lean (hygiene scan clean)
- oeis-a291499: no successful check-proof run found for credited PR #23451 head 1797111a22 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:02:48Z; recommend audit-solved re-check of proofs/oeis-a291499.lean (hygiene scan clean)
- oeis-a291514: no successful check-proof run found for credited PR #23426 head fd61378cf5 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:02:17Z; recommend audit-solved re-check of proofs/oeis-a291514.lean (hygiene scan clean)
- oeis-a291515: no successful check-proof run found for credited PR #23295 head 3fd1a23482 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:01:13Z; recommend audit-solved re-check of proofs/oeis-a291515.lean (hygiene scan clean)
- oeis-a291520: no successful check-proof run found for credited PR #23460 head abc9f99e11 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:02:48Z; recommend audit-solved re-check of proofs/oeis-a291520.lean (hygiene scan clean)
- oeis-a291568: no successful check-proof run found for credited PR #23448 head 95962b95f7 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:02:49Z; recommend audit-solved re-check of proofs/oeis-a291568.lean (hygiene scan clean)
- oeis-a291574: no successful check-proof run found for credited PR #23461 head 725bd2f59c (check=cancelled); merged by github-actions[bot] 2026-11-28T11:02:48Z; recommend audit-solved re-check of proofs/oeis-a291574.lean (hygiene scan clean)
- oeis-a291584: no successful check-proof run found for credited PR #23474 head a0f35a2de7 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:02:55Z; recommend audit-solved re-check of proofs/oeis-a291584.lean (hygiene scan clean)
- oeis-a303540: disproof is valid (n0=210107364447, kernel-checked; reviewer re-checked) but priority unclear: OEIS A303540 comment by Gregoire Golfier dated Nov 27 2026 gives the same smallest counterexample 'confirmed by Zhi-Wei Sun (personal communication)', before credited PR #35593 (k-irona) was opened 2026-11-28T16:25Z; unless Golfier = k-irona, (c) 'no earlier solution' fails
- oeis-a317023: credited PR #33127 returns HTTP 404 (deleted/hidden; handle PrimordialAA), so merge, CI and credit cannot be verified; proofs/oeis-a317023.lean hygiene clean
- oeis-a317850: no successful check-proof run found for credited PR #24600 head 6cc1d4cd63 (check=failure); merged by github-actions[bot] 2026-11-28T15:08:10Z; recommend audit-solved re-check of proofs/oeis-a317850.lean (hygiene scan clean)
- oeis-a322921: no successful check-proof run found for credited PR #22433 head 35aeb3bf9d (check=cancelled); merged by github-actions[bot] 2026-11-28T13:55:41Z; recommend audit-solved re-check of proofs/oeis-a322921.lean (hygiene scan clean)
- oeis-a334386: credited PR #38429 returns HTTP 404 (deleted/hidden; handle PrimordialAA), so merge, CI and credit cannot be verified; proofs/oeis-a334386.lean hygiene clean
- oeis-a346784: disproof uses a semantic record definition; reviewer notes A346784's printed data omits r^2=3 (13 points), so the 'counterexample' n=10 comes from a defect in the entry's data, not from the conjecture as the author related the listed terms; faithfulness questionable
- oeis-a357583: credited PR #31264 returns HTTP 404 (deleted/hidden; handle PrimordialAA), so merge, CI and credit cannot be verified; proofs/oeis-a357583.lean hygiene clean
- oeis-a363473: no successful check-proof run found for credited PR #24588 head f15ccf993c (check=failure); merged by github-actions[bot] 2026-11-28T15:08:10Z; recommend audit-solved re-check of proofs/oeis-a363473.lean (hygiene scan clean)
- oeis-a364470: no successful check-proof run found for credited PR #23387 head ad996716f3 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:01:52Z; recommend audit-solved re-check of proofs/oeis-a364470.lean (hygiene scan clean)
- oeis-a376354: no successful check-proof run found for credited PR #20132 head f64e790f98 (check=cancelled); merged by github-actions[bot] 2026-11-28T12:55:40Z; recommend audit-solved re-check of proofs/oeis-a376354.lean (hygiene scan clean)
- oeis-a376356: no successful check-proof run found for credited PR #20141 head ba496ecc7a (check=cancelled); merged by github-actions[bot] 2026-11-28T16:14:24Z; recommend audit-solved re-check of proofs/oeis-a376356.lean (hygiene scan clean)
- oeis-a386837: no successful check-proof run found for credited PR #21747 head a27e15c9a5 (check=cancelled); merged by github-actions[bot] 2026-11-28T11:55:56Z; recommend audit-solved re-check of proofs/oeis-a386837.lean (hygiene scan clean)
- oeis-a390217: no successful check-proof run found for credited PR #22476 head b9b95dabaf (check=cancelled); merged by github-actions[bot] 2026-11-28T15:07:48Z; recommend audit-solved re-check of proofs/oeis-a390217.lean (hygiene scan clean)
- oeis-a390583: no successful check-proof run found for credited PR #29587 head 3f2818e76f (check=None); merged by github-actions[bot] 2026-11-28T15:37:08Z; recommend audit-solved re-check of proofs/oeis-a390583.lean (hygiene scan clean)
- oeis-a394761: no successful check-proof run found for credited PR #22438 head c63f990d10 (check=cancelled); merged by github-actions[bot] 2026-11-28T13:51:21Z; recommend audit-solved re-check of proofs/oeis-a394761.lean (hygiene scan clean)
- oeis-a401897: no successful check-proof run found for credited PR #22460 head 483085c150 (check=cancelled); merged by github-actions[bot] 2026-11-28T14:09:25Z; recommend audit-solved re-check of proofs/oeis-a401897.lean (hygiene scan clean)
