<div align="center">

# Tempered Fractional Black–Scholes

[![English](https://img.shields.io/badge/Language-English-555555)](./README.md)

**옵션 가격 표면의 기억 구조와 감쇠 효과를 분석하기 위한 진단적 가격결정 모형**

교차 자산 실증분석 · 분수 미적분학 · 편미분방정식 수치해석

[![English paper](https://img.shields.io/badge/Paper-English-2563eb)](./paper_EN.pdf)
[![Korean paper](https://img.shields.io/badge/Paper-Korean-2563eb)](./paper_KOR.pdf)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](./notebooks/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](./notebooks/)

**Useong Jeong · 2026년 6월**

</div>

## 연구 개요

고전적인 Black–Scholes 모형의 시간 비국소적 확장은 모수 추정에 사용하지 않은 행사가격에서 가격결정 오차를 줄일 수 있는가?

본 연구는 Fractional Black–Scholes(FBS) 모형에서 출발하였다. 초기 실험에서 특히 단기 옵션의 분수계 미분 차수 추정이 불안정하고 가격결정 오차가 크게 변동하는 문제가 관찰되었다. 이에 지수적 감쇠 항을 도입하여 고전적인 시간 미분을 Tempered Caputo 분수계 미분으로 대체하는 **Tempered Fractional Black–Scholes(TFBS)** 모형으로 확장하였다. 기억 커널의 형태와 감쇠 속도를 분리하고, 이러한 추가적인 유연성이 검증 가격결정 정확도를 향상시키는지 평가한다.

TFBS를 Black–Scholes의 보편적 대체재로 제안하기보다는 옵션 가격 표면의 만기별·자산별 특성을 분석하는 **축약형 진단 프레임워크**로 해석한다.

## 논문

| 언어 | 논문 전문 | LaTeX 원본 |
| :--- | :--- | :--- |
| 영어 | [영문 PDF](./paper_EN.pdf) | [원본](./LatexSources/main_EN.tex) |
| 한국어 | [국문 PDF](./paper_KOR.pdf) | [원본](./LatexSources/main_KOR.tex) |

*GitHub PDF 뷰어에서 논문이 표시되지 않으면 다운로드하여 열람할 수 있다.*

## 수학적 프레임워크

잔존만기 $\tau=T-t$에 대한 고전적인 Black–Scholes 공간 미분 연산자는 다음과 같다.

$$
\mathcal{L}_{BS}C
=\frac{1}{2}\sigma^2 S^2 C_{SS}+(r-q)SC_S-rC.
$$

| 모형 | 시간 미분 연산자 | 기억 구조 |
| :--- | :--- | :--- |
| BS | 1계 미분 | 고전적·국소적 |
| FBS | Caputo 분수계 미분 | 멱법칙 기억 |
| TFBS | Tempered Caputo 분수계 미분 | 지수적으로 감쇠되는 멱법칙 기억 |

TFBS의 기억 커널은 다음과 같다.

$$
K_{\alpha,\lambda}(t)=e^{-\lambda t}t^{-\alpha}.
$$

- $\alpha$: 기억 커널의 형태를 결정하는 분수계 미분 차수.
- $\lambda$: 기억의 지수적 감쇠 속도를 결정하는 tempering 모수.
- $\sigma$: 변동성 모수.

$\lambda=0$이면 감쇠 항이 없는 분수계 기억 커널로 환원된다.

## 실증분석 방법론

TFBS PDE는 시간 방향의 L1 유형 이산화와 공간 방향의 유한차분법으로 풀이하며, 각 시간 단계에서 삼중대각 선형연립방정식을 얻는다. 모형의 성능은 모수 추정에 사용하지 않은 행사가격에서의 검증 오차로 평가한다.

| 분석 대상 | 종목 |
| :--- | :--- |
| 우량주 | AAPL, MSFT, GOOGL, AMZN, JPM |
| 시장 관심도가 높거나 이벤트에 민감한 주식 | TSLA, GME, DJT |
| 원자재 연계 ETF | GLD, USO |

| 만기 구간 | 잔존만기(일) |
| :--- | :--- |
| 단기 | ≤ 30 |
| 중기 | > 30 및 ≤ 180 |
| 장기 | > 180 |

## 실증분석 결과

검증 RMSE의 상대적 감소율:

$$
\mathrm{Improvement}=100\left(1-\frac{\mathrm{RMSE}_{\mathrm{TFBS}}}{\mathrm{RMSE}_{\mathrm{BS}}}\right).
$$

양수는 TFBS의 성능이 더 우수함을, 음수는 Black–Scholes의 성능이 더 우수함을 의미한다.

| 자산 | 단기 | 중기 | 장기 | 전체 |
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

출처: [국문 논문](./paper_KOR.pdf) 제7장.

### 주요 결과

- **AMZN:** 중기 옵션에서 뚜렷한 개선.
- **JPM:** 장기 옵션에 집중된 개선.
- **MSFT 및 GME:** 추가적인 모형 유연성이 전체 검증 정확도 개선으로 이어지지 않음.
- **종합:** 자산 및 만기에 따라 성능이 이질적으로 나타남.

단기 결과는 작은 표본(본 실험에서 자산별 만기 하나)과 작은 벤치마크 RMSE에 특히 민감하다. 행사가격을 제외한 검증은 시간 순서에 따른 표본 외 예측과 다르며, 가격결정 오차 감소만으로 실제 시장의 기억 효과가 입증되는 것은 아니다.

### 연구 그림

| 그림 | 설명 |
| :--- | :--- |
| [교차 자산 개선율 히트맵](./LatexSources/figures/fig7_1_cross_asset_improvement_heatmap.pdf) | 자산별·만기별 상대적 검증 RMSE |
| [중기 만기 개선율](./LatexSources/figures/fig7_2_medium_improvement.pdf) | 중기 옵션의 검증 성능 |
| [RMSE 기간 구조](./LatexSources/figures/fig7_3_selected_rmse_term_structures.pdf) | 만기별 가격결정 성능 |
| [자산별 분수계 미분 차수](./LatexSources/figures/fig7_4a_alpha_by_asset.pdf) | 추정 분수계 미분 차수 |
| [Tempering 모수 히트맵](./LatexSources/figures/fig7_4b_lambda_bucket_heatmap.pdf) | 추정 기억 감쇠 모수 |

## 설치 및 실행

```bash
git clone https://github.com/UseongJ/TFBS.git
cd TFBS
python -m pip install -r requirements.txt
```

저장소 루트 또는 노트북 디렉터리에서 Jupyter 호환 환경으로 [TFBS.ipynb](./notebooks/TFBS.ipynb)를 실행한다. 통합 노트북은 FBS 특수 사례(λ = 0), 선택적인 FBS–TFBS 비교 실험, 최종 신규 실험 및 논문 그림 5개의 생성 기능을 포함한다.

기본 실행은 [보관된 당시 실험 결과](./results/archive/)로 논문 그림을 생성하며 신규 시장 데이터를 수집하지 않는다. 신규 실험은 선택적으로 실행하고 별도 디렉터리에 저장한다. 보관 자료는 원본 노트북에 표시된 정밀도의 실험 결과이며 행사가격별 원본 시장 호가는 포함하지 않는다.

기존 최종 노트북과 실행 출력은 [Git 이력](https://github.com/UseongJ/TFBS/blob/48875c9c06f113c16fc7ff20b25f25cb1f75c5a4/notebooks/TFBSv2.ipynb)에 보존되어 있다.

## 저장소 구조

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

## 인용

본 연구를 인용할 경우 다음 BibTeX 형식을 사용한다.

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
