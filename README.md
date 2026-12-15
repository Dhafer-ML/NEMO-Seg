# NEMO-Seg: Learning from Hard Negatives on Normal Mucosa to Reduce False Alarms in Colorectal Polyp Segmentation

Code, per-frame results and figure source data for the paper by Dhafer G. Honi and Laszlo Szathmary
(University of Debrecen), evaluated on the FAR-POLYP-SEG benchmark.

NEMO-Seg combines a frozen DINOv3 ViT-S/16 encoder with LoRA, a ResNet-18 spatial-prior branch and a
three-level fusion decoder, and is trained with normal-mucosa frames (top-k blob suppression and hard-negative
mining), clinical metadata as privileged information and soft boundary targets. Two operating modes:

| Mode | FAR Dice | Patient Dice [95% CI] | Never-polyp false alarms | Kvasir-SEG Dice |
|---|---|---|---|---|
| NEMO-Seg-D (polyp frames only) | 0.802 ± 0.029 | 0.806 [0.776, 0.835] | 37.5% | 0.878 ± 0.005 |
| NEMO-Seg-S (normal-mucosa co-training) | 0.758 ± 0.039 | 0.763 [0.724, 0.798] | 8.4% | 0.876 ± 0.004 |

## Repository layout
```
notebooks/
  NEMO_Seg_FAR_final.ipynb               training and testing (5 patient-grouped folds), ablation, speed
  NEMO_Seg_paper_figures.ipynb           result figures and statistics
  NEMO_Seg_Fig_data_preparation.ipynb    data and target preparation figure
configs/                                 final configuration of both modes
results/nemo_seg_S, results/nemo_seg_D   per-fold summaries and per-frame scores (fold*/scores_*.csv)
figures_source_data/                     data behind every figure, paper_numbers.csv
figures/                                 figures (PDF) and the editable study-design diagram (draw.io)
```

## Data
The data are not included. Download
* FAR-POLYP-SEG: https://doi.org/10.5281/zenodo.20284781
* the benchmark code, official splits and per-frame baseline results: https://github.com/FAR-POLYP-SEG/Codes
* Kvasir-SEG and the CVC-ClinicDB / CVC-300 / CVC-ColonDB / ETIS-LaribPolypDB test sets (public sources).

Expected folder (set `PROJECT` in the first code cell of each notebook; it currently reads `path\to\polyp segmentation`):
```
polyp segmentation/
  FAR-Codes-ad3bf1c515/        benchmark repository (splits/, derived/masks_png/, results/)
  Colonoscopy Dataset/         FAR-POLYP-SEG release (PatientX/...)
  data/TestDataset/            Kvasir, CVC-ClinicDB, CVC-300, CVC-ColonDB, ETIS-LaribPolypDB
  data/Kvasir-SEG/             full Kvasir-SEG (images/, masks/)
```

## Reproduce
```
pip install -r requirements.txt
jupyter notebook notebooks/NEMO_Seg_FAR_final.ipynb        # trains NEMO-Seg-S and NEMO-Seg-D, writes results
jupyter notebook notebooks/NEMO_Seg_paper_figures.ipynb    # figures and statistics
```
All evaluation follows the FAR-POLYP-SEG protocol: predictions resampled to native resolution and thresholded
at 0.5, masks binarized at 127, false alarm = largest 4-connected component >= 100 px on a normal frame.
Experiments used Python 3.12, PyTorch 2.7.1 (CUDA 12.8) on one NVIDIA RTX 4070 Laptop GPU.

## Citation
If you use this code, please cite the NEMO-Seg paper (reference to be added on publication) and
FAR-POLYP-SEG: Lalinia et al., J Imaging Inform Med (2026), https://doi.org/10.1007/s10278-026-02268-5

## License
Code: MIT. The datasets keep their own licences.
