<p align="center"><img src="assets/banner.svg" alt="Yaohan Fernandes - SoldrinAI. Production AI by Yaohan Fernandes." width="100%"></p>

# Yaohan Fernandes

**AI Consultant · AI Product Manager · Data Scientist · Interface Designer**

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

> *Personal portfolio: [www.soldrinai.com](https://www.soldrinai.com) · SoldrinAI was chosen as a name reflecting both of my parents' names.*

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

I'm Yaohan Fernandes, an AI consultant, product manager, data scientist, and interface designer based in Mumbai, India. Over 6+ years I've built production AI systems across hybrid search, text-to-SQL analytics, computer vision, voice agents, AI-security tooling, modern web apps, and 10-foot Smart TV interfaces: **57 systems delivered**, generating **Rs. 8 crore+ in enterprise value**, across **automotive**, **consumer electronics**, **industrial**, and **finance/NBFC** sectors.

SoldrinAI is my personal portfolio space and project archive, rather than a SaaS business or commercial offering. Across projects, I enjoy owning the full journey: scoping the problem, designing the interface and system architecture, writing the code, and taking systems reliably into production.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Featured Portfolio Projects

### [Smart Search](https://www.soldrinai.com/projects/smart-search)

Upload a spreadsheet and search it in plain language. Hybrid ranking (semantic embeddings + BM25) finds the right rows by meaning while still matching exact terms. Runs serverless with no GPU, no vector database, and no paid AI API. Uploaded files are never stored.

- Stack: FastAPI, ONNX MiniLM embeddings, React, Vercel
- Repository: [github.com/SoldrinAI/soldrin-smart-search](https://github.com/SoldrinAI/soldrin-smart-search)

### [RAG Chatbot](https://www.soldrinai.com/projects/rag-chatbot)

Upload a PDF, Word, Excel, CSV, or text file and chat with it. Documents are split by meaning (one chunk per spreadsheet row), retrieved with hybrid semantic + BM25 ranking, and answered by a small language model that runs privately in your browser. Choose from five models; uploaded files are never stored.

- Stack: FastAPI, ONNX MiniLM embeddings, BM25 + cosine retrieval, WebLLM (WebGPU), React, Vercel
- Repository: [github.com/SoldrinAI/SoldrinAI-rag-chatbot](https://github.com/SoldrinAI/SoldrinAI-rag-chatbot)

### [CINÉ Android TV Launcher](https://www.soldrinai.com/projects/cine)

A remote-first, jewelry-gold Android TV interface designed and built for Sony Bravia and Android TV, featuring live `PackageManager` app discovery, full D-pad focus navigation, and zero permissions or telemetry.

- Stack: Kotlin, Android Views (1920×1080 10-foot UI)
- Repository: [github.com/SoldrinAI/cine-android-tv-launcher](https://github.com/SoldrinAI/cine-android-tv-launcher)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Domains & Systems Built

| Domain | Technical Work | Industry |
|---|---|---|
| Hybrid Search | BM25 + dense vector search (Qdrant, RRF fusion), deterministic exact-match indexes, per-role Redis cache isolation | Automotive |
| Text-to-SQL / NL Analytics | Hybrid LLM+regex classification, dual-schema routing, RBAC-aware SQL generation, multi-tier caching | Consumer electronics |
| Computer Vision | YOLO ONNX, CLIP, Azure Vision detection pipelines; Gemini Vision-based visual search | Industrial, consumer electronics |
| Voice AI | Tone-engineered multilingual (Hinglish) voice agents | Industrial |
| Edge AI and Hardware Integration | Microcontroller sensor and actuator telemetry, embedded computer vision (YOLO ONNX, MobileNet) | IoT, Industrial |
| AI Security | AST-based taint analysis (SAST), agent-orchestrated VAPT/SCA scanning | Security tooling |
| RAG and Enterprise Chat | Dense+BM25 retrieval, session memory via AstraDB/Qdrant | Finance/NBFC, internal tools |
| Smart TV & Web UI Design | Typography-led React web apps and 10-foot D-pad Android TV interfaces | Consumer electronics, entertainment |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Core Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoft-azure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-FF4500?style=flat&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=white)

`Python` · `SQL Server` · `SQLite` · `JavaScript` · `TypeScript` · `React` · `FastAPI` · `LangChain` · `LangGraph` · `LiteLLM` · `AstraDB` · `Qdrant` · `Redis` · `MongoDB` · `Azure OpenAI` · `OpenAI` · `Gemini` · `Ollama` · `ElevenLabs` · `Edge AI` · `YOLO ONNX` · `MobileNet` · `Arduino & Embedded Systems` · `CLIP` · `Streamlit` · `Docker` · `AWS` · `Prompt Engineering` · `NLP` · `RAG` · `MCP` · `WebSocket` · `Tableau`

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Representative Work

- **Vehicle search platform** (automotive): hybrid BM25+dense retrieval with parallelised embedding and intent extraction.
- **NL-to-SQL sales analytics system** (consumer electronics): ~20,000+ line production codebase; dual-schema routing, RBAC-aware generation, calendar-correct date logic.
- **AI security CLI tool**: AST-based taint analysis combined with LLM-assisted scanning.
- **Parts search platform** (automotive): tiered superimposition logic over hybrid Qdrant+BM25+SOLR retrieval.
- **Multi-agent security orchestrator**: SAST/DAST/VAPT/SCA agents built on open-source scanning tools, LLM as the only paid component.
- **PPE/uniform detection pipeline** (industrial): YOLO to CLIP to Azure Vision.
- **Embedded hardware and sensor integration research** (IRJET): published research on microcontroller architectures (Arduino, ultrasonic range telemetry, servo actuators) for autonomous physical-digital interfaces.
- **Voice AI agent** (industrial): multilingual Hinglish tone engineering.
- **HR RAG chatbot** (finance/NBFC): AstraDB/Qdrant-backed retrieval.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Connect

[Portfolio](https://www.soldrinai.com) · [LinkedIn](https://linkedin.com/in/yaohan-fernandes) · [WhatsApp](https://wa.me/917977382652?text=Hi%20Yaohan%2C%20I%20found%20you%20on%20GitHub) · [ORCID: 0009-0003-3973-0377](https://orcid.org/0009-0003-3973-0377)
