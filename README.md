<div align="left">

### Hi, I'm Matin 👋
**AI & MLOps Engineer** focused on bridging machine learning research and production-grade software systems.  
I design and deploy end-to-end ML pipelines, low-latency computer vision engines, and NLP systems with a strong emphasis on optimization, explainability, and reproducibility.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com)
[![YouTube](https://img.shields.io/badge/YouTube-Channel-FF0000?style=flat-square&logo=youtube)](https://youtube.com)

</div>

---

### Featured Projects by Domain

#### 👁️ Computer Vision & Inference Optimization
| Project | Description & Engineering Highlights | Artifacts & Stack |
| :--- | :--- | :---: |
| **[Real-Time Vision & TensorRT Pipeline](https://github.com/matinzreii/TensorRT-Vision-Inference-Pipeline)** | Dual-backend YOLOv8 object detection pipeline achieving **257.6 FPS (`3.88 ms`)** on **NVIDIA Tesla T4** via **TensorRT FP16** (`2.12x` speedup, `0.6094` mAP@0.5) and **72.85%** model compression via **ONNX INT8**, served with **FastAPI**, **Streamlit**, **Docker**, and CI. | `TensorRT` · `ONNX` · `FastAPI` |

#### 🛡️ Production MLOps & Financial AI
| Project | Description & Engineering Highlights | Live Demo |
| :--- | :--- | :---: |
| **[Real-Time Fraud Detection Engine](https://github.com/matinzreii/Realtime-Fraud-Detection-MLops)** | End-to-end fraud detection pipeline (`XGBoost` / `LightGBM`, `MLflow`) achieving **0.9167 PR-AUC** and **<10ms** inference latency with real-time **SHAP** explainability, **FastAPI**, **Evidently AI** drift monitoring, and CI/CD. | [🚀 Live App](https://huggingface.co/spaces/matinzreii/realtime-fraud-detection) |

#### 💬 Natural Language Processing (NLP) & LLMs
| Project | Description & Engineering Highlights | Status |
| :--- | :--- | :---: |
| **Persian Sentiment Analysis System** | Domain-adapted Persian NLP classification pipeline served via a **FastAPI** backend and interactive Python UI for real-time text inference. | `Completed` |
| **Autonomous Multi-Agent Analyst** | *(In Progress)* Multi-agent reasoning workflow with structured tool execution and sandboxed code verification. | `Building` |

---

### Technical Ecosystem

* **Deep Learning & Vision:** `PyTorch` · `TensorRT` · `ONNX Runtime` · `OpenCV` · `Ultralytics YOLOv8`
* **NLP & Agents:** `Hugging Face Transformers` · `LangChain` · `vLLM`
* **Classical ML & Explainability:** `XGBoost` · `LightGBM` · `Scikit-Learn` · `SHAP` · `Optuna`
* **MLOps, Serving & Infra:** `FastAPI` · `Docker` · `GitHub Actions` · `MLflow` · `Evidently AI` · `Streamlit`

---

### Engineering Standards
* **Hardware-Aware Optimization:** Multi-precision benchmarking (`FP32`, `FP16`, `INT8`) with parity verification and Pareto speed-accuracy profiling.
* **Production-First Architecture:** Modular Python packages, automated `pytest` suites, and multi-container Docker deployments over raw notebooks.
* **Explainable & Monitored:** Model predictions paired with latency telemetry, feature attribution (`SHAP`), and data drift tracking.
