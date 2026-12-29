# Independent Gate Review: Disproof of Chares's Conjecture on the 3D p-Norm Cone

Target: pirau-hildebrand-chares-3d-p-norm-cone-barrier
Source: Vitali Pirau and Roland Hildebrand, "Improving the lower bound on the barrier parameter", arXiv:2612.13010v1 (math.OC, 8 Dec 2026), Theorem 2 (eq. (12), p. 12) and Section 4.1 (p. 14).
Reviewed artifacts:
- swarm6/pirau-chares/REPORT.md (sha256: 646bbb64d7ef5d561530259c0c2b7d810e622696f9be926ab0b0ef3bb875e4c0)
- swarm6/pirau-chares/verify_chares.py (sha256: 736d252c25723ba5873bbd4b40e425a5b60d9eaa492b25c5ef50376b0e76fc8b)
- swarm6/pirau-chares/verify_independent.py (sha256: 83a35627c19083f58ca5276f8256078f23eab1086e734e359b1be8a2c81337d3)
- swarm6/pirau-chares/scan.py (sha256: 6ec49c578efec95f27a28721a62ad376526d10d5b7f25b13320637afb3b65ba6)

Verdict: PASS

## 1. Source Verification (arXiv:2612.13010v1)

The LaTeX source of arXiv:2612.13010v1 (LowerBound.tex) was downloaded into temporary storage, inspected verbatim, and deleted after review.

1. Self-concordance definition (LowerBound.tex lines 54-60):
   F'''(x)[h,h,h] <= 2 (F''(x)[h,h])^{3/2} for all h in the tangent space at x, with barrier property lim_{x -> dK} F(x) = +inf and logarithmic homogeneity F(alpha x) = -nu log(alpha) + F(x). Replacing h by -h gives (F'''[h,h,h])^2 / (4 (F''[h,h])^3) <= 1. For F = kappa(p) U_p with kappa(p) > 0, this is equivalent to R_p(w, h) <= kappa(p), where R_p = (D^3 U_p[h,h,h])^2 / (4 (D^2 U_p[h,h])^3). Exact match with REPORT.md.

2. Theorem 2 (LowerBound.tex lines 645-658):
   Every nu-logarithmically homogeneous self-concordant barrier on P_{p,d} = {(t, x) in R x R^d : t >= ||x||_p} satisfies nu >= b_p := 3/(1 + c_p) = max{3p/(p+1), 3p/(2p-1)}, where c_p = min{p^{-1}, 1 - p^{-1}}. Exact match with REPORT.md.

3. Chares's conjecture (LowerBound.tex lines 748-767):
   The quote in REPORT.md matches LowerBound.tex verbatim. Chares proposed kappa(p) U_p with kappa(p) = p/(2p-1) for 1 < p <= 2 and kappa(p) = p/(p+1) for 2 <= p < inf, where U_p is the unscaled universal barrier of P_{p,2} with U_p(lambda t, lambda x) = U_p(t, x) - 3 log(lambda).

4. Literature check:
   Chares (2009) introduced generalized power cones and p-norm cone barriers in his UCLouvain PhD thesis. A separate recent paper refuted Chares's conjecture for the 3-dimensional power cone, which is a distinct cone from P_{p,2}. arXiv:2612.13010v1 (8 Dec 2026) states Chares's conjecture on P_{p,2} as open and matching its lower bound in Theorem 2. No prior disproof of the universal barrier scaling kappa(p) U_p on P_{p,2} was found.

## 2. Independent Verification of Numerical Scripts and 2D Integral

Both verification scripts were executed independently:

1. verify_chares.py (mpmath.iv, 50 digits, 2nd-order interval jet midpoint rule with exact 2nd-derivative error term (h^3 / 24) f''([a,b]) and rigorous closed-form tail bounds):
   - p = 3/2 (q = 3), w = (5, 4, 0), h = (1, 1, 0), kappa = 3/4:
     D2 in [0.0680976410687, 0.0681320820706]
     D3 in [-0.0308887833384, -0.0308327821257]
     R  in [0.75146793514537, 0.75534508824955]
     R - kappa >= +0.001467935145 > 0 (CERTIFIED VIOLATION).
   - Note: at p = 3 and p = 4 with n_left = 2400, verify_chares.py prints INCONCLUSIVE (intervals straddle kappa). REPORT.md honestly claims interval certification only for p = 3/2.
   - Audit of verify_chares.py math: the Jacobian, jet formulas, midpoint constant 1/24, left tail bound (1 - eps_0^q)^{1/q} <= w <= 1, and right tail bound 0 <= 1 - u^q <= q(1 - u) <= q eps_1 (valid by convexity of u^q for q > 1) are all correct. On [eps_0, 1 - eps_1], Bp >= 1 + eps_0 > 0 and Bm >= eps_1 > 0, so jet_pow avoids zero.

2. verify_independent.py (50-digit mpmath, finite differences vs analytic moments):
   - Executed cleanly with exit code 0.
   - p = 2 sanity check gives R = 2/3 to 1.6e-13.
   - p = 3, 3/2, 4 all match FD vs AN to better than 2e-13.

3. Independent 2D quadrature check (mpmath, 40 digits, 4th-order central FD with eps = 1e-6):
   Directly integrating U_{3/2}(t, x_1, x_2) = log int_{B_3^2} (t + u_1 x_1 + u_2 x_2)^{-3} du_1 du_2 without the 1D reduction at w = (5, 4, 0), h = (1, 1, 0) yields:
   - D2 = 0.0681147997613111
   - D3 = -0.0308607725576005
   - R  = 0.753406119799307
   - R - 3/4 = +0.00340611979931
   All three values agree with the 1D null-coordinate integral to 15 digits and lie strictly inside the certified interval from verify_chares.py.

## 3. Line-by-Line Audit of the General Proof (All p in (1, inf) \ {2})

1. Step 1 (Dual cone, Jacobian, 1D reduction):
   The dual of P_{p,2} is P_{q,2} with 1/p + 1/q = 1. Setting y = s u with u in B_q^2 and 0 <= s <= 1/(t + <u, x>) gives Jacobian s^2 and integral (1/3) int_{B_q^2} (t + <u, x>)^{-3} du (differing from the Laplace-transform universal barrier log int_{K^*} e^{-<y,w>} dy by the additive constant log(6), which drops out of all derivatives). At x_2 = 0, integrating out u_2 and setting w = (1 + u_1)/2, a = t + x_1, b = t - x_1 gives I_p(a, b) = int_0^1 f_q(w) (w a + (1 - w) b)^{-3} dw with alpha = 1/q = 1 - 1/p in (0, 1) and f_q(w) = (1 - |2w - 1|^q)^alpha. Symmetry I_p(a, b) = I_p(b, a) and homogeneity I_p(a, b) = a^{-3} G_p(b/a) = b^{-3} G_p(a/b) hold. Directions h = (-1, 1, 0) (varying b at fixed a = 1) and h = (1, 1, 0) (varying a at fixed b = 1) match up to nonzero scalar factors +/- 1/2, which leave R_p invariant. Correct.

2. Step 2 (Comparison kernel g_q):
   For g_q(w) = (2q)^alpha w^alpha (1 - w)^{1 - alpha}, the substitution t = w/(1 - w) cancels all powers of (1 + t) (-1 + 3 - 2 = 0) and gives A_p s^{-a} with A_p = (2q)^alpha B(alpha + 1, 2 - alpha) > 0 and a = 2 - alpha = 1 + 1/p in (1, 2). Numerical check at s = 0.2 agrees to 2.6e-41 (p = 3) and 1.7e-41 (p = 3/2). At p = 2, f_2(w) = 2 sqrt(w(1 - w)) = g_2(w) identically. Correct.

3. Step 3 (Strict sign of Delta_q on (0, 1)):
   h_q(w) = f_q(w)^q - g_q(w)^q = 1 - |2w - 1|^q - 2q w (1 - w)^{q - 1}.
   - On (0, 1/2), h_q(0) = 0 and h_q'(w) = 2q (1 - w)^{q - 1} [(1 - z)^{q - 1} - (1 - (q - 1) z)] with z = w/(1 - w) in (0, 1). Strict convexity of (1 - z)^{q - 1} for q > 2 (1 < p < 2) gives h_q'(w) > 0 and h_q(w) > 0 on (0, 1/2]; strict concavity for 1 < q < 2 (2 < p < inf) gives h_q'(w) < 0 and h_q(w) < 0 on (0, 1/2].
   - On (1/2, 1), putting y = 1 - w in (0, 1/2) gives h_q(w) - h_q(y) = 2q y (1 - y) [(1 - y)^{q - 2} - y^{q - 2}]. Since 1 - y > y > 0, this has the same strict sign as q - 2, matching h_q(y).
   Thus Delta_q(w) > 0 on (0, 1) for 1 < p < 2 and Delta_q(w) < 0 on (0, 1) for 2 < p < inf. Correct.

4. Step 4 (Asymptotics and dominated convergence):
   As w -> 0^+, 1 - (1 - 2w)^q = 2q w (1 - (q - 1) w + O(w^2)), and alpha(q - 1) = 1 - alpha = 1/p, so both the w^alpha and w^{alpha + 1} terms of f_q and g_q cancel. Thus Delta_q(w) = O(w^{alpha + 2}) as w -> 0^+, and Delta_q is continuous and bounded on [0, 1]. Hence |Delta_q(w)| / w^3 = O(w^{alpha - 1}) is in L^1(0, 1) since alpha > 0.
   Since (w + s(1 - w))^{-3} <= w^{-3} and 0 <= s(1 - w)/(w + s(1 - w)) <= 1 for all s > 0 and w in (0, 1), dominated convergence rigorously yields lim_{s -> 0^+} H_p(s) = B_p = int_0^1 Delta_q(w) w^{-3} dw (finite, strictly positive for 1 < p < 2, strictly negative for 2 < p < inf) and lim_{s -> 0^+} s^k H_p^{(k)}(s) = 0 for all k >= 1. Differentiation under the integral sign for fixed s > 0 is justified by the integrable bound s_0^{-k} |Delta_q(w)| / w^3 on s >= s_0 > 0. Correct.

5. Step 5 (Asymptotic violation of R_p^+ <= kappa(p)):
   With eps_p = B_p / A_p, a = 1 + 1/p in (1, 2), b = 2 - 1/p in (1, 2) (note a + b = 3):
   - For 2 < p < inf (s -> 0^+): s^k r^{(k)}(s) = a(a - 1)...(a - k + 1) eps_p s^a + o(s^a). Since a > 1, s^{2a} = o(s^a). Re-derivation gives s^2 phi''(s) = a(1 + (a - 1) eps_p s^a + o(s^a)) and s^3 phi'''(s) = -2a(1 - ((a - 1)(a - 2)/2) eps_p s^a + o(s^a)), yielding R_p^+(s) = (1/a)(1 - (a^2 - 1) eps_p s^a + o(s^a)). Here 1/a = p/(p + 1) = kappa(p), a^2 - 1 > 0, and eps_p < 0, so R_p^+(s) > kappa(p) for all sufficiently small s > 0.
     Independent numerical check at p = 3: A_p = 0.8384121591, B_p = -0.4232475606, eps_p = -0.504820399; ratio (R_num - 1/a)/(R_asy - 1/a) is 0.7408 at s = 0.01 and 0.9395 at s = 0.001.
   - For 1 < p < 2 (S -> +inf): using G_p(S) = S^{-3} G_p(1/S), a - 3 = -b, and the Euler operator identity S d/dS = -s d/ds (with s = 1/S), Step 4 implies S^j (d/dS)^j H_p(1/S) -> 0 for all j >= 1. Re-derivation gives S^2 psi''(S) = b(1 + (a(a + 1)/b) eps_p S^{-a} + o(S^{-a})) and S^3 psi'''(S) = -2b(1 + (a(a + 1)(a + 2)/(2b)) eps_p S^{-a} + o(S^{-a})), yielding R_p^+(S) = (1/b)(1 + (a(a^2 - 1)/b) eps_p S^{-a} + o(S^{-a})). Here 1/b = p/(2p - 1) = kappa(p), a(a^2 - 1)/b > 0, and eps_p > 0, so R_p^+(S) > kappa(p) for all sufficiently large S > 1.
     Independent numerical check at p = 3/2: A_p = 0.7324204836, B_p = +0.9263382193, eps_p = +1.264762852; ratio (R_num - 1/b)/(R_asy - 1/b) is 0.4911 at S = 100 and 0.7540 at S = 1000.
   Correct.

## 4. Scope Note

This proof refutes Chares's conjecture that the scaled universal barrier kappa(p) U_p is self-concordant on P_{p,2} for every p in (1, inf) \ {2}. As REPORT.md states, it does not determine whether some other barrier (or a larger multiple of U_p) achieves the Theorem 2 lower bound b_p = 3 kappa(p).
