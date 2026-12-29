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
| **[final-dance](https://github.com/atoms-matter/final-dance)**<br><sub>Inter IIT 15.0 · Silver (2nd / 23 IITs) · ideaForge</sub> | Co-led an offline LWIR thermal-to-satellite UAV geo-localisation pipeline on a 15W Jetson Orin NX, building the evaluation harness, the first thermal pipeline and a fine-tuned MINIMA-LoFTR matcher, and leading the audit that fixed an altitude-reference bug. | `0.877/1.0` final eval · `0` wrong answers on 1,000 development frames · harder set `0.778 → 0.844` |
| **[call-around](https://github.com/ouroboros-labs45/call-around)**<br><sub>Python · Sarvam STT/TTS/LLM · Parallel Voice Agents</sub> | Built with a teammate: voice agents that call multiple vendors at once in 10 Indian languages + English, share live quotes on one board, and bargain under rules kept in tested code (87 test files). | [Interactive 5-call demo](https://ouroboros-labs45.github.io/call-around/) · `44/44` first prices right · `27/27` real rival quotes (simulated calls) |
| **[graphcast-8gb-edge](https://github.com/aayan873/graphcast-8gb-edge)**<br><sub>PyTorch · Fused CUDA · Jetson Orin Nano Super</sub> | Solo PyTorch reimplementation of `0.25°` (`36M`-param) GraphCast with fused CUDA kernels (`gc_fused.cu`) and a memory-budget planner without retraining. | `14.85 → 2.1–4.9 GiB` GPU RAM · `38` tests · `5.55–6.78s` / step on 8 GB Jetson |
| **[Cross-Check](https://github.com/aayan873/Cross-Check)**<br><sub>Python · FAISS · BM25 · Cross-Encoder · Docker · CI</sub> | Solo 6-stage measured RAG pipeline on 4,939 Wikipedia articles and 435 HotpotQA queries with BM25 fusion, cross-encoder reranking, faithfulness/relevance evals, latency/refusal monitoring, and CI smoke tests that catch broken retrieval. | `hit_rate@5: 0.669 → 0.894` (`+22.5 pts`) · BM25 `0.775` · rerank `0.894` |
| **[Zynk](https://github.com/aayan873/Zynk)**<br><sub>Node.js · React · Socket.IO · Mediasoup WebRTC</sub> | Team project: built room creation/joining, host approval, participant lists, and WebRTC SFU hookup (`sfu.socket.js`, `useSFU.js`, `Room.jsx`), plus HTTPS setup. | Core meeting room flow and video-layer integration |

---

### Work, Competitions & Research

- **Judix Technologies** *(AI Engineering Intern, Feb–Oct 2026)*: Built a structure-aware chunker for Indian court judgments (`45%` fewer chunks than the existing splitter, no legal citations split), citation extraction into validated JSON, and call scoring with Whisper large-v3 + Gemini.
- **Inter IIT Tech Meet 14.0, ISRO GeoNLI** *(Nov–Dec 2025)*: Built dual general and building-specific YOLO11 OBB remote-sensing detectors (`mAP50: 0.57 → 0.93` objects, `0.71 → 0.91` buildings) inside a 6-member VLM grounding system.
- **RECAP** *(Under Review, AI-NLP Lab, IIT Patna)*: Built the RAG contextual alignment stage and ran ASAP-Review ablations for aspect-level peer-review sentiment classification.

---

### Stack

**Languages** &nbsp; `Python` `C++` `CUDA` `TypeScript` `JavaScript` `SQL` `Bash`  
**ML & AI** &nbsp; `PyTorch` `Transformers` `LoRA/PEFT` `MINIMA-LoFTR` `DINOv2` `CLIP` `Whisper` `BGE` `BM25` `OpenCV` `FAISS` `Qdrant` `LangChain`  
**Systems** &nbsp; `Jetson Orin` `TensorRT` `Vertex AI` `Docker` `GitHub Actions` `Linux` `Node.js` `WebRTC (Mediasoup)` `Socket.IO` `Redis` `MongoDB`
