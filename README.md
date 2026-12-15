<h1 align="center">👋 Hi, I'm Pedro Lucas Lima</h1>
<h3 align="center">Data Engineer | GCP & BigQuery | Secure Data Apps | FinOps</h3>

<p align="center">
  I build data platforms and the applications on top of them on <strong>Google Cloud Platform (GCP)</strong>.
  For 2+ years I have run the cloud data environment of the Forestry Control Tower at the world's largest single-line pulp mill:
  pipelines, data models, executive dashboards and, now, secure internal web apps.
</p>

<p align="center">
  Based in Brazil (UTC-4) · English C1 · Open to remote roles
</p>

---

### 🚀 What I do

* **Data engineering on GCP:** end-to-end ETL/ELT pipelines on BigQuery with a Medallion architecture (Bronze, Silver, Gold). I maintain 200+ orchestrated SQL queries that process logistics and fleet data.
* **FinOps and SQL optimization:** query refactoring, partitioning and clustering that cut monthly BigQuery costs by more than 55%.
* **BI and analytics:** data models and DAX behind 66 executive Power BI dashboards refreshed every day.
* **Secure data applications:** Python web apps on Cloud Run with Google IAP, IAM roles, audit trails and automated CI/CD.
* **Automation:** Python, Alteryx and Power Apps to remove manual work from operations.

---

### 🌳 Featured project: Decision Tree portal (internal, private repo)

A secure web portal that moved the control tower's operational deviation records from SharePoint into BigQuery. It has three layers: data entry, processing and visualization.

| Area | What I built |
| --- | --- |
| **Access and security** | Google IAP + IAM in front of a private Cloud Run service; ES256 JWT signature, issuer and audience checked on the backend; operator and admin roles enforced on the server; CSRF protection; secrets in Secret Manager |
| **Data quality** | Parameterized queries, input validation and normalization, duplicate-safe writes (`MERGE` + signed submission tokens) |
| **Traceability** | Audit log in BigQuery for every request, with before and after values; fail-closed if the audit write fails |
| **Visualization** | Filterable, paginated records and an asset panel with downtime, MTTR, MTBF and an equipment ranking |
| **Cost** | Cached and bounded BigQuery reads, right-sized Cloud Run settings |
| **Delivery** | Docker, Artifact Registry and GitHub Actions running 38 security tests before every deploy, with keyless auth (Workload Identity Federation) |

**Stack:** Python · Flask · BigQuery · Cloud Run · IAP · IAM · Secret Manager · Docker · GitHub Actions · HTML/CSS/JavaScript

---

### 💻 Tech stack

<p align="left">
  <!-- Cloud & Data Engineering -->
  <img src="https://img.shields.io/badge/Google%20Cloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white" alt="GCP" />
  <img src="https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white" alt="BigQuery" />
  <img src="https://img.shields.io/badge/Cloud%20Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Cloud Run" />
  <img src="https://img.shields.io/badge/Advanced%20SQL-336791?style=for-the-badge" alt="SQL" />
  <img src="https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54" alt="Python" />
  <img src="https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
</p>
<p align="left">
  <!-- Apps, Security & DevOps -->
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/IAM%20%26%20IAP-34A853?style=for-the-badge&logo=googlecloud&logoColor=white" alt="IAM and IAP" />
</p>
<p align="left">
  <!-- Analytics & BI -->
  <img src="https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/Alteryx-005FA8?style=for-the-badge&logo=alteryx&logoColor=white" alt="Alteryx" />
  <img src="https://img.shields.io/badge/Power%20Apps-742774?style=for-the-badge&logo=powerapps&logoColor=white" alt="Power Apps" />
  <img src="https://img.shields.io/badge/Jupyter-F37626.svg?style=for-the-badge&logo=Jupyter&logoColor=white" alt="Jupyter" />
</p>
<p align="left">
  <!-- OS & Version Control -->
  <img src="https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu" />
</p>

---

### 🌱 Currently learning

* **PySpark** in a personal AI project
* **React and TypeScript** for native data dashboards
* **Azure** (Functions, Entra ID, Key Vault, Azure DevOps)

---

### 🎓 Education

* B.Sc. in Software Engineering, Cruzeiro do Sul Virtual (in progress, 2028)
* English C1 Advanced, EF SET

---

### 📫 Let's connect

<p align="left">
  <a href="https://linkedin.com/in/pedro-lucas-lima">
    <img src="https://img.shields.io/badge/linkedin-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:pedrolucaslimabarreto377@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
