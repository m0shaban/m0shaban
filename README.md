<div align="center">

<a href="https://nisronix.com">
  <img src="./assets/hero-banner.svg" alt="Mohamed Shaban — Forward Deployed Engineer (FDE) &amp; AI Solutions Engineer · Nisronix Systems" width="100%" />
</a>

<br/><br/>

[![Nisronix](https://img.shields.io/badge/Nisronix-nisronix.com-ffb32c?style=for-the-badge&logo=google-chrome&logoColor=0b1b36)](https://nisronix.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-msalatmani-0b1b36?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/msalatmani)
[![X](https://img.shields.io/badge/X-@mshabanai-0b1b36?style=for-the-badge&logo=x&logoColor=white)](https://x.com/mshabanai)
[![Business Email](https://img.shields.io/badge/Business-m.shaban%40nisronix.com-163466?style=for-the-badge&logo=maildotru&logoColor=white)](mailto:m.shaban@nisronix.com)
[![Personal Email](https://img.shields.io/badge/Personal-msalatmani%40gmail.com-334155?style=for-the-badge&logo=gmail&logoColor=white)](mailto:msalatmani@gmail.com)

</div>

---

## About

I'm **Mohamed Shaban** — a **Forward Deployed Engineer (FDE) / AI Solutions Engineer** based in Cairo, founder of **[Nisronix](https://nisronix.com)** (custom enterprise software, AI systems, and digital transformation for Egypt & GCC).

I work directly with business leaders and operations teams to translate messy, real-world workflows — Arabic PDFs & tenders, ERP/portal bottlenecks, multi-tenant compliance, and KYC verification — into deterministic, production-ready software deployed **on-premise (air-gapped)** or **in the cloud**.

- **AI Intake + Deterministic Core:** Use LLMs where inputs are unstructured (Arabic documents, RFQs, scanned records, messages) and strict code where accuracy is non-negotiable (pricing math, RBAC, ID validation, circuit breaking).
- **MCP-Ready & Verified:** All 5 open-source Python packages below ship with zero-dependency **Model Context Protocol (MCP)** stdio servers, strict `mypy` typing, `ruff` linting, real fixtures, reproducible benchmarks, and cross-platform CI (`Ubuntu` · `Windows` · `macOS`, Python `3.10–3.14`).

---

## Architecture: 5 PyPI + MCP Packages Powering 3 Enterprise Pillars

<div align="center">
  <img src="./assets/architecture-3-pillars.svg" alt="5 PyPI + MCP Open-Source Packages powering 3 Enterprise AI Pillars" width="100%" />
</div>

---

## Core Open-Source Python Packages (Live on PyPI + MCP)

| Package | Version | MCP Entry Point | Live CI | Verified Local Benchmark | Install |
| :--- | :---: | :--- | :---: | :--- | :--- |
| **[`arabic-pdf-rag`](https://github.com/m0shaban/arabic-pdf-rag)** | `v0.3.0` | `arabic-pdf-rag-mcp` | [![CI](https://github.com/m0shaban/arabic-pdf-rag/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/arabic-pdf-rag/actions/workflows/ci.yml) | **100%** Arabic Hit@1 & **15/15** term recovery vs `0/15` raw `pypdf` (`14 ms` w/ PyMuPDF). | `pip install arabic-pdf-rag` |
| **[`llm-failover-router`](https://github.com/m0shaban/llm-failover-router)** | `v0.3.0` | `llm-failover-router-mcp` | [![CI](https://github.com/m0shaban/llm-failover-router/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/llm-failover-router/actions/workflows/ci.yml) | **11.1x faster** during simulated primary outage (`57/60` dead calls skipped). | `pip install llm-failover-router` |
| **[`prompt-shield-guard`](https://github.com/m0shaban/prompt-shield-guard)** | `v0.3.0` | `prompt-shield-guard-mcp` | [![CI](https://github.com/m0shaban/prompt-shield-guard/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/prompt-shield-guard/actions/workflows/ci.yml) | **54.3 µs/prompt** (`~18.4k/s`), **100% F1** on 40-case EN/AR benchmark. | `pip install prompt-shield-guard` |
| **[`robovai-rbac`](https://github.com/m0shaban/robovai-rbac)** | `v0.3.0` | `robovai-rbac-mcp` | [![CI](https://github.com/m0shaban/robovai-rbac/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/robovai-rbac/actions/workflows/ci.yml) | **5.11 µs/op** multi-tenant authorize (`~195k/s`); **114 µs** full HS256 JWT check. | `pip install robovai-rbac` |
| **[`robovai-ocr`](https://github.com/m0shaban/robovai-ocr)** | `v4.0.0` | `robovai-ocr-mcp` | [![CI](https://github.com/m0shaban/robovai-ocr/actions/workflows/ci.yml/badge.svg)](https://github.com/m0shaban/robovai-ocr/actions/workflows/ci.yml) | **7.85 µs/op** Egypt ID (EN+AR govs) & **16.0 µs/op** EG/GCC ALPR parse. | `pip install robovai-ocr` |

### MCP Quick-Connect (Claude Desktop / Cursor / Antigravity)

```json
{
  "mcpServers": {
    "arabic-pdf-rag": { "command": "arabic-pdf-rag-mcp" },
    "prompt-shield-guard": { "command": "prompt-shield-guard-mcp" },
    "robovai-ocr": { "command": "robovai-ocr-mcp" },
    "robovai-rbac": {
      "command": "robovai-rbac-mcp",
      "env": { "ROBOVAI_RBAC_SECRET": "replace-with-32+-byte-secret" }
    },
    "llm-failover-router": {
      "command": "llm-failover-router-mcp",
      "env": { "LLM_ROUTER_ENABLE_OLLAMA": "1" }
    }
  }
}
```

---

## Reference Architectures & Background

- **[`secureai-rag`](https://github.com/m0shaban/secureai-rag)** — Air-gapped Arabic RAG blueprint composing `arabic-pdf-rag`, `prompt-shield-guard`, `robovai-rbac`, and `llm-failover-router` for private on-premise enterprise knowledge systems.
- **[`robofy-parking-ai`](https://github.com/m0shaban/robofy-parking-ai)** — Offline-first ALPR & smart-gate blueprint pairing `robovai-ocr` and `robovai-rbac` with local SQLite buffering.
- **Engineering Foundation:** B.Sc. in **Mechatronics Engineering** (Class of 2024; CMRDI-sponsored graduation project [`Oil-Skimmer-RC-Boat`](https://github.com/m0shaban/Oil-Skimmer-RC-Boat), Excellent grade, plus bare-metal [`AVR-SmartHome`](https://github.com/m0shaban/AVR-SmartHome)) — grounding my systems-first approach to software and enterprise automation.

---

## Core Technical Stack

- **AI, RAG & Interoperability:** Python, Model Context Protocol (MCP), Arabic PDF/RAG & OCR, Qdrant, Ollama / vLLM, Prompt Security & Guardrails, OR-Tools
- **Enterprise Software & Delivery:** FastAPI, TypeScript, Next.js, PostgreSQL, Celery/Redis, Docker, Multi-Tenant RBAC/JWT, GitHub Actions CI/CD, Portal/ERP Automation

---

## Contact

### Enterprise Projects & Digital Transformation (`Nisronix`)
- 🌐 **Website:** **[nisronix.com](https://nisronix.com)** ([Book a Pilot](https://nisronix.com/book-pilot/))
- 💼 **Direct:** [m.shaban@nisronix.com](mailto:m.shaban@nisronix.com) · **Company:** [info@nisronix.com](mailto:info@nisronix.com)
- 🔗 **Nisronix LinkedIn:** [linkedin.com/company/nisronix](https://www.linkedin.com/company/nisronix/)

### Personal, FDE Roles & Open Source
- 💼 **LinkedIn:** [linkedin.com/in/msalatmani](https://www.linkedin.com/in/msalatmani)
- 🐦 **X:** [@mshabanai](https://x.com/mshabanai)
- 📧 **Email:** [msalatmani@gmail.com](mailto:msalatmani@gmail.com)
