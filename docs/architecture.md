# Arsitektur Sistem DevSecOps — Nadi

## 1. Gambaran Umum

**Nadi** adalah layanan web pemantauan endpoint berbasis **Python Flask + Gunicorn** dengan database **MySQL 8.4** dan reverse proxy **Nginx**. Aplikasi ini dipilih sebagai objek proyek UAS mata kuliah DevSecOps untuk mendemonstrasikan pipeline lengkap dari version control hingga monitoring dan centralized logging.

## 2. Diagram Arsitektur

```mermaid
flowchart LR
    DEV["Developer (GitFlow)"] -->|"git push / PR"| GH["GitHub Repo (Public)"]
    GH -->|"Webhook"| JK["Jenkins CI/CD"]

    subgraph CI["Continuous Integration"]
        JK --> B["Build & Unit Test (Coverage >= 70%)"]
        B --> SQ["SonarQube SAST (Quality Gate)"]
        SQ --> AR["Archive Artifact"]
    end

    subgraph CD["Continuous Deployment"]
        AR --> AS["Ansible Deploy Staging"]
        AS --> HC["Health Check /health (3x, 30s)"]
        HC --> PG["Production Gate (Manual Approval)"]
        PG --> AP["Ansible Deploy Production"]
        AP -->|"On Failure"| RB["Auto Rollback"]
    end

    subgraph APP["Docker Application Stack"]
        NG["Nginx Reverse Proxy"] --> FLASK["Nadi App (Flask/Gunicorn)"]
        FLASK --> DB["MySQL 8.4"]
    end

    AP --> APP

    subgraph MON["Monitoring Stack"]
        EX["Node Exporter / cAdvisor / Nginx Exporter"]
        PR["Prometheus + Alert Rules"] --> AM["Alertmanager"]
        PR --> GR["Grafana (8+ Panel)"]
    end

    FLASK -->|"/metrics"| PR
    EX --> PR

    subgraph LOG["ELK Logging Stack"]
        FB["Filebeat Autodiscover"] --> LS["Logstash (Grok, Port 5044)"]
        LS --> ES["Elasticsearch (nginx-logs-*, app-logs-*)"]
        ES --> KB["Kibana (5+ Visualisasi & Alert)"]
    end

    APP -->|"Container Logs"| FB
```

## 3. Strategi Branching (GitFlow)

| Branch | Fungsi | Aturan |
| --- | --- | --- |
| `main` | Kode siap rilis (production-ready) | Terproteksi: wajib PR, min 1 reviewer, dilarang direct push |
| `develop` | Integrasi fitur sebelum rilis | Terproteksi: wajib PR, min 1 reviewer, dilarang direct push |
| `feature/*` | Pengembangan fitur/konfigurasi baru | Dibuat dari `develop`, di-merge kembali ke `develop` via PR |
| `hotfix/*` | Perbaikan darurat di production | Dibuat dari `main`, di-merge kembali ke `main` dan `develop` via PR |

## 4. Roadmap Komponen Teknis

| Komponen | Teknologi | Status |
| --- | --- | --- |
| a. Repository & Version Control | GitHub, GitFlow, Branch Protection | Sedang dikerjakan |
| b. Continuous Integration | Jenkins, SonarQube, Webhook, Notifikasi | Menunggu Tahap 5 |
| c. Configuration Management | Ansible (`provision.yml`, `deploy.yml`, Vault) | Menunggu Tahap 6 |
| d. Continuous Deployment | Jenkins CD, Health Check, Gate, Rollback | Menunggu Tahap 7 |
| e. Containerization | Docker Multi-stage & Docker Compose | Menunggu Tahap 2 |
| f. Monitoring | Prometheus, Exporters, Alertmanager, Grafana | Menunggu Tahap 3 |
| g. Logging | Elasticsearch, Logstash, Kibana, Filebeat | Menunggu Tahap 4 |
