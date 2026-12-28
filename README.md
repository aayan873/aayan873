# Aayan Tejani

[![LinkedIn](https://img.shields.io/badge/LinkedIn-aayan--tejani-111827?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aayan-tejani)
[![Codeforces](https://img.shields.io/badge/Codeforces-Expert_1600-111827?style=flat-square&logo=codeforces&logoColor=white)](https://codeforces.com/profile/aayantejani_iitp)
[![LeetCode](https://img.shields.io/badge/LeetCode-Knight_2005-111827?style=flat-square&logo=leetcode&logoColor=white)](https://leetcode.com/u/aayan873)
[![Email](https://img.shields.io/badge/Email-aayantejani1312@gmail.com-111827?style=flat-square&logo=gmail&logoColor=white)](mailto:aayantejani1312@gmail.com)

Third-year CSE undergrad at **IIT Patna** (`8.80 CPI`), **ML Coordinator @ NJACK**, and former **GenAI Lead @ GDG IITP** (Aug 2025 – Aug 2026).  
I build ML and AI systems across voice agents, evaluated RAG pipelines, computer vision, CUDA inference, and real-time backends.

---

### Selected Builds

| Project | What I built | Result |
| :--- | :--- | :--- |
| **[final-dance](https://github.com/atoms-matter/final-dance)**<br><sub>Inter IIT 15.0 · Silver (2nd / 23 IITs) · ideaForge</sub> | Co-led an offline LWIR thermal-to-satellite UAV geo-localisation pipeline on a 15W Jetson Orin NX, building the LORO eval harness (+10/-20 abstention), synthetic renderer, altitude-routed MINIMA-LoFTR matchers, and GLO-30 DEM/AGL terrain fix. | `0.877/1.0` final eval · `0` wrong predictions / 1k val frames · `14.4s` median · `+0.136` on hills |
| **[call-around](https://github.com/ouroboros-labs45/call-around)**<br><sub>Python · Sarvam STT/TTS/LLM · Parallel Voice Agents</sub> | Voice-agent system that calls multiple vendors at once in 10 Indian languages + English, tracks live quotes, bargains across calls using real offers, and sends browser call links over WhatsApp. | [Interactive 5-call demo](https://ouroboros-labs45.github.io/call-around/) · live cross-call bargaining across 11 languages |
| **[Cross-Check](https://github.com/aayan873/Cross-Check)**<br><sub>Python · FAISS · BM25 · Cross-Encoder · Docker · CI</sub> | 6-stage measured RAG system on 4,939 Wikipedia articles and 435 HotpotQA queries covering semantic chunking, hybrid RRF + cross-encoder reranking, RAGAS-style evals, a CI regression gate, and latency/abstention monitoring. | `hit_rate@5: 0.669 → 0.894` (`+22.5 pts`) · `hit_rate@1: 0.407 → 0.706` · `0%` mid-sentence splits |
| **[graphcast-8gb-edge](https://github.com/aayan873/graphcast-8gb-edge)**<br><sub>PyTorch · Fused CUDA · Jetson Orin Nano Super</sub> | Exact PyTorch reimplementation of full-res `0.25°` (`36M`-param) GraphCast with custom fused CUDA kernels (`gc_fused.cu`) and a memory-budget planner for 5–10 day ERA5 rollouts without retraining. | `14.85 → 2.1–4.9 GiB` GPU RAM · exact JAX match · `5.55–6.78s` / 6h step on 8 GB Jetson |
| **[Misko](https://github.com/aayan873/Misko)**<br><sub>TypeScript · Gemini · Bayesian Knowledge Tracing</sub> | Diagnostic AI tutor that catches lucky guesses with silent confirmation rounds, classifies misconceptions across Algebra I and Chemistry (text, voice, or handwritten photos), and gates progress via live BKT mastery. | Live BKT mastery gating · multi-subject diagnosis + Socratic hints |
| **[Zynk](https://github.com/aayan873/Zynk)**<br><sub>Node.js · Mediasoup WebRTC · Socket.IO · Redis · MongoDB</sub> | Multi-party classroom and live-meeting platform with Mediasoup SFU worker pools, decoupled Socket.IO rooms, AES-encrypted chat, and Redis state caching. | Architected for `1,000+` concurrent sessions |

---

### Work, Competitions & Research

- **Judix Technologies** *(AI Engineering Intern, Feb–Oct 2026)*: Fixed a `16.2x` legal chunking explosion (`133.7 → 8.24 GB` projected 100k-doc Qdrant RAM, `Recall@3 80% → 100%`), benchmarked dense/SPLADE/rerank retrieval over `168K` Supreme Court chunks, and shipped schema-validated citation extraction plus Whisper large-v3 + Gemini call scoring.
- **Inter IIT Tech Meet 14.0, ISRO GeoNLI** *(Nov–Dec 2025)*: Built dual general and building-specific YOLO11 OBB remote-sensing detectors (`mAP50: 0.57 → 0.93` objects, `0.71 → 0.91` buildings) inside a 6-member VLM grounding system.
- **RECAP** *(Under Review, AI-NLP Lab, IIT Patna)*: Built the RAG contextual alignment stage and ran ASAP-Review ablations for aspect-level peer-review sentiment classification.

---

### Stack

**Languages** &nbsp; `Python` `C++` `CUDA` `TypeScript` `JavaScript` `SQL` `Bash`  
**ML & AI** &nbsp; `PyTorch` `Transformers` `LoRA/PEFT` `MINIMA-LoFTR` `DINOv2` `CLIP` `Whisper` `BGE` `SPLADE` `BM25` `OpenCV` `FAISS` `Qdrant` `LangChain`  
**Systems** &nbsp; `Jetson Orin` `TensorRT` `Vertex AI` `Docker` `GitHub Actions` `Linux` `Node.js` `WebRTC (Mediasoup)` `Socket.IO` `Redis` `MongoDB`
