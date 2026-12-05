<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:238636&height=160&section=header&text=Aymen%20Ouerghi&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Building%20end-to-end%20AI%20systems%20that%20ship&descAlignY=58&descSize=16"/>
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:f6f8fa,100:238636&height=160&section=header&text=Aymen%20Ouerghi&fontSize=42&fontColor=0d1117&animation=fadeIn&fontAlignY=38&desc=Building%20end-to-end%20AI%20systems%20that%20ship&descAlignY=58&descSize=16"/>
  <img alt="Aymen Ouerghi" width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:238636&height=160&section=header&text=Aymen%20Ouerghi&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Building%20end-to-end%20AI%20systems%20that%20ship&descAlignY=58&descSize=16"/>
</picture>

**AI Engineering Student @ ESPRIT · Agentic Systems · NLP · MLOps**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1200&color=3FB950&center=true&vCenter=true&width=700&lines=Agentic+B2B+outbound+%C2%B7+LangGraph+%C2%B7+MCP;Whisper+fine-tuned+on+Tunisian+dialect+%E2%80%94+about+13%25+WER;RAG+%C2%B7+FastAPI+%C2%B7+Neo4j+%C2%B7+Docker;Open+to+PFE+internship+%E2%80%94+Jan%2FFeb+2027)](https://github.com/ymen200)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aymen_Ouerghi-238636?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aymen-ouerghi-980bba246)
[![Email](https://img.shields.io/badge/Email-aymen.ouerghi%40esprit.tn-238636?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aymen.ouerghi@esprit.tn)
[![Location](https://img.shields.io/badge/Tunis-Tunisia-238636?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

<br/>

| ~13% WER | ~41 Oracle reports | 4 industry roles | 7 NVIDIA certs |
|:---:|:---:|:---:|:---:|
| Tunisian-dialect ASR | queryable in natural language | Addvocate · MoH · BH · ACTIA | Deep Learning Institute |

</div>

<br/>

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

![Python](https://img.shields.io/badge/Python-238636?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-238636?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-238636?style=flat-square&logo=fastapi&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-238636?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-238636?style=flat-square&logo=neo4j&logoColor=white)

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

![Whisper](https://img.shields.io/badge/Whisper-238636?style=flat-square)
![OCR](https://img.shields.io/badge/OCR-238636?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-238636?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-238636?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-238636?style=flat-square&logo=pytorch&logoColor=white)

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

![Django](https://img.shields.io/badge/Django-238636?style=flat-square&logo=django&logoColor=white)
![MiniLM](https://img.shields.io/badge/MiniLM-238636?style=flat-square)
![Oracle](https://img.shields.io/badge/Oracle-238636?style=flat-square&logo=oracle&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-238636?style=flat-square&logo=redis&logoColor=white)
![LDAP](https://img.shields.io/badge/LDAP-238636?style=flat-square)

### [EmbedAI / STM32 Buddy](https://github.com/ymen200/EmbedAI_STM32)

AI-assisted STM32 development & testing (ACTIA × ESPRIT).

```text
C code  →  Bi-LSTM /predict  →  FastAPI  →  VS Code extension  ·  Clang-Tidy + Unity
```

- Bi-LSTM bug detection on C code (Devign) with XAI
- FastAPI `/predict` + TypeScript VS Code extension
- Clang/Clang-Tidy analysis chain & Unity/CMock tests

![Bi-LSTM](https://img.shields.io/badge/Bi--LSTM-238636?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-238636?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-238636?style=flat-square&logo=typescript&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-238636?style=flat-square)
![XAI](https://img.shields.io/badge/XAI-238636?style=flat-square)

<details>
<summary><strong>More projects</strong></summary>

<br/>

- **[MLops-churn-prediction](https://github.com/ymen200/MLops-churn-prediction)** — End-to-end MLOps churn pipeline: Scikit-learn, FastAPI, Prefect, MLflow, Docker, Elasticsearch/Kibana
- **[lissan-tunisien](https://github.com/ymen200/lissan-tunisien)** — Exploration of NLP for Tunisian dialect
- **[Inject-Collect](https://github.com/ymen200/Inject-Collect)** — Data injection & collection workflows tied to the Nudge Sourcer module
- **[DevOps-AppGestionDesProjets](https://github.com/ymen200/DevOps-AppGestionDesProjets)** *(coursework, fork)* — Jenkins CI/CD practice on a Spring Boot + Angular app (Maven, SonarQube, Docker)

</details>

## Tech stack

<div align="center">

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![C++](https://img.shields.io/badge/C%2F%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)

### AI / ML
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Scikit--learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)

### Backend & Data
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white)

### Frontend
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)

### DevOps & MLOps
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge)
![Prefect](https://img.shields.io/badge/Prefect-070E10?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

</div>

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

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:238636,100:0d1117&height=100&section=footer"/>
  <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:238636,100:f6f8fa&height=100&section=footer"/>
  <img alt="" width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:238636,100:0d1117&height=100&section=footer"/>
</picture>

</div>
