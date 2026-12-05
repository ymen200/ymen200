<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Aymen Ouerghi: Building end-to-end AI systems that ship" width="100%" src="assets/header-light.svg">
</picture>

**AI Engineering Student @ ESPRIT · Agentic Systems · NLP · MLOps**

<sub>Agentic B2B outbound · LangGraph · MCP &nbsp;|&nbsp; Whisper fine-tuned on Tunisian dialect, about 13% WER &nbsp;|&nbsp; RAG · FastAPI · Neo4j · Docker<br>Open to PFE internship, Jan/Feb 2027</sub>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aymen_Ouerghi-21262d?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aymen-ouerghi-980bba246)
[![Email](https://img.shields.io/badge/Email-aymen.ouerghi%40esprit.tn-21262d?style=flat-square&logo=gmail&logoColor=white)](mailto:aymen.ouerghi@esprit.tn)
[![Location](https://img.shields.io/badge/Tunis-Tunisia-21262d?style=flat-square&logo=googlemaps&logoColor=white)](#)

<br/>

| ~13% WER | ~41 Oracle reports | 4 industry roles | 7 NVIDIA certs |
|:---:|:---:|:---:|:---:|
| Tunisian-dialect ASR | queryable in natural language | Addvocate · MoH · BH · ACTIA | Deep Learning Institute |

<br/>

[Why me](#why-me) · [About](#about-me) · [Experience](#experience) · [Projects](#featured-projects) · [Tech stack](#tech-stack) · [Contact](#lets-connect)

</div>

## Why me

<table>
<tr>
<td width="33%" align="center" valign="top">

### End-to-end delivery
From data and models to APIs, orchestration, and deployable services — not demos that stop at a notebook.

</td>
<td width="33%" align="center" valign="top">

### Domain-grounded AI
Hands-on in **healthcare**, **B2B sales**, and **enterprise** NLP — solutions shaped by real workflows.

</td>
<td width="33%" align="center" valign="top">

### Low-resource NLP
Fine-tuned Whisper on **Tunisian dialect** (~13% WER) — a differentiator beyond English-only stacks.

</td>
</tr>
</table>

## About me

AI engineering student at **ESPRIT** (graduating 2027). I build end-to-end AI products — from data pipelines and model training to APIs, orchestration, and deployment.

- Multi-agent systems with **LangGraph**, **LangChain**, **MCP**, and **FastAPI**
- Generative AI & NLP: **RAG**, Whisper ASR, Sentence Transformers, LLM extraction
- Production-minded delivery: Docker, CI/CD, experiment tracking, monitoring

Currently looking for a **final-year (PFE) internship starting January / February 2027** in AI and intelligent agents.

## Experience

<table>
<tr>
<td width="50%" valign="top">

🚀 **AI Developer** (part-time) · Feb–Aug 2026  
**Addvocate** — Marsa, Tunisia  
Agentic B2B outbound: Sourcer MCP server, LangGraph pipelines, Neo4j, FastAPI Global Orchestrator  
→ [ai-outbound-nudge](https://github.com/ymen200/ai-outbound-nudge)

</td>
<td width="50%" valign="top">

🏥 **AI Engineering Intern** · Sep 2025 – Jan 2026  
**Ministry of Public Health** — with Military Hospital of Tunis  
Pre-anesthetic AI: Whisper ASR (Tunisian dialect), OCR, RAG protocols  
→ [AnesthesiaGuard](https://github.com/ymen200/AnesthesiaGuard)

</td>
</tr>
<tr>
<td width="50%" valign="top">

💬 **AI & Web Intern** · Aug–Sep 2025  
**BH Leasing** — Tunis  
NLP chatbot over ~41 Oracle reports (MiniLM, Redis, LDAP/AD)  
→ [finorix-chatbot](https://github.com/ymen200/finorix-chatbot)

</td>
<td width="50%" valign="top">

🔧 **AI Developer Intern** · Jan–May 2025  
**ACTIA Group** — Tunisia  
Bi-LSTM bug detection in C, FastAPI + VS Code extension for STM32  
→ [EmbedAI_STM32](https://github.com/ymen200/EmbedAI_STM32)

</td>
</tr>
</table>

## Featured projects

### [AI Outbound Nudge](https://github.com/ymen200/ai-outbound-nudge)

Agentic B2B outbound platform built at Addvocate.

```text
Apollo  →  Playwright  →  LLM extract  →  Neo4j  →  MCP Sourcer  →  FastAPI Orchestrator
```

- Lead discovery with Apollo, Playwright & LLM extraction
- Confidence scoring, multi-source merge, Neo4j persistence
- Sourcer packaged as an **MCP server**; campaign lifecycle via FastAPI + MCP

![Python](https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-21262d?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-21262d?style=flat-square&logo=fastapi&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-21262d?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-21262d?style=flat-square&logo=neo4j&logoColor=white)

<details>
<summary><strong>Architecture</strong></summary>

```mermaid
flowchart LR
  A[Apollo / Web] --> B[Playwright + cleaning]
  B --> C[LLM extraction]
  C --> D[(Neo4j)]
  D --> E[MCP Sourcer]
  E --> F[FastAPI Global Orchestrator]
  F --> G[Outreach handoff]
```

</details>

### [AnesthesiaGuard](https://github.com/ymen200/AnesthesiaGuard)

AI assistant for pre-anesthetic consultations (ESPRIT × Ministry of Public Health).

```text
Audio  →  Whisper ASR  →  OCR meds  →  RAG protocols  →  Summary / teleconsult
```

- Fine-tuned **Whisper** on Tunisian dialect (~13% WER / ~16% CER)
- Medication OCR (OpenCV, EasyOCR) + RAG over treatment protocols (FAISS + reranker)
- Live teleconsultation & consultation summarization

![Whisper](https://img.shields.io/badge/Whisper-21262d?style=flat-square)
![OCR](https://img.shields.io/badge/OCR-21262d?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-21262d?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-21262d?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-21262d?style=flat-square&logo=pytorch&logoColor=white)

<details>
<summary><strong>Architecture</strong></summary>

```mermaid
flowchart LR
  A[Consultation audio] --> B[Whisper ASR]
  C[Medication photo] --> D[OCR + matching]
  B --> E[Patient context]
  D --> E
  E --> F[RAG / FAISS protocols]
  F --> G[Instructions + summary]
  B --> H[Live teleconsult UI]
```

</details>

### [Finorix](https://github.com/ymen200/finorix-chatbot)

Enterprise NLP chatbot for BH Leasing business teams.

```text
NL question  →  MiniLM retrieval  →  Oracle report  →  Redis cache  →  Answer
```

- Natural-language access to ~41 Oracle reports (no SQL)
- Semantic matching with Sentence Transformers (MiniLM)
- Redis caching + Active Directory (LDAP) auth on the internal network

![Django](https://img.shields.io/badge/Django-21262d?style=flat-square&logo=django&logoColor=white)
![MiniLM](https://img.shields.io/badge/MiniLM-21262d?style=flat-square)
![Oracle](https://img.shields.io/badge/Oracle-21262d?style=flat-square&logo=oracle&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-21262d?style=flat-square&logo=redis&logoColor=white)
![LDAP](https://img.shields.io/badge/LDAP-21262d?style=flat-square)

### [EmbedAI / STM32 Buddy](https://github.com/ymen200/EmbedAI_STM32)

AI-assisted STM32 development & testing (ACTIA × ESPRIT).

```text
C code  →  Bi-LSTM /predict  →  FastAPI  →  VS Code extension  ·  Clang-Tidy + Unity
```

- Bi-LSTM bug detection on C code (Devign) with XAI
- FastAPI `/predict` + TypeScript VS Code extension
- Clang/Clang-Tidy analysis chain & Unity/CMock tests

![Bi-LSTM](https://img.shields.io/badge/Bi--LSTM-21262d?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-21262d?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-21262d?style=flat-square&logo=typescript&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-21262d?style=flat-square)
![XAI](https://img.shields.io/badge/XAI-21262d?style=flat-square)

<details>
<summary><strong>More projects</strong></summary>

<br/>

- **[MLops-churn-prediction](https://github.com/ymen200/MLops-churn-prediction)** — End-to-end MLOps churn pipeline: Scikit-learn, FastAPI, Prefect, MLflow, Docker, Elasticsearch/Kibana
- **[lissan-tunisien](https://github.com/ymen200/lissan-tunisien)** — Exploration of NLP for Tunisian dialect
- **[Inject-Collect](https://github.com/ymen200/Inject-Collect)** — Data injection & collection workflows tied to the Nudge Sourcer module
- **[DevOps-AppGestionDesProjets](https://github.com/ymen200/DevOps-AppGestionDesProjets)** *(coursework, fork)* — Jenkins CI/CD practice on a Spring Boot + Angular app (Maven, SonarQube, Docker)

</details>

## Tech stack

<table>
<tr>
<td><strong>Languages</strong></td>
<td><img alt="Python" src="https://img.shields.io/badge/Python-21262d?style=flat-square&logo=python&logoColor=white"> <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-21262d?style=flat-square&logo=typescript&logoColor=white"> <img alt="C++" src="https://img.shields.io/badge/C%2F%2B%2B-21262d?style=flat-square&logo=cplusplus&logoColor=white"> <img alt="Java" src="https://img.shields.io/badge/Java-21262d?style=flat-square&logo=openjdk&logoColor=white"> <img alt="R" src="https://img.shields.io/badge/R-21262d?style=flat-square&logo=r&logoColor=white"></td>
</tr>
<tr>
<td><strong>AI / ML</strong></td>
<td><img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-21262d?style=flat-square&logo=pytorch&logoColor=white"> <img alt="Scikit--learn" src="https://img.shields.io/badge/Scikit--learn-21262d?style=flat-square&logo=scikitlearn&logoColor=white"> <img alt="LangChain" src="https://img.shields.io/badge/LangChain-21262d?style=flat-square"> <img alt="LangGraph" src="https://img.shields.io/badge/LangGraph-21262d?style=flat-square"> <img alt="OpenAI" src="https://img.shields.io/badge/OpenAI-21262d?style=flat-square&logo=openai&logoColor=white"></td>
</tr>
<tr>
<td><strong>Backend & Data</strong></td>
<td><img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-21262d?style=flat-square&logo=fastapi&logoColor=white"> <img alt="Django" src="https://img.shields.io/badge/Django-21262d?style=flat-square&logo=django&logoColor=white"> <img alt="Neo4j" src="https://img.shields.io/badge/Neo4j-21262d?style=flat-square&logo=neo4j&logoColor=white"> <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-21262d?style=flat-square&logo=postgresql&logoColor=white"> <img alt="Redis" src="https://img.shields.io/badge/Redis-21262d?style=flat-square&logo=redis&logoColor=white"> <img alt="Oracle" src="https://img.shields.io/badge/Oracle-21262d?style=flat-square&logo=oracle&logoColor=white"></td>
</tr>
<tr>
<td><strong>Frontend</strong></td>
<td><img alt="Angular" src="https://img.shields.io/badge/Angular-21262d?style=flat-square&logo=angular&logoColor=white"></td>
</tr>
<tr>
<td><strong>DevOps & MLOps</strong></td>
<td><img alt="Docker" src="https://img.shields.io/badge/Docker-21262d?style=flat-square&logo=docker&logoColor=white"> <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-21262d?style=flat-square&logo=kubernetes&logoColor=white"> <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-21262d?style=flat-square&logo=jenkins&logoColor=white"> <img alt="MLflow" src="https://img.shields.io/badge/MLflow-21262d?style=flat-square"> <img alt="Prefect" src="https://img.shields.io/badge/Prefect-21262d?style=flat-square"> <img alt="Git" src="https://img.shields.io/badge/Git-21262d?style=flat-square&logo=git&logoColor=white"></td>
</tr>
</table>

<details>
<summary><strong>Education & certifications</strong></summary>

<br/>

**Engineering Cycle in Artificial Intelligence** — ESPRIT · 2024 – 2027 (expected)  
**NVIDIA Mediterranean & African Summer School on AI** — June 2025  
**Integrated Preparatory Cycle in Computer Science** — ESPRIT · 2022 – 2024

**NVIDIA Deep Learning Institute** — 7 certifications, including:
- Building AI Agents with Multimodal Models
- Building Transformer-Based NLP Applications
- Rapid Application Development with LLMs
- Building LLM Applications with Prompt Engineering
- Evaluation and Light Customization of LLMs
- Generative AI with Diffusion Models
- Fundamentals of Deep Learning

Also: ESPRIT LearnLab Arena (Reinforcement Learning) · British Council English **B2**

**Languages:** Arabic (native) · English (B2) · French (B2) · German (B1)

</details>

## Let's connect

Open to **PFE internships**, technical collaborations, and open-source work in AI agents, NLP, and MLOps.

- LinkedIn: [Aymen Ouerghi](https://www.linkedin.com/in/aymen-ouerghi-980bba246)
- GitHub: [@ymen200](https://github.com/ymen200)
- Email: [aymen.ouerghi@esprit.tn](mailto:aymen.ouerghi@esprit.tn)
