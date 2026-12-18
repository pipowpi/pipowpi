<h1 align="center">Hi, I'm Gopi 👋</h1>
<p align="center"><b>Software and systems engineer</b> · MS in Computer Science at Stony Brook University (computer vision, VLMs)</p>

<p align="center">
  <a href="https://pipowpi.github.io"><img src="https://img.shields.io/badge/Portfolio-pipowpi.github.io-FFB224?style=flat-square" alt="Portfolio"></a>
  <a href="https://pipowpi.github.io/assets/files/Gopi-Krishna-Kanugula-Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-38C9B0?style=flat-square" alt="Resume"></a>
  <a href="https://linkedin.com/in/gopi-krishna-kanugula/"><img src="https://img.shields.io/badge/LinkedIn-Gopi_Krishna_Kanugula-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:pi.kanugula@gmail.com"><img src="https://img.shields.io/badge/Email-pi.kanugula%40gmail.com-FF6B57?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I've spent eight years building software and ML systems, and now I'm going deeper into the intelligence behind them. I design and build applications and the platforms behind them, and when something breaks, I trace the fault through every layer, from the application code and the database to the operating system and the cluster. At Stony Brook I'm studying vision-language models, and building LLM agents on the side.

> 🎓 **Now:** MS in Computer Science at Stony Brook University, graduating May 2027<br>
> 💼 **Next:** open to systems, infrastructure and applied AI roles from June 2027

---

## 🔧 Industry work

My industry work lives in private repositories, so here is the short version.

### ⚡ NVIDIA · RTX CI for PyTorch on Windows · 2025 - 2026

PyTorch had no CI that tested its Windows builds on GPUs. I designed and built one: Windows VMs with dedicated GPUs, created on demand on Kubernetes, fed by a pull-based job service I wrote as an alternative to GitHub's Actions Runner Controller.

- 🖥️ Built PyTorch CI support for **NVIDIA DGX Spark**
- 🔁 Redesigned the core service for PyTorch's move to **out-of-tree CI**, without pipeline downtime
- 🛡️ Led a **STRIDE threat analysis** of the CI system

### 🧩 Abzooba · Xpresso.ai MLOps platform · 2020 - 2024

Four years on one MLOps platform, growing from software engineer to its core architect and technical lead.

- 🗂️ Built its **data versioning system** from scratch: a local drive for datasets and models that keeps track of both through training and inference
- 🚀 Migrated the backend services from **Flask to FastAPI** on a short timeline, doubling API throughput
- 📉 Cut **model inference compute by 75%** by optimizing inference and serving
- 🔌 Added **pluggable LLM support**, with API wrappers and evaluation tooling to swap models without changing the platform
- 👥 Mentored four engineers and ran regular DevOps and MLOps training sessions

---

## 🧪 What I'm building now

| Project | What it is | Stack | Status |
| --- | --- | --- | --- |
| [**Multimodal AI Lecture Scribe**](https://pipowpi.github.io/projects/#lecture-scribe) | Turns a recorded lecture into notes by combining transcription, whiteboard extraction and note synthesis, all running locally on a 32 GB Mac | Python, MLX, local VLMs | 🟢 In progress |
| [**My cats' way of life**](https://pipowpi.github.io/projects/#my-cats-way-of-life) | A home camera, object tracking and a local VLM that keep a daily diary of what my cats get up to, all running locally | Python, computer vision, local VLMs | 🟡 Planned |
| [**pipowpi.github.io**](https://github.com/pipowpi/pipowpi.github.io) | My portfolio: React rendered to static HTML, with accessibility, speed and visual checks in CI and a resume compiled from LaTeX on every push | React, Tailwind, Playwright, LaTeX | ✅ Live |

## ✅ Recently finished

| Project | What it is | Stack |
| --- | --- | --- |
| [**SMIRK with GNM**](https://pipowpi.github.io/projects/#head-reconstruction) | Replaced the FLAME head model in SMIRK, a pipeline that reconstructs faces from a single photo, with Google's denser and more expressive GNM head model, aiming for more accurate reconstruction of expressive faces | PyTorch, PyTorch3D, MediaPipe |
| [**RISC-V CPU**](https://pipowpi.github.io/projects/#riscv) | A 64-bit, 2-wide superscalar RV64IMA processor with Sv48 virtual memory and caches, running compiled C programs in simulation | SystemVerilog, Verilator |
| [**ShowMe-Bench**](https://pipowpi.github.io/projects/#vlm) | A benchmark for multi-image grounding and abstention in vision-language models, built with two teammates. I built the dataset: 400 requests across 100 product families | Python, VLMs |

<details>
<summary>📚 <b>Learning in public</b></summary>
<br>

Working through Andrej Karpathy's *Neural Networks: Zero to Hero*, rebuilding each piece myself:

- **micrograd:** a small autograd engine and neural network, written from scratch
- **makemore:** character-level language models, from a bigram model to an MLP

</details>

---

## 🧰 How my toolbox fits together

```mermaid
flowchart TB
  subgraph SHIP["🚢 Ship software, securely"]
    direction LR
    A["✍️ <b>Write</b><br/>Python · C++<br/>SystemVerilog<br/>Bash · SQL"]
    B["🧪 <b>Test</b><br/>GitHub Actions<br/>Jenkins<br/>Playwright"]
    C["☸️ <b>Run</b><br/>Kubernetes<br/>Docker · Terraform<br/>AWS · GCP · Azure"]
    W["📈 <b>Watch</b><br/>Prometheus<br/>Grafana · ELK"]
    A --> B --> C --> W
  end
  subgraph AI["🧠 Ship models and AI"]
    direction LR
    T["🏋️ <b>Train</b><br/>PyTorch<br/>PyTorch3D<br/>MLflow · DVC"]
    S["⚡ <b>Serve</b><br/>FastAPI<br/>ONNX Runtime<br/>Airflow"]
    L["🤖 <b>Build with AI</b><br/>LLM APIs<br/>agentic pipelines<br/>local VLMs · MLX"]
    T --> S --> L
  end
  SHIP --> AI
```

---

<p align="center">📫 The fastest way to reach me is <a href="mailto:pi.kanugula@gmail.com">pi.kanugula@gmail.com</a>.</p>
