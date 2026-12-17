# A section-count approach to the first Euler defect

**Credit for the negative answer to Hochster’s weak existence conjecture belongs to Cristian Anghel and Filip Chindea.** Their preprint [*Nonexistence of weakly lim Cohen–Macaulay sequences*](https://arxiv.org/abs/2612.22899v1), Theorems A–C, is the reference for the result. We make no priority claim for the conclusion or the techniques.

[Read the proposed alternative argument](candidate.pdf) · [LaTeX source](candidate.tex) · [Comparison and references](review/lit-final.md)

This repository makes an AI-generated draft available for mathematical scrutiny. Its purpose is to examine whether counting global sections at one fixed twist suffices to prove the linear Euler gap, including for modules of depth one. The draft has received internal AI checks only. It has not been formally verified or externally peer reviewed.

## Where the arguments differ

The difficulty in depth one is that large Koszul homology groups can cancel in the first Euler characteristic. Both arguments use a finite projection to the plane, coefficients of lifted multiplication matrices and Harder–Narasimhan filtrations.

- **Anghel and Chindea** compare maps between sheaves in successive slope intervals. For positive defect, [Lemma 6.1 and Corollary 6.2](https://arxiv.org/pdf/2612.22899v1#page=19) control the images on first cohomology even when the maps are only near-isomorphisms. Section 7 combines these estimates.
- **This draft** uses a universal extension to bound the number of global sections of a semistable sheaf at high slope, uniformly in its rank. A split summand on the plane gives a competing lower bound. For the complete quadrangle surface, the comparison uses twist 17 after one upper cut, with a slope interval of width seven. See Theorem 2, Lemma 3 and Theorem 5 in [§§3–5](candidate.pdf#page=3).

The two arguments address the same obstruction. The figure of $11/120$ in Lemma 3 measures a shortfall in a section count per unit of plane rank. It is not the final Euler-gap constant.

## Scope and dependencies

[Hochster’s Conjecture 13.1](https://sites.lsa.umich.edu/hochster/wp-content/uploads/sites/1337/2024/08/DSlim2.pdf#page=17) concerns the weak condition. Theorems 8 and 9 in this draft treat complete normal local domains of mixed characteristic $(0,p)$, for every prime $p$ and every dimension at least four, with residue field $\overline{\mathbb F}_p$. Theorem 10 treats the complex surface criterion $K_Y^2-8\chi(\mathcal O_Y)>H^2$ with $H$ ample and globally generated.

The surface and polarization come from [Anghel, Remark 4.2 and Corollary 4.3](https://arxiv.org/pdf/2609.15589v1#page=15). [Jiang’s contribution](https://hexagonmath.org/2610.00465v1) concerns ordinary lim Cohen–Macaulay sequences. [Anghel and Chindea, Theorem 7.2 and Proposition 7.7](https://arxiv.org/abs/2611.41725v1) supply the conditional arithmetic transfer and increase in dimension. We include the verifications so that readers can follow the argument from the surface to the mixed-characteristic examples.

## Internal checks

The notes cover the [surface](review/surface-review.md), [arithmetic transfer](review/mixed-review.md), [upper cut](review/cut-review.md) and [section estimate](review/sharp-review.md). References to separate working files and their hashes identify the drafts checked at the time. The combined paper supersedes those drafts. The term “independent” in those notes refers to separate internal checks, with no implication of external endorsement.

## Difficulty in our project

In our project the weak lim Cohen–Macaulay question in mixed characteristic is rated **94/120, layer 5-high** (independent estimates: GPT 96, Gemini 95, and 91 from the search that found it). The negative answer is due to Anghel and Chindea; this repository is an alternative argument awaiting external review, so it is not counted as a completed result in our project.

**How we score.** The score rates the difficulty of the problem itself, as it stood before it was solved; it is not lowered by later tools (including our own methods) or by how quickly we solved it. It is subjective, with an error of about ±10. One AI model proposes the score and a model from another vendor challenges and adjusts it. The scale runs from 1 to 120 in six layers of 20 points, each split into low, medium and high thirds, with Millennium Prize problems at 120. Effort grows roughly by an order of magnitude per layer. Calibration points: Elizalde's Conjecture 6.2 ≈ 52 and Chen–Lin's Problem 6.2 ≈ 58.

| Layer | Score | Typical effort | Reference examples |
| --- | --- | --- | --- |
| 1 | 1–20 | Textbook exercises | — |
| 2 | 21–40 | Hours to days for a strong competitor | Hard olympiad problems |
| 3 (low / medium / high) | 41–47 / 48–53 / 54–60 | Weeks to months for a strong PhD student or an expert | Problems posed at the end of papers; problem-column and Kourovka-type problems |
| 4 (low / medium / high) | 61–67 / 68–73 / 74–80 | Months to years for experts, or large computations | R(4,5) = 25; nonexistence of a projective plane of order 10 |
| 5 (low / medium / high) | 81–87 / 88–93 / 94–100 | Open for decades; breakthroughs by top teams | Sensitivity conjecture; four colour theorem; bounded prime gaps |
| 6 (low / medium / high) | 101–107 / 108–113 / 114–120 | Central problems open for 50–100+ years up to Millennium level | Mordell conjecture; Fermat's Last Theorem; Poincaré conjecture |

## Build

With a TeX installation providing the AMS packages, geometry and hyperref, run the following command twice from this directory.

~~~sh
pdflatex -no-shell-escape -halt-on-error -interaction=nonstopmode candidate.tex
~~~
