<div align="center">

# Hi there, I'm Nandakishor Mukkunnoth 👋

<img src="assets/nandakishor.jpeg" alt="Nandakishor Mukkunnoth" width="220" style="border-radius: 50%; box-shadow: 0 4px 12px rgba(0,0,0,0.15); margin: 15px 0;" />

### Founder & CEO at ConvAI Innovations | AI Researcher & Systems Engineer

**Building explainable, privacy-preserving, and ultra-low-latency AI models for healthcare, edge systems, and calibrated decision-making.**

[![arXiv](https://img.shields.io/badge/arXiv-mukkunnoth__n__1-B31B1B?logo=arxiv&logoColor=white)](https://arxiv.org/a/mukkunnoth_n_1.html)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0921--041X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0006-0921-041X)
[![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Convai%20Innovations-yellow)](https://huggingface.co/convaiinnovations)
[![Embedding Space](https://img.shields.io/badge/Embedding%20Space-embedding.in-9a3412)](https://embedding.in)
[![PyPI](https://img.shields.io/badge/PyPI-Laya-blue?logo=pypi&logoColor=white)](https://pypi.org/project/laya/)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-nandakishorm-FFDD00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/nandakishorm)

<br/>

<a href="https://www.buymeacoffee.com/nandakishorm" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="50" width="210">
</a>

</div>

---

## 👨‍💻 About Me

I am an AI researcher, engineer, and entrepreneur passionate about bridging the gap between frontier AI research and real-world societal impact. My work centers on:

- **Offline, Privacy-First Healthcare AI:** Developing medical intelligence systems that run 100% locally on mid-level PCs to serve rural clinics without cloud dependency or patient data egress.
- **Calibrated "System 1" Decision Engines:** Building fast, non-autoregressive decision models that replace bulky LLMs for structured classification, routing, and guardrails in under 40 milliseconds.
- **Explainable Machine Learning:** Creating attention heatmaps and semantic state-projection techniques to dismantle the "black box" nature of neural networks in clinical diagnosis.

---

## 🌟 Featured Innovations & Open-Source Projects

### 🧠 [Embedding Space](https://embedding.in) - A Decision Engine That Keeps Learning
* **What it is:** vega, a decision engine that learns your app's routine decisions from your LLM and from your people, and asks the LLM less and less. Small enough to run on a CPU.
* **How it works:** Change your LLM client's base URL. vega answers what it is sure of; the rest go to your LLM, and vega learns from each answer. People's corrections teach it too, and a review mode needs no LLM at all.
* **Results:** On 3,000 customer requests, LLM calls fell from 99% to 40% while answers stayed at the LLM's accuracy. Bank ticket routing: an 81% lower LLM bill at the same accuracy. About 0.7 s a decision on a laptop CPU.
* **Also:** [Team rules for AI coding agents](https://embedding.in/team-rules): one set of rules for Claude Code, Codex and Cursor, learned from your lead's corrections.
* **Try it:** [Get a key](https://platform.embedding.in) · [Docs](https://platform.embedding.in/docs) · [Enterprise licence](https://embedding.in/#enterprise) for banks and regulated teams.

### 🏥 [AI4Cardio](https://huggingface.co/spaces/convaiinnovations/ai4cardio) - Digital Cardiologist for Rural Healthcare
* **The Mission:** In rural primary health centers, cardiologists are often unavailable during critical golden-hour windows. Acute cardiac events (STEMI) cause ~228 deaths every hour globally.
* **The Solution:** A completely offline desktop application that processes 12-lead ECG images and blood reports. Powered by a fine-tuned **MedGemma 4B** multimodal model (trained on 1M+ ECGs via 8×A100s on India's **AIRAWAT supercomputer** during the C-DAC AI Innovation Challenge) coupled with an ONNX-quantized **MedSigLIP vision encoder** for instant attention heatmap overlays.
* **Stack:** Electron, node-llama-cpp (GGUF), ONNX Runtime, LangGraph JS, SQLite. Zero cloud egress for strict HIPAA/GDPR compliance.
* [Desktop App Repository](https://github.com/NandhaKishorM/electron_app_heart)

---

### ⚡ [Laya](https://github.com/NandhaKishorM/laya) (`pip install laya`) - Sub-40ms Calibrated Decision Engine
* **The Mission:** Stop using slow, hallucinatory 8B+ LLMs for simple reflex decisions (routing, prompt guardrails, triage).
* **The Solution:** A 421M-parameter bidirectional decision model (**ModernBERT-large** + scratch decision head) trained via **RLCD (Reinforcement Learning for Calibrated Decisions)** using strictly proper scoring rules (log-score + spherical score + ranked probability score).
* **Key Features:** Evaluates `choice`, `score`, and `noul` (calibrated probabilities) in a single forward pass (~33–38 ms on GPU). Delivers **92.2% accuracy at 50% coverage** for selective automation.
* [PyPI Package](https://pypi.org/project/laya/) · [Hugging Face Model](https://huggingface.co/convaiinnovations/laya) · [Interactive Space](https://huggingface.co/spaces/convaiinnovations/laya-demo) · [Dev.to Article](https://dev.to/nandakishor_m_6cc0adfde9f/i-built-non-autoregressive-decision-models-a-year-ago-then-a-frontier-lab-called-it-a-18me)

---

### 🛡️ [Hallunox](https://pypi.org/project/hallunox/) - Pre-Generation Hallucination Mitigation
* A lightweight Python framework designed to reduce LLM hallucinations by projecting internal hidden states into a semantic projection space and measuring alignment with the input prompt before token generation.

---

### 🎙️ [PitchLens](https://github.com/NandhaKishorM/pitchlens) - On-Device Sales Coaching
* Real-time, completely private sales call analysis running locally via Qwen3-ASR and Qwen3.5 GGUF through llama.cpp in an Electron shell. Zero audio or transcript data leaves the machine.

---

### 🇮🇳 DeepRAG & Indic Foundational Embeddings
* Custom Hindi embedding models built from scratch for multilingual Retrieval-Augmented Generation ([convaiinnovations/hindi-embeddings](https://huggingface.co/convaiinnovations/hindi-embeddings)).

---

## 📚 Research Publications ([arXiv Author Page](https://arxiv.org/a/mukkunnoth_n_1.html))

1. **[Confidence-Aware Routing for Large Language Model Reliability Enhancement: A Multi-Signal Approach to Pre-Generation Hallucination Mitigation](https://arxiv.org/abs/2510.01237)**  
   *Nandakishor M* · arXiv:2510.01237 (2025)

2. **[SalesRLAgent: A Reinforcement Learning Approach for Real-Time Sales Conversion Prediction and Optimization](https://arxiv.org/abs/2503.23303)**  
   *Nandakishor M* · arXiv:2503.23303 (2025)

3. **[ForcePose: A Deep Learning Approach for Force Calculation Based on Action Recognition Using MediaPipe Pose Estimation Combined with Object Detection](https://arxiv.org/abs/2503.22363)**  
   *Nandakishor M et al.* · arXiv:2503.22363 (2025)

4. **[DeepRAG: Building a Custom Hindi Embedding Model for Retrieval Augmented Generation from Scratch](https://arxiv.org/abs/2503.08213)**  
   *Nandakishor M* · arXiv:2503.08213 (2025)

5. **[Continuous Learning Conversational AI: A Personalized Agent Framework via A2C Reinforcement Learning](https://arxiv.org/abs/2502.12876)**  
   *Nandakishor M, Dr. Anjali M* · arXiv:2502.12876 (2025)

6. **[High-Accuracy ECG Image Interpretation using Parameter-Efficient LoRA Fine-Tuning with Multimodal LLaMA 3.2](https://arxiv.org/abs/2501.18670)**  
   *Nandakishor M, Dr. Anjali M* · arXiv:2501.18670 (2025)

---

## 🌍 Contribution to Society

- **Democratizing Clinical Diagnostics:** Partnering with medical professionals (like Dr. Anjali M, Assistant Professor at Dr. Moopan's Medical College) to curate authentic clinical archives and validate AI systems for community healthcare workers.
- **Patient Privacy & Edge Sovereignty:** Championing offline AI models that run without internet connectivity, ensuring full compliance with HIPAA and GDPR while functioning reliably in bandwidth-constrained rural hospitals.
- **Genuine Open Science:** Publishing code, model weights, and datasets openly to empower developers and independent researchers worldwide.

---

## 🛠️ Tech Stack & Skills

- **Languages:** Python, JavaScript (ES6+), TypeScript, C++, SQL
- **AI / ML Frameworks:** PyTorch, Hugging Face Transformers, Reinforcement Learning (PPO, A2C, RLCD), ONNX Runtime, llama.cpp (GGUF), MediaPipe
- **Application & Edge Engineering:** Electron, LangGraph, Node.js, FastAPI, Gradio
- **High-Performance Computing:** SLURM Cluster Orchestration, C-DAC AIRAWAT Supercomputing, Distributed Data Parallel (DDP)

---

## ☕ Support My Work

If my open-source models, healthcare diagnostic tools, or research papers have helped you, consider supporting my independent research:

<p align="left">
  <a href="https://www.buymeacoffee.com/nandakishorm" target="_blank">
    <img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=nandakishorm&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy Me A Coffee" />
  </a>
</p>

---

<div align="center">
  <sub>Built with care by Nandakishor Mukkunnoth · ConvAI Innovations</sub>
</div>
