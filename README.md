# Nadi — Proyek DevSecOps (UAS)

Aplikasi pemantauan endpoint berbasis **Flask + Gunicorn + MySQL 8.4 + Nginx** yang dilengkapi pipeline DevSecOps lengkap (CI/CD Jenkins, SonarQube, Ansible, Docker, Prometheus/Grafana, dan ELK Stack).

> Dokumentasi teknis lengkap tersedia di folder [`docs/architecture.md`](docs/architecture.md).

## Arsitektur Sistem

```mermaid
flowchart LR
    DEV["Developer (GitFlow)"] --> GH["GitHub"]
    GH -->|"Webhook"| JK["Jenkins CI/CD"]
    JK --> SQ["SonarQube SAST"]
    JK --> AN["Ansible Deploy"]
    AN --> DK["Docker Stack (Nginx, App, MySQL)"]
    DK --> PR["Prometheus -> Alertmanager & Grafana"]
    DK --> ELK["Filebeat -> Logstash -> Elasticsearch -> Kibana"]
```

## Menjalankan Proyek Lokal (Windows / Docker Desktop)

1. Buka **Docker Desktop** dan pastikan statusnya **Engine running** (mode *Linux containers*).
2. Buka PowerShell di folder proyek yang berisi `compose.yaml`.
3. Jalankan stack aplikasi:

```powershell
docker compose up -d --build --wait
docker compose ps
```

4. Akses endpoint utama melalui browser:

| Metode | Alamat | Fungsi |
| --- | --- | --- |
| GET | http://localhost:5000/ | Halaman dasbor Nadi |
| GET | http://localhost:5000/health | Cek koneksi MySQL (`SELECT 1`): `200` sehat / `503` gagal |
| GET | http://localhost:5000/metrics | Data metrik format teks Prometheus (`200`) |

> Catatan: Kata sandi bawaan hanya untuk demo lokal. Untuk menggantinya, salin `.env.example` menjadi `.env` dan isi nilai unik. **Jangan commit `.env` ke Git.**

## Menjalankan Unit Test

```powershell
docker compose --profile test run --rm --build test
```

Pytest menjalankan 12 unit test dengan batas minimal **code coverage 70%** untuk kode Python di folder `app/`.

## Menguji Kondisi Database Terputus

```powershell
docker compose stop db
# Buka http://localhost:5000/health -> HTTP 503 dan db_up 0.0 pada /metrics
docker compose start db
# Tunggu sehat -> kembali HTTP 200 dan db_up 1.0
```

## Strategi GitFlow & Kontribusi

- Branch utama: `main` (production-ready) dan `develop` (integration).
- Semua pekerjaan baru dilakukan di branch `feature/<nama-fitur>` dari `develop`.
- Perbaikan darurat dilakukan di branch `hotfix/<nama-perbaikan>` dari `main`.
- **Direct push ke `main` dan `develop` dilarang** — seluruh perubahan wajib melalui Pull Request dengan minimal **1 reviewer**.

## Cara Men-trigger Pipeline CI/CD

Pipeline Jenkins (akan dikonfigurasi penuh pada tahap CI/CD) ter-trigger melalui:
1. **Push ke branch `develop`** (via GitHub Webhook).
2. **Pull Request ke branch `main`** (via GitHub Webhook).
3. **Manual** melalui tombol *Build Now* pada dashboard Jenkins untuk keperluan pengujian/demo.

## Struktur Folder Utama

- `app/` — Source code Flask, template HTML, CSS/JS, dan aset lokal.
- `tests/` — Unit test (`pytest`).
- `docker/` — `Dockerfile`, `nginx.conf`, dan konfigurasi `prometheus.yml`.
- `ansible/` — Inventory, `group_vars/`, `host_vars/`, dan playbook (Tahap 6).
- `monitoring/` — Konfigurasi exporter, alert rules, Alertmanager, Grafana (Tahap 3).
- `docs/` — Dokumentasi teknis dan diagram arsitektur.
- `Jenkinsfile` — Pipeline deklaratif CI/CD.
- `compose.yaml` — Orkestrasi container Docker Compose.

## Kendala Umum

- Jika port `5000` terpakai: jalankan `$env:WEB_PORT="5001"` di PowerShell sebelum `docker compose up`.
- Melihat log container: `docker compose logs --tail 50 db app nginx`.
- Menghentikan layanan: `docker compose --profile monitoring down`.

## Lisensi Aset

Ikon berasal dari Lucide. Font Inter dan Plus Jakarta Sans disertakan secara lokal (`app/static/`).
