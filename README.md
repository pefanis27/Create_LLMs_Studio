<div align="center">
  <h1>Create LLMs Studio from Scratch</h1>
  <p><strong>End-to-End Windows Workbench for Pretraining, Reasoning Distillation &amp; Local Deployment of LlamaForCausalLM Models</strong></p>
  <p>
    <a href="https://artificial-intelligence-uop.pages.dev/"><img src="https://img.shields.io/badge/Open_Portal_AI-Live_Ecosystem-0284C7?style=for-the-badge" alt="Open Portal AI" /></a>
    <a href="https://orcid.org/0009-0001-9983-0156"><img src="https://img.shields.io/badge/ORCID-0009%E2%80%900001%E2%80%909983%E2%80%900156-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" alt="ORCID" /></a>
    <a href="https://ieee-collabratec.ieee.org/app/p/EvangelosPefanis"><img src="https://img.shields.io/badge/IEEE_Collabratec-Profile-00629B?style=for-the-badge&logo=ieee&logoColor=white" alt="IEEE Collabratec" /></a>
  </p>
  <img src="./assets/create-llms-studio-cover.jpg" alt="Create LLMs Studio from Scratch" width="100%" />
</div>

## Overview

**Create LLMs Studio from Scratch** is a Windows engineering studio engineered by **Evangelos V. Pefanis** for training, evaluating, and deploying standard **HuggingFace LlamaForCausalLM** language models on single-GPU hardware (including **NVIDIA RTX 3060 12 GB VRAM** with CUDA BF16).

### Core Engineering Pipeline
* **Standard Model Architecture (LlamaForCausalLM):** Grouped-Query Attention (GQA), SwiGLU activations, gradient checkpointing, chunked cross-entropy, PyTorch SDPA with KV cache, and combined **Muon + AdamW** optimization.
* **Custom Tokenization & Corpus Packing:** HuggingFace **ByteLevel BPE** tokenizer (tokenizer.json, Llama-3 chat template), automated corpus collection, Parquet shard discovery, and BOS-aligned best-fit sequence packing.
* **Structured Reasoning & Knowledge Distillation:** Reasoning Chain-of-Thought (<think>), safe Python AST calculator tool-use, and JSON Supervised Fine-Tuning (SFT) over SmolTalk, GSM8K, MMLU, and custom Greek/English JSONL datasets, with local Ollama / LM Studio auto-detection and OpenAI / Gemini / NVIDIA NIM distillation support.
* **Standard Benchmarks & Telemetry:** Built-in evaluation on **MMLU**, **HellaSwag**, **ARC-Challenge**, **GSM8K**, and Bits-Per-Byte (BPB) validation curves.
* **Direct Ecosystem Export:** Export trained models directly to **HuggingFace Hub** (AutoModelForCausalLM), **GGUF (Q8_0 / F16 / Q4_0)** for **LM Studio**, automatic **GGUF + Modelfile** for **Ollama**, and a local **OpenAI-compatible /v1 API**.

## Related Open Projects
* **Open Portal: Artificial Intelligence (AI), Deep Learning, LLMs & Quantum:** https://artificial-intelligence-uop.pages.dev/
* **LLMs Training Studio:** https://github.com/pefanis27/LLMs-Training-Studio
* **Ollama Cloud Chat Studio v4.0:** https://github.com/pefanis27/Ollama-Cloud-Chat-Studio-v4.0
* **Author Profile:** https://github.com/pefanis27 | https://orcid.org/0009-0001-9983-0156
