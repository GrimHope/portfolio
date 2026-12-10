# Marco Falanga

**ML Engineer · Edge AI e software embedded**

Sono un machine learning engineer con laurea magistrale in Ingegneria Informatica (Artificial Intelligence & Robotics) all'Università degli Studi di Padova.
Ho portato in produzione modelli di visione quantizzati e ad apprendimento continuo su hardware embedded con sola CPU, realizzato un servizio di agenti LLM containerizzato e testato, e verificato software avionico safety-critical secondo DO-178C.
Porto i modelli su hardware reale e rendo i sistemi di AI misurabili, testabili e affidabili.

Questo sito raccoglie documentazione e demo dei miei progetti: corsi universitari, tesi, lavoro e progetti personali.
Il codice della maggior parte dei progetti è privato; ogni pagina spiega cosa fa il progetto, come è stato realizzato e quali risultati ha prodotto.

## In evidenza

<!-- featured:start -->
<div class="project-card" markdown>
<h3><a href="projects/EdgeVision/edgevision/">EdgeVision: compact vision models for embedded devices</a></h3>
<p class="project-meta">Master's thesis · 2026-12</p>
<p>Follow-up study of my M31 internship thesis, on public data. A small CNN that spots hands in a lab hazard zone, then made to learn new conditions without forgetting, distilled, quantized to INT8 and served over FastAPI. Every technique measured on public data over several seeds.</p>
<span class="tag">Python</span> <span class="tag">PyTorch</span> <span class="tag">ROCm</span> <span class="tag">ONNX Runtime</span> <span class="tag">TFLite</span> <span class="tag">FastAPI</span> <span class="tag">Docker</span> <span class="tag">pytest</span> <span class="tag">edge AI</span> <span class="tag">continual learning</span> <span class="tag">knowledge distillation</span> <span class="tag">quantization</span> <span class="tag">model export</span>
</div>

<div class="project-card" markdown>
<h3><a href="projects/Kosmos2/kosmos2/">Kosmos 2.0: safe live editing of shared databases</a></h3>
<p class="project-meta">Bachelor's thesis · 2026-11</p>
<p>Several people browse and edit shared MariaDB, PostgreSQL or MongoDB databases from the browser at once. Changes appear live, and concurrent saves become a field-by-field merge instead of overwriting each other.</p>
<span class="tag">Python</span> <span class="tag">FastAPI</span> <span class="tag">SQLAlchemy</span> <span class="tag">PostgreSQL</span> <span class="tag">MariaDB</span> <span class="tag">MongoDB</span> <span class="tag">Docker</span> <span class="tag">Qwen2.5</span> <span class="tag">concurrency</span> <span class="tag">optimistic locking</span> <span class="tag">Server-Sent Events</span> <span class="tag">text-to-SQL</span>
</div>

<div class="project-card" markdown>
<h3><a href="projects/chiron-agent/chiron-agent/">Chiron: a data-analysis agent as a service</a></h3>
<p class="project-meta">Technical assignments · 2026-10</p>
<p>Ask a question about a CSV file; an LLM agent writes and runs Python in a sandbox and returns the answer, a chart and its full reasoning trace over an HTTP API.</p>
<span class="tag">Python</span> <span class="tag">FastAPI</span> <span class="tag">SQLite</span> <span class="tag">Plotly</span> <span class="tag">Docker</span> <span class="tag">pytest</span> <span class="tag">LLM agents</span> <span class="tag">ReAct</span> <span class="tag">sandboxing</span> <span class="tag">hexagonal architecture</span>
</div>

<div class="project-card" markdown>
<h3><a href="projects/MasterChefsRAG/masterchefsrag/">Master Chef's RAG</a></h3>
<p class="project-meta">Personal projects · 2026-11</p>
<p>A recipe assistant over 50,000 recipes that understands constraints like time, diet and ingredients, cites its sources and declines what it cannot answer.</p>
<span class="tag">Python</span> <span class="tag">FastAPI</span> <span class="tag">React</span> <span class="tag">BM25</span> <span class="tag">bge-small</span> <span class="tag">Qwen2.5</span> <span class="tag">RAG</span> <span class="tag">LLM</span> <span class="tag">information retrieval</span> <span class="tag">evaluation</span>
</div>

<div class="project-card" markdown>
<h3><a href="projects/SentinelLens/sentinellens/">SentinelLens: land-cover classification from Sentinel-2 imagery</a></h3>
<p class="project-meta">Personal projects · 2026-12</p>
<p>A multi-branch CNN that reads the 13 spectral bands and 12 spectral indices of Sentinel-2 patches, with a 57-run ablation of what each design choice is worth. 99.09 ± 0.04% test accuracy on EuroSAT MS, up from 93.98% for the approach without the improvements.</p>
<span class="tag">Python</span> <span class="tag">PyTorch</span> <span class="tag">ROCm</span> <span class="tag">uv</span> <span class="tag">pytest</span> <span class="tag">remote sensing</span> <span class="tag">multispectral imaging</span> <span class="tag">image classification</span> <span class="tag">ablation study</span>
</div>

<!-- featured:end -->

[Tutti i progetti](projects/index.md){ .md-button } [Chi sono](about.md){ .md-button }
