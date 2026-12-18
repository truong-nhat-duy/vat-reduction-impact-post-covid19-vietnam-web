# Đánh giá tác động của chính sách giảm thuế GTGT đến doanh nghiệp giai đoạn hậu Covid-19: Bằng chứng thực nghiệm từ dữ liệu VES tại Việt Nam

*Assessing the Impact of the Value-Added Tax Reduction Policy on Enterprises in Post-COVID-19 Vietnam: Empirical Evidence from VES Data*

![Bilingual: VI | EN](https://img.shields.io/badge/Language-Ti%E1%BA%BFng%20Vi%E1%BB%87t%20%7C%20English-0f766e)
![Stack: Static HTML | KaTeX](https://img.shields.io/badge/Stack-Static%20HTML%20%7C%20KaTeX-374151)
![Data: VES 2018–2024](https://img.shields.io/badge/Data-VES%20Panel%20(2018--2024)-1e40af)
![Stage: Working Draft](https://img.shields.io/badge/Stage-Working%20Draft%20(Not%20Peer%20Reviewed)-7c2d12)

| Metadata | Details |
| :--- | :--- |
| **Author** | Trương Nhật Duy — University of Economics Ho Chi Minh City (UEH) |
| **Thesis Supervisor** | Dr. Ngô Hoàng Thảo Trang (TS. Ngô Hoàng Thảo Trang) |
| **Interactive Companion** | https://truong-nhat-duy.github.io/vat-reduction-impact-post-covid19-vietnam-web/ |
| **Full Thesis Text (HTML)** | https://truong-nhat-duy.github.io/vat-reduction-impact-post-covid19-vietnam-web/thesis.html |
| **Empirical Scope** | Vietnam Enterprise Survey (VES) firm-year panel (2018–2024; $\approx 3.86\text{ million}$ observations) |

> [!IMPORTANT]
> **Working Draft & Verification Notice:** This repository hosts the bilingual (Vietnamese/English) static companion website and thesis text. **It is a working draft and has not been peer reviewed.** Headline estimates in `data/results.json` are author-reported from separate output files and have not yet been independently replicated in full; **PSM-DiD** and **Synthetic DiD** estimates are currently unverified and withheld from public display until re-estimated. All reported results should be read as **suggestive empirical evidence** rather than clean causal estimates.

**Contents:**
[1. Research Question & Policy Context](#1-research-question--policy-context) ·
[2. Empirical Design & Headline Findings](#2-empirical-design--headline-findings) ·
[3. Open Issues & Verification Status](#3-open-issues--verification-status) ·
[4. Data Privacy & Access Policy](#4-data-privacy--access-policy) ·
[5. Repository Architecture & Local Preview](#5-repository-architecture--local-preview) ·
[6. Citation & Contact](#6-citation--contact)

---

## 1. Research Question & Policy Context

Following the COVID-19 shock, the Vietnamese government enacted three consecutive rounds of temporary Value-Added Tax (VAT) rate reductions—cutting the standard rate from $10\%$ to $8\%$ for eligible goods and services—to support enterprise recovery and stimulate demand. This thesis investigates two linked questions:

1. **Profitability Effect:** Did the temporary $2\text{-percentage-point}$ VAT reduction improve profitability among enterprises in eligible sectors?
2. **Transmission Mechanisms:** Through which firm-level channels did any adjustment occur—**operating leverage (fixed costs)**, **labour adjustment (labour hoarding vs. employment expansion)**, or **ownership structure**?

### Table 1. Post-COVID-19 VAT Reduction Phases Covered in the Study

| Policy Phase | Effective Window | Legal Instrument | Role in Empirical Design |
| :--- | :---: | :--- | :--- |
| **Phase 1** | `02/2022 – 12/2022` | **Decree 15/2022/NĐ-CP** | Initial post-pandemic VAT cut ($10\% \to 8\%$) within the VES panel |
| **Phase 2** | `07/2023 – 12/2023` | **Decree 44/2023/NĐ-CP** | Second-half 2023 reinstatement of the $8\%$ rate within the VES panel |
| **Phase 3** | `01/2024 – 06/2024` | **Decree 94/2023/NĐ-CP** | First-half 2024 extension within the VES panel |

*Context Note:* The 2026 resolution introducing a $30\%$ tax reduction for household businesses and enterprises with annual revenue below VND $10\text{ billion}$ falls outside the 2018–2024 VES sample window and is referenced solely as institutional background.

---

## 2. Empirical Design & Headline Findings

### Identification Framework

* **Dataset:** Vietnam Enterprise Survey (**VES**, 2018–2024), comprising approximately **$3.86\text{ million}$ firm-year observations**.
* **Treatment vs. Control Assignment:**
  * *Treated Group:* Enterprises operating in sectors eligible for the $8\%$ VAT rate under Decrees `15/2022/NĐ-CP`, `44/2023/NĐ-CP`, and `94/2023/NĐ-CP`.
  * *Control Group:* Enterprises in excluded sectors—specifically **telecommunications, finance, banking, and real estate**.
* **Econometric Specifications:** Two-way fixed effects Difference-in-Differences (`TWFE DiD`), dynamic `Event Study`, Triple-Difference (`DDD` interacted with operating leverage and ownership type), and a Cox proportional hazards survival model for firm exit (alongside `PSM-DiD` and `Synthetic DiD`, currently withheld pending verification).

### Summary of Headline Findings & Policy Implications

| Dimension | Key Empirical Pattern & Caveats |
| :--- | :--- |
| **Profitability & Revenue** | Cutting the VAT rate to $8\%$ shows **no statistically significant improvement in profitability** among eligible firms; estimated revenue coefficients carry a negative sign. |
| **Heterogeneity & Labour Channel** | Treatment responses vary substantially across ownership types and enterprise sizes; employment dynamics point toward **labour hoarding** rather than net workforce expansion. |
| **Firm Exit Hazard (Survival Model)** | In a $20\%$ random subsample ($N = 771{,}413$), Cox proportional hazards estimation yields an elevated exit hazard ratio ($\text{HR} = 2.158^{***}$) for treated firms. Because $\approx 94\%$ of this subsample belongs to the treated group, this estimate must be interpreted with caution. |
| **Policy Takeaways** | (i) Avoid extending blanket sectoral VAT rate cuts solely on the expectation of boosting firm profits; (ii) prioritise targeted instruments addressing fixed costs and liquidity (e.g., faster VAT refunds, lower tax compliance costs) for smaller enterprises; and (iii) embed evaluation infrastructure—clear sector eligibility lists, price series, and e-invoice records to measure tax pass-through—from policy inception. |

---

## 3. Open Issues & Verification Status

To ensure scientific transparency, the interactive site (`index.html`, *Open Issues* section) explicitly documents four active methodological caveats:

1. **Unverified `PSM-DiD` and `Synthetic DiD` Estimates:** Results from propensity-score matching DiD and Synthetic DiD have not yet been reproduced consistently across runs and are temporarily hidden until re-estimation is completed.
2. **Weak Control Group & Unobserved Pass-Through:** Because VAT eligibility is assigned at the broad industry level, excluded control sectors (finance, telecom, real estate) differ structurally from treated manufacturing/service sectors, and price/e-invoice data are unavailable to directly measure consumer vs. firm tax pass-through.
3. **Counter-Hypothetical Low-Leverage `DDD` Estimate:** Triple-difference estimates for low-operating-leverage enterprises run counter to theoretical expectations and remain under diagnostic review.
4. **Interpretation of Null Matching Estimates:** Statistically insignificant `PSM-DiD` point estimates do not constitute proof that the VAT reduction acted as a protective cushion against firm distress.

---

## 4. Data Privacy & Access Policy

* **Restricted Microdata Excluded:** Raw firm-level microdata from the Vietnam Enterprise Survey (VES) are licensed by the General Statistics Office of Vietnam (GSO) and cannot be redistributed publicly.
* **Private Code & Data Appendices:** Firm-level datasets, data appendices, and econometric estimation scripts (`Stata`/`R`/`Python`) are maintained in a separate **private repository** and are not included here.
* **Public Artifacts:** Only aggregated, author-reported model summaries (`data/results.json`), draft visualisations, and the formatted thesis text (`thesis.html`) are hosted in this repository. Researchers seeking verification details or replication access may contact the author directly.

---

## 5. Repository Architecture & Local Preview

### Repository Layout

```text
vat-reduction-impact-post-covid19-vietnam-web/
├── index.html          # Bilingual (VI/EN) interactive overview, policy phases, results explorer, policy brief & open issues
├── thesis.html         # Full thesis body (Chapters 1–4 & Conclusion) converted from LaTeX, with TOC, tables, figures & references
├── data/
│   └── results.json    # Structured headline estimates powering the interactive explorer (PSM-DiD & SDID marked unverified)
├── vendor/             # Self-hosted KaTeX assets for offline/CDN-free mathematical typesetting
└── README.md           # Repository documentation and verification notes
```

### Running Locally

No build step or server-side runtime is required. Serve the repository root with any static HTTP server:

```bash
git clone [https://github.com/truong-nhat-duy/vat-reduction-impact-post-covid19-vietnam-web.git](https://github.com/truong-nhat-duy/vat-reduction-impact-post-covid19-vietnam-web.git)
cd vat-reduction-impact-post-covid19-vietnam-web
python -m http.server 8000
```

Open `http://localhost:8000` for the interactive overview or `http://localhost:8000/thesis.html` for the full thesis text.

---

## 6. Citation & Contact

### How to Cite

Please note the working-draft status when referencing this study:

> Trương, Nhật Duy (2026). *Đánh giá tác động của chính sách giảm thuế GTGT đến doanh nghiệp giai đoạn hậu Covid-19: Bằng chứng thực nghiệm từ dữ liệu VES tại Việt Nam* [Assessing the Impact of the Value-Added Tax Reduction Policy on Enterprises in Post-COVID-19 Vietnam: Empirical Evidence from VES Data]. Working Draft, University of Economics Ho Chi Minh City (UEH). https://truong-nhat-duy.github.io/vat-reduction-impact-post-covid19-vietnam-web/

```bibtex
@misc{truong2026vatreduction,
  author       = {Trương, Nhật Duy},
  title        = {Assessing the Impact of the Value-Added Tax Reduction Policy on Enterprises in Post-COVID-19 Vietnam: Empirical Evidence from VES Data},
  year         = {2026},
  howpublished = {Working Draft \& Bilingual Web Companion, University of Economics Ho Chi Minh City (UEH)},
  note         = {Supervisor: Dr. Ngô Hoàng Thảo Trang},
  url          = {[https://truong-nhat-duy.github.io/vat-reduction-impact-post-covid19-vietnam-web/](https://truong-nhat-duy.github.io/vat-reduction-impact-post-covid19-vietnam-web/)}
}
```

### Contact

For questions regarding the working draft, methodology, or restricted replication access, please open an issue in this repository or contact **Trương Nhật Duy** (UEH).
