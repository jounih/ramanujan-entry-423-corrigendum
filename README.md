# An exact evaluation for Ramanujan's Entry 4.2.3 and a correction to its asymptotic analysis

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24988178.svg)](https://doi.org/10.5281/zenodo.24988178)

**Author:** Jouni Helminen (`jouni@helminen.co`)  
**Preprint PDF (3 pages):** [`main.pdf`](main.pdf)  
**Zenodo Archive (v1.0.0):** [10.5281/zenodo.24988178](https://zenodo.org/records/24988178) (Concept DOI: `10.5281/zenodo.24988177`)

## Summary

At the parameters $\varepsilon = 1, \lambda = 1/2$ used in the published objection to Ramanujan's Entry 4.2.3 (Andrews and Berndt, *Ramanujan's Lost Notebook, Part IV*, Chapter 4, §4.4), we show in closed form that both sides equal $e^a \operatorname{erf}(\sqrt{a})$ identically for every $a > 0$, identify the exact $3/(8 a^{3/2})$ remainder omitted in Eq. (4.4.3), and give a short, complete Laplace-transform and Cauchy-contour proof of Entry 4.2.3 throughout its full range $0 < \varepsilon \le 1$, $0 \le \lambda < \varepsilon$, $a > 0$.

## Reproducibility

To rebuild `main.pdf` from LaTeX source:

```bash
pdflatex main && bibtex main && pdflatex main && pdflatex main
```

## AI-Assistance Disclosure

AI-assisted symbolic checking, numerical verification, and drafting tools were used during preparation; all mathematical proofs, formalizations, citations, and numerical outputs were independently audited and verified by the author.

## License

The manuscript (`main.tex`, `main.pdf`) is distributed under **CC-BY-4.0** (matching the Zenodo archive). Code and formalization scripts, where included, are released under the [MIT License](LICENSE).
