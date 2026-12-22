<!-- DataPulse · README by Usama Shahid (fewgets) -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1E2A10,55:4F6B1E,100:C5D86D&height=230&section=header&text=DataPulse&fontSize=60&fontColor=FFFFFF&fontAlignY=36&desc=AI%20BI%20studio%20%C2%B7%20messy%20files%20and%20databases%20in%2C%20a%20live%20dashboard%20out&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="DataPulse"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=700&color=6B8E23&center=true&vCenter=true&width=720&height=60&lines=Connect+Any+File+or+Database;Clean+It+Bronze+%E2%86%92+Silver+%E2%86%92+Gold;Ask+Your+Data+in+Plain+English" alt="Typing SVG"/>

<p>
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black" alt="DuckDB"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph"/>
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
</p>

<p>
  <a href="https://fewgets.github.io/DataPulse-FYP/"><b>Team page</b></a> · <a href="#-autopilot-the-multi-agent-data-scientist"><b>Autopilot</b></a> · <a href="#-medallion-warehouse-bronze--silver--gold"><b>Warehouse</b></a> · <a href="#-ai-copilot"><b>Copilot</b></a> · <a href="#-team"><b>Team</b></a>
</p>

</div>

---

## 🔭 Overview

**DataPulse** is an AI BI studio. You give it messy sources (Excel workbooks, CSV exports, PDF and Word
tables, JSON, Markdown and more) and live databases. A team of AI agents cleans, joins and models the data,
then builds a full dashboard. You can then ask the data questions in plain English, and every answer shows
the SQL that produced it.

| | |
|---|---|
| 📂 **Input** | Files of almost any type, pasted raw data, and several live databases at once |
| 🧹 **Warehouse** | One Medallion warehouse (DuckDB + Parquet) per workspace: Bronze → Silver → Gold |
| 📊 **Output** | An AI-built dashboard with KPIs, findings and the right chart for each finding |
| 💬 **Ask** | An AI Copilot that answers from the clean tables, with numbers checked and SQL shown |

---

## ❗ The Problem

Business data lives in many places: one Excel file per month, CSV exports, PDF reports, Word documents and
databases. The columns never match, amounts are written as `Rs 1,500/-` or `1.2k`, dates use mixed formats,
and the same department is spelled three ways. Someone has to clean all of it by hand before a single chart
can be made, and the people who need answers are usually not data scientists.

---

## 📂 Sources

**Files it reads:** Excel (every sheet), CSV / TSV, JSON, PDF tables, Word tables, Markdown, TXT, XML,
YAML, HTML, Parquet, ODS and legacy XLS. Any other plain-text file is read as text.

**Paste raw data:** CSV, TSV, JSON or plain text.

**Databases, several at once:** Postgres / Supabase, MongoDB, Firebase, Cloudflare D1 and SQLite. Pick the
tables, sync any time. Connectors read the full data, not only the first rows.

---

## 🤖 Autopilot: the multi-agent data scientist

Press **Run Autopilot** and a team of agents works the way a data scientist does. Every step is shown live.

| Stage | Agents | What they do |
|---|---|---|
| 1. Discovery | one agent per file sheet, PDF table and DB table, all at once | profile every column by its meaning (money, dates with mixed formats, city, category, id, phone, yes/no) and count problems |
| 2. Understanding | lead scientist | reads everything together: business domain, entities, key questions, KPIs, glossary |
| 3. Data model | schema architect | merges sheets with the same columns, splits facts from dimensions, finds foreign keys by matching values |
| 4. Cleaning | one cleaner per table, in parallel | parses amounts (`Rs 1,500/-`, `(300)`, `1.2k`), unifies dates, merges spelling variants (`Cardio` → `Cardiology`), removes duplicates, builds keys |
| Metric engineer | — | adds business numbers such as `net_sales = price × qty × (1 − discount)` from existing columns only |
| 5. Analysis | five specialists: headline, trend, segment, distribution, relationship | KPIs, trends, rankings, shares, outliers and correlations; **each finding carries its SQL** |
| Story editor | LLM | rewrites findings in business language; any number not present in the facts is rejected |
| 6. Design | designer + critic | picks a theme from the data's mood, a layout from the findings, and the right chart for each finding |

Different datasets get different databases **and** different dashboards. Dashboard numbers are computed by
running each widget's SQL through a read-only guard at view time.

---

## 🥉🥈🥇 Medallion Warehouse: Bronze → Silver → Gold

| Layer | What it holds |
|---|---|
| 🥉 **Bronze** | every file, sheet and table exactly as uploaded |
| 🥈 **Silver** | cleaned and made uniform: amounts, dates, spellings, duplicates |
| 🥇 **Gold** | facts, dimensions and analysis marts, linked by keys, ready for charts and answers |

Each workspace has its own isolated DuckDB + Parquet warehouse.

---

## 💬 AI Copilot

- Ask about the data, or ask it to change the dashboard
- Answers come from the Gold tables; numbers are checked before they are shown
- Every answer has a **SQL** button, so you can see exactly how it was calculated

---

## 🧠 AI Models

Each user picks a primary and a backup AI model: **Gemini**, **Claude**, **Orion** (our own fine-tuned
small language model, which can run locally), **Mistral** or **Ollama**. If a provider fails, the backup
takes over.

---

## 🧰 Tech Stack

<table>
<tr><th>Layer</th><th>Technologies</th></tr>
<tr><td><b>Web</b></td><td>Next.js, React, TypeScript, Tailwind CSS</td></tr>
<tr><td><b>API</b></td><td>Python, FastAPI</td></tr>
<tr><td><b>Warehouse</b></td><td>DuckDB, Parquet, pandas, Polars</td></tr>
<tr><td><b>AI / Agents</b></td><td>LangGraph, Google Gemini, Anthropic Claude, Orion (Qwen-based SLM), Mistral, Ollama</td></tr>
<tr><td><b>Connectors</b></td><td>Postgres / Supabase, MongoDB, Firebase, Cloudflare D1, SQLite</td></tr>
<tr><td><b>DevOps</b></td><td>Docker, Docker Compose</td></tr>
</table>

---

## 👥 Team

<div align="center">

| Member | Roll No. |
|---|---|
| **Afnan Shoukat** | BSAI-207 |
| **Usama Shahid** | BSAI-180 |
| **Dur-e-Adan Noor** | BSAI-211 |

**Supervisor:** Hina Ali

Department of Computer Science
**National University of Modern Languages (NUML), Islamabad**

Also from our team: **[IntelliViz](https://github.com/fewgets/IntelliViz-FYP)**, AI predictive maintenance for industrial IoT.

</div>

---

## 📂 Source Code

This repository is a **project showcase**. The full source code of DataPulse is kept private as part of our
Final Year Project.

**Want a demo, collaboration or access to the code?** Get in touch below.

---

## 📜 License

© 2026 Afnan Shoukat, Usama Shahid and Dur-e-Adan Noor (NUML Islamabad). All rights reserved. This repository is a project showcase; the source code is private.

---

## 🤝 Let's Work Together

<div align="center">

<a href="mailto:shaikhusama541@gmail.com?subject=Collaboration%20-%20DataPulse">
  <img src="https://img.shields.io/badge/Email-shaikhusama541%40gmail.com-C5D86D?style=for-the-badge&logo=gmail&logoColor=white&labelColor=1E2A10" alt="Email"/>
</a>
<a href="https://www.linkedin.com/in/-usamashahid/">
  <img src="https://img.shields.io/badge/LinkedIn-Usama%20Shahid-C5D86D?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=1E2A10" alt="LinkedIn"/>
</a>
<a href="https://github.com/fewgets">
  <img src="https://img.shields.io/badge/GitHub-fewgets-C5D86D?style=for-the-badge&logo=github&logoColor=white&labelColor=1E2A10" alt="GitHub"/>
</a>

<br/><br/>

⭐ **If you like this project, please give it a star. It really helps!** ⭐

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:C5D86D,55:4F6B1E,100:1E2A10&height=150&section=footer&animation=twinkling" width="100%" alt="footer"/>

</div>
