<div align="center">

# Tempered Fractional Black–Scholes

[![한국어](https://img.shields.io/badge/Language-한국어-555555)](./README_KOR.md)

**A diagnostic pricing framework for memory-tempering effects in option surfaces**

Cross-asset empirical evidence · Fractional calculus · Numerical PDEs

[![English paper](https://img.shields.io/badge/Paper-English-2563eb)](./paper_EN.pdf)
[![Korean paper](https://img.shields.io/badge/Paper-Korean-2563eb)](./paper_KOR.pdf)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](./notebooks/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](./notebooks/)

**Useong Jeong · June 2026**

</div>

## Overview

Can a time-nonlocal extension of the classical Black–Scholes model reduce pricing errors on unseen option strikes?

The research began with the Fractional Black–Scholes (FBS) model. Preliminary experiments revealed unstable fractional-order estimates and fluctuating pricing errors, particularly for short maturities. This motivated the introduction of exponential tempering, leading to the **Tempered Fractional Black–Scholes (TFBS)** model, which replaces the classical time derivative with a tempered Caputo fractional derivative. The model separates the shape of fractional memory from its rate of decay and evaluates whether this additional flexibility improves validation pricing accuracy.

Rather than proposing TFBS as a universal replacement for Black–Scholes, the study treats it as a **reduced-form diagnostic framework** for investigating maturity-dependent and asset-specific patterns in option surfaces.

## Papers

| Language | Full thesis | LaTeX source |
| :--- | :--- | :--- |
| English | [Read PDF](./paper_EN.pdf) | [Source](./LatexSources/main_EN.tex) |
| Korean | [국문 논문](./paper_KOR.pdf) | [Source](./LatexSources/main_KOR.tex) |

*If GitHub's PDF viewer fails to render a paper, download it and open it locally.*

## Mathematical framework

With time to maturity $\tau=T-t$, the classical Black–Scholes spatial operator is

$$
\mathcal{L}_{BS}C
=\frac{1}{2}\sigma^2 S^2 C_{SS}+(r-q)SC_S-rC.
$$

The three pricing frameworks differ in their time operators:

| Model | Time operator | Memory structure |
| :--- | :--- | :--- |
| BS | First-order derivative | Classical, local |
| FBS | Caputo fractional derivative | Power-law memory |
| TFBS | Tempered Caputo fractional derivative | Exponentially tempered power-law memory |

The TFBS memory kernel has the form

$$
K_{\alpha,\lambda}(t)=e^{-\lambda t}t^{-\alpha}.
$$

- $\alpha$: fractional order governing the shape of the memory kernel.
- $\lambda$: tempering parameter governing the exponential decay of memory.
- $\sigma$: volatility parameter.

Setting $\lambda=0$ recovers the untempered fractional kernel.

## Empirical methodology

The TFBS PDE is solved using an L1-type time discretization and spatial finite differences, yielding a tridiagonal linear system at each time step. Model performance is evaluated on held-out strikes rather than calibration errors.

| Asset universe | Tickers |
| :--- | :--- |
| Blue-chip equities | AAPL, MSFT, GOOGL, AMZN, JPM |
| High-attention / event-driven equities | TSLA, GME, DJT |
| Commodity-linked ETFs | GLD, USO |

| Maturity bucket | Days to expiry |
| :--- | :--- |
| Short | ≤ 30 |
| Medium | > 30 and ≤ 180 |
| Long | > 180 |

## Empirical results

Relative reduction in validation RMSE:

$$
\mathrm{Improvement}=100\left(1-\frac{\mathrm{RMSE}_{\mathrm{TFBS}}}{\mathrm{RMSE}_{\mathrm{BS}}}\right).
$$

Positive values favor TFBS; negative values favor Black–Scholes.

| Asset | Short | Medium | Long | All |
| :--- | ---: | ---: | ---: | ---: |
| AAPL | −145.9% | +9.2% | −30.4% | −13.2% |
| MSFT | +38.0% | −29.9% | −70.9% | −39.0% |
| GOOGL | +5.8% | −3.1% | +5.0% | −0.4% |
| AMZN | −71.3% | **+41.4%** | +8.8% | **+31.1%** |
| JPM | −160.5% | −13.3% | **+45.2%** | +19.8% |
| TSLA | −80.5% | +6.9% | +19.0% | +16.1% |
| GME | +17.2% | −53.0% | −35.5% | −43.1% |
| DJT | +30.3% | −18.8% | −40.3% | −6.0% |
| GLD | −615.6% | +4.2% | +2.1% | +1.9% |
| USO | −0.2% | +0.3% | −4.6% | −1.6% |

Source: Chapter 7 of the [English thesis](./paper_EN.pdf).

### Key findings

- **AMZN:** strong medium-maturity improvement.
- **JPM:** improvement concentrated in long-maturity options.
- **MSFT and GME:** additional model flexibility does not translate into better overall validation accuracy.
- **Overall:** performance is heterogeneous across assets and maturities.

Short-maturity results are especially sensitive to small samples (one expiry per asset in this experiment) and small benchmark RMSE values. Held-out-strike validation is not chronological out-of-sample forecasting, and lower pricing error alone does not establish the existence of genuine market memory.

### Research figures

| Figure | Description |
| :--- | :--- |
| [Cross-asset improvement heatmap](./LatexSources/figures/fig7_1_cross_asset_improvement_heatmap.pdf) | Relative validation RMSE by asset and maturity |
| [Medium-bucket improvement](./LatexSources/figures/fig7_2_medium_improvement.pdf) | Validation improvement for medium maturities |
| [Selected RMSE term structures](./LatexSources/figures/fig7_3_selected_rmse_term_structures.pdf) | Pricing performance across expiries |
| [Fractional order by asset](./LatexSources/figures/fig7_4a_alpha_by_asset.pdf) | Estimated fractional-order patterns |
| [Tempering parameter heatmap](./LatexSources/figures/fig7_4b_lambda_bucket_heatmap.pdf) | Estimated tempering patterns |

## Getting started

Clone the repository and install the listed dependencies.

```bash
git clone https://github.com/UseongJ/TFBS.git
cd TFBS
python -m pip install -r requirements.txt
```

Open [TFBS.ipynb](./notebooks/TFBS.ipynb) in a Jupyter-compatible environment from the repository root or notebook directory. The unified notebook includes the FBS special case (lambda = 0), an optional controlled FBS–TFBS comparison, the final live experiment, and the five thesis figure generators. By default it uses the [archived historical results](./results/archive/) to recreate the figures without downloading current market data. Live experiments are opt-in and save to a separate directory. The archive contains derived results at the precision displayed in the original notebook, not strike-level market quotes.

The original final notebook, including its execution outputs, is preserved in [Git history](https://github.com/UseongJ/TFBS/blob/48875c9c06f113c16fc7ff20b25f25cb1f75c5a4/notebooks/TFBSv2.ipynb).

## Repository structure

<!-- AUTO-GENERATED-FILE-TREE:START -->
```text
.
├── LatexSources/
│   ├── figures/
│   │   ├── fig7_1_cross_asset_improvement_heatmap.pdf
│   │   ├── fig7_1_improvement_heatmap.pdf
│   │   ├── fig7_2_medium_advantage.pdf
│   │   ├── fig7_2_medium_improvement.pdf
│   │   ├── fig7_3_rmse_term_structure_AAPL.pdf
│   │   ├── fig7_3_rmse_term_structure_MSFT.pdf
│   │   ├── fig7_3_selected_rmse_term_structures.pdf
│   │   ├── fig7_4a_alpha_by_asset.pdf
│   │   └── fig7_4b_lambda_bucket_heatmap.pdf
│   ├── main_EN.tex
│   └── main_KOR.tex
├── notebooks/
│   └── TFBS.ipynb
├── results/
│   └── archive/
│       ├── README.md
│       ├── asset_parameters.csv
│       ├── expiry_final.csv
│       └── summary_final.csv
├── paper_EN.pdf
├── paper_KOR.pdf
├── README.md
├── README_KOR.md
└── requirements.txt
```
<!-- AUTO-GENERATED-FILE-TREE:END -->


## Citation

If you reference this work, please cite:

```bibtex
@misc{jeong2026tfbs,
  author = {Jeong, Useong},
  title  = {The Tempered Fractional Black--Scholes Model as a
            Diagnostic Pricing Framework: Cross-Asset Evidence
            Across Option Maturities},
  year   = {2026},
  url    = {https://github.com/UseongJ/TFBS}
}
```
