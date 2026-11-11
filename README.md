<p align="center">
  <img
    width="900"
    alt="Jonathan Mirabal — GitHub profile banner"
    src="https://github.com/user-attachments/assets/382d0422-478b-445b-b39a-2bf622a63057"
  />
</p>

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,45:0B3A66,100:0D9488&height=230&section=header&text=Hey%2C%20I%27m%20Jonathan%20%F0%9F%91%8B&fontColor=FFFFFF&fontSize=45&fontAlignY=39&desc=AI%20Engineer%20%7C%20LLM%20Systems%20%7C%20Agentic%20RAG%20%7C%20AI%20Automation&descAlignY=60&descSize=18&animation=fadeIn" alt="Jonathan Mirabal - AI Engineer animated banner" />

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=550&size=19&duration=3200&pause=1100&color=20C9B1&center=true&vCenter=true&width=700&height=55&lines=Building+LLM+systems+that+work+in+practice;Agentic+RAG+%7C+Document+Intelligence;AI+Automation+%7C+Coding+Agent+Evaluation;Testing+reliability%2C+performance+%26+security" alt="Typing animation showing AI engineering specialties" /></a>

<br />

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jonathanmirabal)
[![Portfolio](https://img.shields.io/badge/JAMX_Studios-111827?style=for-the-badge&logo=vercel&logoColor=white)](https://jamxstudios.vercel.app)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jonathan.a.mirabal@gmail.com)

<br />

![Profile Views](https://komarev.com/ghpvc/?username=jonathanprogram2&color=0D9488&style=flat-square&label=Profile+Views)

</div>
---

## 🧠 About Me

I'm an **AI Engineer** based in Cleveland, Ohio, with a background in Computer Science and a strong interest in building intelligent, reliable, and practical AI systems.

My work focuses on **LLM engineering, agentic RAG, AI automation, and model evaluation**. I enjoy building applications that go beyond simply connecting to an AI model, whether that means developing agents that interact with tools, creating systems that retrieve information from documents, or designing automated workflows that solve real problems.

I primarily work with **Python, FastAPI, LangGraph, Ollama, PostgreSQL, and Docker**, alongside React and TypeScript for building interactive interfaces. I also place a strong emphasis on testing, performance monitoring, and making sure the systems I develop are reliable and secure.

Outside of development, I'm continuing my education with a **Master's in Human-Computer Interaction at Rochester Institute of Technology**. I also hold a **Bachelor's in Computer Science with a concentration in AI** from Full Sail University, where I graduated as Valedictorian.

---

## 🚀 Featured AI Projects

### 📚 [ContextIQ — AI Document Intelligence & Agentic RAG](https://github.com/jonathanprogram2/ContextIq)

An AI document intelligence application that lets users ask questions about their PDFs and get answers grounded in the source material. It combines **hybrid retrieval, local LLM inference, and LangGraph-powered retrieval workflows** with page-level citations and the ability to abstain when the documents don't support an answer.

- Built authenticated document workflows with **PostgreSQL/pgvector**, owner-scoped access, and CSRF safeguards.
- Added **Redis and Celery** for background indexing, plus Prometheus/Grafana observability.
- Load-tested a read-heavy workflow with **577 requests, zero failures, and 140 ms p95 latency** across 10 simulated users.

`Python` `FastAPI` `LangGraph` `Ollama` `Qwen3` `PostgreSQL` `pgvector` `Redis` `Celery` `React` `Prometheus`

### 🖥️ [CloudForge AI — LLM Inference & MLOps Platform](https://github.com/jonathanprogram2/CloudForge-AI)

A local-first platform for running and comparing LLMs, recording inference history, and understanding how models and the services around them perform. I built it to get hands-on with **model serving, observability, benchmarking, and reliability testing**.

- Track API/inference latency and model activity using **Prometheus and Grafana**.
- Test database outage detection and recovery with automated integration checks.
- Benchmarked **Qwen3 1.7B at 163.04 output tokens/second** across 10 local Ollama requests on an RTX 4070 Laptop GPU.

`Python` `FastAPI` `Ollama` `Qwen3` `PostgreSQL` `Docker` `React` `Grafana` `Terraform` `GitHub Actions`

### 🤖 [AgentForge — AI Coding-Agent Evaluation Platform](https://github.com/jonathanprogram2/agentforge)

An environment for testing how AI coding agents approach software engineering tasks. A tool-calling agent can inspect files, propose code changes, and run tests, while the platform records what happened and whether the proposed fix actually worked.

- Evaluates code repairs across **four synthetic Python benchmarks** in Docker.
- Uses **fail-to-pass, pass-to-pass, and held-out tests** to check fixes and regressions.
- Captures execution traces, latency, and token usage in a **React/TypeScript dashboard**, with **22 platform tests**.

`Python` `FastAPI` `Groq` `GPT-OSS` `Docker` `Pytest` `React` `TypeScript` `GitHub Actions`

### ⚙️ [JayEX — AI Customer Support Automation](https://github.com/jonathanprogram2/jayex-ai-customer-support)

A human-in-the-loop support workflow that uses an LLM to classify incoming inquiries and prepare response drafts without automatically sending them. It routes sensitive or uncertain cases for review and keeps a record of what happened.

- Built authenticated webhooks, request validation, classification, and draft generation.
- Added human-review escalation, **Google Sheets audit logs**, Gmail notifications, and a separate error workflow.
- Validated the prototype with **3/3 API-validation checks and 6/6 classification/escalation scenarios** using fictional inquiries.

`n8n` `GPT-4o-mini` `JavaScript` `Webhooks` `Google Sheets` `Gmail` `PowerShell`


---

## 🔎 What I'm Building

<div align="center">

| **Document intelligence** | **Model systems & evaluation** | **Human-centered automation** |
| :---: | :---: | :---: |
| PDFs → Hybrid retrieval → Grounded answers | LLM inference → Benchmarks → Observability | Webhooks → LLM decisions → Human review |
| [**ContextIQ**](https://github.com/jonathanprogram2/ContextIq) | [**CloudForge AI**](https://github.com/jonathanprogram2/CloudForge-AI) · [**AgentForge**](https://github.com/jonathanprogram2/agentforge) | [**JayEX**](https://github.com/jonathanprogram2/jayex-ai-customer-support) |

</div>

## 🧰 Technologies I Work With

**LLMs & AI systems**  
`Ollama` `Qwen3` `LangGraph` `Agentic RAG` `Embeddings` `Hybrid Retrieval` `Groq API` `OpenAI API`

**Backend & automation**  
`Python` `FastAPI` `Node.js` `Express` `n8n` `REST APIs` `Webhooks` `Redis` `Celery`

**Data, infrastructure & testing**  
`PostgreSQL` `pgvector` `Docker` `Docker Compose` `Terraform` `Prometheus` `Grafana` `Pytest` `Locust` `Ruff` `GitHub Actions`

**Frontend**  
`React` `TypeScript` `JavaScript` `Next.js` `HTML/CSS` `Figma`


---

## 📊 GitHub Activity

<div align="center">

<!-- Animated entrance; external stats are automatically generated for this GitHub account. -->
<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=jonathanprogram2&theme=github_dark&animation=load&duration=3" width="95%" alt="Animated GitHub contribution summary" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=jonathanprogram2&theme=github_dark&animation=draw&duration=3" width="46%" alt="GitHub repositories by language" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=jonathanprogram2&theme=github_dark&animation=load&duration=3" width="46%" alt="Animated GitHub stats" />

</div>

---

## 🌐 More Projects

- **[Obel](https://theobel.vercel.app/)** — A React command center for financial tracking, productivity, APIs, and AI-assisted workflows.
- **[Crypto Sentiment Analyzer](https://cryptosenanalyzer.vercel.app/)** — A Next.js/TypeScript app that combines headline sentiment and market momentum into a cryptocurrency sentiment score.
- **[Space Tourism Website](https://space-tourism-jonathan.vercel.app/)** — A responsive React interface with custom navigation and animations.

---

<div align="center">

**Interested in LLM systems, AI automation, or building reliable AI products?**  
[Connect with me on LinkedIn](https://www.linkedin.com/in/jonathanmirabal) · [Explore my repositories](https://github.com/jonathanprogram2?tab=repositories)

</div>


<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,45:0B3A66,100:0D9488&height=90&section=footer" alt="Gradient wave footer" />
</div>
