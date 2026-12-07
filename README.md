<!--
  Profile README — Aymen Ouerghi
  Accent: #238636 / #3FB950 (GitHub green) · Brand colors only in Tech stack
-->

<div align="center">

<img src="./assets/header.svg" width="100%" alt="Aymen Ouerghi — AI Engineer · Agentic Systems · Low-resource NLP"/>

<img src="./assets/open-to-work.svg" width="100%" alt="Open to PFE internship — Jan / Feb 2027"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1200&color=3FB950&center=true&vCenter=true&width=700&height=40&lines=Open+to+PFE+internships+in+AI+Agents+%2F+NLP;LangGraph+%C2%B7+MCP+%C2%B7+FastAPI+%C2%B7+RAG;From+prototype+to+deployable+AI+systems)](https://github.com/ymen200)

<a href="mailto:aymen.ouerghi@esprit.tn"><img src="https://img.shields.io/badge/Hire_me-3FB950?style=for-the-badge&logo=telegram&logoColor=white" alt="Hire me"/></a>
<a href="https://www.linkedin.com/in/aymen-ouerghi-980bba246"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://github.com/ymen200?tab=repositories"><img src="https://img.shields.io/badge/Projects-000000?style=for-the-badge&logo=github&logoColor=white" alt="Projects"/></a>
<a href="#education--certifications"><img src="https://img.shields.io/badge/NVIDIA_DLI-7_certs-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA DLI"/></a>

<br/><br/>

<img src="./assets/highlights.svg" width="100%" alt="~13% WER on Tunisian dialect · 4 industry roles · ~41 Oracle reports · 7 NVIDIA DLI certs"/>

<br/>

<a href="#about">About</a> ·
<a href="#experience">Experience</a> ·
<a href="#featured-projects">Projects</a> ·
<a href="#play">Play</a> ·
<a href="#tech-stack">Stack</a> ·
<a href="#lets-connect">Connect</a>

</div>

---

<a id="about"></a>

## 👋 About

AI engineering student at **ESPRIT** (graduating 2027). I build **agentic systems**, **RAG / NLP pipelines** and production-minded services with **LangGraph**, **MCP**, **FastAPI** and **Docker** — from data to deployment.

```python
aymen = {
    "focus":     ["Agentic AI", "RAG", "Low-resource NLP", "MLOps"],
    "currently": "Building MCP-based B2B outreach agents @ Addvocate",
    "learning":  ["Multi-agent evaluation", "LLM serving at scale"],
    "looking":   "PFE internship — Jan / Feb 2027",
    "languages": ["Arabic", "English (B2)", "French (B2)", "German (B1)"],
}
```

### Why me

<table>
  <tr>
    <td width="33%" valign="top">
      <img src="https://img.shields.io/badge/01-Ship_end--to--end-238636?style=for-the-badge" alt="01"/><br/><br/>
      Data → models → APIs → orchestration → deploy.<br/>
      <sub>Not notebook-only demos.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="https://img.shields.io/badge/02-Domain_grounded-238636?style=for-the-badge" alt="02"/><br/><br/>
      Healthcare · B2B sales · enterprise NLP.<br/>
      <sub>Shaped by real workflows.</sub>
    </td>
    <td width="33%" valign="top">
      <img src="https://img.shields.io/badge/03-Low--resource_NLP-238636?style=for-the-badge" alt="03"/><br/><br/>
      Tunisian-dialect Whisper (~13% WER).<br/>
      <sub>Beyond English-only stacks.</sub>
    </td>
  </tr>
</table>

<a id="experience"></a>

## 💼 Experience

| When | Role | What I built |
|:-----|:-----|:-------------|
| **Feb – Aug 2026**<br/><sub>Part-time</sub> | **AI Developer**<br/>Addvocate | Agentic B2B outbound — Sourcer **MCP server**, LangGraph pipelines, Neo4j, FastAPI orchestrator · [`ai-outbound-nudge`](https://github.com/ymen200/ai-outbound-nudge) |
| **Sep 2025 – Jan 2026**<br/><sub>Internship</sub> | **AI Engineering Intern**<br/>Ministry of Public Health | Pre-anesthetic AI with the Military Hospital of Tunis — Whisper ASR, OCR, protocol RAG · [`AnesthesiaGuard`](https://github.com/ymen200/AnesthesiaGuard) |
| **Aug – Sep 2025**<br/><sub>Internship</sub> | **AI & Web Intern**<br/>BH Leasing | NLP chatbot over ~41 Oracle reports — MiniLM, Redis, LDAP/AD · [`finorix-chatbot`](https://github.com/ymen200/finorix-chatbot) |
| **Jan – May 2025**<br/><sub>Internship</sub> | **AI Developer Intern**<br/>ACTIA Group | Bi-LSTM bug detection in C — FastAPI + VS Code extension for STM32 · [`EmbedAI_STM32`](https://github.com/ymen200/EmbedAI_STM32) |

<a id="featured-projects"></a>

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [🤖 AI Outbound Nudge](https://github.com/ymen200/ai-outbound-nudge)
<sub>Addvocate · Agentic B2B</sub>

`Apollo → Playwright → LLM → Neo4j → MCP → FastAPI`

- Lead discovery & LLM extraction
- Multi-source merge into a Neo4j graph
- Sourcer exposed as an **MCP server** + campaign orchestrator

![Python](https://img.shields.io/badge/Python-238636?style=flat-square&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-238636?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-238636?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-238636?style=flat-square&logo=neo4j&logoColor=white)

<details>
<summary>Architecture</summary>

```mermaid
flowchart LR
  A[Apollo / Web] --> B[Playwright]
  B --> C[LLM extract]
  C --> D[(Neo4j)]
  D --> E[MCP Sourcer]
  E --> F[FastAPI Orchestrator]
  F --> G[Outreach]
```

</details>

</td>
<td width="50%" valign="top">

### [🩺 AnesthesiaGuard](https://github.com/ymen200/AnesthesiaGuard)
<sub>MoH × ESPRIT · Healthcare AI</sub>

`Audio → Whisper → OCR → RAG → Summary`

- Tunisian Whisper (**~13% WER / ~16% CER**) — [`tunisian-asr`](https://github.com/ymen200/tunisian-asr)
- Medication OCR + protocol RAG
- Teleconsult & consultation summary

![Whisper](https://img.shields.io/badge/Whisper-238636?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-238636?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-238636?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-238636?style=flat-square&logo=pytorch&logoColor=white)

<details>
<summary>Architecture</summary>

```mermaid
flowchart LR
  A[Audio] --> B[Whisper ASR]
  C[Med photo] --> D[OCR]
  B --> E[Context]
  D --> E
  E --> F[RAG / FAISS]
  F --> G[Instructions]
```

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [📊 Finorix](https://github.com/ymen200/finorix-chatbot)
<sub>BH Leasing · Enterprise NLP</sub>

`Question → MiniLM → Oracle → Redis → Answer`

- ~41 Oracle reports in natural language
- Semantic retrieval (MiniLM)
- Redis cache + LDAP/AD auth

![Django](https://img.shields.io/badge/Django-238636?style=flat-square&logo=django&logoColor=white)
![MiniLM](https://img.shields.io/badge/MiniLM-238636?style=flat-square)
![Oracle](https://img.shields.io/badge/Oracle-238636?style=flat-square&logo=oracle&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-238636?style=flat-square&logo=redis&logoColor=white)

</td>
<td width="50%" valign="top">

### [🔧 EmbedAI / STM32 Buddy](https://github.com/ymen200/EmbedAI_STM32)
<sub>ACTIA × ESPRIT · Embedded AI</sub>

`C code → Bi-LSTM → FastAPI → VS Code`

- Bug detection on C (Devign) + XAI — [`bilstm-detection-vulnerabilites-devign`](https://github.com/ymen200/bilstm-detection-vulnerabilites-devign)
- `/predict` API + TypeScript extension
- Clang-Tidy + Unity/CMock

![Bi-LSTM](https://img.shields.io/badge/Bi--LSTM-238636?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-238636?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-238636?style=flat-square&logo=typescript&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-238636?style=flat-square)

</td>
</tr>
</table>

<details>
<summary><strong>📁 More projects</strong></summary>

<br/>

| Project | Stack / note |
|:--------|:-------------|
| [tunisian-asr](https://github.com/ymen200/tunisian-asr) | Whisper fine-tune on TunSwitchTO · WER/CER · XAI — ASR backbone for [AnesthesiaGuard](https://github.com/ymen200/AnesthesiaGuard) |
| [bilstm-detection-vulnerabilites-devign](https://github.com/ymen200/bilstm-detection-vulnerabilites-devign) | Bi-LSTM vulnerability detection on Devign · notebook — model backbone for [EmbedAI_STM32](https://github.com/ymen200/EmbedAI_STM32) |
| [MLops-churn-prediction](https://github.com/ymen200/MLops-churn-prediction) | Scikit-learn · FastAPI · Prefect · MLflow · Docker |
| [lissan-tunisien](https://github.com/ymen200/lissan-tunisien) | NLP exploration for Tunisian dialect |
| [Inject-Collect](https://github.com/ymen200/Inject-Collect) | Data workflows tied to Nudge Sourcer |
| [DevOps-AppGestionDesProjets](https://github.com/ymen200/DevOps-AppGestionDesProjets) | *Coursework (fork)* — Jenkins CI/CD practice |

</details>

<a id="play"></a>

## 🎮 Play: Reward Designer

<div align="center">

<a href="https://ymen200.github.io/reward-designer/"><img src="./assets/reward-designer.svg" width="100%" alt="Reward Designer — design a robot's rewards and watch it learn with Q-learning. Click to play."/></a>

<sub>Tabular Q-learning in plain TypeScript · runs in your browser · <a href="https://ymen200.github.io/reward-designer/">ymen200.github.io/reward-designer</a></sub>

</div>

<a id="tech-stack"></a>

## 🛠️ Tech stack

| | |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![C/C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) |
| **AI / ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square) ![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white) |
| **Backend & data** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white) |
| **DevOps & MLOps** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![Prefect](https://img.shields.io/badge/Prefect-070E10?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) |
| **Frontend** | ![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/VS_Code_Extensions-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white) |

<a id="education--certifications"></a>

## 🎓 Education & certifications

| | |
|:--|:--|
| 🎓 **AI Engineering** · ESPRIT | 2024 – 2027 |
| 🎓 **Preparatory Cycle · CS** · ESPRIT | 2022 – 2024 |
| 🟩 **NVIDIA AI Summer School** | June 2025 |
| 🏅 **NVIDIA DLI** | 7 certifications — agents, transformers, LLMs, diffusion, … |
| 🌍 **Languages** | Arabic · English B2 · French B2 · German B1 |

<a id="lets-connect"></a>

## 🤝 Let's connect

<div align="center">

Open to **PFE internships**, technical collaborations and open-source work in **AI agents, NLP and MLOps**.

<br/>

<a href="https://www.linkedin.com/in/aymen-ouerghi-980bba246"><img src="https://img.shields.io/badge/LinkedIn-Aymen_Ouerghi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="mailto:aymen.ouerghi@esprit.tn"><img src="https://img.shields.io/badge/Email-aymen.ouerghi@esprit.tn-238636?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://github.com/ymen200"><img src="https://img.shields.io/badge/GitHub-ymen200-24292F?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>

<br/><br/>

<sub>⭐ If one of my projects helped you, a star is always appreciated.</sub>

<img src="./assets/footer.svg" width="100%" alt="Let's build agents that ship — plan · act · observe · reflect"/>

</div>
