<div align="center">

<a href="https://github.com/Abdur-Rahman-Jami">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=900&color=1F6FEB&center=true&vCenter=true&width=680&lines=Hi%2C+I'm+Abdur+Rahman+%F0%9F%91%8B;AI+%26+Data+Analytics+%7C+Business+Intelligence;SQL+%C2%B7+Python+%C2%B7+Power+BI+%C2%B7+Excel+%C2%B7+AI+Analytics;CSE+Graduate+%E2%80%94+North+South+University" alt="Typing SVG" />
</a>

**Turning raw business data into clean SQL pipelines, executive Power BI dashboards, and AI-assisted analytics tools (Local Ollama & Gemini API).**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Abdur_Rahman-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdur-rahman-jami-7840ba362)
[![Email](https://img.shields.io/badge/Email-Contact_Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdurrahmanjami005@gmail.com)
[![Location](https://img.shields.io/badge/Dhaka-Bangladesh-006A4E?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

<br/>

[Workflow](#how-i-build-analytics-systems) · [Featured Projects](#featured-projects) · [Tech Stack](#tech-stack) · [GitHub Activity](#github-activity)

</div>

---

## About Me

* **Background:** B.Sc. in Computer Science & Engineering — **North South University (2026)**
* **Focus Areas:** Data Analytics, Business Intelligence (Power BI & Excel), SQL Data Pipelines, and AI Analytics Apps (Ollama & Gemini API)
* **Approach:** Practical, reproducible projects — taking messy CSVs, relational databases, and documents from cleaning all the way to interactive dashboards and verifiable insights
* **Open To:** Entry-level roles & internships in **Data Analytics, Business Intelligence, AI-Enabled Analytics, or Data Engineering**

---

## How I Build Analytics Systems

*(Interactive on GitHub — use the pan & zoom controls in the corner to explore)*

```mermaid
flowchart LR
    SRC["Raw Business Data\n(CSV, Excel, PDF, Images)"] --> ETL["Cleaning & Structuring\n(Python, Pandas, SQL)"]
    ETL --> DB["Storage & Modeling\n(PostgreSQL, DuckDB, Qdrant)"]
    DB --> BI["BI & Visualization\n(Power BI, Excel, Plotly)"]
    DB --> AI["AI & ML Modules\n(LangGraph, Ollama, Gemini, PyTorch)"]
    BI & AI --> OUT["Executive Decisions\n(KPIs, Dashboards & Cited Q&A)"]
```

---

## Featured Projects

| Project | Domain | Core Stack | Repo |
| :--- | :--- | :--- | :---: |
| **Agentic_BI** | AI & Data Analytics | Python, DuckDB, SQL, Plotly, Streamlit, LangGraph, Qdrant, Ollama, Gemini API | [Explore](https://github.com/Abdur-Rahman-Jami/Agentic_BI) |
| **Marketplace SLA & Retention Analytics** | BI & Data Analytics | Python, PostgreSQL, SQL, Power BI, Excel | [Explore](https://github.com/Abdur-Rahman-Jami/marketplace-sla-retention-analytics) |
| **Fabric Defect Detection Prototype** | Computer Vision (Capstone) | Python, PyTorch, OpenCV, Flask, SQLite | [Explore](https://github.com/Abdur-Rahman-Jami/An-Adaptive-Few-Shot-Learning-Framework-for-Fabric-Defect-Detection-and-Inspection) |
| **Autonomous Object-Avoidance Car** | Edge AI / Hardware (Thesis) | Python, TinyML, TensorFlow Lite, Raspberry Pi Pico | *Hardware* |
| **EDUAnxiety Support System** | Machine Learning | Python, scikit-learn, Pandas | *Academic* |
| **Bicycle Rental System** | Web Application | Python, Django, MySQL | *Academic* |

### Click Any Project Below to Expand Details

<details open>
<summary><b>1. Agentic_BI — Hybrid AI Business Intelligence Platform (Ollama & Gemini API)</b></summary>
<br/>

A hybrid AI data analytics web application built to analyze business and product datasets — supporting both **offline local models (Ollama `qwen2.5:7b`)** for private data and a **cloud Google Gemini API toggle** for faster analysis.

* **Instant Dashboards:** Loads CSV, Excel, and PDF files into DuckDB and Qdrant and automatically generates KPIs, filters, and interactive Plotly charts.
* **Verified AI Chat:** Connects the AI analyst (Ollama or Gemini API) to read-only SQL queries and document search, displaying the exact query and source proof under every answer.
* **Tech:** `Python` · `DuckDB` · `SQL` · `Plotly` · `Streamlit` · `LangGraph` · `Qdrant` · `Ollama` · `Gemini API`

**[View Agentic_BI Repository →](https://github.com/Abdur-Rahman-Jami/Agentic_BI)**

</details>

<details>
<summary><b>2. Marketplace Delivery SLA & Customer Retention Analytics</b></summary>
<br/>

An end-to-end e-commerce BI case study built on **99K+ real marketplace orders** to connect delivery delays, seller performance, and customer review scores.

* **Data Pipeline:** Cleaned and structured raw relational tables in Python and PostgreSQL to analyze GMV, late deliveries, seller SLA, and customer retention.
* **BI Deliverables:** Built an interactive **Power BI dashboard** and an **Excel summary workbook** for executive KPI tracking and delay analysis.
* **Tech:** `Python` · `PostgreSQL` · `SQL` · `Power BI` · `Excel`

<p align="center">
  <img src="https://raw.githubusercontent.com/Abdur-Rahman-Jami/marketplace-sla-retention-analytics/main/docs/dashboard_screenshots/page1_executive_overview.png" alt="Power BI Executive Overview Dashboard" width="90%" />
</p>

**[View Marketplace Analytics Repository →](https://github.com/Abdur-Rahman-Jami/marketplace-sla-retention-analytics)**

</details>

<details>
<summary><b>3. Fabric Defect Detection & Inspection Prototype (Capstone Project)</b></summary>
<br/>

A web-based quality inspection prototype built with a teammate to assist textile defect screening.

* **Inspection App:** Takes fabric images through a Flask web interface and returns a defect heatmap with an **Accept, Hold, or Reject** decision.
* **Dataset & Modeling:** Combined and hand-annotated four public fabric datasets and compared anomaly detection models across seven fabric types.
* **Tech:** `Python` · `PyTorch` · `OpenCV` · `Flask` · `SQLite`

**[View Fabric Defect Detection Repository →](https://github.com/Abdur-Rahman-Jami/An-Adaptive-Few-Shot-Learning-Framework-for-Fabric-Defect-Detection-and-Inspection)**

</details>

<details>
<summary><b>4. Autonomous Object-Avoidance Car (Undergraduate Thesis)</b></summary>
<br/>

An embedded edge-AI robotics prototype built to detect and navigate around obstacles in real time on low-power hardware.

* **Obstacle Avoidance:** Combined a camera module and ultrasonic sensor to detect nearby objects and steer around them automatically.
* **Edge Deployment:** Compressed the detection model with **TinyML & TensorFlow Lite** to run efficiently on a **Raspberry Pi Pico**.
* **Tech:** `Python` · `TinyML` · `TensorFlow Lite` · `Raspberry Pi Pico`

</details>

<details>
<summary><b>5. EDUAnxiety — Anxiety Detection & Counseling Support System</b></summary>
<br/>

A machine learning and chatbot project built to screen student anxiety levels and connect users with guided support.

* **Data & Modeling:** Cleaned and prepared a 2,000-student survey dataset and compared six machine learning classifiers to predict four levels of student anxiety.
* **Frontend Contribution:** Built part of the chatbot frontend where users view predicted anxiety levels alongside guidance from the team's fine-tuned LLM.
* **Tech:** `Python` · `scikit-learn` · `Pandas`

</details>

<details>
<summary><b>6. Bicycle Rental System (Web Application)</b></summary>
<br/>

A full-stack database-backed web application for managing bicycle rentals and customer bookings.

* **Inventory & Transactions:** Built a Django and MySQL web app to manage rental inventory and user transactions.
* **Role-Based Dashboards:** Implemented separate **Admin** and **Customer** dashboards to support inventory tracking and rental workflows.
* **Tech:** `Python` · `Django` · `MySQL`

</details>

---

## Tech Stack

**Data & Business Intelligence**  
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-005C84?style=for-the-badge&logo=mysql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)

**AI, Machine Learning & Development**  
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Gemini API](https://img.shields.io/badge/Gemini_API-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## GitHub Activity

<div align="center">

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=Abdur-Rahman-Jami&show_icons=true&theme=transparent&hide_border=true&title_color=1F6FEB&icon_color=1F6FEB&text_color=7D8590" alt="GitHub Stats" />
<img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Abdur-Rahman-Jami&layout=compact&theme=transparent&hide_border=true&title_color=1F6FEB&text_color=7D8590" alt="Top Languages" />

</div>
