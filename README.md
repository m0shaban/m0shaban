<div align="center">

<a href="https://nisronix.com">
  <img src="./assets/hero-banner.svg" alt="Mohamed Shaban — Applied AI &amp; Solutions Engineer · Nisronix Systems" width="100%" />
</a>

<br/><br/>

[![Website](https://img.shields.io/badge/Nisronix-nisronix.com-ffb32c?style=for-the-badge&logo=google-chrome&logoColor=0b1b36)](https://nisronix.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-msalatmani-0b1b36?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/msalatmani)
[![X](https://img.shields.io/badge/X-@mshabanai-0b1b36?style=for-the-badge&logo=x&logoColor=white)](https://x.com/mshabanai)
[![Email](https://img.shields.io/badge/Email-msalatmani%40gmail.com-163466?style=for-the-badge&logo=gmail&logoColor=white)](mailto:msalatmani@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Chat-16a34a?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/201121891913)

</div>

---

## About

I'm **Mohamed Shaban** — an **Applied AI & Solutions Engineer** (Mechatronics Engineering, Class of 2024) based in Cairo, building custom software and AI engineering systems at **[Nisronix](https://nisronix.com)**.

My work focuses on connecting real-world operational bottlenecks — factories, regulated document archives, ERP/portal workflows, and edge gates — to deterministic, production-ready software that runs **on-premise (air-gapped)** or **in the cloud**.

- **Deterministic Core + AI Intake:** Use LLMs where inputs are messy (Arabic PDFs, RFQs, scanned documents, voice/WhatsApp) and deterministic code where accuracy is non-negotiable (pricing math, RBAC, ID validation, circuit-breaking).
- **Verified Engineering Over Hype:** Every open-source package below ships with strict typing (`mypy --disallow-untyped-defs`), `ruff` linting, real fixtures, reproducible benchmarks, and cross-platform CI (`Ubuntu` · `Windows` · `macOS`, Python `3.10–3.14`).

---

## Architecture: One Open-Source Core, Three Focus Pillars

<div align="center">
  <img src="./assets/architecture-3-pillars.svg" alt="Shared Open-Source Core powering 3 Engineering Pillars" width="100%" />
</div>

---

## Core Open-Source Python Packages (CI-Verified)

| Package | What It Solves | Live CI | Measured Local Benchmark | Install |
| :--- | :--- | :---: | :--- | :--- |
| **[`arabic-pdf-rag`](https://github.com/m0shaban/arabic-pdf-rag)** | Automatic 3-mode Arabic RTL restoration, safe NFKC Shadda fix (`U+FC60`), and sentence/table-aware RAG chunking. | [![CI](https://github.com/m0shaban/arabic-pdf-rag/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/arabic-pdf-rag/actions/workflows/ci.yml) | **100%** Arabic Hit@1 & **15/15** term recovery vs `0/15` raw `pypdf` (`14 ms` w/ PyMuPDF). | `pip install arabic-pdf-rag` |
| **[`llm-failover-router`](https://github.com/m0shaban/llm-failover-router)** | Multi-provider LLM failover (`OpenAI`, `DeepSeek`, `Ollama`, `Anthropic`, `Gemini`) with per-provider Circuit Breaker & smart HTTP retries. | [![CI](https://github.com/m0shaban/llm-failover-router/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/llm-failover-router/actions/workflows/ci.yml) | **11.1x faster** during simulated primary outage (57/60 dead calls skipped). | `pip install llm-failover-router` |
| **[`prompt-shield-guard`](https://github.com/m0shaban/prompt-shield-guard)** | Zero-dependency English & Arabic prompt-injection defender, deobfuscator (Harakat/Tatweel/zero-width/Base64), and RAG chunk filter. | [![CI](https://github.com/m0shaban/prompt-shield-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/prompt-shield-guard/actions/workflows/ci.yml) | **54.3 µs/prompt** (`~18.4k/s`), **100% F1** on 40-case EN/AR benchmark. | `pip install prompt-shield-guard` |
| **[`robovai-rbac`](https://github.com/m0shaban/robovai-rbac)** | Multi-tenant RBAC, cycle-safe role inheritance, wildcard permissions, hardened JWT (`RFC 7518`), sync/async decorators & audit hooks. | [![CI](https://github.com/m0shaban/robovai-rbac/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/robovai-rbac/actions/workflows/ci.yml) | **5.11 µs/op** multi-tenant authorize (`~195k/s`); **114 µs** full HS256 JWT check. | `pip install robovai-rbac` |
| **[`robovai-ocr`](https://github.com/m0shaban/robovai-ocr)** | Zero-dependency Egyptian 14-digit National ID parser/validator, Egyptian/Arabic ALPR plate normalizer & pluggable edge OCR engine. | [![CI](https://github.com/m0shaban/robovai-ocr/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/robovai-ocr/actions/workflows/ci.yml) | **7.85 µs/op** National ID parse (`~127k/s`); **16.0 µs/op** ALPR plate parse. | `pip install robovai-ocr` |

---

## Featured Systems & Hardware-to-AI Roots

| Repository | Focus | Summary |
| :--- | :--- | :--- |
| **[`secureai-rag`](https://github.com/m0shaban/secureai-rag)** | Air-Gapped Arabic RAG | Reference architecture composing `arabic-pdf-rag`, `prompt-shield-guard`, `robovai-rbac`, and `llm-failover-router` for private on-premise document intelligence. |
| **[`robofy-parking-ai`](https://github.com/m0shaban/robofy-parking-ai)** | Edge Computer Vision | Offline-first ALPR & barrier-gate reference architecture pairing `robovai-ocr` and `robovai-rbac` with local SQLite buffering. |
| **[`Oil-Skimmer-RC-Boat`](https://github.com/m0shaban/Oil-Skimmer-RC-Boat)** | Mechatronics & Robotics | B.Sc. Graduation Project (**Excellent** grade, CMRDI-sponsored) — ESP32-CAM teleoperated marine surface oil skimmer built and water-tested end-to-end. |
| **[`AVR-SmartHome`](https://github.com/m0shaban/AVR-SmartHome)** | Bare-Metal Embedded C | Register-level ATmega32 layered firmware (`MCAL`: DIO/ADC/UART · `HAL`: CLCD/Keypad/LM35 · `APP`: state machine) with zero Arduino abstraction. |

---

## Core Engineering Stack

- **AI & Data Systems:** Python, FastAPI, Qdrant, PostgreSQL, Celery/Redis, Ollama / llama.cpp / vLLM, Arabic OCR & RAG, OR-Tools
- **Web, Product & Automation:** TypeScript, Next.js, Docker, GitHub Actions CI/CD, Playwright / Portal Automation, WhatsApp & Arabic Voice Agents
- **Hardware & Edge Roots:** C / Embedded AVR, ESP32 / ESP32-CAM, OpenCV, YOLO, Modbus / Industrial Interfacing

---

## Connect & Work Together

Building an air-gapped Arabic AI platform, deterministic quoting/ERP automation, or custom engineering system for Egypt & GCC?

- 🌐 **Company & Solutions:** **[nisronix.com](https://nisronix.com)** ([Book a Pilot](https://nisronix.com/book-pilot/))
- 💼 **LinkedIn:** [linkedin.com/in/msalatmani](https://www.linkedin.com/in/msalatmani) · [Nisronix on LinkedIn](https://www.linkedin.com/company/nisronix/)
- 🐦 **X:** [@mshabanai](https://x.com/mshabanai) · [@nisronix](https://x.com/nisronix)
- 📧 **Email:** [msalatmani@gmail.com](mailto:msalatmani@gmail.com)
