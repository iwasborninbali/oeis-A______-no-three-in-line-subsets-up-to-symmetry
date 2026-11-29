# Prior art

OEIS searches on 2026-11-13, `https://oeis.org/search` with `fmt=json`:

| Exact query | Results |
|---|---:|
| `2,6,46,667,14066` | 0 |
| `6,46,667,14066` | 0 |
| `46,667,14066` | 0 |
| `no three collinear subsets square symmetries` | 0 |

The shifted searches omit the first one or two terms. These searches are not proof of novelty. [A398172](https://oeis.org/A398172) is the number of labelled no-three-collinear subsets, including the empty set; [A398184](https://oeis.org/A398184) is the labelled inclusion-maximal count. [A000769](https://oeis.org/A000769) concerns inequivalent solutions of the 2n-point placement problem rather than sets of every size. None has the definition used here.

The source workspace `oeis-row8` contains seven nonidentity symmetry fixed-set profiles for each of n=8 and 9, together with the labelled identity profiles and Burnside-by-size checks. Its reports cite the endpoint counts at n=8 and 9 as agreeing with A000769. Those earlier computations belong to the lab and do not by themselves give a separate independent check of every fixed-set profile here.

## Literature search of 29 November 2026 (`athanor-oeis/LITERATURE-SEARCH.md`)

One search was made for the three no-three-in-line candidates together. Its brief, the agent's report, the identifiers, the guide's
search log and the verdicts are in the companion repository
[oeis-A______-maximal-no-three-in-line-by-size](https://github.com/iwasborninbali/oeis-A______-maximal-no-three-in-line-by-size)
(`PRIOR-ART.md`, `prior-art/`).

**Verdict for this sequence: `follows`.** OEIS A235453 (Heinrich Ludwig, Jan 12 2014; b-file with complete rows
n = 1..9) gives the number of no-three-in-line arrangements of k points up to the symmetries of the square. Our
a(n) is one plus its row sum (the empty set). The guide compared all nine terms on 29 Nov 2026: nine matches. So the
values are Ludwig's, in the OEIS since 2014; ours is an independent recomputation, and the agreement is a check of
both. **Not submitted as a new sequence** (the guide's decision): it would be the row sums of an existing entry.
