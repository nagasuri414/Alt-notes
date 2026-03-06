# ALT Notes — Algorithmic Learning Theory

These 6 PDF files are handwritten lecture notes covering **Algorithmic Learning Theory (ALT)**, a branch of theoretical computer science and machine learning. Below is a summary of each note.

---

## Note 1 — `ALT-SHARE_260222_162246-processed.pdf` (12 pages)
**Topic: Introduction to PAC Learning**

This note introduces the **PAC (Probably Approximately Correct)** learning framework, which is the foundation of the course.

Key concepts covered:
- **Concept class C and hypothesis class H**: A concept `c ∈ C` is the unknown target function to be learned; the learner outputs a hypothesis `h ∈ H`.
- **Error and Confidence parameters**: `ε` (epsilon) controls how accurate the hypothesis must be; `δ` (delta) controls the probability of failure.
- **PAC Learnable**: A concept class C is PAC learnable if there exists an algorithm that, for any distribution D and any target concept `c ∈ C`, outputs `h` with `err(c, h, D) ≤ ε` with probability `≥ 1 − δ`, using a polynomial number of examples.
- **First Algorithm**: Compute the tightest axis-aligned rectangle containing all positive training points.
- **Sample size**: The number of training examples required as a function of `ε` and `δ`.
- **Polynomial-time learnability** and course content overview:
  - PAC model for regression / other kernels
  - Learnability and VC-dimension
  - PAC learning of Boolean functions (DNF, Decision Trees)

---

## Note 2 — `ALT-SHARE_260222_162246-processed 2.pdf` (12 pages)
**Topic: k-CNF, k-DNF, Computational Complexity, and Randomized Algorithms**

This note connects learning theory with computational complexity.

Key concepts covered:
- **k-CNF**: A conjunction of clauses, each clause being a disjunction of at most k literals.  
  Example (k=3): `(x₁ ∨ x₂ ∨ x₃) ∧ (x₂ ∨ x₄ ∨ ¬x₃) ∧ …`
- **k-DNF**: A disjunction of terms, each term being a conjunction of at most k literals.
- **2-Term DNF** and **3-Term DNF** — PAC learnability analysis.
- **3-SAT**: Given a 3-CNF formula, decide if there is a satisfying assignment — NP-complete.
- **NP-Hard and NP-Complete** problems, Cook's theorem.
- **Reductions**: Showing that learning certain classes is NP-hard by reduction from known NP-hard problems.
- **Randomized Algorithms**: Algorithms that make random choices; class RP (Randomized Polynomial time).
- **Key result**: 3-Term DNF is PAC learnable only if NP = RP — connecting hardness of learning to complexity theory.

---

## Note 3 — `ALT-SHARE_260222_162246-processed 3.pdf` (12 pages)
**Topic: VC Dimension, Shattering, and Agnostic PAC Learning**

This note dives into the combinatorial characterization of learnability.

Key concepts covered:
- **Agnostic PAC learning**: A generalization of PAC learning where the target concept may not belong to the hypothesis class; the goal is to compete with the best hypothesis in H.
- **Bad hypothesis**: `h` is "bad" if `err(c, h, D) > ε`; a key concern is bounding the probability that a bad hypothesis is consistent with the training sample.
- **VC (Vapnik-Chervonenkis) Dimension**:
  - A set `S ⊆ X` is **shattered** by concept class C if for every subset `T ⊆ S`, there exists a concept `c ∈ C` that agrees with T on positive examples and its complement on negatives.
  - `VCdim(C)` = size of the largest set that can be shattered by C.
- **Shattering examples**: Half-spaces in R² have VC-dimension 3.
- **Empirical Risk Minimization (ERM)**: Choose the hypothesis `h ∈ H` that minimizes training error.
- **ε-representative sample**: A sample S such that for all `h ∈ H`, `|L_D(h) − L_S(h)| ≤ ε/2`, ensuring ERM finds a near-optimal hypothesis.
- **Occam's Razor for Agnostic PAC Learning**: Simpler hypotheses that fit the data well generalize better.
- **Growth function / dichotomies**: `Π_C(S)` counts how many distinct labelings C induces on S.

---

## Note 4 — `ALT-SHARE_260222_162246-processed 4.pdf` (13 pages)
**Topic: Symmetrization, Chernoff Bounds, VC Theory, and Boosting**

This note gives the full proof machinery behind VC-based generalization bounds.

Key concepts covered:
- **Symmetrization (Ghost Sample) technique**: To bound the probability over a single sample S, introduce a "ghost" sample S′ drawn from the same distribution. The event `A` (bad hypothesis exists) is related to `A'` (bad hypothesis on ghost sample). This is a standard proof technique.
- **Chernoff Bounds**: Tail inequalities for sums of independent Bernoulli random variables — used to show that if `err(h, D) > ε`, the probability that h is consistent with a random sample of size `m ≥ (1/ε) log(|H|/δ)` is small.
- **Union Bound**: Used to bound the probability that any hypothesis in H is simultaneously bad and consistent.
- **VC dimension bounds on sample complexity**: The number of examples needed for agnostic PAC learning scales as `O((VCdim(H) + log(1/δ)) / ε²)`.
- **Rademacher complexity**: Mentioned as a measure of hypothesis class complexity beyond VC dimension.
- **Weak learnability**: An algorithm is a weak learner if it produces a hypothesis with error `≤ 1/2 − γ` for some `γ > 0`.
- **Boosting**: Combining many weak learners (each slightly better than random) to produce a strong learner — theoretical basis of AdaBoost.

---

## Note 5 — `ALT_share_2_260305_151528-processed.pdf` (12 pages)
**Topic: Other Models of PAC Learning — Exact Learning, Membership & Equivalence Queries, and Learning DFAs**

This note covers variants of the PAC model where the learner can interact with oracles.

Key concepts covered:
- **2-Term DNF** PAC learning — revisited to show hardness under cryptographic assumptions.
- **Membership Query (MQ)**: The learner can query the oracle with any point `x` and learn `c(x)`.
- **Equivalence Query (EQ)**: The learner can propose a hypothesis `h`; if `h = c`, learning succeeds; otherwise the oracle returns a counterexample.
- **Exact learning with MQ + EQ**: Framework where a concept can be learned exactly (not just approximately) in polynomial time.
- **Monotone DNF**: A DNF formula with no negated variables. Learning Monotone 2-Term DNF using MQ + EQ.
- **Learning DFAs (Deterministic Finite Automata) / Regular Languages**:
  - **Myhill-Nerode theorem**: A language L is regular iff the equivalence relation `≡_L` (where `x ≡_L y` iff `∀z, xz ∈ L ↔ yz ∈ L`) has finite index (finitely many equivalence classes).
  - **Separable and Closed pairs `(Q, T)`**: Structural properties of state sets used in DFA learning algorithms.
  - **Angluin's L* Algorithm**: An algorithm for learning the minimal DFA of a regular language using membership and equivalence queries in polynomial time.

---

## Note 6 — `ALT_share_2_260305_151528-processed 2.pdf` (11 pages)
**Topic: Learning Boolean Functions — Fourier Analysis, Decision Trees, and Mistake-Bounded Learning**

This note studies Boolean functions using algebraic and Fourier analytic tools.

Key concepts covered:
- **DFA learning continued**: Lemmas on separability and closedness used in the proof of correctness of L* algorithm.
  - *Lemma 1*: If `(Q, T)` is separable, then `|Q| ≤ |L|` (number of states ≤ number of equivalence classes).
  - *Lemma 2 & 3*: Structural lemmas used to build the minimal DFA step by step.
- **Learning Boolean Functions**:
  - **Fourier Representation**: Boolean functions `f: {0,1}^n → {0,1}` can be represented as multilinear polynomials over the field GF(2) — this is the Fourier/Walsh-Hadamard representation.
  - **B_n (Boolean functions)** form a vector space over GF(2); the parity functions `χ_S(x) = ∏_{i∈S} x_i` form an orthonormal basis.
  - Mapping `{0,1} → {+1, −1}` transforms B_n into F_n, a real vector space — enabling real Fourier analysis.
  - **Standard basis** for F_n: parity functions `χ_S`.
- **Decision Trees**:
  - A Decision Tree is a binary tree where internal nodes are labeled with variables and leaves are labeled 0 or 1.
  - Every Boolean function can be represented as a Decision Tree; DNF formulas correspond to special decision trees.
- **Mistake-Bounded Learning**: A learning model where the goal is to minimize the total number of mistakes an online learner makes before converging to the correct hypothesis.
- **k-CNF PAC learning**: Efficient PAC learning of k-CNF formulas using random examples.

---

## Summary

| # | File | Main Topic |
|---|------|-----------|
| 1 | `ALT-SHARE_260222_162246-processed.pdf` | Introduction to PAC Learning, concept/hypothesis classes, sample complexity |
| 2 | `ALT-SHARE_260222_162246-processed 2.pdf` | k-CNF/DNF, computational complexity, NP-hardness of learning, randomized algorithms |
| 3 | `ALT-SHARE_260222_162246-processed 3.pdf` | VC dimension, shattering, agnostic PAC learning, Empirical Risk Minimization |
| 4 | `ALT-SHARE_260222_162246-processed 4.pdf` | Symmetrization, Chernoff bounds, VC-based generalization bounds, weak learning & boosting |
| 5 | `ALT_share_2_260305_151528-processed.pdf` | Exact learning, membership/equivalence queries, learning DFAs (Angluin's L* algorithm) |
| 6 | `ALT_share_2_260305_151528-processed 2.pdf` | Fourier analysis of Boolean functions, decision trees, mistake-bounded learning |

These notes collectively provide a rigorous theoretical foundation for understanding **when and how** machine learning algorithms can efficiently learn from examples, both in the classical PAC model and in interactive query models.
