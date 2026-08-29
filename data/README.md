# Dataset

The raw medical imaging data are intentionally **not included** in this repository.

This project uses the public brain tumor MRI dataset released by Cheng et al. and hosted on Figshare (article ID: `1512427`).

## Dataset Summary

The dataset contains:

- 3,064 T1-weighted contrast-enhanced MRI slices
- 233 patients
- Three tumor classes:
  - Meningioma
  - Glioma
  - Pituitary tumor
- Patient identifiers
- Tumor boundary information
- Tumor segmentation masks

The original dataset is distributed as MATLAB `.mat` files.

## Use in This Project

The MRI slices were converted to 224 × 224 PNG images for model training.

Tumor masks were retained for:

- Data-quality inspection
- Visual verification
- Grad-CAM comparison

The tumor masks were **not used as input to the classifier**.

All train, validation, and test partitions were created at the **patient level** to prevent slices from the same patient appearing in more than one split.

## Obtaining the Data

Please obtain the original dataset directly from the official Figshare source rather than redistributing the MRI files through this repository.

The data preparation procedure is documented in:

`notebooks/01_Brain_MRI_Data_Exploration.ipynb`

That notebook covers dataset acquisition, extraction, metadata inspection, patient-aware splitting, quality control, and preprocessing.

## Citation

If you use the dataset, please cite the original dataset and associated work by Cheng et al. according to the citation information provided by the official dataset source.

## Privacy and Repository Policy

This repository does not redistribute:

- Raw MRI files
- Processed MRI image archives
- Tumor mask archives
- Patient-level data files containing identifiers

Only code, aggregate evaluation results, and selected figures required to document the project are included.
