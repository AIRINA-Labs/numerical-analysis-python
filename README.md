# Numerical Analysis with Python — AIRINA Labs

A Quarto-based course site for **Numerical Analysis with Python**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/numerical-analysis-python/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/academic/analyse-numerique/>
- **Sister sites**: [TDA](https://airina-labs.github.io/tda/) · [Linear Algebra with Julia](https://airina-labs.github.io/linear-algebra-julia/) · [Machine Learning](https://airina-labs.github.io/machine-learning/) · [MLOps](https://airina-labs.github.io/mlops/)

## Structure

```
.
├── index.qmd
├── about.qmd
├── lectures/  # errors+conditioning · root finding · interpolation · integration · ODEs
├── labs/      # Three root-finders compared (bisection vs Newton vs secant, with timings)
├── resources.qmd
├── assets/styles.css      # NAP-teal + copper brand
├── _quarto.yml
└── .github/workflows/publish.yml   # Quarto + Python/NumPy/SciPy → gh-pages
```

## Local development

```bash
pip install quarto-cli numpy scipy matplotlib
quarto preview   # live reload
quarto render    # one-shot
```

## Licence

Content: CC BY 4.0 · Code: MIT

## Citation

```bibtex
@misc{airina2026napython,
  title        = {Numerical Analysis with Python},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/numerical-analysis-python/}}
}
```
