# Elad Hazan

I’m a professor of computer science at Princeton University and director of [Princeton AI Alignment + Safety](https://alignment.dais.princeton.edu/). I study how algorithms learn from experience and how to evaluate AI systems when people can no longer reliably judge their answers.

[Homepage](https://www.ehazan.com/) · [Publications](https://scholar.google.com/citations?user=LnhCGNMAAAAJ&hl=en) · [Research group](https://www.minregret.com/) · [Teaching](https://www.ehazan.com/teaching/)

## Selected projects

### [LeanRegret](https://github.com/eladhazan/LeanRegret)

LeanRegret is a Lean 4 library for optimization, online learning and control. It includes machine-checked proofs and exercise solutions from three books.

- [*Introduction to Online Convex Optimization*](https://www.ehazan.com/oco/)
- [*Optimization for Machine Learning*](https://www.ehazan.com/optml/)
- [*Introduction to Online Control*](https://www.ehazan.com/control/), with Karan Singh

[Search the proofs](https://www.ehazan.com/LeanRegret/) or [contribute a result](https://github.com/eladhazan/LeanRegret/blob/main/CONTRIBUTING.md).

### [SepaRank](https://www.ehazan.com/separank/)

How can we rank AI systems once they outgrow human benchmarks? In SepaRank, models take turns posing and solving challenges. A model earns points for posing questions that divide the other solvers. [Read the paper](https://arxiv.org/abs/2607.07040) · [Explore the experiments](https://www.ehazan.com/separank/#experiments)

### [AI Alignment via Incentives and Correction](https://arxiv.org/abs/2605.01643)

A solver proposes an answer and an auditor looks for mistakes. Penalizing the solver more heavily can give the auditor less reason to check. We use mechanism design to adapt both agents’ rewards during training.
