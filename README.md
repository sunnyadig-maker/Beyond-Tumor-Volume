# Beyond Tumor Volume: A Size-Adjusted Radiomic Machine Learning Audit of Prognostic and Histologic CT Biomarkers in Non-Small Cell Lung Cancer.

These notebooks turn CT scans and tumour outlines into radiomic features. Each one runs in Google Colab: it installs PyRadiomics, downloads the scans and outlines, measures the features and saves them to a CSV, then deletes the images.

**Settings used everywhere:** PyRadiomics installed from GitHub at commit `8ed5793` (there's no prebuilt package for current Python), default settings (bin width 25, no resampling, original image), all feature classes enabled. That gives the same 107 features in every cohort: shape, first-order, GLCM, GLRLM, GLSZM, GLDM and NGTDM.

```bash
pip install "git+https://github.com/AIM-Harvard/pyradiomics.git@8ed579383b44806651c463d5e691f3b2b57522ab"
```

| Notebook | Cohort | Tumour outline | Output | Used for |
|---|---|---|---|---|
| `01_lung1_original_extraction_june2026_HAS_MASK_BUG.ipynb` | Lung1 | Radiation oncologists' RTSTRUCT, read with rt-utils | `radiomic_features.csv` | First analyses. **Superseded** (see below) |
| `02_lung1_official_outline_extraction.ipynb` | Lung1 | Official GTV-1 outline (DICOM SEG, Imaging Data Commons) | `lung1_gtv_features.csv` | **Main corrected features** |
| `03_stanford_extraction.ipynb` | Stanford NSCLC Radiogenomics (144 patients) | Expert outline (DICOM SEG) | `stanford_features.csv`, `stanford_clinical_labels.csv` | External test |
| `04_tumour_and_10mm_ring_features.ipynb` | Lung1 or Stanford | Official outline plus a 10 mm ring around it | `ring_features_<cohort>.csv` | Ring analysis; first re-measurement of Lung1 |
| `05_filtered_LoG_wavelet_features.ipynb` | Stanford, then Lung1 | Official outline | `filtered_features_<cohort>.csv` | Filtered-feature check (Lung1 run not finished) |
| `06_lung_pet_ct_dx_extraction.ipynb` | Lung-PET-CT-Dx | AI-made outline ("Nodule" segment) | `lungdx_features.csv` | Subtype check |
| `07_size_audit_cohorts_crlm_hcc.ipynb` | Colorectal-Liver-Metastases, HCC-TACE-Seg | Expert "mass" segments, merged | `features_crlm.csv`, `features_hcc.csv` | Four-cohort size audit |

## The mask bug in notebook 01

Notebook 01 builds the tumour mask with:

```python
sitk.GetImageFromArray(mask_array.transpose(2, 1, 0))   # wrong
```

rt-utils returns masks as (rows, columns, slices), so the correct order is:

```python
sitk.GetImageFromArray(mask_array.transpose(2, 0, 1))   # right
```

The wrong order mirrors the outline across each slice's diagonal. The images are square (512 × 512), so no error is raised and the voxel count stays the same, but most first-order and texture features end up measured on lung tissue instead of tumour. The batch loop also takes the first structure with "GTV" in its name rather than GTV-1, and its shape features disagree with the official outlines (Spearman about 0.4). Notebook 01 is kept for the record. All main results use notebook 02's features.

## Notes

- Saved outputs (CT overlay pictures, progress logs) were cleared before upload.
- Not included: two earlier copies of the Stanford notebook (a 3-patient test run and a near-identical rerun) and an empty notebook.
- The scans and outlines are public: NSCLC-Radiomics, NSCLC Radiogenomics, Lung-PET-CT-Dx, Colorectal-Liver-Metastases and HCC-TACE-Seg, via TCIA and Imaging Data Commons. Each collection has its own licence.
