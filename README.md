
<div align="center">

# Document Intelligence: Image to Structured Data

**An end-to-end pipeline that turns scanned forms into validated, machine-readable JSON.**

Built on the [FUNSD](https://guillaumejaume.github.io/FUNSD/) dataset · Graduation Project, Digital Egypt Pioneers Initiative (DEPI)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/15c_IISnngkJ8C-KZWAw5TODau0XWI08k?usp=sharing)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-Tesseract-5FB4C9)
![Models](https://img.shields.io/badge/Models-Random%20Forest%20%7C%20LayoutLMv3-7A6CC0)

<img src="assets/annotated_form.png" alt="A FUNSD form with colour-coded entity boxes and linking arrows" width="360">

</div>

---

## Table of contents

- [Overview](#overview)
- [Highlights](#highlights)
- [Pipeline](#pipeline)
- [Dataset](#dataset)
- [Target JSON](#target-json)
- [Experiments and results](#experiments-and-results)
- [Review interface](#review-interface)
- [Limitations](#limitations)
- [Getting started](#getting-started)
- [Repository structure](#repository-structure)
- [Team](#team)
- [Acknowledgements and citation](#acknowledgements-and-citation)
- [License](#license)

## Overview

A scanned form is only pixels. This project converts form images into structured JSON and evaluates the **whole pipeline**, not OCR alone:

1. **Inspect** the images, annotations, labels and bounding boxes, and define one target JSON schema.
2. **Preprocess** the images and measure whether each step really helps OCR.
3. **Run OCR** (Tesseract) and keep text, boxes and confidence in one unified format.
4. **Extract** fields with a rule-based baseline and with machine-learning models (Random Forest, LayoutLMv3).
5. **Evaluate** with Precision, Recall, F1, CER, WER and complete-record accuracy, then test on held-out forms and review results in a small Gradio app.

Design rule: **missing or uncertain values are never silently invented.** They stay `null` and are flagged.

## Highlights

| | Result (50 held-out test forms) |
|---|---|
| OCR F1, baseline → tuned | **62.1% → 84.2%** |
| OCR precision, baseline → tuned | 63.2% → 90.7% |
| Character error rate (lower is better) | 29.5% → 20.2% |
| Word error rate (lower is better) | 63.5% → 38.2% |
| End-to-end F1, baseline → tuned | 38.3% → 63.8% |
| Complete-record accuracy (full pipeline) | 26% |
| Best extractor (pair F1, real OCR) | LayoutLMv3, 29.2% |

The honest takeaway: tuning OCR gave a large gain, but **extraction, not OCR alone, defines real accuracy.** OCR loses the text for about one third of the true question-answer pairs.

## Pipeline

```mermaid
flowchart LR
    A[Scanned form] --> B[Preprocessing<br/>resize, line removal]
    B --> C[Tesseract OCR<br/>PSM 3, confidence >= 0.4]
    C --> D[Unified OCR JSON<br/>text, box, confidence]
    D --> E[Extraction<br/>rules / Random Forest / LayoutLMv3]
    E --> F[Validated JSON]
    F --> G[Human review in Gradio]
```

## Dataset

[FUNSD](https://guillaumejaume.github.io/FUNSD/) (Form Understanding in Noisy Scanned Documents): **199 annotated scanned forms**, 149 for training and 50 for testing, with 9,743 annotated entities. Each entity is a `header`, `question`, `answer` or `other`, with a bounding box and optional links (for example question → answer).

| Split | Documents | Used for |
|---|---|---|
| Train | 119 | Training the ML models |
| Validation | 30 | Choosing preprocessing and OCR settings |
| Test | 50 (official) | Final evaluation only |

<p align="center"><img src="assets/annotation_gallery.png" alt="Gallery of FUNSD forms with entity boxes" width="900"></p>

Only public data is used. No personal documents.

## Target JSON

One schema is used across the whole project and validated with `jsonschema`. Boxes are always `[x_min, y_min, x_max, y_max]`.

Illustrative example of the review-app export (schema version `1.0`; values are placeholders):

```json
{
  "schema_version": "1.0",
  "document": "example_form.png",
  "mode": "merge",
  "fields": {
    "date":         { "value": "2020-01-31", "confidence": 0.91, "status": "ok",        "source": "rule"  },
    "name":         { "value": null,         "confidence": null, "status": "missing",   "source": "rule"  },
    "organization": { "value": "Example Co", "confidence": 0.48, "status": "uncertain", "source": "model" }
  }
}
```

Target fields: `name`, `date`, `organization`, `amount`, `phone`, `fax`. Field status: `ok`, `uncertain` (confidence below 0.6), `missing`, `edited` (changed by a person).

## Experiments and results

### 1. Preprocessing (30 validation forms, 15 pipelines)

Resizing helps; hard binarization hurts. The best pipeline, `resize_no_lines`, improved OCR F1 by **11.6 points** over the original image, and 27 of 30 forms improved.

| Pipeline | Precision | Recall | F1 | CER | WER |
|---|---|---|---|---|---|
| **resize_no_lines** | 0.817 | 0.901 | **0.854** | 0.241 | 0.551 |
| resize | 0.797 | 0.875 | 0.830 | 0.249 | 0.545 |
| resize_otsu | 0.758 | 0.826 | 0.788 | 0.270 | 0.567 |
| morphology | 0.751 | 0.832 | 0.785 | 0.271 | 0.583 |
| deskew | 0.743 | 0.751 | 0.741 | 0.246 | 0.544 |
| original | 0.737 | 0.752 | 0.738 | 0.252 | 0.553 |
| otsu | 0.551 | 0.500 | 0.507 | 0.359 | 0.696 |
| adaptive | 0.383 | 0.387 | 0.382 | 0.403 | 0.825 |

<p align="center"><img src="assets/preprocessing_comparison.png" alt="Visual comparison of preprocessing pipelines on one form" width="900"></p>

### 2. OCR tuning

Tesseract page segmentation mode **3** was best (F1 0.879). Filtering words below confidence **0.4** raised validation F1 to **0.898** and precision to 0.934. Confidence is well calibrated: words above 0.9 are correct about 80% of the time, words at or below 0.3 only 9%.

| Min confidence | Precision | Recall | F1 |
|---|---|---|---|
| 0.0 | 0.868 | 0.892 | 0.879 |
| 0.3 | 0.923 | 0.873 | 0.896 |
| **0.4** | 0.934 | 0.866 | **0.898** |
| 0.5 | 0.944 | 0.851 | 0.894 |
| 0.7 | 0.960 | 0.816 | 0.880 |

### 3. Final OCR result on the test set

| Configuration | Precision | Recall | F1 | CER | WER |
|---|---|---|---|---|---|
| Baseline (original image, PSM 6) | 0.632 | 0.619 | 0.621 | 0.295 | 0.635 |
| **Selected (resize_no_lines, PSM 3, conf ≥ 0.4)** | **0.907** | **0.793** | **0.842** | **0.202** | **0.382** |

Entity-level F1 by label (ground-truth boxes): answer 87.1%, question 87.0%, header 81.9%, other 61.3%. Logos, stamps and numbers (`other`) are the weak spot, with a character error rate of 69.3%.

<p align="center"><img src="assets/ocr_boxes_confidence.png" alt="Tesseract word boxes coloured by confidence" width="520"></p>

### 4. Field and pair extraction

Question-answer pair F1 on the 50 test forms:

| System | Input words | Precision | Recall | F1 |
|---|---|---|---|---|
| Rule-based | ground truth | 0.597 | 0.297 | 0.397 |
| Rule-based | real OCR | 0.427 | 0.161 | 0.234 |
| Random Forest | ground truth | 0.212 | 0.210 | 0.211 |
| Random Forest | real OCR | 0.132 | 0.162 | 0.145 |
| **LayoutLMv3** | ground truth | 0.514 | 0.331 | **0.402** |
| **LayoutLMv3** | real OCR | 0.342 | 0.255 | **0.292** |

LayoutLMv3 word classification reached 79.5% macro F1 (82.3% accuracy) on the test set.

### 5. End-to-end

| System | Recall | Precision | F1 | Invented values |
|---|---|---|---|---|
| OCR only | 66.0% | – | – | – |
| OCR + rules | 45.7% | 53.1% | 49.1% | 5.8% |
| OCR + Random Forest | 38.3% | 52.2% | 44.2% | 3.4% |
| OCR + rules + Random Forest | 43.6% | 46.1% | 44.8% | 7.8% |

Complete-record accuracy (every field exactly right) is **26%**.

## Review interface

A small **Gradio** app (Colab-friendly) closes the loop with a person:

1. Upload a form image and choose the mode: `rule`, `model` or `merge`.
2. Inspect the OCR boxes: green = confident, orange = low confidence (threshold 0.6).
3. Review the fields table (value, confidence, status badge).
4. Correct any value by editing its cell. A cleared cell becomes `null`/`missing`, a changed cell becomes `edited`.
5. Export valid JSON.

## Limitations

- Tesseract is designed for printed text. Handwriting, vertical stamps and very noisy scans remain difficult.
- CER and WER depend on a heuristic reading order.
- The rules know English labels and a limited list of field names only.
- FUNSD has no official `name`, `date` or `amount` annotations, so field scores rely on matching the true question text. Fields that occur in few forms (for example `amount`, 5 forms) are not statistically reliable.
- The models are trained on 119 documents, and settings are chosen on 30 validation documents.
- Pair scoring requires the answer to be about 80% similar, which is strict for long multi-line answers.
- LayoutLMv3 weights are licensed for non-commercial use.

**Future work:** train the ML models on OCR output, replace the Random Forest linker with a neural relation-extraction head, try Donut or LayoutXLM (multilingual, including Arabic), and add Arabic label rules.

## Getting started

The project runs as a notebook in **Google Colab**.

1. Open the notebook with the Colab badge above (or upload `FUNSD_Project7_Complete_Integrated.ipynb` to Colab).
2. Select a **T4 GPU** runtime.
3. Choose **Runtime → Run all**. Cells must run from top to bottom. The notebook installs Tesseract and the Python packages it needs, downloads FUNSD, and writes all results to `outputs/`.

To run locally you need Python 3, [Tesseract](https://github.com/tesseract-ocr/tesseract) installed on your system, and the packages the notebook installs (OpenCV, pytesseract, pandas, scikit-learn, jsonschema, Gradio, and PyTorch with Hugging Face Transformers for LayoutLMv3).

## Repository structure

```text
.
├── FUNSD_Project7_Complete_Integrated.ipynb   # full pipeline: data, OCR, extraction, evaluation, interface
├── assets/                                    # figures used in this README
└── README.md
```

Running the notebook also generates an `outputs/` folder with the target JSON schema, schema-validated splits, OCR outputs, metric tables and figures.

## Team

| Name |
|---|
| Eman Fares Mohamed |
| Shahd Waleed Fayez |
| Alaa Mahmoud Abdelmawla |
| Hussien Mohamed Okely |
| Samaa Shehab Eldeen |

## Acknowledgements and citation

Graduation project of the **Digital Egypt Pioneers Initiative (DEPI)**.

This work uses the FUNSD dataset:

> Jaume, G., Ekenel, H. K., Thiran, J.-P. (2019). *FUNSD: A Dataset for Form Understanding in Noisy Scanned Documents.*

## License

[Add your license here, for example MIT.] Note that the FUNSD dataset and the LayoutLMv3 weights have their own licenses; LayoutLMv3 is non-commercial.
