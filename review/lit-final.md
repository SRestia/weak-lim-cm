# Comparison with Anghel and Chindea

Updated 16 December 2026. We credit Cristian Anghel and Filip Chindea with the negative answer to Hochster’s weak existence conjecture. The reference is [*Nonexistence of weakly lim Cohen–Macaulay sequences*, arXiv:2612.22899v1](https://arxiv.org/abs/2612.22899v1).

## Which question is settled by the preprint?

[Hochster, §10 and Conjecture 13.1](https://sites.lsa.umich.edu/hochster/wp-content/uploads/sites/1337/2024/08/DSlim2.pdf#page=17) asks for a sequence of finite full-dimensional modules whose parameter quotient length divided by multiplicity tends to one. [Bhatt, Hochster and Ma, §4.1](https://arxiv.org/pdf/2410.18372v2#page=16) give the Euler characteristic formulation. The ordinary condition in Conjecture 13.2 is stronger. Excluding ordinary sequences alone leaves the weak question open.

[Section 1.5 of the new preprint](https://arxiv.org/pdf/2612.22899v1#page=5) identifies the earlier working title cited in [the preceding paper](https://arxiv.org/abs/2611.41725v1). Its former partial results on weak sequences appear in Supplement 1. The main text of the new preprint covers every depth.

| Point of comparison | Anghel and Chindea | This candidate draft |
|---|---|---|
| Linear gap at the complex cone | [Theorems A and B](https://arxiv.org/pdf/2612.22899v1#page=2) | [Theorem 5](../candidate.pdf#page=8) for the complete quadrangle, with a general surface argument in §7 |
| Mixed characteristic for every prime and dimension at least four | [Theorem C](https://arxiv.org/pdf/2612.22899v1#page=3), with a uniform rank bound across the family | §6, Theorems 8 and 9, for nonexistence |
| Key comparison for positive defect | [§§5–7](https://arxiv.org/pdf/2612.22899v1#page=19), images on first cohomology across a chain of slope intervals | §§3–5, upper and lower bounds on global sections at a fixed twist after one cut |

## How to check the alternative step

Both proofs use the geometry of the finite projection and filtrations by slope. In [Lemma 6.1 and Corollary 6.2](https://arxiv.org/pdf/2612.22899v1#page=19), Anghel and Chindea control the error for a map close to an isomorphism. The error is linear in the deviation, which lets them sum over transitions in §7. Their proof also uses estimates for global sections.

In the [candidate](../candidate.tex), first check the universal extension in Theorem 2 and the bound in Lemma 3. For the chosen surface the latter subtracts $(1872-1080)/(8\cdot1080)=11/120$ per unit of plane rank from the predicted section count. Next check the direct summand in §4.3 and the two exact sequences in Theorem 5. The lower estimate must lose only $O(m)+O_b(s)$, where $m$ is the number of generators over the regular base, $s$ is the Euler defect and $b$ is the truncation parameter. The coefficient of $m$ must be independent of $b$ to obtain the contradiction. The general argument in §7 lets the twist and interval width depend on the surface.

This comparison concerns the structure of the arguments. It does not certify the draft, establish novelty of an individual estimate, or claim every refinement in the preprint.

## Earlier work

- [Anghel, Remark 4.2 and Corollary 4.3](https://arxiv.org/pdf/2609.15589v1#page=15) gives the polarized surface used for the concrete examples.
- [Andy Jiang, Hexagon 2610.00465v1](https://hexagonmath.org/2610.00465v1) addresses the ordinary condition on this example.
- [Anghel and Chindea, Theorem 7.2 and Proposition 7.7](https://arxiv.org/pdf/2611.41725v1#page=33) give the arithmetic transfer and dimension increase conditional on the weak obstruction on the complex cone.
