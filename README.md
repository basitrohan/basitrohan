<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&height=170&color=0:059669,100:34d399&text=Basit%20Rohan&fontColor=ffffff&fontSize=46&fontAlignY=38&desc=AI%20Engineer%20%7C%20Data%20Analyst%20%7C%20UI%2FUX%20Designer%20%7C%20Electrical%20and%20Electronics%20Engineer&descSize=15&descAlignY=62" alt="Basit Rohan" />
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&pause=1400&color=059669&center=true&vCenter=true&width=760&lines=I+build+secure+RAG+and+LLM+applications;I+turn+raw+data+into+SQL%2C+Power+BI+and+Tableau+dashboards;I+design+mobile+and+web+interfaces+in+Figma;I+build+websites+with+AI;I+design+systems+that+scale;I+started+in+electrical+and+electronics+engineering" alt="Typing animation" />
  </a>
</p>

---

## About me

- AI engineer building secure RAG systems, agents and LLM applications, backed by data analytics (Excel, SQL, Python, Power BI, Tableau, forecasting) and UI/UX design in Figma. Also building websites with AI, designing scalable systems, and drawing on roots in electrical and electronics engineering.
- Ask me about AI engineering, data analytics, UI/UX design, system design or electronics.

---

## Featured project: Glyco

**A secure medical RAG assistant over the ADA Standards of Care 2026.** Clinicians ask a diabetes question and get a cited answer from the guideline text, with safety checks around every step.

<p align="center">
  <img src="assets/glyco-flow.svg" alt="Animated Glyco request flow: ask, guard, retrieve, re-rank, answer, verify, trace" width="100%" />
</p>

| What I built | Result |
|---|---|
| Hybrid retrieval (dense plus BM25 plus RRF), cross-encoder re-ranking, table-aware chunking | Context recall 0.846 without a re-ranker, 0.882 with one, 0.961 after table-aware chunks |
| Layered guardrails: injection guard, emergency triage, grounding check, output sanitiser | 71 of 71 red-team prompts handled in the latest run |
| Streaming answers, signed retrieval cache, automatic Groq to Gemini fallback | A repeated question drops from about 90 s to about 6 s on my laptop |
| Email code login, admin roles, hash-chained audit log, Postgres and Redis | 178 automated tests, run in GitHub Actions |
| Langfuse tracing and a Power BI dashboard on a read-only audit view | Traffic, safety and eval results in one report |

Honest notes: factual correctness stayed at about 0.37 to 0.40 because long answers are penalised by the metric, and the app is not HIPAA compliant or a medical device. Next up: cloud deployment, multilingual answers (Urdu, Roman Urdu, Pashto, Sindhi) and nearby hospital lookup.

<p align="center">
  <a href="https://github.com/basitrohan/Medical-RAG-App"><img src="https://img.shields.io/badge/View%20Glyco%20on%20GitHub-059669?style=for-the-badge&logo=github&logoColor=white" alt="Glyco repository" /></a>
</p>

---

## What I do

<details open>
<summary><b>AI engineering</b>: RAG, agents and LLM applications</summary>

- RAG pipelines: Docling parsing, structure aware and table aware chunking, hybrid search, re-ranking, citations and grounding checks
- Agents and orchestration with **LangGraph**, **LangChain** and multi-agent systems, with **Haystack** on my learning list
- LLM apps with Groq, Gemini and AWS Bedrock, streaming, caching and provider fallback
- Evaluation and safety: Ragas, red-teaming, prompt injection defences, risk triage and hallucination guarding
- Observability with Langfuse, backends in FastAPI, and CI with GitHub Actions and Docker

</details>

<details>
<summary><b>Data analytics</b>: from raw data to decisions</summary>

- Excel workbooks and models, SQL databases (PostgreSQL), and Python (pandas, NumPy) for cleaning and analysis
- Dashboards in **Power BI** and **Tableau**, including DAX measures and privacy safe data views
- Machine learning for prediction and forecasting with scikit-learn
- Data storytelling: picking the right chart and explaining what it means in plain words

</details>

<details>
<summary><b>UI/UX design</b>: Figma for mobile and web</summary>

- Mobile app UI and web design, from user flow and wireframe to polished screens
- Custom assets, icons and illustrations, and reusable design systems
- Handoff that developers can build from, and interfaces that stay accessible and clear

</details>

<details>
<summary><b>Building websites with AI</b></summary>

- Design in Figma, then build with AI assisted coding using React, Next.js and Tailwind
- Fast iterations, real deployment on Vercel, and a review pass for performance and accessibility

</details>

<details>
<summary><b>System design and architecture</b></summary>

- High level design: components, data flow, APIs and trade-offs
- Low level design: modules, data models and failure handling
- Scalability and reliability: caching, rate limiting, fallbacks, monitoring and cost

</details>

<details>
<summary><b>Electrical and electronics engineering</b></summary>

- Signal processing, control systems and digital system design
- Microcontrollers (Arduino, Raspberry Pi), embedded C and C++, Verilog and FPGA
- Bridging hardware and software through data driven systems, now exploring predictive analytics and IoT

</details>

---

## Tech stack

**AI and backend**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
  <img src="https://img.shields.io/badge/LangGraph-059669?style=for-the-badge" />
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
</p>

**Data analytics and visualization**

<p>
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
  <img src="https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Seaborn-4C8CB5?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white" />
</p>

**Design and web**

<p>
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" />
</p>

**Electrical and electronics**

<p>
  <img src="https://img.shields.io/badge/MATLAB-orange?style=for-the-badge&logo=mathworks" />
  <img src="https://img.shields.io/badge/Proteus-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white" />
  <img src="https://img.shields.io/badge/Raspberry%20Pi-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white" />
  <img src="https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/Fritzing-FF6600?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Verilog-3D6117?style=for-the-badge" />
  <img src="https://img.shields.io/badge/FPGA-00629B?style=for-the-badge" />
</p>

---

## Connect with me

<p align="center">
  <a href="https://linkedin.com/in/basitrohan"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://github.com/basitrohan"><img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" /></a>
  <a href="mailto:basitrohan331@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

---

## GitHub stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=basitrohan&show_icons=true&hide=stars,issues,prs,contribs&theme=default&card_width=495" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=basitrohan&theme=default&hide_border=true&card_width=495" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=basitrohan&label=Profile%20Views&color=059669&style=flat" />
</p>
