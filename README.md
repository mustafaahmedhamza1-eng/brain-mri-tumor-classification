# Patient-Aware Brain Tumor MRI Classification Using Transfer Learning

A reproducible medical image analysis project for multi-class brain tumor classification using T1-weighted contrast-enhanced MRI and transfer learning with MobileNetV2.

The project focuses not only on classification accuracy, but also on patient-aware data splitting, data quality control, patient-level evaluation, error analysis, and model interpretability using Grad-CAM.

> **Important:** This project is intended for educational and portfolio purposes only. It is not a clinical diagnostic system.

---

## Project Overview

The goal is to classify brain MRI slices into three tumor categories:

- Meningioma
- Glioma
- Pituitary Tumor

The dataset contains **3,064 MRI slices from 233 patients**.

A key methodological requirement was preventing data leakage between patients. All MRI slices belonging to the same patient were therefore kept within a single training, validation, or test split.

### Patient-Aware Split

| Split | Images | Patients |
|---|---:|---:|
| Training | 2,150 | 163 |
| Validation | 494 | 35 |
| Test | 420 | 35 |
| **Total** | **3,064** | **233** |

No patient appears in more than one split.

---

## Dataset

The project uses the public brain tumor MRI dataset released by Cheng et al.

The dataset contains T1-weighted contrast-enhanced MRI slices with three tumor classes and includes patient identifiers and tumor masks.

Tumor masks were used for quality control and interpretability comparisons only. They were **not used as model inputs**.

Raw MRI data are not included in this repository.

---

## Data Preparation

The data preparation workflow includes:

- MATLAB dataset inspection and metadata extraction
- Patient-level class verification
- Patient-aware training/validation/test splitting
- Data-leakage checks
- Image and mask quality auditing
- Exact duplicate detection
- Conversion to 224 × 224 PNG images
- Preservation of tumor masks for quality control and interpretability

A small subset of images had a different original spatial resolution. These cases were manually reviewed and retained after confirming that the MRI slices and tumor masks were valid.

---

## Model

The final classifier uses **MobileNetV2 pretrained on ImageNet**.

MRI slices are grayscale images. Each slice is converted to three identical channels to make it compatible with the pretrained MobileNetV2 architecture.

### Training Strategy

Training was performed in two stages.

### Stage 1 — Transfer Learning

The MobileNetV2 backbone was frozen and only the new classification head was trained.

Best validation performance:

- Validation Accuracy: **85.83%**
- Validation Loss: **0.3768**

### Stage 2 — Fine-Tuning

The upper layers of MobileNetV2 were selectively unfrozen and fine-tuned using a lower learning rate.

Best validation performance:

- Validation Accuracy: **87.04%**
- Validation Loss: **0.3327**

The fine-tuned Stage 2 model was selected for final evaluation.

---

## Final Test Results

The final model was evaluated only after model selection using the untouched test set of **420 MRI slices from 35 patients**.

### Image-Level Performance

| Metric | Result |
|---|---:|
| Accuracy | **86.67%** |
| Balanced Accuracy | **84.88%** |
| Macro Precision | **86.33%** |
| Macro Recall | **84.88%** |
| Macro F1-score | **85.16%** |
| Weighted F1-score | **86.37%** |
| Macro ROC-AUC | **97.19%** |
| Weighted ROC-AUC | **97.38%** |
| Macro Average Precision | **93.99%** |

### Per-Class Performance

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Meningioma | 87.64% | 69.64% | 77.61% |
| Glioma | 89.39% | 94.15% | 91.71% |
| Pituitary Tumor | 81.95% | 90.83% | 86.17% |

Meningioma showed the lowest recall and represented the main source of classification errors.

---

## Patient-Level Evaluation

Because each patient contributes multiple MRI slices, slice probabilities were averaged for each patient to obtain a patient-level prediction.

| Metric | Result |
|---|---:|
| Patients | **35** |
| Correctly Classified | **31** |
| Accuracy | **88.57%** |
| Balanced Accuracy | **89.74%** |
| Macro F1-score | **88.46%** |
| Macro ROC-AUC | **97.10%** |

Patient-level aggregation improved overall performance compared with individual slice classification.

---

## Confusion Matrix

![Normalized Confusion Matrix](results/figures/test_confusion_matrix_normalized.png)

The most prominent error pattern occurred in the meningioma class, where some MRI slices were classified as glioma or pituitary tumor.

---

## ROC Analysis

![Test ROC Curves](results/figures/test_roc_curves.png)

Image-level one-vs-rest ROC-AUC values were high across all three classes.

---

## Precision-Recall Analysis

![Precision-Recall Curves](results/figures/test_precision_recall_curves.png)

Precision-recall analysis provides an additional view of classifier performance under the unequal class distribution.

---

## Error Analysis

The final model produced:

- **364 correct image-level predictions**
- **56 incorrect image-level predictions**

Errors were not distributed uniformly across the test set. Several misclassified slices were concentrated within a small number of patients.

Fourteen of the 56 incorrect image-level predictions had a maximum softmax score of at least 0.90, demonstrating that high model confidence does not necessarily imply a correct prediction.

![High-Confidence Misclassifications](results/figures/highest_confidence_misclassified_slices.png)

---

## Grad-CAM Interpretability

Grad-CAM was applied to the final MobileNetV2 feature maps to explore image regions contributing to model predictions.

Tumor masks were overlaid only for visual comparison.

![Grad-CAM Examples](results/figures/gradcam_correct_and_misclassified_cases.png)

The heatmaps sometimes overlapped with or surrounded the annotated tumor region, but the relationship was not consistent across cases.

Therefore, Grad-CAM outputs in this project should be interpreted only as qualitative indications of regions influencing the classifier and **not as tumor localization maps**.

---

## Repository Structure

    .
    ├── README.md
    ├── notebooks/
    │   ├── 01_Brain_MRI_Data_Exploration.ipynb
    │   └── 02_Brain_MRI_Model_Training.ipynb
    ├── data/
    └── results/
        ├── final_metrics_summary.csv
        └── figures/

### Notebook 1

`01_Brain_MRI_Data_Exploration.ipynb`

Covers dataset acquisition, exploration, patient-aware splitting, quality control, leakage checks, and preprocessing.

### Notebook 2

`02_Brain_MRI_Model_Training.ipynb`

Covers TensorFlow input pipelines, augmentation, MobileNetV2 transfer learning, fine-tuning, test evaluation, patient-level analysis, error analysis, and Grad-CAM.

---

## Limitations

This project has several important limitations:

- Only one public MRI dataset was used.
- The patient-level test set contains only 35 patients.
- No external dataset validation was performed.
- The reported final model was evaluated after a single primary training workflow.
- Softmax output scores are not calibrated clinical probabilities.
- Grad-CAM provides coarse qualitative explanations and should not be interpreted as tumor segmentation or localization.
- The model is not intended for clinical decision-making.

Potential future work includes external validation, repeated experiments with multiple random seeds, comparison with additional architectures, probability calibration, and more extensive explainability analysis.

---

## Tools and Libraries

- Python
- TensorFlow / Keras
- MobileNetV2
- NumPy
- Pandas
- scikit-learn
- Matplotlib
- Google Colab

---

## Reproducibility

The repository notebooks document the workflow from dataset preparation through final model evaluation.

Raw medical imaging data and trained model files are intentionally excluded from this repository. The notebooks contain the steps required to obtain and prepare the public dataset.

---

## Disclaimer

This repository is an educational medical image analysis project. The model has not undergone clinical validation and must not be used for diagnosis, treatment decisions, or patient care.
