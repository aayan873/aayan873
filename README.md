# Aayan Tejani

[![LinkedIn](https://img.shields.io/badge/LinkedIn-aayan--tejani-111827?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aayan-tejani)
[![Codeforces](https://img.shields.io/badge/Codeforces-Expert_1600-111827?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/aayantejani_iitp)
[![LeetCode](https://img.shields.io/badge/LeetCode-Knight_2005-111827?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/aayan873)
[![Email](https://img.shields.io/badge/Email-aayantejani1312@gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:aayantejani1312@gmail.com)

Third-year CSE undergrad at **IIT Patna** (`8.80 CPI`), **ML Coordinator @ NJACK**, and former **GenAI Lead @ GDG IITP** (Aug 2025 – Aug 2026).  
I build edge vision pipelines, retrieval and evaluation systems, and real-time backends. Most of my best numbers came from auditing silent bugs in systems that already looked fine on paper.

---

### Selected Builds

| Project | What I built | Result |
| :--- | :--- | :--- |
| **[final-dance](https://github.com/atoms-matter/final-dance)**<br><sub>Inter IIT 15.0 · Silver (2nd / 23 IITs) · ideaForge</sub> | Co-led an offline LWIR thermal-to-satellite UAV geo-localisation pipeline on a 15W Jetson Orin NX, including the LORO eval harness (+10/-20 abstention), synthetic renderer, and altitude-routed MINIMA-LoFTR matchers. | `0.877/1.0` final eval · `0` wrong predictions / 1k val frames · `14.4s` median · `+0.136` on hills after AGL/DEM audit |
| **[Zynk](https://github.com/aayan873/Zynk)**<br><sub>Node.js · Mediasoup WebRTC · Redis · MongoDB</sub> | Multi-party classroom and meeting backend with Mediasoup SFU worker pools, decoupled Socket.IO rooms, AES-encrypted chat, and Redis state caching. | Architected for `1,000+` concurrent sessions |
| **[Multimodal-Rag](https://github.com/aayan873/Multimodal-Rag)**<br><sub>PyTorch · FAISS · CLIP · Whisper · OCR</sub> | Air-gapped multimodal RAG unifying Tesseract OCR (PDFs), Whisper (audio), and CLIP (images) inside a shared cross-modal FAISS index with local LLM inference. | Fully offline PDF, audio, and image search |
| **ISRO GeoNLI**<br><sub>Inter IIT 14.0 · Vision-Language Grounding</sub> | Dual general and building-specific YOLO11 OBB remote-sensing detectors inside a 6-member VLM pipeline (DistilBERT router, BLIP, LoRA Gemma-3, Adaptive RAG). | `mAP50` lifted `0.57 → 0.93` (objects) and `0.71 → 0.91` (buildings) |

---

### Work & Research

- **Judix Technologies** *(AI Engineering Intern, Feb–Oct 2026)*: Caught a `16.2x` legal chunking explosion (`133.7 GB → 8.24 GB` projected 100k-doc Qdrant RAM, `Recall@3 80% → 100%`, `100%` citation boundary integrity), benchmarked dense/SPLADE/rerank retrieval over `168K` Supreme Court chunks and `301` queries, and shipped validated-JSON citation extraction plus Whisper large-v3 + Gemini call scoring.
- **RECAP** *(Under Review, AI-NLP Lab, IIT Patna)*: Built the RAG contextual alignment stage and ran ASAP-Review ablations for aspect-level peer-review sentiment classification.

---

### Stack

**Languages** &nbsp; `Python` `C++` `JavaScript` `SQL` `Bash`  
**ML & AI** &nbsp; `PyTorch` `Transformers` `LoRA/PEFT` `MINIMA-LoFTR` `DINOv2` `CLIP` `Whisper` `BGE` `SPLADE` `OpenCV` `FAISS` `Qdrant` `LangChain`  
**Systems** &nbsp; `Jetson Orin NX` `TensorRT` `Vertex AI` `Docker` `Linux` `Node.js` `WebRTC (Mediasoup)` `Redis` `MongoDB`
