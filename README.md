# DermaEquity AI

A high school machine-learning research prototype exploring skin-lesion image classification, dataset representation, and evaluation across recorded Fitzpatrick phototypes.

**Research use only. Not for diagnosis or medical decisions.**

## Observed results

The experiment was executed in Google Colab on December 21, 2026.

- 2,298 original research images; 1,568 selected images from 969 patients.
- Patient-separated train/validation/test splits; 16 potentially duplicate cross-patient pairs flagged.
- Held-out test: 292 images from 191 patients.
- Accuracy: 82.9%; balanced accuracy: 79.9%; ROC-AUC: 0.892.
- Only one Fitzpatrick V–VI test image: subgroup performance cannot be reliably estimated. Results are exploratory, not evidence of clinical fairness.

## Explore the project

- [Research report (draft)](RESEARCH_REPORT.md)
- [Reproducible Colab notebook](DermaEquity_AI.ipynb)
- [Aggregate test results](results.csv)
- [Project website source](index.html)

## Reproduce

Download the notebook and upload it to [Google Colab](https://colab.research.google.com/). Run cells in order; follow the data and research-use restrictions. GPU is helpful but optional. The notebook has cleared outputs for public sharing and suppresses sparse group metrics; the original run is represented in the aggregate results. It has not been rerun after public-copy edits. DDI evaluation was not performed. The classifier weights and original images are intentionally not included.

## Attribution and transparency

PAD-UFES-20: Pacheco et al., *Data in Brief* (2020), https://doi.org/10.1016/j.dib.2020.106221; data https://doi.org/10.17632/zr7vgbcyr2.1 (CC BY 4.0). Delivered through https://huggingface.co/datasets/chehablab/PAD-UFES-20.

This student research project was completed with ChatGPT assistance in code, research design, troubleshooting and drafting. The student ran the experiment and reviewed its outputs. Review and personalize the report before publishing. No personal photos or patient-level data should be uploaded.
