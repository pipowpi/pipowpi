<h1 align="center">Hi, I'm Gopi 👋</h1>
<p align="center"><b>Systems and infrastructure engineer</b> · MS in Computer Science at Stony Brook University (computer vision, VLMs)</p>

<p align="center">
  <a href="https://pipowpi.github.io"><img src="https://img.shields.io/badge/Portfolio-pipowpi.github.io-FFB224?style=flat-square" alt="Portfolio"></a>
  <a href="https://pipowpi.github.io/assets/files/Gopi-Krishna-Kanugula-Resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-38C9B0?style=flat-square" alt="Resume"></a>
  <a href="https://linkedin.com/in/gopi-krishna-kanugula/"><img src="https://img.shields.io/badge/LinkedIn-Gopi_Krishna_Kanugula-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:pi.kanugula@gmail.com"><img src="https://img.shields.io/badge/Email-pi.kanugula%40gmail.com-FF6B57?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I build the systems that help teams develop, test and ship software. For eight years that meant CI/CD pipelines, Kubernetes clusters, GPU virtualization and MLOps platforms, first at Abzooba and then at NVIDIA. I'm now back at school for an MS, studying the models that this kind of infrastructure serves.

> 🎓 **Now:** MS in Computer Science at Stony Brook University, graduating May 2027<br>
> 💼 **Next:** open to systems, infrastructure and applied AI roles from June 2027

---

## 🔧 Industry work

My industry work lives in private repositories, so here is the short version.

### ⚡ NVIDIA · RTX CI for PyTorch on Windows · 2025 - 2026

PyTorch had no CI that tested its Windows builds on RTX GPUs. I designed and built one. Each job runs in a fresh Windows VM inside a Kubernetes pod on our own bare-metal machines, with a physical RTX GPU passed through to it using VFIO and KubeVirt. Runners pull their jobs from a job query service I wrote as an alternative to GitHub's Actions Runner Controller, so the GPU cluster never has to accept an inbound connection.

```text
 GitHub Actions ──► job query service ◄── runner pod      (outbound connections only)
                     (gateway screens          │
                      every job)               ▼
                                  fresh Windows VM + RTX GPU
                                  (KubeVirt, VFIO, custom QEMU image)
```

- 🪟 Brought the same CI to NVIDIA's then-unreleased **Windows on ARM** platform, working with PyTorch core developers on cross-compilation
- 🔁 Redesigned the core service for PyTorch's move to **out-of-tree CI**, without pipeline downtime
- 🛡️ Led a **STRIDE threat analysis** that shaped the cluster's network policies and a pre-execution security gateway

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
| [**3D head reconstruction**](https://pipowpi.github.io/projects/#head-reconstruction) | Replacing the FLAME head model in SMIRK with GNM, a denser model with 383 region-grouped expression controls, then fine-tuning on FEED | PyTorch | 🟢 4 of 7 milestones |
| [**RISC-V CPU**](https://pipowpi.github.io/projects/#riscv) | A RISC-V processor for my graduate computer architecture course | SystemVerilog | 🟢 In progress |
| [**VLM course project**](https://pipowpi.github.io/projects/#vlm) | An applied project for my graduate vision-language models course | PyTorch | 🟢 In progress |
| [**Open RTX CI**](https://pipowpi.github.io/projects/#open-ci) | A public, from-scratch version of the pull-based CI design, built only from open-source tools | Kubernetes, KubeVirt, Python | 🟡 Planned |
| [**pipowpi.github.io**](https://github.com/pipowpi/pipowpi.github.io) | My portfolio: React rendered to static HTML, with accessibility, speed and visual checks in CI and a resume compiled from LaTeX on every push | React, Tailwind, Playwright, LaTeX | ✅ Live |

<details>
<summary>📚 <b>Learning in public</b></summary>
<br>

Working through Andrej Karpathy's *Neural Networks: Zero to Hero*, rebuilding each piece myself:

- **micrograd:** a small autograd engine and neural network, written from scratch
- **makemore:** character-level language models, from a bigram model to an MLP

</details>

---

## 🧰 Toolbox

**Infrastructure** · `Kubernetes` `KubeVirt` `VFIO` `QEMU/KVM` `Docker` `Terraform` `Ansible` `AWS` `GCP` `Azure`<br>
**CI/CD and observability** · `GitHub Actions` `Jenkins` `Azure DevOps` `Prometheus` `Grafana` `ELK`<br>
**ML and vision** · `PyTorch` `ONNX Runtime` `Databricks` `Airflow` `MLflow` `DVC`<br>
**Languages and frameworks** · `Python` `C++` `SystemVerilog` `Bash` `SQL` `Node.js` `FastAPI`<br>
**Security** · `STRIDE` `Kubernetes network policies` `RBAC` `JWT`

---

<p align="center">📫 The fastest way to reach me is <a href="mailto:pi.kanugula@gmail.com">pi.kanugula@gmail.com</a>.</p>
