# Tutti i progetti

<!-- generated:start -->
## Tesi

### Master's thesis

<div class="project-card" markdown>
<h3><a href="EdgeVision/edgevision/">EdgeVision: compact vision models for embedded devices</a></h3>
<p class="project-meta">Master's thesis · 2026-12</p>
<p>Follow-up study of my M31 internship thesis, on public data. A small CNN that spots hands in a lab hazard zone, then made to learn new conditions without forgetting, distilled, quantized to INT8 and served over FastAPI. Every technique measured on public data over several seeds.</p>
<span class="tag">Python</span> <span class="tag">PyTorch</span> <span class="tag">ROCm</span> <span class="tag">ONNX Runtime</span> <span class="tag">TFLite</span> <span class="tag">FastAPI</span> <span class="tag">Docker</span> <span class="tag">pytest</span> <span class="tag">edge AI</span> <span class="tag">continual learning</span> <span class="tag">knowledge distillation</span> <span class="tag">quantization</span> <span class="tag">model export</span>
</div>

### Bachelor's thesis

<div class="project-card" markdown>
<h3><a href="Kosmos2/kosmos2/">Kosmos 2.0: safe live editing of shared databases</a></h3>
<p class="project-meta">Bachelor's thesis · 2026-11</p>
<p>Several people browse and edit shared MariaDB, PostgreSQL or MongoDB databases from the browser at once. Changes appear live, and concurrent saves become a field-by-field merge instead of overwriting each other.</p>
<span class="tag">Python</span> <span class="tag">FastAPI</span> <span class="tag">SQLAlchemy</span> <span class="tag">PostgreSQL</span> <span class="tag">MariaDB</span> <span class="tag">MongoDB</span> <span class="tag">Docker</span> <span class="tag">Qwen2.5</span> <span class="tag">concurrency</span> <span class="tag">optimistic locking</span> <span class="tag">Server-Sent Events</span> <span class="tag">text-to-SQL</span>
</div>

## Progetti personali

### Technical assignments

<div class="project-card" markdown>
<h3><a href="chiron-agent/chiron-agent/">Chiron: a data-analysis agent as a service</a></h3>
<p class="project-meta">Technical assignments · 2026-10</p>
<p>Ask a question about a CSV file; an LLM agent writes and runs Python in a sandbox and returns the answer, a chart and its full reasoning trace over an HTTP API.</p>
<span class="tag">Python</span> <span class="tag">FastAPI</span> <span class="tag">SQLite</span> <span class="tag">Plotly</span> <span class="tag">Docker</span> <span class="tag">pytest</span> <span class="tag">LLM agents</span> <span class="tag">ReAct</span> <span class="tag">sandboxing</span> <span class="tag">hexagonal architecture</span>
</div>

### Personal projects

<div class="project-card" markdown>
<h3><a href="MasterChefsRAG/masterchefsrag/">Master Chef's RAG</a></h3>
<p class="project-meta">Personal projects · 2026-11</p>
<p>A recipe assistant over 50,000 recipes that understands constraints like time, diet and ingredients, cites its sources and declines what it cannot answer.</p>
<span class="tag">Python</span> <span class="tag">FastAPI</span> <span class="tag">React</span> <span class="tag">BM25</span> <span class="tag">bge-small</span> <span class="tag">Qwen2.5</span> <span class="tag">RAG</span> <span class="tag">LLM</span> <span class="tag">information retrieval</span> <span class="tag">evaluation</span>
</div>

<div class="project-card" markdown>
<h3><a href="SentinelLens/sentinellens/">SentinelLens: land-cover classification from Sentinel-2 imagery</a></h3>
<p class="project-meta">Personal projects · 2026-12</p>
<p>A multi-branch CNN that reads the 13 spectral bands and 12 spectral indices of Sentinel-2 patches, with a 57-run ablation of what each design choice is worth. 99.09 ± 0.04% test accuracy on EuroSAT MS, up from 93.98% for the approach without the improvements.</p>
<span class="tag">Python</span> <span class="tag">PyTorch</span> <span class="tag">ROCm</span> <span class="tag">uv</span> <span class="tag">pytest</span> <span class="tag">remote sensing</span> <span class="tag">multispectral imaging</span> <span class="tag">image classification</span> <span class="tag">ablation study</span>
</div>

## Corsi universitari

### Operations Research 2 (M.Sc.)

<div class="project-card" markdown>
<h3>TSPSolver: heuristics and branch-and-cut for the travelling salesman problem</h3>
<p class="project-meta">Operations Research 2 (M.Sc.) · 2022-08</p>
<p>A C solver for the symmetric TSP with the main families of methods side by side: constructive heuristics, tabu search, VNS, simulated annealing, a genetic algorithm, CPLEX branch-and-cut and matheuristics. On ten TSPLIB instances, VNS ends 0.23% above the optimum on average after 10 seconds.</p>
<span class="tag">C</span> <span class="tag">CPLEX</span> <span class="tag">CMake</span> <span class="tag">combinatorial optimisation</span> <span class="tag">travelling salesman problem</span> <span class="tag">metaheuristics</span> <span class="tag">mixed-integer programming</span>
</div>

### Computer Vision (M.Sc.)

<div class="project-card" markdown>
<h3>Billiard ball detection and tracking</h3>
<p class="project-meta">Computer Vision (M.Sc.) · 2024-07</p>
<p>A classical C++/OpenCV pipeline for broadcast pool videos: it finds the table, detects and classifies the balls, tracks them and draws a top-view minimap of their paths. On a 10-clip benchmark it reaches 0.76 detection mAP@0.5, 0.71 segmentation mIoU and 0.74 mAP for balls tracked to the last frame.</p>
<span class="tag">C++</span> <span class="tag">OpenCV</span> <span class="tag">CMake</span> <span class="tag">object detection</span> <span class="tag">segmentation</span> <span class="tag">object tracking</span> <span class="tag">homography</span> <span class="tag">sports analytics</span>
</div>

### Deep Learning (M.Sc.)

<div class="project-card" markdown>
<h3>RNA m5U modification site prediction</h3>
<p class="project-meta">Deep Learning (M.Sc.) · 2025-06</p>
<p>A custom MATLAB deep network that predicts m5U modification sites in RNA sequence windows, using learned per-position scale and shift of the base embeddings, residual 1D convolutions and multi-head attention. On the Deep-m5U benchmark test set (Noor et al., 2024) it reaches 89.8% accuracy (MCC 0.79), 87.3 ± 1.2% over five seeds on the windows not seen in training.</p>
<span class="tag">MATLAB</span> <span class="tag">Deep Learning Toolbox</span> <span class="tag">bioinformatics</span> <span class="tag">RNA modification</span> <span class="tag">sequence classification</span> <span class="tag">attention</span>
</div>

<div class="project-card" markdown>
<h3>Risiko! army detector</h3>
<p class="project-meta">Deep Learning (M.Sc.) · 2025-05</p>
<p>A Tiny YOLOv4 detector in MATLAB that finds the tanks and flags of six armies on Risiko! board photos, trained on synthetic renders and fine-tuned on a few real photos; tiled detection lifts real-photo mAP@0.5 from 0.003 to 0.68.</p>
<span class="tag">MATLAB</span> <span class="tag">Computer Vision Toolbox</span> <span class="tag">Deep Learning Toolbox</span> <span class="tag">YOLOv4</span> <span class="tag">object detection</span> <span class="tag">synthetic data</span> <span class="tag">sim-to-real</span> <span class="tag">small objects</span> <span class="tag">tiling</span>
</div>

<!-- generated:end -->
