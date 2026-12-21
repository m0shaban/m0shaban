<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Mohamed Shaban, Forward Deployed Engineer and AI Solutions Engineer at Nisronix" src="./assets/banner-light.svg" width="100%">
</picture>

I work with founders, executives, and operations teams to turn messy business workflows into working software and AI systems. That usually covers scoping, architecture, deployment, and handoff, whether on-premise or in the cloud. Currently building [Nisronix](https://nisronix.com) out of Cairo.

## What I build

- Private and cloud AI systems: Arabic RAG pipelines, multi-agent workflows, and deterministic guardrails that do not rely on prompt wording alone.
- Business software and digital transformation: custom internal tools, ERP/CRM integrations, workflow automation, and pricing or decision engines.
- Developer tooling and security: multi-tenant RBAC, LLM failover routing, I/O firewalls, and MCP-compatible packages built to run offline.

## Open-source ecosystem

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/ecosystem-architecture-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/ecosystem-architecture-light.svg">
  <img alt="Open-source stack architecture across Document Intelligence, Security, and Reliability" src="./assets/ecosystem-architecture-light.svg" width="100%">
</picture>

- **[nisronix/sovereign-ai-kit](https://github.com/nisronix/sovereign-ai-kit)** *(Flagship)*: Air-gapped enterprise AI starter bundling deterministic I/O guardrails, a drop-in Docling/MarkItDown/pypdf bilingual RTL post-processor bridge, offline Docker Compose (`Ollama` + `Qdrant` + `pgvector`), 4 Agent Skills (`SKILL.md`), and unified MCP config.
- [ai-io-guard](https://github.com/m0shaban/ai-io-guard): Zero-dependency I/O firewall for AI agents covering Read-Only Text-to-SQL, Magic-Byte/OOXML/Zip-Bomb/XXE inspection, offline Global + MENA PDPL PII redaction, symlink-safe path containment, and ReDoS defense ([PyPI](https://pypi.org/project/ai-io-guard/) · [Glama](https://glama.ai/mcp/servers/m0shaban/ai-io-guard) · MCP, 6 tools).
- [arabic-pdf-rag](https://github.com/m0shaban/arabic-pdf-rag): Arabic PDF extraction, logical RTL restoration, scanned OCR cleaning, and structural RAG chunking ([PyPI](https://pypi.org/project/arabic-pdf-rag/) · [Glama](https://glama.ai/mcp/servers/m0shaban/arabic-pdf-rag) · MCP, 5 tools).
- [arabic-docx-healer](https://github.com/m0shaban/arabic-docx-healer): ECMA-376 OpenXML RTL repair, table geometry fixes, safe Arabic-Indic digit localization, and A4 page-budget compaction ([PyPI](https://pypi.org/project/arabic-docx-healer/) · [Glama](https://glama.ai/mcp/servers/m0shaban/arabic-docx-healer) · MCP, 4 tools).
- [mena-domain-primitives](https://github.com/m0shaban/mena-domain-primitives): Zero-dependency TypeScript value objects for MENA and GCC software: 2/3-decimal integer Money (`EGP`/`SAR`/`AED`/`KWD`/`BHD`), ambiguity-safe E.164 phones, and B2B account deduplication ([npm](https://www.npmjs.com/package/mena-domain-primitives) · [Glama](https://glama.ai/mcp/servers/m0shaban/mena-domain-primitives) · MCP, 5 tools).
- [llm-failover-router](https://github.com/m0shaban/llm-failover-router): Multi-provider LLM failover with circuit breaking and smart retries across cloud and local backends ([PyPI](https://pypi.org/project/llm-failover-router/) · [Glama](https://glama.ai/mcp/servers/m0shaban/llm-failover-router) · MCP).
- [prompt-shield-guard](https://github.com/m0shaban/prompt-shield-guard): Zero-dependency English and Arabic prompt-injection detection and RAG context filtering ([PyPI](https://pypi.org/project/prompt-shield-guard/) · [Glama](https://glama.ai/mcp/servers/m0shaban/prompt-shield-guard) · MCP).
- [robovai-rbac](https://github.com/m0shaban/robovai-rbac): Multi-tenant RBAC, hierarchical permissions, and JWT authorization for Python APIs ([PyPI](https://pypi.org/project/robovai-rbac/) · [Glama](https://glama.ai/mcp/servers/m0shaban/robovai-rbac) · MCP).
- [robovai-ocr](https://github.com/m0shaban/robovai-ocr): Egyptian 14-digit National ID (KYC) and Arabic/GCC license plate normalization ([PyPI](https://pypi.org/project/robovai-ocr/) · [Glama](https://glama.ai/mcp/servers/m0shaban/robovai-ocr) · MCP).
- [enterprise-ai-field-notes](https://m0shaban.github.io/enterprise-ai-field-notes/): Vendor-neutral production checklists, air-gapped deployment gates, Arabic RAG notes, and LLM TCO matrices (`CC BY-NC-SA 4.0`).

## Background and stack

B.Sc. in Mechatronics Engineering (2024). Starting in hardware and embedded control ([Oil-Skimmer-RC-Boat](https://github.com/m0shaban/Oil-Skimmer-RC-Boat), [AVR-SmartHome](https://github.com/m0shaban/AVR-SmartHome)) shaped how I design software systems: trace the real bottleneck first, verify failure modes, and ship something operators can run.

Stack: Python, TypeScript, FastAPI, Next.js, PostgreSQL, Qdrant, Docker, Ollama / vLLM, MCP, GitHub Actions.

## Connect

[Nisronix GitHub](https://github.com/nisronix) · [Nisronix](https://nisronix.com) · [LinkedIn](https://www.linkedin.com/in/msalatmani) · [X](https://x.com/mshabanai) · [PyPI](https://pypi.org/user/msalatmani/) · [npm](https://www.npmjs.com/~moshaban) · [msalatmani@gmail.com](mailto:msalatmani@gmail.com) · [m.shaban@nisronix.com](mailto:m.shaban@nisronix.com)
