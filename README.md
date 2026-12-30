# Disproof of Chares's Conjecture on the 3-Dimensional p-Norm Cone

This repository contains an analytic disproof, a Lean 4 formalisation of it, and an interval-arithmetic certification refuting Chares's conjecture on the 3-dimensional p-norm cone P_{p,2}, as stated in Section 4.1 of Vitali Pirau and Roland Hildebrand, "Improving the lower bound on the barrier parameter" (arXiv:2612.13010v1).

## Main Result

Chares's conjecture is false for every p in (1, inf) \ {2}. The scaled universal barrier kappa(p) U_p, where kappa(p) = p / (2p - 1) for 1 < p <= 2 and kappa(p) = p / (p + 1) for 2 <= p < inf, fails the self-concordance inequality

    D^3 F(w)[h, h, h] <= 2 (D^2 F(w)[h, h])^{3/2}

strictly in the interior of P_{p,2} for every p != 2.

In null coordinates along the slice x_2 = 0, PROOF.md decomposes the 1D integral representation into an exact power term A_p s^{-a} plus a perturbation H_p(s) with a strictly signed kernel difference Delta_q(w). Dominated convergence and asymptotic expansion yield R_p^+(s) > kappa(p) for all sufficiently small s > 0 when 2 < p < inf, and for all sufficiently large S > 1 when 1 < p < 2.

In addition, verify_chares.py uses rigorous interval arithmetic (mpmath.iv, 50 digits) to certify the explicit rational counterexample p = 3/2, w = (5, 4, 0), h = (1, 1, 0), where R_{3/2}(w, h) - 3/4 >= +0.001467935145 > 0.

## Lean 4 formalisation

Lean 4 with Mathlib checks that for every real p with 1 < p < infinity and p != 2, the function kappa(p) U_p on the cone {(t,x1,x2) : t >= (|x1|^p + |x2|^p)^(1/p)}, with U_p = log volume of {z in the dual cone : <z,w> <= 1} and kappa(p) = p/(2p-1) for p <= 2 and p/(p+1) for p > 2, violates the self-concordance inequality D^3F[h,h,h] <= 2 (D^2F[h,h])^(3/2) at an interior point; this refutes Chares's conjecture as stated in Pirau and Hildebrand, arXiv:2612.13010v1, Section 4.1, for all those p.

Not formalised: that the log volume differs from the logarithm of the characteristic function (the barrier in Chares's thesis) by the constant log 6, which is checked on paper only and drops out of all derivatives; p = 1 (part of the thesis's range), p = 2 and p = infinity; the barrier property at the boundary; an explicit counterexample point; the interval certificate at p = 3/2; Theorem 2 of the paper (the lower bound); the closed form of A_p and the asymptotic expansions of PROOF.md. The comparison of the printed conjecture with the Lean statement is a reading, not a Lean fact. The result concerns this barrier, not whether some other barrier attains the same parameter.

The file uses only the axioms propext, Classical.choice and Quot.sound. To check it, run `lake env lean Pirau.lean` in a Lean 4.36.0 project with Mathlib.

## Contents

- Pirau.lean: the Lean 4 formalisation.
- STATEMENT.md: the formal definitions and statements, and what is not formalised.

- PROOF.md: full analytic disproof for all p in (1, inf) \ {2}, explicit interval-certified example, and numerical checks.
- GATE.md: independent audit against the LaTeX source of arXiv:2612.13010v1 and independent 2D quadrature verification (verdict: PASS).
- verify_chares.py: interval-arithmetic (mpmath.iv) certification script.
- verify_independent.py: independent 50-digit mpmath check comparing 4th-order central finite differences against analytic moments.
- CITATION.cff: citation metadata.
- .zenodo.json: Zenodo archive metadata.
- LICENSE: Apache License, Version 2.0.
- SHA256SUMS.txt: SHA-256 checksums for repository files.

## Verification

Both Python scripts require mpmath:

    python3 verify_chares.py
    python3 verify_independent.py

Verify file integrity:

    shasum -a 256 -c SHA256SUMS.txt

## Source Paper

Vitali Pirau and Roland Hildebrand, "Improving the lower bound on the barrier parameter", arXiv:2612.13010v1 (math.OC, submitted 8 December 2026).

## Author and License

Author: Sebastian Sonntag, Tampere University.
License: Apache-2.0. See LICENSE for full terms.
