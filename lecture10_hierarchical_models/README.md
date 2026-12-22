# Lecture 10 · Hierarchical Models

📄 **[Handwritten notes](lecture10_hierarchical_models.pdf)** (14 pages)  
📝 **[Typeset version (LaTeX)](lecture10_hierarchical_models_typeset.pdf)** (6 pages, [source](latex/lecture10_hierarchical_models_typeset.tex))

## Outline

- Grouped data: complete pooling, no pooling and partial pooling
- Hyperparameters and the joint distribution p(φ, θ, y)
- Plate diagrams
- A two-level example with group-specific intercepts and slopes
- The eight-schools example (SAT coaching)
- Model selection: marginal likelihood and leave-one-out predictive density from the full posterior

## Code

| Notebook | What it does |
|---|---|
| [`hierarchical_model`](code/hierarchical_model.ipynb) | The eight-schools model in PyMC with a non-centred parametrization: MCMC samples compared with an ADVI approximation. |

---

← [Lecture 9: Variational Inference](../lecture09_variational_inference) · [Course map](../README.md#course-map) · [Lecture 11: Probabilistic Graphical Models](../lecture11_pgms) →
