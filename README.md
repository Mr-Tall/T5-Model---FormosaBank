# Interlinear Glossing with T5 (Fall 2025)

This project trains a **T5-based model** for a low-resource language to predict **interlinear glossed text (IGT)**:

* **Morpheme segmentation** (inserting hyphen boundaries),
* **Morpheme-by-morpheme glossing** (aligned gloss tags),
* **Optional free translation**.

The goal is to replicate the formatting of glossed corpora and evaluate how well T5 can generalize to unseen examples.

---

## 📌 Project Objectives

* Build T5 models for:

  * **Segmentation:** raw sentence → morpheme-segmented line.
  * **Glossing:** segmented line → gloss line.
  * **Joint task:** raw sentence → segmented + gloss lines (multi-target output).
* Maintain **formatting fidelity** (hyphens preserved).
* Track **evaluation metrics** carefully to avoid mix-ups.
* Deliver a reproducible pipeline that can be extended to new languages.

---

## 📂 Repo Structure

```
igloss/
├─ data/
│  ├─ raw/             # Original text + gloss files
│  ├─ processed/       # Train/dev/test splits (80/10/10)
│  └─ checksums.json   # Split hashes for reproducibility
├─ scripts/
│  ├─ preprocess.py        # Normalize, clean, split data
│  ├─ train_tokenizer.py   # Train SentencePiece tokenizer
│  ├─ eval_boundary_f1.py  # Segmentation metrics
│  ├─ eval_gloss_metrics.py# Gloss metrics (acc, F1, CHRF)
├─ notebooks/
│  ├─ 00_data_audit.ipynb
│  ├─ 10_train_seg_t5.ipynb
│  ├─ 11_train_gloss_t5.ipynb
│  └─ 20_train_joint_t5.ipynb
├─ slurm/
│  ├─ train_seg.sbatch
│  ├─ train_gloss.sbatch
│  └─ train_joint.sbatch
├─ runs/              # Auto-created: metrics + predictions
├─ tests/
│  └─ metrics_test.py # Unit tests for metric calculations
├─ reports/
│  ├─ figures/        # Plots, error examples
│  └─ fall25_results.md
├─ iglosslib/         # Small helper library
│  ├─ data.py
│  ├─ metrics.py
│  └─ utils.py
└─ README.md
```

---

## 🛠️ Setup

### 1. Clone repo & create environment

```bash
git clone https://github.com/yourusername/igloss.git
cd igloss
conda create -n igloss python=3.10
conda activate igloss
pip install -r requirements.txt
```

### 2. Data Preparation

* Place original files in `data/raw/`.
* Run preprocessing:

  ```bash
  python scripts/preprocess.py --input data/raw --output data/processed
  ```
* Verify splits and checksums:

  ```bash
  cat data/checksums.json
  ```

### 3. Train Tokenizer

```bash
python scripts/train_tokenizer.py --input data/processed/train.txt --model data/tokenizer.model
```

---

## 🚀 Training

Run interactively via Jupyter (notebooks in `notebooks/`) or on Andromeda with Slurm scripts.

### Segmentation

```bash
sbatch slurm/train_seg.sbatch
```

### Glossing

```bash
sbatch slurm/train_gloss.sbatch
```

### Joint Model

```bash
sbatch slurm/train_joint.sbatch
```

All runs save metrics and predictions under `runs/<task>/<run_id>/`.

---

## 📊 Evaluation Metrics

### Segmentation

* **Boundary F1**: precision/recall of hyphen positions.
* **Levenshtein distance**: edit distance vs gold segmentation.
* **Exact match rate**.

### Glossing

* **Token-level accuracy & F1** (morpheme-aligned).
* **CHRF++ / BLEU** (string-form).
* **Consistency check**: morpheme count in segmented vs glossed line.

### Joint

* Evaluate segmentation & gloss sections independently.
* Check **cross-section consistency**.

### Translation (optional)

* **CHRF++**, **BLEU**, **TER**.

---

## 🗓️ Project Timeline (12 Weeks)

* **Weeks 1–2**: Data audit, cleaning, splits, tokenizer.
* **Weeks 3–4**: Train + evaluate segmentation model.
* **Weeks 5–6**: Train + evaluate glossing model.
* **Week 7**: Prototype joint model.
* **Weeks 8–9**: Error analysis + ablations.
* **Week 10**: Domain shift evaluation.
* **Week 11**: Final runs + freeze results.
* **Week 12**: Report & slides.
