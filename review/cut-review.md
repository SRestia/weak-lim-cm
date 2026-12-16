# Independent review of the upper-cut proof of the complex gap

I read the complete argument in the following versions, using the jet section through (2) in the earlier working notes. The SHA-256 fingerprints are given to distinguish the checked argument from the unsuccessful intermediate-cohomology approaches.

| File | SHA-256 |
|---|---|
| cut.tex | DB770ED95E77AC97EB50905FCB16E9518E84750FA49120C14E8EFC161AE5FE16 |
| sharp.tex | 95BCE5FEB154E2BB6135DA6600873E58A69FE30E4A55E9D929FC56AD237A219D |
| weak.tex | 1694EDDB83317A7B3E8ECEEA978DAD36150722CEEEA302906EBFCC032AEEAC02 |
| surface.tex | 32E1F03C9185001929F0D1774968F6D59B5F52DF5E4DCC098A8210266F1789B6 |

**Verdict.** I find no gap in this derivation of the strict Euler-defect bound over the completed complex section ring. In particular, there is no need to bound the first cohomology of the small-rank HN subquotients from (2), to lift any of their morphisms to split bundles, or to use the unproved degree-one factorization condition. The new argument compares spaces of sections at a single high twist after one HN truncation. Below I supply an independent reconstruction and explicit constants. The surface construction and arithmetic transfer have separate reviews. Here I take the numerical surface data and smoothness as inputs.

## 1. Scope and normalization

Write \(X=\mathbb P^2\), with hyperplane class \(h_X\). Let \(Y\) be smooth connected projective over \(\mathbb C\), \(H\) very ample,
\[
 K_Y\sim4H,\qquad H^2=d=1080,\qquad \chi(\mathcal O_Y)=1926.
\]
Projection by three sections without common zero gives a morphism \(f:Y\to X\). It has no positive-dimensional fibers since \(H=f^*h_X\) is ample. It is proper and quasi-finite, thus finite, and its image has dimension two so it is surjective. Its degree is \(d\), and finite flatness follows from the source being Cohen–Macaulay, the target being regular and the equality of dimensions. All slopes on \(Y\) use \(c_1\cdot H/(d\,\mathrm{rk})\). Ordinary plane slopes use \(c_1\cdot h_X/\mathrm{rk}\).

Slope statements below apply to torsion-free sheaves, including those singular in codimension two. For pullback from X, finite flatness and vector-bundle double duals over a smooth surface give torsion-freeness and allow one to ignore finite-support differences for slope computations. For pushforward the generic field extension and finiteness give torsion-freeness. The direct image of an exact sequence remains exact. The lower and upper HN cuts are understood to be saturated cuts, and an absent extreme is harmless.

## 2. High-slope bound on Y

Let \(W\) be torsion free semistable of rank \(r\) and slope at least 17. Put \(V=W(-4H)\) of slope \(t\ge13\), and \(h=h^1(W)\). Serre duality for coherent sheaves gives
\[
 H^1(W)^\vee\simeq\operatorname{Ext}^1(W,\omega_Y)
 =\operatorname{Ext}^1(V,\mathcal O_Y).
\]
One must use the full Ext group here, including any contribution from nonfree points. No identification of that group with \(H^1(V^\vee)\) is required. The extension by \(\mathcal O^h\) formed using a basis exists by additivity in the second argument. In the Hom long exact sequence its connecting map from \(\operatorname{Hom}(\mathcal O^h,\mathcal O)\) takes the coordinate projections to this basis. Since \(\operatorname{Hom}(V,\mathcal O)=0\), the extension E has \(\operatorname{Hom}(E,\mathcal O)=0\). Its slopes lie in \([0,t]\) by the extension and semistability of the extremes.

Take the quotient L with slopes below 1. If it has rank \(n>0\) and degree \(e=c_1(L)\cdot H\), the image of \(\mathcal O^h\to L\) is generated and has nonnegative degree. The cokernel of that entire image is a quotient of V. Writing \(a\) for the rank of the image and \(l=n-a\), its degree is at least \(dtl\): discard torsion for the slope bound, then restore its effective codimension-one cycle. Hence \(dtl\le e\). Selecting \(a\) independent columns at the generic point gives an injection \(\mathcal O^a\to L\). Write T for its cokernel, with no purity assumption. It has rank \(l\), degree e and \(\operatorname{ch}_2(T)=\operatorname{ch}_2(L)\).

The map \(\operatorname{Hom}(L,\mathcal O)\to\operatorname{Hom}(E,\mathcal O)\) is injective. Thus \(H^2(L(4H))=0\). From the sequence after twisting by \(4H\) we obtain \(h^2(T(4H))=0\) and a surjection onto \(H^2(\mathcal O(4H))^a\) from \(H^1(T(4H))\), giving \(h^1(T(4H))\ge a\). A section of H avoiding the finitely many associated points of T is a nonzerodivisor on T, including when T has dimension-one or dimension-zero torsion. Therefore
\[
 h^0(T(4H))\le h^0(T(5H))
 =h^0(L(5H))-a h^0(\mathcal O(5H))
\]
using Kodaira vanishing at \(K_Y+H\).

For I the generated subsheaf of \(L(5H)\), all sections of \(L(5H)\) belong to I and \(\mathcal O(5H)^a\subset I\). A general smooth connected member \(C\in|6H|\) avoids the nonfree points of I and is not contained in the degeneracy locus of the injection of those a columns. Their restriction is still injective as a sheaf map on the curve, and torsion in its quotient is permitted. Since \(I(-6H)\subset L(-H)\) has no sections, restriction of sections to I on C is injective. Also \(H^0(\mathcal O_Y(5H))\to H^0(\mathcal O_C(5H))\) is an isomorphism by \(H^0(\mathcal O_Y(-H))=H^1(\mathcal O_Y(-H))=0\), using duality and Kodaira vanishing for the latter. The quotient \(L(5H)/I\) has nonnegative degree since \(L(5H)\) has minimum slope at least 5. Consequently
\[
 \deg(I|_C/\mathcal O_C(5H)^a)\le6(e+5dl).
\]
The generated quotient on C has at most its rank plus its degree sections by choosing a generic frame and counting the length of the remaining torsion. This proves \(h^0(T(4H))\le l+6(e+5dl)\).

Riemann–Roch for T, including torsion, gives
\[
 \chi(T(4H))=l\chi(\mathcal O_Y)+2e+\operatorname{ch}_2(L).
\]
Here the quadratic term in \(4H\) cancels the contribution of \(K_Y=4H\). Combining the bounds gives
\[
 \operatorname{ch}_2(L)\le -n+(2-\chi(\mathcal O_Y))l+4e+30dl
 \le -n+(4+30/t)e\le -n+\tfrac t2 e.
\]
The last inequality holds already at \(t=13\) and improves thereafter. This computation also covers \(a=0\) and \(l=0\). For \(L=0\) the inequality holds without the construction.

For a remaining semistable factor of slope \(1\le x\le t\) and rank \(r_i\), Bogomolov and Hodge give \(\operatorname{ch}_2\le d r_i x^2/2\). The difference between \((t/2)e_i-r_i(1-x/t)\) and this last bound equals \(r_i(t-x)(d x/2-1/t)\ge0\). The estimate on L is at least as strong as this linear bound summed over its rank and degree. Adding all the estimates and using \(\mathrm{rk}\,E=r+h\), \(e(E)=drt\), gives
\[
 \operatorname{ch}_2(V)=\operatorname{ch}_2(E)\le \tfrac d2rt^2-h.
\]
Finally \(H^2(W)=0\) by its slope. Riemann–Roch for \(V(4H)\) now gives
\(h^0(W)\le r(\chi(\mathcal O_Y)+(d/2)(t+4)t)\), exactly the asserted estimate. This proof has no bound depending on a particular rank or discriminant.

## 3. Pushforward and the two section estimates

The characteristic-zero separable pullback statement used by the draft is justified for the finite map in question. Pass to the normalization of X in a Galois closure of the function field extension. A destabilizer on Y gives a destabilizing subspace after pullback to the cover. This assertion is checked in codimension one by taking saturated subsheaves, whose quotients are free over the relevant discrete valuation rings. Degrees scale by the projection formula for finite maps with the pulled-back polarization. The maximal destabilizer on the normal cover is unique, so its generic subspace is Galois invariant. It descends to a subspace over the function field of X. Pulling back its saturation from X agrees in codimension one with the original saturated destabilizer, because their generic subspaces agree and taking saturation over a discrete valuation ring is unique. This contradicts semistability on X. In particular the statement holds for non-locally-free plane HN factors. Finite duality, by the dualizing sheaf formula and finite flatness, gives \(f^!D=f^*D(7H)\) for a coherent D: the relative dualizing line bundle is \(\omega_Y\otimes f^*\omega_X^{-1}\).

If W has normalized slope x, the linear coefficient of \(\chi(W(kH))\) is \(d\,\mathrm{rk}_Y W(x-2)\). The corresponding coefficient of the Hilbert polynomial of \(f_*W\) on X is \(d\,\mathrm{rk}_Y W(y+3/2)\), giving ordinary plane slope \(y=x-7/2\). With \(P(z)=(z+1)(z+2)/2\),
\[
 dP(x-7/2+17)-\tfrac d2(x+17)(x+13)
 =\tfrac{1080}2(14.5\cdot15.5-17\cdot13)=2025.
\]
Subtracting \(\chi(\mathcal O_Y)=1926\) leaves 99. Every HN factor of a W with nonnegative minimum slope satisfies the sharp bound at twist 17. The pushforward of the filtration need not be a semistable filtration, but it has decreasing slopes and torsion-free quotients. Its polygon is dominated by the HN polygon with equal endpoints. At the vertices this follows from the maximal degree property of the HN polygon, and on the edges from concavity. Majorization therefore gives the inequality with the convex quadratic in exactly the upper-bound direction used in cut.tex.

On the plane, for a semistable sheaf of slope \(u\ge0\) and rank r, the generated part at twist \(-i\) has rank at most r and degree at most \(r(u-i)\) for \(i\le\lfloor u\rfloor\). If it has full rank, the same bound follows from effectivity of the degree of a torsion quotient. Taking a general line avoids its finite nonfree locus. The loss in global sections under the next negative twist is at most the number of sections of the generated part restricted to the line, since sections of the whole sheaf come from this part. Their restriction may have a kernel, which only improves the inequality. Summing the resulting bound \(r(1+u-i)\) gives \(r(P(u)-\rho(1+\rho)/2)\) for \(\rho=u-\lfloor u\rfloor\). This gives the claimed upper bound on every plane HN factor after twisting by 17 when its original slope is at least \(-17\).

## 4. Jet input and explicit rank losses

Let \(p\) denote the number of chosen homogeneous module generators, \(e_0\) the number of relation-error and product-error matrices together, and \(L=\binom{q+3}3\) with q as in the draft. For \(s=0\) the free-cover kernel is zero. Otherwise choose a minor of order minimal among the nonzero maximal minors of a generic basis of this kernel. Every other row is a combination of the chosen rows with coefficients in the valuation ring of total order. Total order on the power series ring is multiplicative because the associated graded ring is a domain. Thus projection onto the s rows preserves order, even in the presence of arbitrarily many module generators. The kernel truncated through degree q injects into s copies of the truncated ring. Taking coefficients of a basis yields a common span of dimension at most \(L^2s\).

Each error coefficient has image in this span, so taking common kernels and then preimages under the finitely many jet coefficients gives a choice of \(U'\subseteq U''\subseteq\mathbb C^m\) with
\[
 \delta=m-\dim U'\le(1+pL)e_0 L^3 s .
\]
Products and module relations hold to the required order on \(U''\). The coefficient formula on input n and output h uses order \(h-n+r\) for a relation of total degree r. In the two-step product it uses \(h-n+d_i+d_l\); the intermediate indices below \(-D\) are absent, and those above \(b+D\) cannot return to output \(\le b\). These bounds apply before any cancellation. Unit evaluation zero then forces the intermediate indices in \([-D,b]\) to vanish after summation. Consequently the kernel of full unit evaluation lies in \(Z_1\), contains \(Z_0\), and \(r(Z_1/Z_0)\le D\delta\). The inclusion of \(Z_0\) is in the pushforward of the S-span and follows directly from its definition. The section ring presentation sheafifies to S because the inverse images of the standard affine charts have coordinate rings the corresponding degree-zero localizations for this ample polarization.

The plane retraction onto \(F=\bigoplus_{j=0}^b\mathcal O_X(j)^{m-\delta}\) is literal. Its complement B satisfies
\[
 \mathrm{rk}\,B\le2Dm+(b+1)\delta,\qquad
 \mathrm{rk}\,B_{[0,b+1)}\le\alpha=(b+1+D)\delta.
\]
For the first inequality count the negative rows of unit evaluation, the nonnegative complementary rows, and the full kernel \(Z_1\) bound. For the second, \(B_{\ge0}\) maps trivially to the negative rows. The same kernel count applies after quotienting by \(Z_0\), which has minimum slope at least \(b+1\). There is no assumption on first cohomology, on the dimension of a free resolution of M, or on the sizes of the Betti numbers of the saturation quotient.

## 5. The cut and the uniform constant

Put \(t=\lfloor b/2\rfloor\), \(U=G_{\ge t}\), \(Q=G/U\). The projection formula and the two adjunctions imply
\[
  N_{\ge t}\subseteq f_*U\subseteq N_{\ge t-7},\qquad
 \mu_{\min}(N)\ge-7,\qquad N=f_*G.
\]
Indeed a semistable top factor of \(f_*Q\) maps by adjunction from its pullback into Q, so has slope strictly below t. A semistable final quotient of \(f_*U\) receives a map adjoint to a nonzero map from U into its pullback twisted by \(7H\), so has slope at least \(t-7\). Apply the latter statement also to G. The inclusions hold as sheaves by HN slope vanishing, with equality at \(t-7\) allowed on the upper side of the cut.

Write \(D_0=N_{[t-7,t)}\) to avoid collision with the jet cutoff D. The sequence \(0\to R\to D_0\to C\to0\) in the proof is exact with both extremes torsion-free, as R is a subsheaf of \(D_0\) and C a subsheaf of \(f_*Q\). R is a quotient of \(f_*U\) and C of \(D_0\), so both have all slopes in \([t-7,t)\). Consequently \(0\to C\to f_*Q\to N_{<t-7}\to0\) is a true HN cut. The first sequence need not be one. Its quadratic loss is bounded because the first-order Taylor terms of \(P(y+17)\) at \(y=t-7\) cancel by additivity of rank and degree. The remaining terms are half the squared deviations, all at most \(49/2\) per rank. Thus
\[
 \Phi(R)+\Phi(C)-\Phi(D_0)\le(49/2)\mathrm{rk}\,D_0 .
\]
The 7 split levels in \(D_0\) give their exact polynomial values in dimension of sections. The other summand has rank at most \(\alpha\), so costs at most \(P(b+18)\alpha\). Since \(\mathrm{rk}\,D_0\le7m+\alpha\), the bounds on R and the first exact sequence yield
\[
 h^0(C(17))\ge\Phi(C)-(49/2)(7m+\alpha)-P(b+18)\alpha .
\]

The split summand \(F_{<t-7}\) remains a summand of \(N/f_*U\), since \(f_*U\) lies in \(F_{\ge t-7}\oplus B_{\ge t-7}\). Its sections and those of C have independent images by the second sequence. This is the step that avoids any first-cohomology estimate of a boundary quotient. The negative levels of B have slopes in \([-7,0)\) and hence polynomial values at most \(P(17)=171\). The nonnegative levels below \(t-7\) have rank at most \(\alpha\). Combining with the pushforward gap for Q gives, with \(g=99/1080=11/120\),
\[
 g(t-7)(m-\delta)
 \le (343/2+342D)m + (49/2+2P(b+18))\alpha+171(b+1)\delta.
\]
The coefficient \(343/2=7\cdot49/2\) does not depend on b. For example \(b=10000(D+1)\) gives \(g(t-7)>343/2+342D\) and also satisfies the jet and slope restrictions. After this choice the displayed inequality and the explicit bound for \(\delta\) imply \(m\le C_b s\). One may add 1 to the final constant to include an empty list of error matrices. This is an actual linear gap and is incompatible with \(s=o(m)\).

## Scope of the verdict

The argument through the single cut proves the required complex bound for all finite modules, including torsion-free modules of depth one. To present the finished argument, retain the surface data, the jet construction and the finite pullback discussion through (2), followed by the high-slope section theorem and the single cut. The former sufficiency test (5), the proposed implication from degrees to first cohomology, and the old working abstract are not needed. The application to Hochster's mixed-characteristic problem still requires the arithmetic transfer, which is separate from this review.
