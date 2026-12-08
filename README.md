## Hi, I'm Abdelaziz Laissaoui

**AI / ML engineer**, currently in an M2 in Artificial Intelligence & Data Science at UPEC (Île-de-France).\
**Looking for a 6-month AI / ML engineering internship (stage de fin d'études) from March 2027.**

I build machine learning and LLM systems that are correct first and evaluated honestly, and I ship them as deployed software. Before AI, I spent two years as a freelance developer building production apps for real clients.

🌐 [Portfolio](https://abdelaziz-laissaoui.github.io) · [LinkedIn](https://www.linkedin.com/in/abdelaziz-laissaoui-4426b9253/) · azizaissa2004@gmail.com\
🗣️ Arabic (native) · French (C1) · English (C2)

---

### 🔬 Featured work

**[invoice-agent](https://github.com/Abdelaziz-LAISSAOUI/invoice-agent): LLM agent for French supplier invoices**\
Reads Factur-X e-invoices, text PDFs and scans, checks them in plain Python (totals, per-rate VAT, SIREN/SIRET/VAT checksums, legal mentions, duplicates), proposes a balanced journal entry under the French chart of accounts (PCG), and justifies the VAT treatment with citations from BOFiP and Légifrance that are verified in code. Doubtful cases go to human review with an audit log. The LLM picks accounts; Python computes every amount. Evaluated on 100 synthetic invoices (31 held out) against a no-LLM baseline:
- **0 wrong entries auto-approved** (0 / 36); **97%** of entries fully correct vs 90% for the baseline, at about **$0.0025 per invoice**.
- **6 / 6 prompt-injection invoices** sent to review, no false alarm on the other 94.
- RAG over French tax sources (hybrid search, pgvector): **96%** of citations valid, **91%** of answers correct, abstains on every question the sources don't cover.

Runs without an API key (`docker compose up`) by replaying recorded model answers; CI runs lint, types, tests on PostgreSQL and the evaluation.\
`Python` `FastAPI` `LangGraph` `Gemini API` `RAG` `PostgreSQL` `pgvector` `Langfuse` `Streamlit` `Docker`

**[lte-sla-early-warning](https://github.com/Abdelaziz-LAISSAOUI/lte-sla-early-warning): Federated SLA-breach early warning for LTE networks**: final-year ML project at **Ericsson**\
Built on real KPIs from a live LTE network (19 sites, 114 cells, 600 days), with every result measured on a leakage-safe rolling backtest:
- Warns of **75%** of new E-RAB drop degradations about 6 days ahead (baseline: 55%).
- Forecasts traffic 1–7 days ahead at **9.7% WAPE**, with conformal intervals that hit their 80% target.
- Federated learning with one client per site: FedProx beats each site's own model on **17 of 19 sites**.

*The raw data is under NDA and is not in the repository.*\
`PyTorch` `LightGBM` `Flower` `SHAP` `Streamlit`

---

### 💼 Freelance (2024 – 2026)

- **Janitou Food:** sole backend developer of a catering ordering app in daily use since April 2025 by about 120 clients (320 meals a day; 32,000 orders so far). It replaced order-taking over WhatsApp: kitchen, packaging and delivery lists, and tiered bills built from recorded orders. `Node.js` `TypeScript` `PostgreSQL`
- **Timgad Voyages:** ticket management API with a dynamic form builder and CI/CD (Docker, GitHub Actions, Watchtower, Caddy). `FastAPI` `PostgreSQL`
- **ElecSun Power:** store and admin app for a solar company, with a solar sizing calculator. `React` `TypeScript`
- **Prosnel Agriculture:** ordering and billing dashboard used by 25 fertilizer distributors. `React` `TypeScript`

### 🏆 Hackathons

🥇 **1st place**, GHack Algiers 2024 (GDG Algiers) · 🥈 **2nd place**, Deliver the Future 2025 (Yalidine)

### 🤝 Community

Member of the [GDG Algiers](https://gdgalgiers.dev/) development department (2022 – 2025), where I worked on the club's event organisation platform. Ran a backend workshop at GDG School (Dec 2024): an introduction to backend engineering, then a hands-on session where we built a REST API.

---

### 🛠️ Stack

**AI / ML:** PyTorch · scikit-learn · LightGBM · SHAP · Flower · LangGraph · Gemini API · RAG / pgvector · LLM evaluation · Langfuse\
**Data:** Python · SQL · pandas · NumPy · Plotly · Streamlit · Jupyter\
**Backend & Ops:** FastAPI · PostgreSQL · SQLAlchemy · Node.js · TypeScript · Docker · GitHub Actions · pytest · mypy\
**Frontend:** React · Tailwind CSS · TanStack Query\
**Daily driver:** Linux · Sway · tmux · C
