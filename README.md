# Odd tiles in a perfect squared square

**This repository has moved to [tilings](https://github.com/Sinity/tilings), folder [`papers/earlier/odd-tiles`](https://github.com/Sinity/tilings/tree/main/papers/earlier/odd-tiles), with its history.** New versions of the paper and of the Lean proofs appear only there. This repository stays readable but is no longer maintained.

**The paper is now part of [Odd tiles and the gcd of a perfect squared square](https://hexagonmath.org/2612.05700)** ([Diderot](https://projectdiderot.com/papers/0e38c5e4-4469-4ef5-ac6c-c1a34dea7b72), [repository](https://github.com/Sinity/tile-gcd)). Version 3 here is the last one; the Lean proofs stay.

[Paper, version 3 (PDF)](paper/odd-tiles.pdf) · [Statement](Challenge.lean) · [Lean proof and examples](Solution.lean) · [Checking it](#checking-it) · [Provenance](formalization.yaml)

Tile a square with at least two smaller squares of distinct integer sides, and divide all lengths by their greatest common divisor. **Then at least eight tiles have odd side, and at least nine if the side of the large square is odd.** Both bounds are attained, and both are checked in Lean.

![Two squared squares. The one of side 110 has eight odd tiles, the one of side 139 has nine; odd tiles are dark](paper/figure.svg)

Odd tiles are dark. The odd tiles too small for a label have side 3 on the left and side 1 on the right. Without the division, scaling by two could remove every odd tile.

| Reduced board | Minimum number of odd tiles | A board attaining it |
|---|---:|---|
| Even side | **8** | Side 110, 22 tiles |
| Odd side | **9** | Side 139, 23 tiles |

These bounds hold for every nontrivial axis-parallel dissection, whether simple or compound. There is no upper bound on the number of tiles in the statement.

The [parity section of Stuart Anderson’s catalogue](https://www.squaring.net/sq/ss/s-pss.html#minimum-number-of-even-elements-in-a-PSS) reports the observed minima and discusses Joe DeVincentis’s area congruence. The examples were already known. We give an elementary proof of the general lower bounds and a Lean verification of sharpness. We have not found an earlier proof of the two minima, and priority remains uncertain.

Published at [Hexagon 2612.05367](https://hexagonmath.org/2612.05367) · [Diderot](https://projectdiderot.com/papers/7e559916-0a75-49a2-84ad-21b920ad66b1) · [Palomar registry entry](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-22-000027&version=1). New in version 3: a note on the first page that points to the paper which contains this one; the text is unchanged. New in version 2: a proof that squared rectangles with real sides reduce to integer sides, a figure for the main step, and Lean proofs of both.

## Checking it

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

A tiling is indexed by its distinct sizes and has integer coordinates. Lean verifies containment, positive sides, disjoint interiors and equality of total area. The proof derives coverage of every cell. The reduction from real to integer coordinates is proved in Lean in our [tile gcd project](https://github.com/Sinity/tile-gcd/tree/ce44d8968e59d1157bfce3cf8a01b54d2b534754), as `TileGcd.exists_rect`; the claims of Figure 2 of the paper are proved there as `TileGcd.Witness.four_witnesses`.

## The idea of the proof

Give the cells of a unit column alternating signs. An even tile contributes zero to the sum and an odd tile contributes one sign, so every column that meets an odd tile must meet others that cancel it, up to the parity of the board. The same holds for rows. On an even board the four outer strips of the largest odd tile need four further odd tiles, so there are at least five, and counting area modulo four raises five to eight. On an odd board the same area count leaves only one or five odd tiles below nine. A single odd tile would fill the board, and five are excluded by counting the rows and columns that meet three of them. The [paper](paper/odd-tiles.pdf) gives the details on two pages.

## The examples

* [A. J. W. Duijvestijn’s side-110 dissection](https://mathworld.wolfram.com/PerfectSquareDissection.html) has odd sizes 3, 7, 13, 15, 17, 21, 23 and 27.
* [The side-139 dissection](https://www.squaring.net/sq/ss/s-pss.html) whose tablecode starts with 80, 59, 21, 38 has odd sizes 1, 7, 13, 15, 19, 21, 27, 33 and 59.

## Related projects

- [One square of each size](https://github.com/Sinity/one-square-of-each-size): one square of each side 1, 2, 3, … tiles a quarter-plane and a half-plane.
- [More tilings by different squares](https://github.com/Sinity/more-square-tilings): unbounded regions, prescribed multiplicities, surfaces, and the squares 1, …, *n* in a small square.
- [The small squares cannot stay together](https://github.com/Sinity/connected-squares): in no tiling of the plane by different squares are the squares 1, …, *n* connected for all *n* ≤ 19 at once; for all *n* ≤ 18 there is one.
- [Every triangle twice](https://github.com/Sinity/triangle-tilings): the plane tiled by equilateral triangles of sides 1, 2, 3, …, each side exactly twice.
- [Consecutive squares in disjoint rectangles](https://github.com/Sinity/consecutive-squares): for every large *n* the squares 1, …, *n* can be split into at least two groups, each of at least two squares that tile a rectangle.
- [The tile gcd of perfect squared squares](https://github.com/Sinity/tile-gcd): deleting up to seven tiles never changes the gcd of the sides.

## Sources and contributions

The problem arose while investigating [MathOverflow 332294](https://mathoverflow.net/questions/332294), a different problem about partitioning consecutive square sizes among several rectangles. See the [separate proof and paper](https://github.com/Sinity/consecutive-squares).

Sinity directed this investigation, supplied the computing environment and maintains the formalization. OpenAI Codex agents (GPT-6.3 Astra) developed the proof, formalized it, checked prior work and wrote the exposition. For version 2 of the paper, Anthropic Claude agents (Opus 5.6) added the section on real sides, the figure and their Lean proofs. No human mathematical review is claimed. See the [process record](formalization.yaml).

This repository is licensed under [Apache 2.0](LICENSE). The paper is also available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). References and dependencies retain their own licences.
