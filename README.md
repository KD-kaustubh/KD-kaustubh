<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=180&section=header&text=Kaustubh%20Dwivedi&fontSize=42&fontColor=fff&animation=twinkling&fontAlignY=32&desc=Data%20Science%20%7C%20IIT%20Madras%20BS%20DS%20%7C%20Python%20Developer&descAlignY=55&descSize=16" />
</div>

<h3 align="center">
  Hey there! I'm Kaustubh 👋 — a Data Science student at IIT Madras
  who enjoys building practical AI, ML, and backend systems.
</h3>

<p align="center">
  💡 From data analysis and machine learning to APIs, RAG systems, and deployed applications
</p>

<p align="center">
  <a href="https://kd-kaustubh.github.io"><img src="https://img.shields.io/badge/Portfolio-kd--kaustubh.github.io-c8f169?style=for-the-badge&logo=googlechrome&logoColor=white&labelColor=0b0c0d" alt="Portfolio: kd-kaustubh.github.io" /></a>
</p>

<br/>

- 🎓 Pursuing **BS in Data Science & Applications** at **IIT Madras**
- 💻 Software Developer Intern at **Sudha Gopalakrishnan Brain Centre, IIT Madras** (May – Oct 2026)
- 🤖 Building **AI/RAG systems, ML applications, and backend services**
- 🏠 Built **PG Manager** — rent, day-based electricity split, UPI payments, deposit settlement, electricity anomaly alerts and an AI assistant over the PG's own data; [live demo](https://pg-manager-pi.vercel.app) on Vercel + Supabase with CI/CD and Docker
- 🏗️ Built **Plumbline** for the Kaya AI Grand Challenge 2026 — a vision LLM reads site photos and deterministic rules check them against purchase orders, served over MCP
- 🛠️ Built **DevPilot MCP** — chat with a code repository through 18 safe MCP tools, with approval before any change
- 🎓 Rebuilt & upgraded an **IITM BS Degree Assistant** — a RAG chatbot over the Sep 2026 grading document, student handbook & course docs, with multi-LLM fallback (OpenAI, Gemini, Groq), deployed on Streamlit
- 📄 Built a **Research Paper RAG Assistant** with PDF upload, FAISS retrieval, Gemini, FastAPI & Streamlit
- 🧮 Built an **AI Data Analyst Agent** with structured LLM tool calling, multi-step reasoning, grounding validation, a React web app with live-streamed steps and a FastAPI backend; [live demo](https://ai-data-analyst-web.onrender.com)
- 📊 Built an end-to-end **Customer Churn Prediction API** with XGBoost
- 🧠 Built a **Brain Tumor Detection CNN** with live inference
- 🧺 Completed a real-world **Business Data Management Capstone** for inventory & customer analysis
- 🌱 Currently strengthening **Machine Learning, LLM applications, backend engineering & system design**
- 🔌 Learning **MCP (Model Context Protocol)** — building tool servers to connect LLMs with local data/actions
- 📍 India

---

## 🚀 Featured Projects

### 🤖 AI & LLM Applications

| Project | Description | Tech | Link |
| --- | --- | --- | --- |
| **Plumbline** | Verification agent for construction deliveries (Kaya AI Grand Challenge 2026) — a vision LLM reads nameplates, packing slips and room signs into a fixed schema, deterministic rules check them against purchase orders, submittals and equipment schedules, a ledger totals split deliveries, and anything under 0.75 confidence goes to a person; 34/35 on a held-out eval set | Python, Anthropic/OpenAI/Groq vision, MCP, Starlette, SQLite, React, TypeScript | [GitHub](https://github.com/KD-kaustubh/plumbline) |
| **AI Data Analyst Agent** | Upload a CSV/XLSX and ask questions in plain English — a bounded agent picks from a fixed set of Pandas tools via structured LLM tool calling, runs the real computation, and grounds its answer in the verified result, with follow-up conversation support; a React web app streams each step live and marks every figure as checked | Python, FastAPI, React, TypeScript, Pandas, AI Pipe, Groq, Gemini, Docker | [GitHub](https://github.com/KD-kaustubh/AI-DATA-ANALYST-AGENT) · [Live Demo](https://ai-data-analyst-web.onrender.com) |
| **IITM BS Degree Assistant** | RAG chatbot for IITM BS students — an LLM router sends each question to the right course documents or a ChromaDB search over the current grading document and handbook, with grading formulas for all 57 courses, grounded answers, follow-up support and automatic fallback across OpenAI (AI Pipe), Gemini and Groq | Python, LangChain, ChromaDB, OpenAI, Gemini, Groq, Streamlit | [GitHub](https://github.com/KD-kaustubh/Chatbot-RAG) · [Live Demo](https://chatbot-rag-a2fhptorpybnshppovni3r.streamlit.app/) |
| **RAG Research Assistant** | Research-paper Q&A system with PDF upload, document cleaning, semantic chunking, FAISS retrieval, grounded Gemini answers, source/page citations, session memory, FastAPI & Streamlit | Python, FastAPI, Streamlit, FAISS, Gemini, Docker | [GitHub](https://github.com/KD-kaustubh/RAG-RESEARCH-ASSISTANT) · [Live Demo](https://rag-ui-cbjo.onrender.com) |

### 📊 Data Science & ML

| Project | Description | Tech | Link |
| --- | --- | --- | --- |
| **Customer Churn Prediction API** | End-to-end ML pipeline using XGBoost with model evaluation and a deployed REST API | Python, XGBoost, Flask, Render | [Live API](https://churn-predictor-api.onrender.com) |
| **Brain Tumor Detection** | CNN-based MRI image classifier with confidence scoring and interactive inference | Python, TensorFlow, CNN, Flask, OpenCV | [Live App](https://brain-tumor-detection-cnn-jz82.onrender.com) |
| **BDM Capstone — Inventory Optimization** | Real-world business analysis using RFM segmentation and seasonal analysis to identify revenue opportunities | Python, Pandas, Seaborn, Excel | [GitHub](https://github.com/KD-kaustubh/BDM-capstone_project) |
| **Olist Sales Analytics Dashboard** | Interactive analytics dashboard built around 100k+ orders using SQL and business-focused visualizations | Python, SQL, PostgreSQL, Plotly Dash | [Dashboard](https://sales-analytics-dashboard-fjj4.onrender.com) |

### 🌐 Full-Stack & Backend

| Project | Description | Tech | Link |
| --- | --- | --- | --- |
| **PG Manager** | Software for running a PG or hostel — rent and the room's electricity split by the days each person stayed, UPI payments through Razorpay, cash and part payments recorded by managers, move-out deposit settlement checked in the database, complaints, menu and notices, and a public page to book a visit; electricity anomaly alerts (robust z-score) and an "Ask your PG" assistant that answers through read-only tools under row-level security; CI/CD with GitHub Actions and Docker | Next.js, TypeScript, Supabase, PostgreSQL, Razorpay, LLM tool calling, GitHub Actions, Docker | [Live](https://pg-manager-pi.vercel.app) · [GitHub](https://github.com/KD-kaustubh/pg-manager) |
| **Examination Management Portal** | Role-based portal for slot-based exams like vivas and practicals — admins set up exams and weighted rubrics, examiners publish slots and evaluate, students book slots and view results; Redis caching and Celery jobs for email reminders, monthly reports and CSV exports | Flask, Vue.js, JWT, SQLAlchemy, PostgreSQL, Redis, Celery | [Live](https://emp-portal-1i4w.onrender.com) · [GitHub](https://github.com/KD-kaustubh/examination-management-portal_v2) |
| **QuizMaster Platform** | Role-based quiz platform with authentication, timed tests, scheduling and performance analytics | Flask, Vue.js, SQLite | [Live](https://quizmaster-application.onrender.com) · [GitHub](https://github.com/KD-kaustubh/Quizmaster_Application) |
| **Vehicle Parking Management** | Parking management system with real-time slot tracking, REST APIs, reservations and automated billing | Flask, Vue.js, SQLAlchemy, SQLite | [Live](https://vehicle-parking-app-6vcv.onrender.com) · [GitHub](https://github.com/KD-kaustubh/APP_DEV_2-PROJECT) |
| **Brain Atlas** | Interactive 3D atlas of the human brain — 139 selectable structures across 9 regions, hover to name what is under the pointer, and search across 308 named concepts | React, Three.js, TypeScript, shadcn/ui, Vercel | [Live](https://brain-atlas-ivory.vercel.app/) · [GitHub](https://github.com/KD-kaustubh/BRAIN-ATLAS) |

### 🛠️ Developer Tools & AI Infrastructure

| Project | Description | Tech | Link |
| --- | --- | --- | --- |
| **DevPilot MCP** | Chat with a code repository and watch exactly what the AI does — 18 safe MCP tools to read, search and inspect a repo, with approval before any file change or test run; ships with a local web UI (DevPilot Studio) | Python, MCP, GitHub API, pytest | [GitHub](https://github.com/KD-kaustubh/devpilot-mcp) |
| **LLM API Gateway** | One authenticated, rate-limited API in front of Groq and Gemini, with retries, response caching, usage tracking and Prometheus metrics, in a hardened Docker image | FastAPI, Pydantic, SQLite, Docker, Prometheus | [GitHub](https://github.com/KD-kaustubh/LLM-API-GATEWAY) |
| **GenOps AI** | One control plane for ML and LLM workloads — model registry with MLflow lineage, drift monitoring, and LLM latency, error and cost tracking by model and team | FastAPI, PostgreSQL, MLflow, Prometheus, Docker | Private · [code on request](mailto:kaustubhdwivedi100@gmail.com?subject=Code%20access%3A%20GenOps%20AI) |
| **Observable Incident Agent** | AI incident-response agent with full OTLP tracing, a receipt-driven state machine, approval flows and replay | JavaScript, OpenTelemetry | [GitHub](https://github.com/KD-kaustubh/incident-agent) |

<details>
<summary><b>📁 More projects</b></summary>

<br/>

| Project | What it is | Link |
| --- | --- | --- |
| **Gemini MCP Notes Assistant** | Hands-on MCP project: Gemini decides which MCP tool to call for a notes assistant | [GitHub](https://github.com/KD-kaustubh/mcp-learning) |
| **Customer Churn Prediction** | Notebook and Flask API behind the live churn predictor | [GitHub](https://github.com/KD-kaustubh/churn-predictor-api) |
| **Brain Tumor Detection CNN** | Notebook and app behind the live tumor classifier | [GitHub](https://github.com/KD-kaustubh/Brain-Tumor-Detection-CNN) |
| **Olist Sales Analytics Dashboard** | Source for the live dashboard | [GitHub](https://github.com/KD-kaustubh/sales-analytics-dashboard) |
| **Automated CSV Analysis** | Summary statistics, missing values, correlations, outliers and clustering for any CSV, with charts | [GitHub](https://github.com/KD-kaustubh/Tds-project-2) |
| **Data Analysis Project** | Tools in Data Science course project | [GitHub](https://github.com/KD-kaustubh/Tds-project-1) |
| **TDS Telegram Bot** | Tools in Data Science course project | [GitHub](https://github.com/KD-kaustubh/tds-telegram-bot) |
| **Tic-Tac-Toe** | Browser game in HTML, CSS and JavaScript | [GitHub](https://github.com/KD-kaustubh/Game-TIC-TAC-TOE) |
| **Hangman** | Browser game in HTML, CSS and JavaScript | [GitHub](https://github.com/KD-kaustubh/HANGMAN_game) |

</details>

---

## 💼 Experience

### Software Developer Intern — Sudha Gopalakrishnan Brain Centre, IIT Madras

*May 2026 – Oct 2026*

Worked on software systems for neuroscience research workflows, including:

- Developed and integrated full-stack plugins for research visualization and analysis
- Built frontend/backend integrations for brain-image analysis workflows
- Worked with REST APIs, image processing, registration/alignment and visualization
- Integrated machine-learning classification workflows into research tools
- Debugged and improved existing production-oriented research software

---

## 🛠️ Tech Stack

### 🐍 Programming & Data

![Python](https://img.shields.io/badge/Python-3670A0?style=flat&logo=python&logoColor=ffdd54)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)

### 🤖 Machine Learning & AI

![XGBoost](https://custom-icon-badges.demolab.com/badge/XGBoost-EC4E20?style=flat&logo=xgboost&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=flat&logo=meta&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6446?style=flat)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=flat&logo=groq&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)

### ⚙️ Backend & APIs

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-02569B?style=flat&logo=swagger&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat&logo=sqlalchemy&logoColor=white)
![Celery](https://img.shields.io/badge/Celery-37814A?style=flat&logo=celery&logoColor=white)

### 🌐 Frontend

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=flat&logo=vuedotjs&logoColor=4FC08D)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat&logo=threedotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F172A?style=flat&logo=tailwindcss&logoColor=38BDF8)
![Bootstrap](https://img.shields.io/badge/Bootstrap-8511FA?style=flat&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

### 🗄️ Databases & Infrastructure

![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat&logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?style=flat&logo=supabase&logoColor=3ECF8E)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat&logo=razorpay&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat&logo=render&logoColor=black)

---

## 🧠 What I Like Building

- **RAG & LLM applications**
- **Machine learning systems**
- **Backend APIs and services**
- **Data-driven applications**
- **Computer vision systems**
- **Practical automation and developer tools**

I enjoy understanding systems from the fundamentals and then turning them into working applications.

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=KD-kaustubh&theme=dark&hide_border=false"/>
</p>

<br/>

---

## 🌐 Connect

[![Portfolio](https://img.shields.io/badge/Portfolio-c8f169?style=flat&logo=googlechrome&logoColor=14200a)](https://kd-kaustubh.github.io)
[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-0A66C2?style=flat&logo=linkedin-white&logoColor=white)](https://linkedin.com/in/kaustubh-dwivedi-kd/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/KD-kaustubh)

---

## 💬 Open to Opportunities

💼 Open to **Software Engineering, Backend, Data Science & ML/AI Internships**

🤝 Interested in building **practical AI systems, backend services and data-driven products**

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=100&section=footer"/>
</div>
