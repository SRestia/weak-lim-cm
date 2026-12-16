# Independent review of mixed.tex

**Verdict.** The conditional transfer and the normalization of the weak condition are valid. This review assumes only the existence of the smooth geometrically integral polarized surface over \(\mathbb Q\) from surface.tex and the stated hypothetical obstruction on its completed complex cone. It provides no proof of the latter. No assertion of Anghel–Chindea is needed for the transfer.

## Scope of the definition

[Hochster, §10 and Conjecture 13.1](https://sites.lsa.umich.edu/hochster/wp-content/uploads/sites/1337/2024/08/DSlim2.pdf) uses the length-to-multiplicity ratio for modules of the same dimension as the local ring. The dimension convention comes from §10. Without this convention, taking a residue field in every term would give a vacuous formulation under the intrinsic module-dimension convention for Hilbert–Samuel multiplicity. [BHM, §4.1, especially Theorem 4.9, Proposition 4.14 and Theorem 4.17](https://arxiv.org/pdf/2410.18372) confirms the full-dimensional convention, generator normalization, parameter independence and rank normalization. Its definition quantifies over every parameter system.

Over a domain, a finite module of full dimension has positive generic rank \(r\). Conversely its support is the whole spectrum if \(r>0\). Associativity gives multiplicity \(r e_{\mathbf y}(D)\), regardless of torsion. The inequalities in the proof give
\[
  1\le\nu_D(M)/r\le e_{\mathbf y}(D)+\delta_{\mathbf y}(M)/r.
\]
If \(\delta/\nu\to0\), absorb the last term by multiplying the upper bound by \(1-\delta/\nu\) on the left. This gives bounded \(\nu/r\) eventually. The other implication follows from \(r\le\nu\), and the ratio condition is precisely \(1+\delta/(r e_{\mathbf y}(D))\to1\).

## Replacing one parameter

For \(C=M/(\mathbf z)M\) we have \(\dim C=1\). Indeed \(\operatorname{Supp} M=\operatorname{Spec}D\) and \(D/(\mathbf z)\) has dimension at most one because \(a\) completes the system. Dimension zero would contradict the height theorem. Thus the one-variable Euler formula applies to \(C\), producing the stated annihilator term. In the degree-\(j\) layer for the \((\mathbf z)\)-adic filtration, all \(\mathbf z\)-coefficients vanish modulo the next layer, and all \(a^{n-j}\)-coefficients vanish modulo \((a,\mathbf z)^n M\). The monomial surjections used in the upper bound exist without any regularity assumption on the sequence. The leading coefficient follows from
\[
 \sum_{j=0}^{n-1}(n-j)\binom{j+d-2}{d-2}=\binom{n+d-1}{d}.
\]
This proves nonnegativity of the bracket. The two-column Koszul spectral sequence for \(\mathbf z\) followed by \(a\) has finite-length terms from the second page onwards, since each \(H_i(\mathbf z;M)\) is supported on \(V(\mathbf z)\). Multiplication by \(ab\) gives the sum of the two one-variable Euler characteristics by the exact sequence on kernels and cokernels. Hence the bracket is additive in a product of completing parameters. The annihilator length is nondecreasing under that product. If \(x^n=ab\bmod(\mathbf z)\), then either \(b\) is a unit or \((b,\mathbf z)\) contains the parameter ideal \((x^n,\mathbf z)\) and is proper, hence primary to the maximal ideal. Finally \(\ell(C/x^n C)\le n\ell(C/x C)\) and the multiplicity scales by \(n\). The intermediate-system argument uses only finitely many dimension-one minimal primes per replacement. This verifies both directions for arbitrary parameter systems, even for modules with embedded torsion.

## Nonlocal base change

Let \(F=\operatorname{Frac}\Lambda\), \(L=\operatorname{Frac}T\), \(F'=\operatorname{Frac}A'\). Injectivity of the coefficient map makes \(F'\) an extension of \(F\). The generic fiber \(L\otimes_F F'\) is a nonzero \(F'\)-space of dimension \([L:F]\). As a localization of the assumed domain \(B'\) it is a field. This gives the injection of \(A'\) and the new fraction field. Tensoring \(M\) up to that field simply extends its generic \(L\)-space. Thus the new module has the original rank and full dimension. No flatness of \(A'\) over \(\Lambda\) is used.

The multiplicities upstairs equal ranks over the respective regular rings because lengths agree on finite-length modules under the induced residue-field isomorphisms and regular rings have multiplicity one. The parameter quotients have length equal to the respective numbers of generators over the regular bases. A presentation by \(\nu_\Lambda(M)\) generators stays surjective after tensoring, proving the defect inequality in the required direction. In particular inverting \(p\) can kill torsion without spoiling the comparison.

Minor editorial point only. The transfer lemma allows regular local fields whereas the parameter lemma is stated in positive dimension. With an empty system of parameters the defect of a finite vector space is zero. One can add this sentence or restrict both regular bases to positive dimension. The application has dimensions four and three.

## Arithmetic model

* Three degree-one sections without common zeros exist over \(\mathbb Q\) by incidence dimension and density of rational triples. A contracted curve would contradict ampleness. Proper quasi-finiteness therefore gives finiteness, and the image is all of \(\mathbb P^2\) by dimension. The graded section theorem for the finite direct image gives module finiteness over the polynomial ring. The full section ring is normal, as one can also see by intersecting \(K(Y)[t]\) with the valuation rings of the weighted Gauss valuations \(v_D(f t^i)=v_D(f)+i\operatorname{ord}_D(H)\) for all prime divisors \(D\). Smooth geometric integrality guarantees the degree-zero field and geometric domain property.
* The abstract embedding of \(K\) into \(\mathbb C\) exists by the stated cardinality and transcendence-basis argument. The integral closure is finite by excellence. Localization at \(p\) in the sense of inverting \(p\) recovers \(R_K\), since it is finite normal over \(K[\mathbf s]\) with the specified fraction field. The Vandermonde extraction is valid over \(V\) because any finite number of distinct nonzero residues is available in \(\overline{\mathbb F}_p\). The augmentation proves the zero piece is \(V\). A finite graded \(V\)-module with \(V\) in degree zero has bounded degree support. Thus the positive ideal of the quotient by \(\mathbf s\) is nilpotent, proving uniqueness of the prime over \((p,\mathbf s)\).
* Completion at that maximal ideal agrees with the stated tensor by finiteness, uniqueness of the prime and equivalence of the two adic topologies. Excellence gives a normal local completion and hence a domain. Flatness of completion preserves the injection from the regular base. This gives dimension four, characteristic zero and residue field \(\overline{\mathbb F}_p\).
* The map \(V[[\mathbf s]]\to\mathbb C[[\mathbf s]]\) acts coefficientwise and is injective. The scalar-extension computation uses finite algebra base change and \(p\) becoming invertible. It never interchanges arbitrary completed tensor products. The complex section ring has only the irrelevant maximal ideal over \((\mathbf s)\), by the same bounded-degree argument. Its completion is a normal local domain by excellence. Thus the receiving algebra is exactly the cone completion, independent of which finite triple was used there.

The resulting implication holds for every prime, including primes of bad reduction. The outstanding finite-window \(H^1\) issue concerns the antecedent of the conditional theorem alone.
