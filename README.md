# Band Gap Prediction with Machine Learning

🔬 **AI for Science / Materials Machine Learning Case Study**

This repository contains a research-style Jupyter notebook that explores
machine learning approaches for predicting electronic band gaps of
crystalline materials.

The study compares:
- A **composition-based Random Forest** model using MAGPIE descriptors
- A **structure-based Crystal Graph Convolutional Neural Network (CGCNN)**

with a particular focus on **low-bandgap materials (< 1 eV)**.

---

## 📘 Notebook

- `bandgap_prediction.ipynb`

The notebook is organized as a mini research workflow, covering:
1. Dataset preparation from the Materials Project
2. Random Forest baseline using composition features
3. CGCNN model construction and training
4. Systematic evaluation and hyperparameter tuning
5. Targeted analysis of low-bandgap materials
6. Discussion of data efficiency and model trade-offs

---

## 📊 Key Results

| Model | Overall MAE (eV) | Low-bandgap MAE (<1 eV) |
|------|------------------|--------------------------|
| Random Forest (MAGPIE) | ~0.46 | ~0.36 |
| CGCNN (baseline) | ~0.39 | ~0.33 |
| CGCNN (tuned) | ~0.30 | **0.28** |

**Key observations:**
- Composition-based models are highly data-efficient and provide strong baselines.
- CGCNN captures structural sensitivity and shows improved performance in the low-bandgap regime.
- Increasing CGCNN model capacity does not guarantee better generalization on small datasets.

---

## 🧪 Dataset

- Source: **Materials Project**
- Property: DFT-calculated band gap
- Dataset size: ~5000 materials

Crystal structures are obtained from the Materials Project and converted to CIF format.
Large data files (e.g., CIFs, serialized datasets) are not included in the repository
but can be regenerated using the notebook.

---

## ⚙️ Environment

The notebook was developed and executed using the following core libraries:

```text
python
numpy
pandas
scikit-learn
pymatgen
matminer
torch
mp-api
