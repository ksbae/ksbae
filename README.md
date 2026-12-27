# Kyun-Seop Bae · 배균섭

**Clinical pharmacology and pharmacometrics**  
Asan Medical Center · University of Ulsan · Seoul, Korea

[Research homepage](https://ksbae.github.io/) · [한글 홈페이지](https://ksbae.github.io/ko.html) · [Citations and R package use](https://ksbae.github.io/citations/en.html) · [인용과 활용 사례](https://ksbae.github.io/citations/)

I study how drug concentrations change over time and develop methods for analyzing clinical trial data. I write R packages so that researchers can reproduce the calculations, inspect the assumptions, and compare results across software.

임상약리학과 계량약리학을 연구하는 배균섭입니다. 약물 농도의 시간에 따른 변화를 분석하고, 임상시험 자료를 해석하는 방법을 연구합니다. 연구자가 계산 과정을 직접 확인하고 여러 소프트웨어의 결과를 비교할 수 있도록 R 패키지를 개발합니다.

<!-- book-list -->
## Books · 저서와 번역서

[Books and sample code](https://ksbae.github.io/#books) · [도서 소개와 예제 코드](https://ksbae.github.io/ko.html#books) · [ISBN 목록 CSV](https://ksbae.github.io/books/catalog.csv)

| Year | Book · 저서 | Author(s) · 저자 | Editions and code · 판본과 코드 |
| --- | --- | --- | --- |
| 2026 | [과학 계산 with R](https://ksbae.github.io/ko.html#book-SciCompR)<br>Scientific Computation with R | 김민규 · 임진아 · 배균섭<br>Minkyu Kim, Jina Lim and Kyun-Seop Bae | [한국어](https://m.yes24.com/goods/detail/200725088) · [Code](https://github.com/AMC-CPT/SciCompR) |
| 2026 | [임상시험에서의 과학적 추론 with R](https://ksbae.github.io/ko.html#book-CTDA)<br>Scientific Inference in Clinical Trials with R | 배균섭<br>Kyun-Seop Bae | [한국어](https://m.yes24.com/goods/detail/199841295) · [English](https://www.lulu.com/shop/kyun-seop-bae/scientific-inference-in-clinical-trials-with-r/paperback/product-yv6pgg5.html) · [Code](https://github.com/AMC-CPT/CTDA) |
| 2026 | [약동학 with R](https://ksbae.github.io/ko.html#book-PKwR)<br>Pharmacokinetics with R | 배균섭<br>Kyun-Seop Bae | [한국어](https://m.yes24.com/goods/detail/199841302) · [English](https://www.lulu.com/shop/kyun-seop-bae/pharmacokinetics-with-r/paperback/product-84825q7.html) · [Code](https://github.com/AMC-CPT/PKwR) |
| 2026 | [계량약리학 with NONMEM and R](https://ksbae.github.io/ko.html#book-PMx)<br>Pharmacometrics with NONMEM and R | 배균섭<br>Kyun-Seop Bae | [한국어](https://m.yes24.com/goods/detail/199841288) · [English](https://www.lulu.com/shop/kyun-seop-bae/pharmacometrics-with-nonmem-and-r/paperback/product-e7v9ddm.html) · [Code](https://github.com/AMC-CPT/PMx) |
| 2026 | [R을 이용한 다변량 자료분석](https://ksbae.github.io/ko.html#book-MDA)<br>Multivariate Data Analysis Using R | 박흥선 · 배균섭<br>Heungsun Park and Kyun-Seop Bae | [한국어](https://www.yes24.com/product/goods/195440759) |
| 2023 | [R을 이용한 데이터 분석](https://ksbae.github.io/ko.html#book-DAwR)<br>Data Analysis with R | 배균섭<br>Kyun-Seop Bae | [한국어](https://m.yes24.com/goods/detail/122851561) |
| 2023 | [R을 이용한 실험계획과 분산분석](https://ksbae.github.io/ko.html#book-DOE)<br>Design of Experiments and Analysis of Variance Using R | 박흥선 · 배균섭<br>Heungsun Park and Kyun-Seop Bae | [한국어](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=320154654) |

**Contributing translator · 공동 번역**

2007 · [임상약동학·약력학](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=14691389) · *Applied Pharmacokinetics and Pharmacodynamics* · 신일북스

<details>
<summary>Open teaching materials · 온라인 교재와 강의자료</summary>

- 2020 · [R을 사용한 비구획분석과 생물학적동등성 평가](https://asancpt.github.io/book-ncar/) — Noncompartmental Analysis and Bioequivalence Assessment with R
- 2020 · [nmw: R패키지를 통해 이해하는 비선형 혼합효과 모델링](https://asancpt.github.io/nmw-nonmem/) — Nonlinear Mixed-Effects Modeling with the nmw R Package
- 2020 · [EDISON 사이언스 앱, R 샤이니 앱을 사용한 비구획분석과 생물학적동등성 분석의 통합](https://asancpt.github.io/BE-apps/) — Integrating Noncompartmental and Bioequivalence Analyses with EDISON and R Shiny
- 2017 · [R 프로그래밍 강의노트](https://asancpt.github.io/Rprogramming/) — R Programming: Lecture Notes

</details>
<!-- /book-list -->

## R packages · R 패키지

| Package | Purpose | 용도 |
| --- | --- | --- |
| [NonCompart](https://cran.r-project.org/package=NonCompart) | Noncompartmental analysis of pharmacokinetic data | 약동학 자료의 비구획분석 |
| [ncar](https://cran.r-project.org/package=ncar) | Reports for noncompartmental analysis | 비구획분석 보고서 작성 |
| [sasLM](https://cran.r-project.org/package=sasLM) | Linear models and Type III sums of squares | 선형모형과 제3형 제곱합 |
| [BE](https://cran.r-project.org/package=BE) | Bioequivalence data analysis | 생물학적 동등성 자료 분석 |

## Selected methods papers · 주요 방법론 논문

- Reproducing NONMEM estimation in R · NONMEM 추정 과정의 R 구현 — [FO (2015)](https://doi.org/10.12793/tcp.2015.23.1.1) · [FOCE (2016)](https://doi.org/10.12793/tcp.2016.24.4.161)
- [Development of NonCompart and ncar · 비구획분석 패키지 개발 (2018)](https://doi.org/10.12793/tcp.2018.26.1.10)
- [Validation of sasLM · 선형모형 분석 결과 검증 (2020)](https://doi.org/10.12793/tcp.2020.28.e9)
- [Likelihood intervals for nonlinear regression · 비선형 회귀의 가능도 구간 (2023)](https://doi.org/10.12793/tcp.2023.31.e8)

[Google Scholar](https://scholar.google.com/citations?user=YG5sstUAAAAJ) · [ORCID](https://orcid.org/0000-0001-7399-5879) · [pmx.amc.seoul.kr](http://pmx.amc.seoul.kr/) · [r.acr.kr](http://r.acr.kr/) · [www.acr.kr](http://www.acr.kr/)
