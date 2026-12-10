# SentinelLens: land-cover classification from Sentinel-2 imagery

<p class="project-meta">Personal projects · 2026-12</p>

<span class="tag">Python</span> <span class="tag">PyTorch</span> <span class="tag">ROCm</span> <span class="tag">uv</span> <span class="tag">pytest</span> <span class="tag">remote sensing</span> <span class="tag">multispectral imaging</span> <span class="tag">image classification</span> <span class="tag">ablation study</span>

!!! note ""
    The source code is private; get in touch to request access.

Land-cover classification of Sentinel-2 satellite image patches. A multi-branch convolutional
network reads the 13 spectral bands and 12 spectral indices in separate branches, and a controlled
ablation of 19 configurations × 3 seeds measures what each design choice is worth.

**99.09 ± 0.04% test accuracy on EuroSAT MS** (10 classes, 5,400 held-out patches), up from
93.98 ± 0.46% for the approach without the improvements: about 85% fewer mistakes with the same
network.

## See it in action

<video class="demo-video" src="media/demo.mp4" autoplay loop muted playsinline controls style="max-width:360px"></video>

Held-out test patches, one per frame: true colour on the left, near-infrared on the right, and the
model's three most likely classes.

## Highlights

- **A reproducible ablation, not a single lucky run.** Every number is the mean of 3 seeds on a
  fixed stratified split. The model is chosen on validation loss, and the test set is used once per run.
- **The training recipe matters more than the architecture.** Learning rate, fresh augmentation,
  dataset-level normalisation and lossless flips and rotations add 5.1 points. Squeeze-and-excitation
  and CBAM attention add nothing measurable on top.
- **Multispectral input pays off.** 13 bands beat RGB by 0.6 points, a third fewer errors, and the
  spectral indices add a little more.
- **A GPU-resident data pipeline.** The whole dataset (2.9 GB) lives in GPU memory as integers.
  Indices, normalisation and augmentation are computed per batch on the GPU, with no data-loader
  workers. A 60-epoch run takes about 25 minutes on one consumer GPU (RX 9070 XT, ROCm).
- **One configurable pipeline.** Every experiment is a small YAML file that inherits from another,
  so the chain of configs reads as the ablation itself. 30 tests run on the CPU.

![One correct test patch per class, plus the two most confident mistakes](media/predictions.png){ .chart }

## How it works

```
13 bands + spectral indices
64 × 64 pixels
        │
        ▼
3 spectral branches
  visible + NIR + water and
    vegetation indices
  red edge + SWIR + soil and
    moisture indices
  atmospheric + visible bands
  each: 2 conv layers, 64 ch
        │
        ▼
concatenate
        │
        ▼
3 conv stages
256 → 512 → 1024 channels
        │
        ▼
fully connected head
1024 → 512 → 10 classes
```

## Results

### Training recipe

Each row adds one change to the row above, on the same network.

| Step | Accuracy (%) | Macro-F1 (%) |
|---|---|---|
| The approach without the improvements | 93.98 ± 0.46 | 93.84 ± 0.51 |
| + correctly sized one-cycle schedule | 93.94 ± 0.65 | 93.83 ± 0.65 |
| + peak learning rate 1e-2 | 96.93 ± 0.30 | 96.86 ± 0.32 |
| + fresh augmentation every epoch | 97.82 ± 0.16 | 97.76 ± 0.16 |
| + dataset-level normalisation | 98.63 ± 0.15 | 98.60 ± 0.15 |
| **+ flips and 90° turns only** | **99.09 ± 0.04** | **99.04 ± 0.04** |

- **The learning rate is the largest single gain (+3.0 points).** The schedule fix changes nothing
  by itself, but matters once the learning rate is right.
- **Fresh augmentation (+0.9).** One fixed augmented copy per image lets the network memorise the
  copies; drawing new ones every epoch removes that.
- **Dataset-level normalisation (+0.8).** Normalising each image by its own statistics throws away
  absolute reflectance, which is what separates a dark lake from a dark forest.
- **Lossless augmentation (+0.5).** Flips and 90° turns keep every pixel exact, and overhead imagery
  has no "up".

The spread between seeds also shrinks tenfold.

![Test accuracy of every run, grouped by study](media/ablation_accuracy.png){ .chart }

### Architecture, inputs and size

On the best recipe.

| Variant | Accuracy (%) | Params (M) |
|---|---|---|
| 3 overlapping branches (best) | 99.09 ± 0.04 | 36.2 |
| 4 disjoint spectral branches | 99.04 ± 0.08 | 36.4 |
| + squeeze-and-excitation | 99.01–99.02 | 36.4 |
| + CBAM | 98.90–99.02 | 36.4 |
| one branch, all channels | 98.94 ± 0.19 | 35.8 |
| ResNet-18, all channels | 98.80 ± 0.06 | 11.2 |
| global-average-pool head | 98.94 ± 0.04 | 20.6 |
| 13 bands, no indices | 98.91 ± 0.09 | 36.2 |
| RGB only | 98.28 ± 0.05 | 35.8 |

- **Attention adds nothing measurable** once the recipe is right, and CBAM in every branch costs
  50% more training time.
- **A global-average-pool head** removes almost half the parameters for 0.1 point.
- On a harder split with half the data for testing, the improved model reaches 98.86% against
  93.39% for the approach without the improvements.

### Where it still fails

![Confusion matrix of the best configuration, summed over 3 seeds](media/confusion_best.png){ .chart }

148 mistakes out of 16,200 test predictions over the 3 seeds. They fall between classes that also
look alike on the ground: annual vs permanent crops, pasture vs annual crops, industrial sites next
to highways, and rivers vs lakes.

### What each branch is used for

![Recall lost per class when one branch is blanked](media/branch_drop.png){ .chart }

Blanking one branch at a time shows what the trained network relies on. The visible + NIR and index
branches carry the decision, the index branch alone handles rivers, pasture and forest, and the red
edge and SWIR branches act as backups. Water survives the loss of any single branch.

## Stack

Python 3.12 · PyTorch (ROCm on an RX 9070 XT) · uv · pytest · ruff

<small>Data: EuroSAT MS (Helber, Bischke, Dengel and Borth, IEEE JSTARS 2019), MIT licence, contains
Copernicus Sentinel data.</small>

## Origin

SentinelLens is the rebuild of a land-cover project I first made for the Deep Learning course of my
M.Sc. at the University of Padova.
