<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="./assets/profile-mobile-still.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="./assets/profile-desktop-still.svg">
  <source media="(max-width: 600px)" srcset="./assets/profile-mobile.svg">
  <img src="./assets/profile-desktop.svg" alt="Jonathan Bamberger. Machine learning and explainable AI for clinical prediction and medical LLMs." width="1080">
</picture>

<p align="center"><a href="https://www.uni-marburg.de/de/fb20/bereiche/methoden-gesundheit/idm"><img width="24%" src="./assets/link0.svg" alt="IDM Marburg: Research group"></a> <a href="https://www.linkedin.com/in/jonathan-bamberger-57ba33454/"><img width="24%" src="./assets/link1.svg" alt="LinkedIn: Professional profile"></a> <a href="https://orcid.org/0009-0002-2160-6418"><img width="24%" src="./assets/link2.svg" alt="ORCID: Research record"></a> <a href="https://www.researchgate.net/profile/Jonathan-Bamberger"><img width="24%" src="./assets/link3.svg" alt="ResearchGate: Publications"></a></p>

<br>

## Timeline

```text
now   ┌─ Research Associate
      │  ├─ Institute of Digital Medicine, UKGM Marburg
      │  └─ Faculty of Health, Witten/Herdecke University
      │
2026  ├─ M.Sc. Data Science, JLU Gießen
      │  ├─ Clinical prediction models
      │  ├─ Explainable AI (SHAP, Grad-CAM++)
      │  └─ RAG and LLM evaluation
      │
2024  ├─ B.Sc. Data Science, University of Marburg
      │  ├─ Statistics and machine learning
      │  ├─ Deep learning
      │  └─ AI in medicine
      │
2021  └─ University of Marburg
```

<br>

## Selected work

### [OncoGuide](https://www.uni-marburg.de/de/fb20/bereiche/methoden-gesundheit/idm/forschung/aktuelle-projekte)

**Guideline-based oncology chatbot**

I build the local RAG backend: hybrid retrieval (semantic + BM25) over oncology guidelines, answers with sources, and a FastAPI interface for chat and follow-up questions.

<br>

### [Rheumatology self-referral](https://doi.org/10.1007/s00296-026-06220-2)

**First-author paper, Rheumatology International**

ML models on RhePort questionnaire data that help patients find their way to a rheumatologist, validated on registry data with calibration and threshold analysis.

<br>

### [Cardiac arrest and MCS](https://doi.org/10.1093/ehjdh/ztaf082)

**Marburg Cardiac Arrest Center**

Models that estimate which out-of-hospital cardiac arrest patients benefit from mechanical circulatory support, explained with SHAP.

<br>

## Master’s thesis

**Unplanned 30-day hospital readmission** &nbsp; `Grade 1.0`

Admission- and discharge-time prediction on German routine inpatient data. I compare logistic regression, tree models and neural networks, explain them with SHAP and test how sensitive they are to length of stay.

<br>

## Publications

- **Bamberger, J.** et al. *Machine learning improves online self-referral for inflammatory rheumatic diseases.* Rheumatol Int, 2026. [doi](https://doi.org/10.1007/s00296-026-06220-2)
- AI-enabled clinical decision support in breast cancer care: a blinded multicenter benchmarking study. J Med Syst, 2026. [doi](https://doi.org/10.1007/s10916-026-02434-w)
- Physicians’ attitudes and diagnostic confidence in point-of-care ultrasound in gynecology and obstetrics (GO-POCUS). BMC Med Educ, 2026. [doi](https://doi.org/10.1186/s12909-026-09799-z)
- Diagnostic performance of Prof. Valmed, ChatGPT-5 Thinking, and OpenEvidence in rheumatology. Rheumatol Int, 2026. [doi](https://doi.org/10.1007/s00296-025-06068-y)
- Machine learning for benefit of mechanical circulatory support after out-of-hospital cardiac arrest. Eur Heart J Digit Health, 2025. [doi](https://doi.org/10.1093/ehjdh/ztaf082)

<br>

## Toolbox

`Python` `R` `pandas` `scikit-learn` `XGBoost` `LightGBM` `PyTorch` `SHAP` `FastAPI` `RAG` `Matplotlib`
