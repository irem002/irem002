# Hi, I'm İrem Oğuz

Computer Engineering Student (4th Year) focused on **AI / Deep Learning**, **Privacy & AI Security**, and **Backend Engineering**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-irem--oğuz-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/irem-o%C4%9Fuz)

---

## Featured Projects

### 1. SYNAP — Synthetic Neural Adaptive Platform *(Ongoing — TÜBİTAK 2209-A Project)*
> **Status:** Active **TÜBİTAK 2209-A** undergraduate research project (OSTİM Technical University). The source repository is currently kept private during active development and research evaluation.

A privacy-preserving synthetic data generation and AI security evaluation platform built with a **Contract-First** architecture (`BaseGenerativeModel`) across tabular, vision, text, and sensor modalities.

- **Generative AI & Privacy Core:** PyTorch (`VAE`, `GAN`, `DDPM` / Diffusion), Differential Privacy (**DP-SGD** & **DPAA Adaptive Privacy** via **Opacus**), and privacy attack auditing (**Membership Inference Attack (MIA)**, **Model Inversion**, **Privacy Leakage Index (PLI)**).
- **My Core Contributions (Backend, MLOps & Integrity):**
  - Designed and implemented the **Flask + SQLAlchemy/SQLite** REST API with multi-modal endpoints (`vision`, `text`, `sensor`, `tabular`).
  - Built the **`ModelRouter`** and integrated **MLflow** for experiment tracking and model management.
  - Implemented an asynchronous job execution queue (`job_manager`) with real-time **Server-Sent Events (SSE)** progress streaming.
  - Added **SHA-256 cryptographic artifact signing** (`sha256_signer`), structured logging, OpenAPI/Swagger specs, **Docker** containerization, automated `pytest` suites, and GitHub Actions CI.

```mermaid
flowchart LR
    A[Multi-Modal Data\nTabular / Vision / Text / Sensor] --> B[Flask REST API\n& Async Job Queue + SSE]
    B --> C[ModelRouter\nVAE / GAN / DDPM]
    C --> D[Privacy Layer\nOpacus DP-SGD / DPAA]
    D --> E[Security Audit\nMIA / Model Inversion / PLI]
    E --> F[MLflow Tracking\n& SHA-256 Signed Artifacts]
```

**Tech Stack:** `Python` · `PyTorch` · `Opacus` · `MLflow` · `Flask` · `SQLAlchemy` · `Docker` · `Pytest` · `GitHub Actions`

---

### 2. [Weekly Activity & Reporting System (`raporlama_sistemi`)](https://github.com/irem002/raporlama_sistemi)
A full-stack enterprise web application for tracking weekly engineering activities, managing multi-role approval workflows (**Engineer** & **Chief**), and automatically generating formatted Word (`.docx`) reports.

- **Security & Architecture:** Spring Boot 4, Spring Security with stateless **JWT** authentication, role-based access control, and **Audit Logging**.
- **Automation:** Automated `.docx` report generation with **Apache POI**, dynamic deadline scheduling (`DynamicSchedulerConfig`), email notifications, and JPA `Specification`-based dynamic filtering on **PostgreSQL**.

**Tech Stack:** `Java` · `Spring Boot` · `Spring Security` · `JWT` · `PostgreSQL` · `Apache POI` · `HTML/CSS/JS`

---

## Technical Skills

- **Languages:** Python, Java, SQL, JavaScript, C++
- **AI / ML & Privacy:** PyTorch, Opacus (Differential Privacy), MLflow, Generative Models (VAE, DDPM, GAN), Privacy Attack Evaluation (MIA, PLI)
- **Backend & Web:** Spring Boot, Spring Security (JWT), Flask, REST APIs, SQLAlchemy, PostgreSQL, SQLite, OpenAPI/Swagger
- **DevOps & Tools:** Docker, Git, GitHub Actions, Maven, Pytest
