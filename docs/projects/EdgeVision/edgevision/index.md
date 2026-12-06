# EdgeVision: compact vision models for embedded devices

<p class="project-meta">Master's thesis · 2026-12</p>

<span class="tag">Python</span> <span class="tag">PyTorch</span> <span class="tag">ROCm</span> <span class="tag">ONNX Runtime</span> <span class="tag">TFLite</span> <span class="tag">FastAPI</span> <span class="tag">Docker</span> <span class="tag">pytest</span> <span class="tag">edge AI</span> <span class="tag">continual learning</span> <span class="tag">knowledge distillation</span> <span class="tag">quantization</span> <span class="tag">model export</span>

!!! note ""
    The source code is private; get in touch to request access.

A camera watches a lab automation rack. If a hand enters the hazard zone, the machine must stop. The model that
decides this has to run on a small CPU-only embedded board, keep up with new conditions (gloves of a new colour, a
new rack) without forgetting the old ones, and stay accurate once it is shrunk to fit.

My master's thesis (University of Padova) built that pipeline during an internship at M31, on embedded
liquid-handling systems, using the company's own images and devices. EdgeVision is a follow-up study I did after the
internship: it rebuilds the pipeline on public data only and turns each step into a measured study, with several
seeds, 95% confidence intervals, and the approach without the improvement as the baseline every time. The studies
could not run on the laptop the thesis was written on; here they run on a desktop GPU.

![Synthetic lab scenes: the rack, and a hand (bare or gloved) inside or outside the hazard zone](media/hand_zone_scenes.jpg)

## Highlights

- **A public hand-in-zone dataset.** Hands from EgoHands (bare, or recoloured as blue, white, purple or black
  gloves) are composited onto synthetic racks: 6,000 balanced hand / no-hand samples with fixed splits.
- **Continual learning**: replay, EWC and their combinations, benchmarked on Split CIFAR-100 and on a stream of
  glove colours.
- **Knowledge distillation** from a ResNet-50 into the deployed MobileNetV3-Small, 15x smaller and 19x faster on a
  CPU.
- **INT8 quantization** that keeps the accuracy: the two layers that break MobileNetV3 were found, layer by layer,
  and kept in float.
- **Export to TFLite** for the device runtime, with every conversion path checked for correct outputs.
- **A FastAPI prediction service** in a 481 MB Docker image, about 600 requests per second per worker.
- **87 automated tests**, and every study is one script that resumes where it stopped.

![What the model sees: hand and no-hand crops of the zone](media/hand_zone_crops.jpg)

## How it works

```
Hand-in-zone dataset    EgoHands hands, gloves,
                        synthetic racks
        │
        ▼
Training                MobileNetV3-Small
  + continual learning  new gloves without forgetting
  + distillation        ResNet-50 teacher
        │
        ▼
Compression             mixed-precision INT8
                        (PTQ and QAT)
        │
        ▼
Export                  ONNX → TFLite
                        for the embedded runtime
        │
        ▼
Serving                 FastAPI + Docker
```

## Results

Each study has a short video: the same images go through each model variant, so you can see what the technique
changes. The examples were chosen to show the difference; every prediction is the real output of the trained model,
and the caption gives the accuracy on the whole test set.

### Continual learning


Split CIFAR-100, 10 tasks of 10 classes, one shared head, 3 seeds (mean ± 95% CI):

| Method | Final accuracy | Forgetting |
|---|---:|---:|
| Fine-tuning only (no protection) | 7.0 ± 1.2 | 63.3 ± 7.9 |
| EWC | 5.6 ± 0.6 | 54.1 ± 2.3 |
| EWC + replay | 18.7 ± 2.8 | **10.1 ± 4.0** |
| Replay | **29.1 ± 2.0** | 18.5 ± 4.2 |
| Retrain on everything (upper bound) | 61.5 ± 0.7 | 2.8 ± 0.8 |

![Split CIFAR-100: accuracy on the tasks seen so far](media/cl_cifar100.png){ .chart }

- **Replay does most of the work**, lifting final accuracy from 7% to 29%.
- **EWC alone does not help** when all classes share one head, which matches the literature.
- **EWC + replay forgets least**, about half as much as replay alone, at the cost of learning new tasks less well.
  That suits a safety model, where old behaviour must not regress.

On the hand-zone glove stream (bare hands, then four glove colours in turn, model trained from scratch),
fine-tuning alone ends at 60%, EWC + replay at 85%, and retraining on everything at 96%:

<video class="demo-video" src="media/compare_cl.webm" autoplay loop muted playsinline controls></video>


### Distillation

<video class="demo-video" src="media/compare_kd.webm" autoplay loop muted playsinline controls></video>


ResNet-50 teacher (97.4%) into MobileNetV3-Small, 3 seeds:

| Training data | Student alone | With distillation | Gain |
|---|---:|---:|---:|
| 9,469 images, student from scratch | 83.4 ± 1.9 | 84.4 ± 1.3 | +1.0 ± 3.1 (within noise) |
| 1,000 images, pretrained student | 88.6 ± 0.6 | **90.2 ± 0.4** | **+1.5 ± 1.0** |

Distillation pays off in the small-data regime, which is the size of a real hand dataset, and not when labels are
plentiful.

### INT8 quantization

<video class="demo-video" src="media/compare_quant.webm" autoplay loop muted playsinline controls></video>


MobileNetV3-Small at 95.4% in FP32:

| Variant | Accuracy | Size |
|---|---:|---:|
| FP32 | 95.4 | 6.6 MB |
| All layers INT8 (best of four calibration settings) | 42.9 | 1.8 MB |
| **Mixed INT8: stem and first depthwise conv in float** | **95.1** | **1.8 MB** |
| Mixed INT8 with quantization-aware training (PyTorch, 3 seeds) | 94.4 ± 0.5 | |

Quantizing every layer collapses the model. Checking one layer at a time found the cause in exactly two layers, whose
activation ranges are dozens of times wider than the rest. Keeping just those in float brings accuracy back to within
0.3 points of FP32, with a model 3.6x smaller and as fast. With the layers fixed, the calibration set barely matters:
10 images, or a single class, stay within about one point. Quantization-aware training adds about one point over
plain post-training quantization in the same runtime, but only after the layer choice is right.

### Export and serving

- Of the conversion paths to TFLite, only ONNX → TensorFlow (opset 13, batch 1, mixed INT8) gives correct INT8
  outputs on the device's older runtime. The newer converters are better for FP32 and modern runtimes.
- The FastAPI service answers about 600 requests per second per worker, and its predictions match the offline
  evaluation.

## Stack

Python 3.12 · PyTorch (ROCm on an RX 9070 XT) · torchvision · ONNX Runtime · TFLite · FastAPI · Docker · pytest · uv

<small>Data: EgoHands (IU Computer Vision Lab, CC BY 4.0), Imagenette (fast.ai, Apache-2.0), CIFAR-100
(Krizhevsky, 2009). No data, images or models from the M31 internship are used.</small>
