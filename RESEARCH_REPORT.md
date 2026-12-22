# DermaEquity AI
## Evaluating skin-lesion image classification and representation across Fitzpatrick phototypes

High school research project | Experiment completed December 21, 2026

### Abstract

This educational study examined a machine-learning classifier that distinguished selected benign and malignant skin-lesion image labels, with an emphasis on how well different recorded Fitzpatrick phototypes were represented in the data. The original PAD-UFES-20 dataset contained 2,298 photographs. After excluding actinic keratosis, the study included 1,568 images from 969 patients. Frozen MobileNetV2 image features were used to train two logistic regression classifiers. Training, validation and testing were separated by patient and suspected duplicate image groups. The model selected using validation balanced accuracy achieved 82.9% accuracy, 79.9% balanced accuracy, and 0.892 ROC-AUC on 292 previously held-out images from 191 patients. Subgroup evaluation was limited by unequal representation and missing phototype data: only one test image was from types V–VI. The findings demonstrate the importance of representation and transparent limitations when evaluating dermatology AI; they do not establish clinical reliability, causal bias, or fairness.

### Research question

How does the performance of an image-only classifier of selected skin lesion labels vary across recorded Fitzpatrick phototypes, and how does dataset representation limit the assessment?

A motivating expectation was that unequal representation could affect the model's measured performance. No formal preregistration or significance test was performed.

### Background and data

PAD-UFES-20 contains smartphone photographs of six skin-lesion categories collected through a dermatology program in Brazil. The dataset was accessed via the Chehab Lab mirror after the original download endpoint refused access. Fitzpatrick phototype, which describes skin response to sunlight, is an imperfect proxy for skin color and should not be treated as race or ethnicity.

The task grouped basal cell carcinoma (BCC), squamous cell carcinoma (SCC, including Bowen's disease) and melanoma (MEL) as malignant dataset labels; nevus (NEV) and seborrheic keratosis (SEK) were benign labels. Actinic keratosis (ACK) was excluded because its premalignant status does not fit the binary research question.

| Phototype | Benign | Malignant | Total |
|---|---:|---:|---:|
| I–II | 65 | 783 | 848 |
| III–IV | 54 | 301 | 355 |
| V–VI | 3 | 5 | 8 |
| Unknown | 357 | 0 | 357 |
| Total | 479 | 1,089 | 1,568 |

Recorded phototype was missing in 74.5% of benign images and 0% of malignant images. This nonrandom missingness limits subgroup interpretation.

### Methodology

1. Prepared labeled image data and checked required metadata.
2. Used exact and perceptual image fingerprints to flag potentially duplicated images. The audit identified 16 suspicious cross-patient image pairs; the relevant patient groups were kept together.
3. Separated patients into training (931 images, 585 patients), validation (345 images, 193 patients), and held-out testing (292 images, 191 patients).
4. Used MobileNetV2 pretrained on ImageNet as a frozen feature extractor. Image pixels, not the patient identifier or phototype metadata, were predictive inputs.
5. Fitted unweighted and class-balanced logistic regression on training features, with feature scaling learned on training data only.
6. Selected the unweighted model on validation balanced accuracy (78.5% vs. 78.1%). Validation ROC-AUC was 0.862 and 0.863, respectively. Fixed a 0.5 score threshold and evaluated the selected classifier on held-out images without test-driven tuning.

### Results

| Test metric | Value |
|---|---:|
| Accuracy | 82.9% (242/292) |
| Balanced accuracy | 79.9% |
| Sensitivity | 88.0% (176/200) |
| Specificity | 71.7% (66/92) |
| ROC-AUC | 0.892 |
| Average precision | 0.947 |
| Majority-label baseline accuracy | 68.5% |
| Majority-label balanced accuracy | 50.0% |

| Fitzpatrick group | Test images | Malignant / benign | Sensitivity | Specificity | Balanced accuracy |
|---|---:|---:|---:|---:|---:|
| I–II | 155 | 148 / 7 | 88.5% | 71.4% | 80.0% |
| III–IV | 57 | 51 / 6 | 86.3% | 83.3% | 84.8% |
| V–VI | 1 | Insufficient data | Not reported | Not reported | Not estimable |
| Unknown | 79 | No malignant images | Not estimable | Not reported | Not estimable |

Sparse subgroup performance is not reported in this public write-up. The overall classifier mislabeled 24 malignant research images and 26 benign research images; these are dataset errors, not clinical outcomes.

### Discussion and limitations

The model outperformed a majority-label baseline. Comparing groups I–II and III–IV descriptively, sensitivity differed by approximately 2.2 percentage points, while specificity differed by approximately 11.9 percentage points. Only seven benign images in I–II and six in III–IV contributed to subgroup specificity, so these differences may be unstable. With one image in V–VI, the experiment cannot estimate reliable performance in that group. Missing phototype information was strongly associated with diagnosis category, and could distort comparisons. Fitzpatrick type is not a direct measure of pigmentation. Photographs vary in lighting, devices, lesion type and clinical context. Some benign diagnoses reflect clinical consensus rather than biopsy. Multiple images per patient may remain correlated within splits, and duplicate detection cannot guarantee the absence of every similar image. No confidence intervals or significance testing were conducted; this is a one-dataset exploratory study, without independent external validation. Test results cannot establish causation, clinical safety, or population-level fairness.

### Conclusion and next steps

The experiment shows how a functioning AI classifier can achieve reasonable overall dataset performance while leaving major questions about representation unresolved. A stronger future experiment would obtain permission to evaluate on a more balanced external dataset such as Stanford's Diverse Dermatology Images (DDI), assess patient-level uncertainty, and investigate label and missingness differences. No DDI images or results were used here.

### Research transparency

This is an educational prototype, not a diagnostic application. The student executed the notebook in Colab, addressed a dataset-download issue with AI assistance, inspected outputs, and saved the actual results. ChatGPT assisted with project design, coding, troubleshooting, and drafting this report. The student should personalize this section with the reasoning and interpretation they can independently explain before publication. This report is a draft, not a peer-reviewed publication.

### References

- Pacheco, A. G. C. et al. (2020). PAD-UFES-20: A skin lesion dataset composed of patient data and clinical images collected from smartphones. *Data in Brief*, 32, 106221. https://doi.org/10.1016/j.dib.2020.106221
- PAD-UFES-20 dataset v1, CC BY 4.0. https://doi.org/10.17632/zr7vgbcyr2.1
- Chehab Lab mirror of PAD-UFES-20 (data delivery). https://huggingface.co/datasets/chehablab/PAD-UFES-20
- Daneshjou, R. et al. (2022). Disparities in dermatology AI performance on a diverse, curated clinical image set. *Science Advances*. DDI information: https://ddi-dataset.github.io/index.html (future work only; access agreement applies).
