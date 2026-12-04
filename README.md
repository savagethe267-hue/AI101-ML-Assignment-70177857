# AI101 ML Assignment — Three Data Modalities

| Name | Roll No. | Section | Course | Instructor |
|---|---|---|---|---|
| **Saim Arshad** | **70177857** | **A** | AI-101 Introduction to Artificial Intelligence | Dr. Muhammad Awais |

Repository: https://github.com/savagethe267-hue/AI101-ML-Assignment-70177857  
AI Use Disclosure: [AI_DISCLOSURE.md](AI_DISCLOSURE.md)

## Graded Tasks (One Per Pool — Bonus Not Attempted)

| Pool | Task | Key Result (Test Set) | Notebook | Report (2-Page PDF) |
|---|---|---|---|---|
| **Pool A** (Numerical) | **A2** — Concrete Compressive Strength | Gradient Boosting RMSE `4.152 MPa` (`R² = 0.942`) orig.; `4.178 MPa` eng. (`MAE 2.764`) | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70177857_A2_Report.pdf](A2_Concrete_Strength/report/70177857_A2_Report.pdf) |
| **Pool B** (Numerical + Text) | **B1** — Fake Job Postings | Linear SVM (combined) fraud-class F1 `0.869`, PR-AUC `0.931` | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70177857_B1_Report.pdf](B1_Fake_Job_Postings/report/70177857_B1_Report.pdf) |
| **Pool C** (Seq2Seq) | **C3** — Image Captioning (CNN + LSTM) | ResNet-50 + Merge-LSTM (`beam k=3`) BLEU-1 `0.582`, BLEU-4 `0.193` | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70177857_C3_Report.pdf](C3_Image_Captioning/report/70177857_C3_Report.pdf) |

## How to Reproduce

1. Install dependencies (`Python 3.11+`; original runs executed on Google Colab `Python 3.13` with T4 GPU for C3):
   ```bash
   pip install -r requirements.txt
   ```
2. Follow each task folder's `data/README.md` (`A2` fetches via `ucimlrepo`; `B1` uploads the Kaggle EMSCAD zip; `C3` downloads Flickr8k via `kagglehub` and uses a T4 GPU).
3. Open each notebook and run all cells top-to-bottom (`SEED = 42`).
4. LaTeX sources (`.tex`) and figure assets for each report are stored in `<TaskFolder>/report/source/` and compile with Tectonic / XeLaTeX.
