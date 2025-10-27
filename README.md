# 📝 Scalable Task Management API with Django & AWS

[![Python](https://img.shields.io/badge/Python-3.12-blue)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-4.2-blueviolet)](https://www.djangoproject.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-blue)](https://www.postgresql.org/)
[![AWS](https://img.shields.io/badge/AWS-cloud-orange)](https://aws.amazon.com/)
[![CI/CD](https://img.shields.io/badge/CI/CD-passing-brightgreen)](#)

🧠 1. Unified User Identity & Privacy Platform

- Keywords: Python • FastAPI • PostgreSQL • AWS Lambda • GDPR • Authentication

📘 Overview

- A scalable identity management and privacy-compliance API that handles user authentication, consent tracking, and GDPR-compliant data exports across multiple regions.

🚀 Achievements

- Designed modular microservice architecture with FastAPI and PostgreSQL.

- Automated user data anonymization and export workflows through AWS Lambda & S3.

- Achieved sub-100ms average latency under 10k concurrent users.

- Integrated OAuth2 + JWT for secure multi-tenant access.

⚙️ Tech Stack

- Python 3.11 • FastAPI • SQLAlchemy • PostgreSQL • AWS Lambda • S3 • CloudFormation • Docker • pytest

🧩 Architecture

- API Layer: FastAPI

- Auth Layer: OAuth2/JWT

- Storage: PostgreSQL (RDS)

- Background Jobs: Lambda + EventBridge

- Storage: S3 for export files

---

## Architecture

```mermaid
graph TD
    A[User] -->|REST API| B[Django REST Framework]
    B --> C[PostgreSQL]
    B --> D["AWS S3 (File Storage)"]
    B --> E[Celery Worker]
    B --> F["CI/CD Pipeline (GitHub Actions)"]
