# NEMO-Seg: Learning from Hard Negatives on Normal Mucosa to Reduce False Alarms in Colorectal Polyp Segmentation

Code for the paper by Dhafer G. Honi and Laszlo Szathmary (University of Debrecen). It was evaluated on the
[FAR-POLYP-SEG](https://doi.org/10.1007/s10278-026-02268-5) colonoscopy benchmark.

NEMO-Seg has three parts:

- a frozen DINOv3 ViT-S/16 encoder with LoRA adapters,
- a ResNet-18 spatial-prior branch,
- a three-level fusion decoder.

It is trained with:

- frames of normal mucosa, using top-k blob suppression and hard-negative mining,
- clinical metadata (BBPS, age) as privileged information,
- soft boundary targets.

It has two operating modes. All metrics use five patient-grouped folds.

| Mode | FAR Dice | Patient Dice [95% CI] | Never-polyp false alarms | Kvasir-SEG Dice |
|---|---|---|---|---|
| NEMO-Seg-D (polyp frames only) | 0.802 ± 0.029 | 0.806 [0.776, 0.835] | 37.5% | 0.878 ± 0.005 |
| NEMO-Seg-S (normal-mucosa co-training) | 0.758 ± 0.039 | 0.763 [0.724, 0.798] | 8.4% | 0.876 ± 0.004 |

## Repository contents

```
NEMO_Seg_complete.ipynb            the full pipeline: training, evaluation, statistics and all paper figures
Fig1_study_design_NEMO_Seg.drawio  study design and architecture diagram (Fig. 1), editable in draw.io
requirements.txt                   Python dependencies
LICENSE                            MIT
```

## The notebook

`NEMO_Seg_complete.ipynb` has three parts. Each part reads what the previous part wrote to disk.

| Part | What it does | GPU |
|---|---|---|
| **A · Training and evaluation** | Data loading, model, five-fold training and testing, validation-selected inference (TTA, threshold, post-processing), comparison with the six FAR baselines, the NEMO-Seg-D ablation (no normal frames), inference speed, qualitative examples | Yes |
| **B · Statistics and figure data** | Patient-level Wilcoxon tests with Holm correction, McNemar tests, patient bootstrap 95% CIs (5,000 resamples), one CSV of source data per figure, `paper_numbers.csv`, data-preparation figure | No |
| **C · Manuscript figures** | Figs. 2–10 exactly as printed in the paper (vector PDF + 300 dpi PNG) | No |

The saved outputs of the original run are kept in the notebook, so you can read the results without running it.
Training is resumable: folds that are already trained are skipped. Parts B and C can be rerun on their own once
Part A has finished.

## Data

The data are not included. Download:

- FAR-POLYP-SEG: https://doi.org/10.5281/zenodo.20284781
- the FAR benchmark code, which provides the official splits, derived masks and per-frame baseline results: https://github.com/FAR-POLYP-SEG/Codes
- Kvasir-SEG and the CVC-ClinicDB / CVC-300 / CVC-ColonDB / ETIS-LaribPolypDB test sets, from their public sources.

Arrange them as follows:

```
polyp segmentation/
  FAR-Codes-ad3bf1c515/        FAR benchmark repository (splits/, derived/masks_png/, results/)
  Colonoscopy Dataset/         FAR-POLYP-SEG release (Patient1/, Patient2/, ...)
  data/TestDataset/            Kvasir, CVC-ClinicDB, CVC-300, CVC-ColonDB, ETIS-LaribPolypDB
  data/Kvasir-SEG/             full Kvasir-SEG (images/, masks/), optional
```

Set `PROJECT` to this folder. It is defined in three cells:

- the first code cell of Part A,
- section B.0,
- section B.10.

## Reproduce

```bash
# install PyTorch for your CUDA version first, e.g.
pip install torch==2.7.1 torchvision --index-url https://download.pytorch.org/whl/cu128
pip install -r requirements.txt
jupyter notebook NEMO_Seg_complete.ipynb      # Kernel → Restart & Run All
```

Outputs are written under `polyp segmentation/FAR_Model_Development/`:

```
nemo_seg_v2/                       NEMO-Seg-S: checkpoints, per-fold summaries, per-frame scores
nemo_seg_no_neg/                   NEMO-Seg-D
nemo_seg_v2/figures_paper/         source data (CSV) of every figure and paper_numbers.csv
nemo_seg_v2/figures_manuscript/    final figures Fig2–Fig10 (PDF + PNG)
```

**Evaluation protocol.** It is identical to FAR-POLYP-SEG:

- predictions are resampled to native resolution and thresholded at 0.5;
- ground-truth masks are binarized at 127;
- a false alarm is a largest 4-connected component of at least 100 px on a normal frame;
- model selection and all thresholds use validation patients only.

The experiments used Python 3.12 and PyTorch 2.7.1 (CUDA 12.8) on one NVIDIA RTX 4070 Laptop GPU.

## Citation

If you use this code, please cite the NEMO-Seg paper (the reference will be added on publication) and the FAR-POLYP-SEG paper:

Lalinia et al., *J Imaging Inform Med* (2026). https://doi.org/10.1007/s10278-026-02268-5

## License

The code is released under the MIT license. The datasets keep their own licenses.
