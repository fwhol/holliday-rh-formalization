# holliday-rh-formalization
Teamwork on formalized RH based on Holliday Double Convolution over Zeta function


[![Lean 4 Build](https://img.shields.io/badge/Lean%204-Passing-success)](#) [![Python Heuristics](https://img.shields.io/badge/Python-Active-blue)](#) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](#)

Welcome to the official formalization and computational verification repository for Frank W. Holliday's March 2026 manuscript: **"A Spectral-Theoretic Approach to the Riemann Hypothesis"**.

This cross-disciplinary project unites analytic number theorists, Lean 4 formal verification engineers, and AI specialists. Our mission is to translate the manuscript's functional analysis and complex limit interchanges into machine-verifiable truth, systematically addressing the open gaps identified in Chapter 6 of the text.

---

## 🔬 Project Overview

The Holliday framework constructs a symmetrized convolution operator $T_J$ on the multiplicative Hilbert space $L^2((0,\infty), dx/x)$. By utilizing the multiplier $\Phi(s) = \zeta(s)^2 + \zeta(1-s)^2$, the operator natively encodes the functional equation of the Riemann zeta function. The core argument proposes that any non-trivial zero strictly off the critical line would generate a non-vanishing imaginary contribution to the operator's regularized trace, contradicting the fundamental vanishing of that imaginary part.

This repository tests that framework through two distinct computational lenses:
1. **Heuristic Falsification (Python/mpmath):** High-precision evolutionary searches of the complex plane to find counter-examples.
2. **Formal Verification (Lean 4 / Mathlib):** Strict, compiler-verified proofs of measure-theoretic bounds and operator extensions.

---

## 🎯 Core Milestones & Active Phases

### Phase 1: The Laplace Pole Falsification Search (Active)
* **Objective:** Test the framework's assumption that the Laplace poles $\lambda_j$ are generically distinct.
* **Method:** A high-precision `mpmath` evolutionary algorithm hunting for hypothetical zeros $\rho_1$ and $\rho_2$ where the residues cancel out.
* **Stack:** Python 3.12, `mpmath`.

### Phase 2: Formalizing the $\epsilon$-Expansion (Pending)
* **Objective:** Strictly justify the Dominated Convergence Theorem required to interchange the infinite sum and integral in the trace formula.
* **Method:** Seeding Lean 4 with known zero-density estimates (e.g., Ingham's bounds) to formally deduce that the heat-kernel's exponential decay dominates polynomial zero growth.
* **Stack:** Lean 4, Mathlib (Measure Theory).

### Phase 3: Measure-Theoretic Trace Equality (Pending)
* **Objective:** Prove the absolute integrability of the continuous heat-kernel over the infinite domain.
* **Method:** Formalizing the Haar measure on the half-line in Lean 4 to ensure boundary integrals do not diverge, upgrading the formal Mellin-Parseval invocation to strict measure theory.
* **Stack:** Lean 4, Mathlib.

### Phase 4: Rectifying the Operator Domain (Pending)
* **Objective:** Bypass the manuscript's mathematically invalid invocation of the Friedrichs extension (since $T_J$ is not semi-bounded).
* **Method:** Using Lean 4 to formally prove essential self-adjointness via the vanishing of deficiency indices, securing the unique self-adjoint closure.
* **Stack:** Lean 4, Mathlib (Unbounded Operators).

---

## 📂 Repository Architecture

* `/manuscript/` - Source files and PDFs of the original Holliday framework.
* `/python_heuristics/` - Arbitrary-precision Python scripts for complex plane evolutionary searches (Phase 1).
* `/lean4_workspace/` - The core formal verification environment. All `.lean` files proving measure theory and functional analysis reside here.
* `/.github/workflows/` - CI/CD pipelines enforcing our strict mathematical review policies.

---

## 🚀 Getting Started

We support a hybrid workflow designed for mobile/iPadOS development and high-performance cloud compilation.

### For Python Heuristics (Local / iPadOS)
You can run the Phase 1 search entirely offline:
1. Clone the repository locally (e.g., using `a-Shell` on iPadOS).
2. Navigate to the Python directory: `cd python_heuristics`
3. Install dependencies: `pip install -r requirements.txt`
4. Execute the search: `python pole_collision_search.py`

### For Lean 4 Formalization (Cloud / Codespaces)
Due to compiler constraints, Lean 4 development is handled via GitHub Codespaces:
1. Click the **"<> Code"** button at the top of this repository.
2. Launch a **Codespace** on the `main` branch.
3. Open the VS Code terminal in your browser and ensure the toolchain is active: `lake build`

---

## 🤝 Contribution Guidelines

This project merges abstract mathematics with strict software engineering. Please review `CONTRIBUTING.md` before submitting a Pull Request.
* **Zero "Sorry" Policy:** No Lean 4 code containing `sorry` macros will be accepted into the `main` branch.
* **CI/CD Enforcement:** All Lean 4 Pull Requests are automatically compiled by GitHub Actions. If the math doesn't compile, the PR cannot be merged.
* **Dual Review:** Functional analysis modifications require approval from both a Formal Verification Engineer and an Analytic Number Theorist.

**Project Lead:** Mathematical Peer Review Group
