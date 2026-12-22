# Odd tiles in a perfect squared square

[Paper (PDF)](paper/odd-tiles.pdf) · [Statement](Challenge.lean) · [Lean proof and examples](Solution.lean) · [Verification](#verification) · [Provenance](formalization.yaml)

[Hexagon preprint](https://hexagonmath.org/2612.05367) · [Diderot](https://projectdiderot.com/papers/70200a67-2085-4490-8d15-f986774c62f6) · [Palomar registry entry](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-22-000027&version=1). The PDF in this repository has a newer layout. Its content is the same as that of the version on Hexagon and Diderot.

Tile a square with at least two smaller squares of distinct integer sides, and divide all lengths by their greatest common divisor. **Then at least eight tiles have odd side, and at least nine if the side of the large square is odd.** Both bounds are attained, and both are checked in Lean.

![Two squared squares. The one of side 110 has eight odd tiles, the one of side 139 has nine; odd tiles are dark](paper/figure.svg)

Odd tiles are dark. The odd tiles too small for a label have side 3 on the left and side 1 on the right. Without the division, scaling by two could remove every odd tile.

| Reduced board | Minimum number of odd tiles | A board attaining it |
|---|---:|---|
| Even side | **8** | Side 110, 22 tiles |
| Odd side | **9** | Side 139, 23 tiles |

These bounds hold for every nontrivial axis-parallel dissection, whether simple or compound. There is no upper bound on the number of tiles in the statement.

The [parity section of Stuart Anderson’s catalogue](https://www.squaring.net/sq/ss/s-pss.html#minimum-number-of-even-elements-in-a-PSS) reports the observed minima and discusses Joe DeVincentis’s area congruence. The examples were already known. We give an elementary proof of the general lower bounds and a Lean verification of sharpness. We have not found an earlier proof of the two minima, and priority remains uncertain.

## Verification

The repository pins Lean and Mathlib 4.37.1. From this directory run

```sh
lake exe cache get
lake build
lake comparator --config comparator.json
```

[`Challenge.lean`](Challenge.lean) gives the geometric definition and the three statements to audit. Its proof holes are intentional. [`Solution.lean`](Solution.lean) proves all three statements without proof holes. Comparator checks that the statements agree and that the proofs use only the permitted axioms.

| Declaration in namespace `SquareParity` | Formal conclusion |
|---|---|
| `lowerBound` | At least $8+(n\bmod 2)$ odd tiles when the tile sizes have gcd one |
| `example110` | Existence at side 110 with gcd one and eight odd sizes |
| `example139` | Existence at side 139 with gcd one and nine odd sizes |

A tiling is indexed by its distinct sizes and has integer coordinates. Lean verifies containment, positive sides, disjoint interiors and equality of total area. The proof derives coverage of every cell. The reduction from real to integer coordinates, described below, is informal.

## The proof

Let the board side be $n$, write $e=n\bmod 2$, and let $k$ count the odd tiles. Primitivity gives $k>0$. Area modulo four gives $k\equiv e\pmod 4$.

Work on the unit grid with the origin in the lower left corner. The grid is automatic after reduction. A horizontal line through a tile away from the horizontal edges reaches its left edge after crossing a sum of entire tile widths. A vertical line gives the corresponding conclusion for heights.

In a unit column give successive cells alternating signs starting with $+1$ at the bottom. The sum is $e$. An even tile contributes zero and an odd tile with lower left corner $(x,y)$ contributes $(-1)^y$. A unit row gives the same identity with $x$ in place of $y$. On the whole board, the checkerboard sign $(-1)^{x+y}$ sums to $e$, with only odd tiles contributing.

A row and a column meet at most one common tile, since it must cover their intersection cell.

### Even side

The first and last columns of the largest odd tile each require another odd tile for cancellation. No smaller tile can meet both. The first and last rows likewise need two other tiles, different from the column witnesses because the four intersection cells already belong to the largest tile. Thus $k\ge 5$, and the area congruence gives $k\ge 8$.

### Odd side

Every row and column meets an odd number of odd tiles. A single odd tile would have to fill the board. The only remaining possibility below nine is five.

Suppose there are five. A column meeting all five forces every row to meet exactly one. This is impossible because the total number of incidences with rows equals the total with columns, both being the sum of the five side lengths. Likewise no row meets all five. Each row and column therefore meets one or three. Equal totals give equally many triple rows and triple columns, say $b$ of each.

A triple row and a triple column together meet all five tiles. A tile missing some triple row must therefore meet every triple column. Thus each odd tile has side at least $b$.

The five checkerboard signs sum to one, so exactly two are negative. Each negative tile has either $y$ odd, making every column it meets triple, or $x$ odd, making every row it meets triple. Its side is at most $b$. Both negative tiles have side exactly $b$, a contradiction.

## The examples

* [A. J. W. Duijvestijn’s side-110 dissection](https://mathworld.wolfram.com/PerfectSquareDissection.html) has odd sizes 3, 7, 13, 15, 17, 21, 23 and 27.
* [The side-139 dissection](https://www.squaring.net/sq/ss/s-pss.html) whose tablecode starts with 80, 59, 21, 38 has odd sizes 1, 7, 13, 15, 19, 21, 27, 33 and 59.

## Sources and contributions

The problem arose while investigating [MathOverflow 332294](https://mathoverflow.net/questions/332294), a different problem about partitioning consecutive square sizes among several rectangles. See the [separate proof and paper](https://github.com/Sinity/open-math-agents/tree/cb64aa61b56fb16a8f92bb8c6a5e4f52caa3c1d4/supplements/mo-332294).

Sinity directed this investigation, supplied the computing environment and maintains the formalization. OpenAI Codex agents (GPT-6.3 Astra) developed the proof, formalized it, checked prior work and wrote the exposition. No human mathematical review is claimed. See the [process record](formalization.yaml).

This repository is licensed under [Apache 2.0](LICENSE). The paper is also available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). References and dependencies retain their own licences.
