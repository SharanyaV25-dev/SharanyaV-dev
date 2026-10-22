# 👋 Hi, I'm Sharanya Velappasami (V Sharanya)

**Backend & Data Platform Engineer | PySpark • AWS Glue • Apache Iceberg • SQL • Python • Airflow**

I am a **Backend & Data Platform Engineer** with **3+ years of enterprise backend software engineering experience** (Python, Java, C#, SQL/PL-SQL, REST APIs) across insurance and CRM platforms. I specialize in designing defensive, production-grade cloud lakehouse pipelines—treating data infrastructure with strict software engineering rigor: **idempotent upserts (`MERGE INTO`), automated schema validation, fan-out prevention, quarantine routing, and post-ETL financial reconciliation.**

---

### 🛠 Tech Stack & Core Competencies
- **Data Engineering & Lakehouse:** PySpark, Apache Iceberg (v2), AWS Glue (Serverless ETL & Data Catalog), Amazon S3, Amazon Athena, Databricks SQL, Medallion Architecture (Bronze/Silver/Gold)
- **Defensive Data Quality:** Idempotent Pipelines, Recency Window Deduplication (`ROW_NUMBER()`), Child-Table Fan-Out Pre-Aggregation, S3 Quarantine Routing, Control Total Reconciliation
- **Orchestration & DevOps:** Apache Airflow (Dockerized), GitHub Actions (CI/CD), Pytest, Git
- **Backend & Database Foundation:** Python (Pandas, Boto3, Connectors), Advanced SQL (Window Functions, CTEs), Oracle PL/SQL, Java, C#, RESTful APIs, PostgreSQL, MySQL

---

### 📂 Featured Production Data Engineering Architecture

#### [🚀 SwiftRoute Logistics: Cloud Lakehouse & Automated Data Pipeline](https://github.com/SharanyaV25-dev/swift-route-logistics-data-engineering)
An enterprise-grade cloud data lakehouse processing **350,000+ logistics & fleet management records** across 8 operational tables using **AWS Glue (PySpark)**, **Apache Iceberg**, **S3**, **Athena**, and **Apache Airflow**.
- **Medallion Lakehouse & ACID Upserts:** Implemented Bronze/Silver/Gold zones on S3 using **Apache Iceberg `MERGE INTO`** to guarantee 100% pipeline idempotency against duplicate batch deliveries.
- **6 Production Failure Proofs Verified:** Tested and proven against **duplicate file delivery, 1:N child-table revenue fan-out, late order cancellations, 7-day late telemetry restatements, Airflow task failure recovery, and zero-byte holiday files** (see [`validation/`](https://github.com/SharanyaV25-dev/swift-route-logistics-data-engineering/tree/main/validation) and [`run_logs/`](https://github.com/SharanyaV25-dev/swift-route-logistics-data-engineering/tree/main/run_logs)).
- **Automated Control Total Reconciliation:** Built post-transform verification asserting mathematical parity (`<$0.01` variance) between Silver source loads and published Gold analytical marts.
- **Gated CI/CD Pipeline:** Configured **GitHub Actions** to execute **Pytest** unit and data quality suites on every push prior to syncing DAGs and Glue jobs to AWS S3.

---

### 💼 Enterprise Software Engineering Experience (3+ Years)
- **Software Engineer (Python & CRM API Integration)** | **Success4 Solutions Pvt Ltd** *(Jul 2024 – Oct 2024)* — Automated Python backend workflows, HubSpot CRM API data synchronization, and payload deduplication.
- **Software Engineer (Java Backend & SQL Optimization)** | **Solartis LLC** *(Oct 2022 – May 2024)* — Built enterprise insurance REST APIs in Java and optimized complex relational SQL queries across policy/quote schemas.
- **System Engineer (C# & Oracle PL/SQL)** | **Tata Consultancy Services (TCS)** *(May 2021 – Sep 2022)* — Developed backend insurance claims modules in C# and authored PL/SQL stored procedures for batch database operations.

---

### 📫 Let's Connect
Actively seeking **Remote** or **Hybrid (Coimbatore / Tirunelveli)** roles in **Data Engineering / Backend & Data Platform Engineering**.

- 📧 **Email:** [vsharanya00@gmail.com](mailto:vsharanya00@gmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/v-sharanya](https://www.linkedin.com/in/v-sharanya/)
