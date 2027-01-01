# Panduan Step-by-Step Lengkap dari Awal — Proyek UAS DevOpsSec (Nadi)

Dokumen ini adalah panduan lengkap dari **Tahap 0 sampai Tahap 8** untuk membangun (atau mengulang dari nol) seluruh **7 komponen wajib** soal UAS mata kuliah **DevOpsSec (KBTI210102)** pada laptop **Windows 11 + Docker Desktop + WSL2 Ubuntu** menggunakan aplikasi **Nadi (Flask + Gunicorn + MySQL 8.4 + Nginx)**.

> **Cara memakai panduan ini:** Kerjakan satu tahap secara berurutan. Jangan lanjut ke tahap berikutnya sebelum bagian **G. Verifikasi** benar-benar lulus. Kalau muncul error, kirim pesan errornya ke mentor untuk di-troubleshoot bareng.

---

## Daftar Isi

- [Peta Arsitektur & Progres Saat Ini](#peta-arsitektur--progres-saat-ini)
- [Tahap 0 — Audit Lingkungan & Persiapan Laptop](#tahap-0--audit-lingkungan--persiapan-laptop)
- [Tahap 1 — Repository, GitFlow & Dokumentasi Dasar *(Komponen a)*](#tahap-1--repository-gitflow--dokumentasi-dasar-komponen-a)
- [Tahap 2 — Kontainerisasi & Orkestrasi Docker *(Komponen e)*](#tahap-2--kontainerisasi--orkestrasi-docker-komponen-e)
- [Tahap 3 — Monitoring Infrastruktur & Alerting *(Komponen f)*](#tahap-3--monitoring-infrastruktur--alerting-komponen-f)
- [Tahap 4 — Manajemen Log dengan ELK Stack & Filebeat *(Komponen g)*](#tahap-4--manajemen-log-dengan-elk-stack--filebeat-komponen-g)
- [Tahap 5 — Continuous Integration dengan Jenkins & SonarQube *(Komponen b)*](#tahap-5--continuous-integration-dengan-jenkins--sonarqube-komponen-b)
- [Tahap 6 — Configuration Management dengan Ansible & Vault *(Komponen c)*](#tahap-6--configuration-management-dengan-ansible--vault-komponen-c)
- [Tahap 7 — Continuous Deployment, Production Gate & Auto-Rollback *(Komponen d)*](#tahap-7--continuous-deployment-production-gate--auto-rollback-komponen-d)
- [Tahap 8 — Integrasi End-to-End, Simulasi Kegagalan & Persiapan UAS](#tahap-8--integrasi-end-to-end-simulasi-kegagalan--persiapan-uas)

---

## Peta Arsitektur & Progres Saat Ini

```mermaid
flowchart LR
    DEV["Developer (GitFlow)"] -->|"git push / PR"| GH["GitHub Repo (Public)"]
    GH -->|"Webhook (cloudflared)"| JK["Jenkins CI/CD"]

    subgraph CI["Continuous Integration"]
        JK --> B["Build & Unit Test (Coverage >= 70%)"]
        B --> SQ["SonarQube SAST (Quality Gate)"]
        SQ --> AR["Archive Artifact & Build Image"]
    end

    subgraph CD["Continuous Deployment"]
        AR --> AS["Ansible Deploy Staging"]
        AS --> HC["Health Check /health (3x, 30s)"]
        HC --> PG["Production Gate (Manual Input)"]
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
        PR["Prometheus + Alert Rules"] --> AM["Alertmanager (Discord)"]
        PR --> GR["Grafana (8 Panel)"]
    end

    FLASK -->|"/metrics"| PR
    EX --> PR

    subgraph LOG["ELK Logging Stack"]
        FB["Filebeat Autodiscover"] --> LS["Logstash (Grok, Port 5044)"]
        LS --> ES["Elasticsearch (nginx-logs-*, app-logs-*)"]
        ES --> KB["Kibana (5 Visualisasi & Alert)"]
    end

    APP -->|"Container Logs"| FB
```

| Tahap | Materi & Komponen Soal | Status Proyek Saat Ini | Branch GitFlow |
| --- | --- | --- | --- |
| Tahap 0 | Audit laptop & WSL2 | ✅ Selesai | — |
| Tahap 1 | Repo, GitFlow, Ruleset, `.gitignore`, `docs/`, `README.md` *(a)* | ✅ Selesai (PR #3 merged) | `feature/repo-docs-and-gitignore` |
| Tahap 2 | Dockerfile Multi-Stage Alpine, Nginx, Compose 4 service *(e)* | ✅ Selesai (PR #4 merged) | `feature/docker-multistage-compose` |
| Tahap 3 | Prometheus, Exporters, 5 Alert, Alertmanager, Grafana *(f)* | ✅ Di-commit *(lakukan PR → `develop`)* | `feature/monitoring-prometheus-grafana` |
| Tahap 4 | ELK Stack & Filebeat *(g)* | 🔄 Lanjutkan verifikasi `_cat/indices` | `feature/elk-logging-stack` |
| Tahap 5 | Jenkins CI + SonarQube + Webhook + Notifikasi *(b)* | ⏳ Berikutnya | `feature/jenkins-sonarqube-ci` |
| Tahap 6 | Ansible (`provision.yml`, `deploy.yml`, Vault) *(c)* | ⏳ Berikutnya | `feature/ansible-vault` |
| Tahap 7 | Continuous Deployment, Gate & Rollback *(d)* | ⏳ Berikutnya | `feature/jenkins-cd-rollback` |
| Tahap 8 | Integrasi End-to-End, Simulasi Gagal & UAS | ⏳ Terakhir | `develop` → PR ke `main` |

> **Aturan keamanan wajib (berlaku di semua tahap):**
> - **Dilarang keras** meng-commit folder `secrets/`, file `.env`, private key SSH (`*.pem`, `*.key`, `ansible_ed25519`), token API, maupun file password Ansible Vault (`vault_pass*`).
> - Di screenshot **Laporan PDF / Slide UAS**, **crop atau sensor** URL Webhook Discord, token SonarQube, dan credential apa pun.
> - **Tips RAM laptop:** Jika RAM Docker terasa penuh saat menyalakan ELK + Jenkins + SonarQube bersamaan, hentikan sementara profile yang tidak sedang diuji (`docker compose --profile logging stop` atau `docker compose -f docker-compose.cicd.yml stop`).

---

## Tahap 0 — Audit Lingkungan & Persiapan Laptop

### A. TUJUAN
Memastikan laptop Windows 11 siap menjalankan seluruh container DevOpsSec tanpa kendala spesifikasi, mode container, maupun WSL2.

### B. PERSIAPAN
- Windows 11 dengan **Docker Desktop** sudah terbuka dan berstatus **Engine running** (mode *Linux containers*).
- **Git**, **VS Code**, **WSL2 Ubuntu**, akun **GitHub** (2 akun/rekan untuk simulasi PR reviewer), dan akun **Discord** (untuk notifikasi Alertmanager & Jenkins).

### C. LANGKAH PENGERJAAN
1. Buka Docker Desktop → tunggu indikator kiri bawah hijau (**Engine running**).
2. Buka PowerShell di folder proyek `C:\Kuliah\Nadi\Nadi`.
3. Jalankan perintah audit di **Bagian D** untuk mengecek RAM, sisa disk C:, Docker Engine/Compose, WSL2, Git, dan Python.

### D. PERINTAH TERMINAL
> Lokasi: **Windows PowerShell** di `C:\Kuliah\Nadi\Nadi`.

```powershell
cd C:\Kuliah\Nadi\Nadi

# Cek RAM (GB) dan sisa disk C:
[math]::Round((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory / 1GB, 1)
Get-PSDrive C | Select-Object Name, @{N='Used(GB)';E={[math]::Round($_.Used/1GB,1)}}, @{N='Free(GB)';E={[math]::Round($_.Free/1GB,1)}}

# Cek Docker Engine & Compose
docker version
docker compose version
docker info --format "OS: {{.OSType}} | MemBytes: {{.MemTotal}} | CPU: {{.NCPU}}"

# Cek WSL2 & distro Linux (Ubuntu wajib ada untuk Ansible di Tahap 6)
wsl -l -v

# Cek Git & Python
git status
git config user.name
git config user.email
python --version
```

### E. STRUKTUR FILE
Belum ada file baru yang dibuat di Tahap 0.

### F. KONFIGURASI KODE
Tidak ada perubahan konfigurasi di Tahap 0. Jika identitas Git belum diset, jalankan:
```powershell
git config --global user.name "Nama Anda"
git config --global user.email "email-github-anda@contoh.com"
```

### G. VERIFIKASI
- `OS: linux` muncul pada `docker info`.
- `Docker Compose version` tampil.
- Sisa disk C: minimal **20–25 GB**.
- `wsl -l -v` menampilkan `Ubuntu` (VERSION `2`) dan `docker-desktop` (VERSION `2`).

### H. TROUBLESHOOTING
- **`open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified`:** Docker Desktop belum aktif; buka Docker Desktop dan tunggu **Engine running**.
- **Belum ada distro Ubuntu di WSL2:** Jalankan `wsl --install -d Ubuntu` di PowerShell (Run as Administrator), lalu restart laptop.

### I. CHECKLIST
- [ ] Docker Desktop aktif (mode *Linux containers*).
- [ ] Kapasitas RAM & disk C: mencukupi.
- [ ] WSL2 Ubuntu terpasang (`VERSION 2`).
- [ ] `git config user.name` & `user.email` sudah benar.

---

## Tahap 1 — Repository, GitFlow & Dokumentasi Dasar *(Komponen a)*

### A. TUJUAN
Membangun fondasi *version control* sesuai soal UAS: repository GitHub **Public**, struktur folder rapi, `.gitignore` ketat, dokumentasi arsitektur (`docs/architecture.md` & `README.md`), serta **GitFlow + Branch Protection Ruleset** pada `main` dan `develop`.

### B. PERSIAPAN
- Repository GitHub berstatus **Public** (contoh: `https://github.com/Denyidns/Project-UAS-DevSecOps`).
- Minimal 1 rekan sudah diundang sebagai **Collaborator** (`Settings → Collaborators → Add people`) dan sudah klik **Accept invitation**.
- *(Cek aturan dosen: apakah nama repo wajib memakai prefiks kelompok seperti `nutech-kelompokA`.)*

### C. LANGKAH PENGERJAAN
1. Pastikan branch `main` dan `develop` ada di GitHub.
2. Buat branch fitur baru **`feature/repo-docs-and-gitignore`** dari `develop`.
3. Perbarui `.gitignore`, buat `docs/architecture.md`, dan perbarui `README.md` memakai isi di **Bagian F**.
4. Commit secara terpisah (agar riwayat rapi dan memenuhi syarat minimal **5 commit bermakna per anggota**) lalu push ke GitHub.
5. Aktifkan **GitHub Ruleset** (`Settings → Rules → Rulesets → New branch ruleset`):
   - **Ruleset Name:** `protect-main-develop`
   - **Enforcement status:** **`Active`**
   - **Bypass list:** kosongkan
   - **Target branches:** klik *Add target → Include by pattern* → tambahkan **`main`**, lalu ulangi untuk **`develop`**.
   - **Rules:** centang:
     - `Restrict deletions`
     - `Block force pushes`
     - `Require a pull request before merging` → **Required approvals: `1`**
     - *(Centang `Require status checks to pass` **nanti** setelah Jenkins terhubung di Tahap 5.)*
   - Klik **Save changes**.
6. Buka **Pull Request** `feature/repo-docs-and-gitignore` → **`develop`**.
   - Simpan screenshot saat tombol merge masih terkunci (*Review required / Merging is blocked*).
   - Minta **akun rekan** membuka PR → tab **`Files changed`** → **`Review changes`** → **`Approve`** → **`Submit review`**.
   - Klik **Merge pull request → Confirm merge**.
7. Sinkronkan `develop` lokal di PowerShell.

### D. PERINTAH TERMINAL
> Lokasi: **Windows PowerShell** di `C:\Kuliah\Nadi\Nadi`.

```powershell
# Jika mengulang dari awal & branch develop belum ada di GitHub:
git checkout develop
git push -u origin develop

# Buat branch fitur dari develop
git checkout develop
git pull origin develop
git checkout -b feature/repo-docs-and-gitignore

# (Setelah mengedit .gitignore, docs/architecture.md, README.md)
git status
git add .gitignore
git commit -m "chore: harden gitignore for build artifacts and secrets"
git add docs/architecture.md README.md
git commit -m "docs: add architecture diagram, GitFlow guide, and pipeline overview"
git push -u origin feature/repo-docs-and-gitignore

# (Setelah PR di-Approve rekan & di-Merge di GitHub)
git checkout develop
git pull origin develop
```

### E. STRUKTUR FILE
```text
C:\Kuliah\Nadi\Nadi\
├── .gitignore                 (diperketat)
├── README.md                  (panduan & diagram)
└── docs/
    ├── architecture.md        (dokumentasi arsitektur & GitFlow)
    └── PANDUAN_STEP_BY_STEP.md (file panduan ini)
```

### F. KONFIGURASI KODE

#### 1. `.gitignore`
```gitignore
# Environment & Secrets (JANGAN PERNAH di-commit)
.env
.env.*
!.env.example
*.pem
*.key
*.p12
*.pfx
vault_pass*
.vault_pass
secrets/
credentials.json

# Python & Testing
.venv/
venv/
__pycache__/
*.py[cod]
.pytest_cache/
.coverage*
coverage.xml
htmlcov/

# Node.js / Frontend build (pencegahan sesuai standar UAS)
node_modules/
dist/
build/
*.log

# Ansible temporary files
*.retry

# IDE & OS
.DS_Store
Thumbs.db
.vscode/
.idea/
```

#### 2. `docs/architecture.md`
````markdown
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
````

#### 3. `README.md`
````markdown
# Nadi — Proyek DevSecOps (UAS)

Aplikasi pemantauan endpoint berbasis **Flask + Gunicorn + MySQL 8.4 + Nginx** yang dilengkapi pipeline DevSecOps lengkap (CI/CD Jenkins, SonarQube, Ansible, Docker, Prometheus/Grafana, dan ELK Stack).

> Dokumentasi teknis lengkap: [`docs/architecture.md`](docs/architecture.md) · Panduan ulang dari awal: [`docs/PANDUAN_STEP_BY_STEP.md`](docs/PANDUAN_STEP_BY_STEP.md).

## Menjalankan Proyek Lokal (Windows / Docker Desktop)

```powershell
docker compose up -d --build --wait
docker compose ps
```

| Metode | Alamat | Fungsi |
| --- | --- | --- |
| GET | http://localhost:5000/ | Halaman dasbor Nadi |
| GET | http://localhost:5000/health | Cek koneksi MySQL (`200` sehat / `503` gagal) |
| GET | http://localhost:5000/metrics | Data metrik format Prometheus (`200`) |

## Menjalankan Unit Test

```powershell
docker compose --profile test run --rm --build test
```

## Strategi GitFlow & Pemicu Pipeline

- Branch utama: `main` dan `develop` (terproteksi, wajib PR + min 1 reviewer).
- Kerjaan baru di branch `feature/<nama>` dari `develop`; perbaikan darurat di `hotfix/<nama>` dari `main`.
- Jenkins pipeline otomatis ter-trigger saat `push` ke `develop` atau `PR` ke `main` (atau manual *Build Now*).
````

### G. VERIFIKASI
- Repo GitHub berstatus **Public**.
- `Settings → Rules → Rulesets` berstatus **`Active`** menargetkan **`main`** dan **`develop`**.
- Screenshot PR terkunci (*Review required*) dan PR sudah **`Merged`**.
- `git log --oneline -n 5` menampilkan commit bermakna Anda.

### H. TROUBLESHOOTING
- **`Sorry, the branch feature could not be created`:** Jangan mengetik `feature/` saja tanpa nama — isi lengkap seperti `feature/repo-docs-and-gitignore`.
- **Branch lokal belum muncul di GitHub:** Normal! Branch baru muncul di GitHub setelah `git push -u origin <nama-branch>`.
- **Tombol `Approve` tidak bisa diklik:** Pembuat PR tidak bisa meng-approve PR sendiri — wajib akun rekan yang sudah menerima undangan Collaborator.
- **Peringatan kuning di GitHub Ruleset:** Artinya **Target branches** (`main`, `develop`) belum ditambahkan atau **Enforcement status** masih `Disabled`.

### I. CHECKLIST
- [ ] Repo GitHub berstatus **Public** & rekan sudah jadi Collaborator.
- [ ] `.gitignore`, `docs/architecture.md`, dan `README.md` ter-update.
- [ ] Ruleset `Active` melindungi `main` dan `develop` (min 1 reviewer, dilarang direct push/hapus/force push).
- [ ] PR di-approve rekan & di-merge ke `develop`.

---

## Tahap 2 — Kontainerisasi & Orkestrasi Docker *(Komponen e)*

### A. TUJUAN
1. Membuat **`docker/Dockerfile`** **multi-stage build** (`python:3.12-alpine`) dengan non-root user **`nadi`**, tanpa build tools (`gcc`), punya `HEALTHCHECK`, dan ukuran image production jauh lebih kecil dari builder.
2. Memperbarui **`docker/nginx.conf`** agar mencatat `rt=$request_time` (untuk Grok Logstash), menyembunyikan versi server (`server_tokens off`), menyediakan `/nginx_health` dan `/stub_status` (untuk `nginx-exporter`).
3. Menjalankan **4 service inti** (`db`, `app`, `nginx`, `prometheus`) di **`docker-compose.yml`** dengan `healthcheck`, `restart: unless-stopped`, named `networks`, named `volumes`, dan label Filebeat `co.elastic.logs/enabled: "true"`.

### B. PERSIAPAN
- Docker Desktop aktif (**Engine running**).
- Berada di branch `develop` hasil merge Tahap 1.

### C. LANGKAH PENGERJAAN
1. Buat branch baru **`feature/docker-multistage-compose`** dari `develop`.
2. Ganti isi `docker/Dockerfile` dan `docker/nginx.conf` sesuai **Bagian F**.
3. Buat file **`docker-compose.yml`** di root proyek dan **hapus `compose.yaml` lama** (jika masih ada).
4. Build & bandingkan ukuran `nadi-app:builder` vs `nadi-app:prod`.
5. Jalankan 4 service inti sampai semuanya **`healthy`**, cek `gcc` & `whoami`, cek `/health`, dan jalankan unit test di container Alpine.
6. Commit, push, PR → `develop` (Approve & Merge).

### D. PERINTAH TERMINAL
> Lokasi: **Windows PowerShell** di `C:\Kuliah\Nadi\Nadi`.

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/docker-multistage-compose

# (Setelah mengubah docker/Dockerfile, docker/nginx.conf, docker-compose.yml, dan menghapus compose.yaml)

# Bandingkan ukuran image builder vs production (simpan screenshot untuk Laporan UAS!)
docker build --target builder -t nadi-app:builder -f docker/Dockerfile .
docker build --target runtime -t nadi-app:prod -f docker/Dockerfile .
docker images nadi-app

# Jalankan 4 service inti sampai semua healthy
docker compose up -d --build --wait
docker compose ps

# Verifikasi hardening & endpoint
docker run --rm --entrypoint sh nadi-app:prod -c "which gcc || echo 'AMAN: gcc tidak ada'"
docker run --rm --entrypoint sh nadi-app:prod -c "whoami"
curl.exe -i http://localhost:5000/health
curl.exe -i http://localhost:5000/nginx_health

# Jalankan unit test Alpine (wajib coverage >= 70%)
docker compose --profile test run --rm --build test

# Commit & Push
git add docker/Dockerfile docker/nginx.conf docker-compose.yml
git commit -m "feat(docker): add alpine multi-stage build, nginx stub_status, and healthy compose stack"
git push -u origin feature/docker-multistage-compose
```

### E. STRUKTUR FILE
```text
C:\Kuliah\Nadi\Nadi\
├── docker-compose.yml     (baru — menggantikan compose.yaml)
└── docker/
    ├── Dockerfile         (multi-stage python:3.12-alpine)
    └── nginx.conf         (log rt=$request_time, /nginx_health, /stub_status)
```

### F. KONFIGURASI KODE

#### 1. `docker/Dockerfile`
```dockerfile
# Build context adalah root proyek, bukan folder docker/.

# ---- Stage 1: Builder (boleh besar, berisi tool compile) ----
FROM python:3.12-alpine AS builder
WORKDIR /build
ENV PIP_DISABLE_PIP_VERSION_CHECK=1
RUN apk add --no-cache build-base libffi-dev
RUN python -m venv /opt/venv
COPY app/requirements.txt app/requirements.txt
RUN /opt/venv/bin/python -m pip install --no-cache-dir -r app/requirements.txt

# ---- Stage opsional: Unit Test ----
FROM builder AS test
COPY requirements-test.txt pytest.ini ./
RUN /opt/venv/bin/python -m pip install --no-cache-dir -r requirements-test.txt
COPY app/ app/
COPY tests/ tests/
CMD ["/opt/venv/bin/python", "-m", "pytest"]

# ---- Stage 2: Production / Runtime (minimal, non-root, tanpa build tools) ----
FROM python:3.12-alpine AS runtime
ENV PATH="/opt/venv/bin:$PATH" PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /srv
RUN addgroup -g 10001 -S nadi \
  && adduser -u 10001 -S -G nadi -H nadi \
  && mkdir -p /var/log/nadi \
  && chown -R nadi:nadi /var/log/nadi
COPY --from=builder /opt/venv /opt/venv
COPY app/ app/
USER nadi
EXPOSE 5000
HEALTHCHECK --interval=15s --timeout=8s --start-period=15s --retries=3 \
  CMD ["python", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:5000/health', timeout=7).close()"]
# Satu worker agar seluruh permintaan masuk ke registry Prometheus yang sama.
CMD ["gunicorn", "--no-control-socket", "--bind", "0.0.0.0:5000", "--workers", "1", "--threads", "4", "--access-logfile", "-", "--error-logfile", "-", "app:create_app()"]
```

#### 2. `docker/nginx.conf`
```nginx
worker_processes auto;
error_log /dev/stderr warn;

events {
    worker_connections 1024;
}

http {
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" rt=$request_time';

    access_log /dev/stdout main;
    server_tokens off;

    server {
        listen 80;
        server_name _;

        # Perbarui IP jika container app dibuat ulang.
        resolver 127.0.0.11 valid=10s ipv6=off;
        set $backend app:5000;

        # Endpoint ringan khusus healthcheck container Nginx.
        location = /nginx_health {
            access_log off;
            default_type text/plain;
            return 200 "ok\n";
        }

        # Endpoint metrik internal untuk nginx-prometheus-exporter (Tahap 3).
        location = /stub_status {
            stub_status;
            allow 127.0.0.1;
            allow 10.0.0.0/8;
            allow 172.16.0.0/12;
            allow 192.168.0.0/16;
            deny all;
            access_log off;
        }

        location / {
            proxy_pass http://$backend;
            proxy_http_version 1.1;
            proxy_set_header Host $http_host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header Connection "";
            proxy_connect_timeout 3s;
            proxy_read_timeout 10s;
            proxy_intercept_errors off;
        }
    }
}
```

#### 3. `docker-compose.yml` (Versi Inti Tahap 2 — dilengkapi lagi di Tahap 3 & 4)
```yaml
services:
  db:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE:-nadi}
      MYSQL_USER: ${MYSQL_USER:-nadi}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:-nadi_demo_local}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:-admin_demo_local}
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD", "mysqladmin", "--protocol=TCP", "--host=127.0.0.1", "--silent", "ping"]
      start_period: 30s
      interval: 10s
      timeout: 5s
      retries: 12

  app:
    image: nadi-app:prod
    build:
      context: .
      dockerfile: docker/Dockerfile
      target: runtime
    restart: unless-stopped
    environment:
      MYSQL_HOST: db
      MYSQL_PORT: "3306"
      MYSQL_DATABASE: ${MYSQL_DATABASE:-nadi}
      MYSQL_USER: ${MYSQL_USER:-nadi}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:-nadi_demo_local}
    volumes:
      - app_logs:/var/log/nadi
    networks:
      - nadi_net
    labels:
      co.elastic.logs/enabled: "true"
      service.name: "nadi-app"
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request as u; u.urlopen('http://127.0.0.1:5000/health', timeout=5).close()"]
      start_period: 15s
      interval: 15s
      timeout: 8s
      retries: 3
    depends_on:
      db:
        condition: service_healthy

  nginx:
    image: nginx:stable-alpine
    restart: unless-stopped
    volumes:
      - ./docker/nginx.conf:/etc/nginx/nginx.conf:ro
      - nginx_logs:/var/log/nginx
    ports:
      - "127.0.0.1:${WEB_PORT:-5000}:80"
    networks:
      - nadi_net
    labels:
      co.elastic.logs/enabled: "true"
      service.name: "nginx"
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1/nginx_health > /dev/null 2>&1 || exit 1"]
      start_period: 10s
      interval: 15s
      timeout: 5s
      retries: 3
    depends_on:
      app:
        condition: service_healthy

  prometheus:
    image: prom/prometheus:v3.5.0
    restart: unless-stopped
    volumes:
      - ./docker/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    ports:
      - "127.0.0.1:${PROMETHEUS_PORT:-9090}:9090"
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:9090/-/healthy > /dev/null 2>&1 || exit 1"]
      start_period: 15s
      interval: 15s
      timeout: 5s
      retries: 3
    depends_on:
      nginx:
        condition: service_healthy

  test:
    profiles: ["test"]
    build:
      context: .
      dockerfile: docker/Dockerfile
      target: test
    networks:
      - nadi_net

networks:
  nadi_net:
    name: nadi_net
    driver: bridge

volumes:
  mysql_data:
    name: nadi_mysql_data
  app_logs:
    name: nadi_app_logs
  nginx_logs:
    name: nadi_nginx_logs
  prometheus_data:
    name: nadi_prometheus_data
```

### G. VERIFIKASI
- `docker images nadi-app` → `nadi-app:prod` (≈129 MB) jauh lebih kecil dari `nadi-app:builder` (≈533 MB).
- `docker compose ps` → 4 service (`db`, `app`, `nginx`, `prometheus`) berstatus **`healthy`**.
- `which gcc` → `AMAN: gcc tidak ada` & `whoami` → **`nadi`**.
- `curl.exe -i http://localhost:5000/health` → `HTTP/1.1 200 OK` (header `Server: nginx` tanpa versi).
- `pytest` Alpine → **12 passed, coverage 100%** (≥ 70%).

### H. TROUBLESHOOTING
- **`empty compose file`:** Pastikan file `docker-compose.yml` sudah di-**save (`Ctrl + S`)** di VS Code.
- **Port `5000` atau `9090` terpakai:** Set `$env:WEB_PORT="5001"` atau `$env:PROMETHEUS_PORT="9091"` sebelum `docker compose up -d`.
- **Warning dua file compose:** Hapus `compose.yaml` lama agar hanya tersisa `docker-compose.yml`.

### I. CHECKLIST
- [ ] `Dockerfile` multi-stage Alpine, non-root `nadi`, tanpa `gcc`, punya `HEALTHCHECK`.
- [ ] Ukuran image `prod` < `builder`.
- [ ] `nginx.conf` mencatat `rt=$request_time`, menyediakan `/nginx_health` dan `/stub_status`.
- [ ] 4 service inti punya `healthcheck`, `restart: unless-stopped`, named `network`, named `volume`.
- [ ] Semua 4 service `healthy` & unit test ≥ 70%.
- [ ] Merge PR `feature/docker-multistage-compose` → `develop`.

---

## Tahap 3 — Monitoring Infrastruktur & Alerting *(Komponen f)*

### A. TUJUAN
Memasang monitoring real-time lengkap:
1. **Prometheus** melakukan scrape ke 5 target: `prometheus`, `nadi` (`/metrics`), `node-exporter`, `cadvisor`, `nginx-exporter`.
2. **5 alert rule wajib** (`ServiceDown`, `HighCPUUsage`, `HighMemoryUsage`, `DiskSpaceCritical`, `HighHTTPErrorRate`).
3. **Alertmanager** mengirim notifikasi nyata ke **Discord Webhook** (URL disimpan aman di `secrets/discord_webhook_url`, **tidak masuk Git**).
4. **Grafana** ter-provision otomatis lewat YAML dengan **8 panel wajib real-time** dan share link.

### B. PERSIAPAN
- Stack Tahap 2 sudah berjalan.
- **Webhook Discord:** Buka Discord → ikon gir (`⚙️`) di samping channel (misal `#general`) → **Integrations → Create Webhook → Copy Webhook URL → Save Changes**.

### C. LANGKAH PENGERJAAN
1. Buat branch baru **`feature/monitoring-prometheus-grafana`** dari `develop`.
2. Simpan URL Webhook Discord di file lokal `secrets/discord_webhook_url` (otomatis di-ignore `.gitignore`).
3. Buat/perbarui file konfigurasi Prometheus, Alertmanager, Grafana, dan `docker-compose.yml` di **Bagian F**.
4. Nyalakan stack dengan `docker compose up -d --wait`.
5. Kirim trafik HTTP + 404 agar seluruh grafik Grafana terisi.
6. Simulasi alert nyata: `docker compose stop app` selama **±90 detik** → cek `[FIRING] ServiceDown` di Discord → `docker compose start app` → cek `[RESOLVED]`.
7. Commit, push, PR → `develop` (pastikan `secrets/` tidak muncul di `git status`!).

### D. PERINTAH TERMINAL
> Lokasi: **Windows PowerShell** di `C:\Kuliah\Nadi\Nadi`.

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/monitoring-prometheus-grafana

# Buat file secret Discord lokal (ganti URL dengan milik Anda; JANGAN di-commit!)
New-Item -ItemType Directory -Force -Path secrets | Out-Null
Set-Content -Path secrets\discord_webhook_url -Value "PASTE_URL_WEBHOOK_DISCORD_ANDA_DI_SINI" -NoNewline

# (Setelah file di Bagian F siap) Nyalakan seluruh stack monitoring
docker compose up -d --wait
docker compose ps

# Reload alert.rules.yml kapan saja tanpa restart (pakai curl.exe agar bebas popup PS 5.1)
curl.exe -X POST http://localhost:9090/-/reload

# Cek bahwa cAdvisor membaca nama container (> 0)
curl.exe -s "http://localhost:9090/api/v1/query?query=count%28container_memory_working_set_bytes%7Bname%21%3D%22%22%7D%29"

# Kirim trafik uji (200 & 404) agar semua grafik Grafana terisi
1..20 | ForEach-Object { curl.exe -s http://localhost:5000/ > $null; curl.exe -s http://localhost:5000/health > $null; Start-Sleep -Milliseconds 300 }
1..5  | ForEach-Object { curl.exe -s http://localhost:5000/tes-404 > $null }

# Commit & Push (pastikan secrets/ tidak ikut!)
git status
git add docker-compose.yml docker/prometheus.yml monitoring/ grafana/
git commit -m "feat(monitoring): add exporters, 5 alert rules, alertmanager discord, and 8-panel grafana"
git push -u origin feature/monitoring-prometheus-grafana
```

### E. STRUKTUR FILE
```text
C:\Kuliah\Nadi\Nadi\
├── docker-compose.yml                              (tambah 5 service monitoring)
├── docker/prometheus.yml                           (5 scrape target + rules + alertmanager)
├── monitoring/
│   ├── prometheus/alert.rules.yml                  (5 alert rule wajib)
│   └── alertmanager/alertmanager.yml               (Discord receiver via webhook_url_file)
├── grafana/provisioning/
│   ├── datasources/datasource.yml
│   └── dashboards/
│       ├── dashboards.yml
│       └── nadi-overview.json                      (8 panel wajib)
└── secrets/discord_webhook_url                     (LOKAL saja — di-ignore Git!)
```

### F. KONFIGURASI KODE

#### 1. `docker/prometheus.yml`
```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/alert.rules.yml

alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: nadi
    metrics_path: /metrics
    static_configs:
      - targets: ["nginx:80"]

  - job_name: node-exporter
    static_configs:
      - targets: ["node-exporter:9100"]

  - job_name: cadvisor
    static_configs:
      - targets: ["cadvisor:8080"]

  - job_name: nginx-exporter
    static_configs:
      - targets: ["nginx-exporter:9113"]
```

#### 2. `monitoring/prometheus/alert.rules.yml`
```yaml
groups:
  - name: nadi-infrastructure-and-app-alerts
    rules:
      - alert: ServiceDown
        expr: up == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Service {{ $labels.job }} down ({{ $labels.instance }})"
          description: "Target {{ $labels.instance }} pada job {{ $labels.job }} tidak dapat dijangkau selama lebih dari 1 menit."

      - alert: HighCPUUsage
        expr: (100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)) > 80
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "CPU tinggi pada {{ $labels.instance }}"
          description: "Penggunaan CPU melebihi 80% selama 5 menit (saat ini {{ printf \"%.1f\" $value }}%)."

      - alert: HighMemoryUsage
        expr: (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100 > 85
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Memori tinggi pada {{ $labels.instance }}"
          description: "Penggunaan memori melebihi 85% (saat ini {{ printf \"%.1f\" $value }}%)."

      - alert: DiskSpaceCritical
        expr: (node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs|nsfs|iso9660|fuse.*",mountpoint!~"/parent-distro.*|/etc/.*|/usr/.*|/lib.*"} / node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs|nsfs|iso9660|fuse.*",mountpoint!~"/parent-distro.*|/etc/.*|/usr/.*|/lib.*"}) * 100 < 15
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Sisa disk kritis pada {{ $labels.mountpoint }}"
          description: "Sisa ruang disk kurang dari 15% (tersisa {{ printf \"%.1f\" $value }}%)."

      - alert: HighHTTPErrorRate
        expr: (sum(rate(http_requests_total{status=~"5.."}[2m])) / clamp_min(sum(rate(http_requests_total[2m])), 0.001)) * 100 > 5
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Error HTTP 5xx tinggi pada Nadi"
          description: "Rasio error HTTP 5xx melebihi 5% selama 2 menit (saat ini {{ printf \"%.1f\" $value }}%)."
```

#### 3. `monitoring/alertmanager/alertmanager.yml`
```yaml
global:
  resolve_timeout: 5m

route:
  receiver: discord-alerts
  group_by: ["alertname", "job"]
  group_wait: 15s
  group_interval: 1m
  repeat_interval: 30m

receivers:
  - name: discord-alerts
    discord_configs:
      - webhook_url_file: /etc/alertmanager/secrets/discord_webhook_url
        send_resolved: true
        title: '{{ if eq .Status "firing" }}[FIRING]{{ else }}[RESOLVED]{{ end }} {{ .CommonLabels.alertname }}'
        message: |
          {{ range .Alerts }}
          **Severity:** {{ .Labels.severity }}
          **Summary:** {{ .Annotations.summary }}
          **Detail:** {{ .Annotations.description }}
          {{ end }}
```

#### 4. `grafana/provisioning/datasources/datasource.yml` & `dashboards.yml`
```yaml
# grafana/provisioning/datasources/datasource.yml
apiVersion: 1

datasources:
  - name: Prometheus
    uid: prometheus-ds
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
```
```yaml
# grafana/provisioning/dashboards/dashboards.yml
apiVersion: 1

providers:
  - name: "Nadi DevOpsSec Dashboards"
    orgId: 1
    folder: "Nadi Monitoring"
    type: file
    disableDeletion: false
    updateIntervalSeconds: 30
    options:
      path: /etc/grafana/provisioning/dashboards
```

#### 5. `grafana/provisioning/dashboards/nadi-overview.json` (8 Panel Wajib)
```json
{
  "uid": "nadi-devopssec-overview",
  "title": "Nadi — DevOpsSec Monitoring",
  "tags": ["nadi", "devopssec", "uas"],
  "timezone": "browser",
  "schemaVersion": 39,
  "version": 1,
  "refresh": "10s",
  "time": { "from": "now-15m", "to": "now" },
  "panels": [
    {
      "id": 1,
      "type": "stat",
      "title": "1. Service Uptime / Availability",
      "gridPos": { "x": 0, "y": 0, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "up", "legendFormat": "{{job}}", "refId": "A" }
      ],
      "fieldConfig": {
        "defaults": {
          "mappings": [
            { "type": "value", "options": { "0": { "text": "DOWN", "color": "red" }, "1": { "text": "UP", "color": "green" } } }
          ]
        }
      }
    },
    {
      "id": 2,
      "type": "timeseries",
      "title": "2. CPU Usage per Container (%)",
      "gridPos": { "x": 12, "y": 0, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "sum by (name) (rate(container_cpu_usage_seconds_total{name!=\"\"}[2m])) * 100", "legendFormat": "{{name}}", "refId": "A" }
      ],
      "fieldConfig": { "defaults": { "unit": "percent" } }
    },
    {
      "id": 3,
      "type": "timeseries",
      "title": "3. Memory Usage per Container",
      "gridPos": { "x": 0, "y": 7, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "container_memory_working_set_bytes{name!=\"\"}", "legendFormat": "{{name}}", "refId": "A" }
      ],
      "fieldConfig": { "defaults": { "unit": "bytes" } }
    },
    {
      "id": 4,
      "type": "timeseries",
      "title": "4. Disk I/O Throughput",
      "gridPos": { "x": 12, "y": 7, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "sum(rate(node_disk_read_bytes_total[2m]))", "legendFormat": "Read", "refId": "A" },
        { "expr": "sum(rate(node_disk_written_bytes_total[2m]))", "legendFormat": "Write", "refId": "B" }
      ],
      "fieldConfig": { "defaults": { "unit": "Bps" } }
    },
    {
      "id": 5,
      "type": "timeseries",
      "title": "5. HTTP Request Rate (req/s)",
      "gridPos": { "x": 0, "y": 14, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "sum(rate(http_requests_total[1m]))", "legendFormat": "Total req/s", "refId": "A" }
      ],
      "fieldConfig": { "defaults": { "unit": "reqps" } }
    },
    {
      "id": 6,
      "type": "timeseries",
      "title": "6. HTTP Error Rate (4xx & 5xx)",
      "gridPos": { "x": 12, "y": 14, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "sum by (status) (rate(http_requests_total{status=~\"4..|5..\"}[2m])) or vector(0)", "legendFormat": "HTTP {{status}}", "refId": "A" }
      ],
      "fieldConfig": { "defaults": { "unit": "reqps" } }
    },
    {
      "id": 7,
      "type": "timeseries",
      "title": "7. Response Time Percentiles (p50 / p95 / p99)",
      "gridPos": { "x": 0, "y": 21, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "histogram_quantile(0.50, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))", "legendFormat": "p50", "refId": "A" },
        { "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))", "legendFormat": "p95", "refId": "B" },
        { "expr": "histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))", "legendFormat": "p99", "refId": "C" }
      ],
      "fieldConfig": { "defaults": { "unit": "s" } }
    },
    {
      "id": 8,
      "type": "timeseries",
      "title": "8. Active Connections (Nginx)",
      "gridPos": { "x": 12, "y": 21, "w": 12, "h": 7 },
      "datasource": { "type": "prometheus", "uid": "prometheus-ds" },
      "targets": [
        { "expr": "nginx_connections_active", "legendFormat": "Active", "refId": "A" }
      ],
      "fieldConfig": { "defaults": { "unit": "short" } }
    }
  ]
}
```

#### 6. Tambahan Service Monitoring di `docker-compose.yml`
*(Pastikan service `prometheus` juga me-mount `./monitoring/prometheus/alert.rules.yml:/etc/prometheus/alert.rules.yml:ro` dan memiliki flag `--web.enable-lifecycle`, serta di `volumes:` ditambahkan `alertmanager_data:` dan `grafana_data:`.)*

```yaml
  node-exporter:
    image: prom/node-exporter:v1.9.0
    restart: unless-stopped
    command:
      - "--path.procfs=/host/proc"
      - "--path.sysfs=/host/sys"
      - "--path.rootfs=/rootfs"
      - "--collector.filesystem.mount-points-exclude=^/(sys|proc|dev|host|etc)($$|/)"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:9100/metrics > /dev/null 2>&1 || exit 1"]
      start_period: 10s
      interval: 15s
      timeout: 5s
      retries: 3

  cadvisor:
    image: ghcr.io/google/cadvisor:0.55.1
    restart: unless-stopped
    privileged: true
    command:
      - "--docker_only=true"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
      - /dev/disk/:/dev/disk:ro
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:8080/healthz > /dev/null 2>&1 || exit 1"]
      start_period: 15s
      interval: 15s
      timeout: 5s
      retries: 3

  nginx-exporter:
    image: nginx/nginx-prometheus-exporter:1.4.2
    restart: unless-stopped
    command:
      - "--nginx.scrape-uri=http://nginx:80/stub_status"
    networks:
      - nadi_net
    depends_on:
      nginx:
        condition: service_healthy

  alertmanager:
    image: prom/alertmanager:v0.28.1
    restart: unless-stopped
    command:
      - "--config.file=/etc/alertmanager/alertmanager.yml"
      - "--storage.path=/alertmanager"
    volumes:
      - ./monitoring/alertmanager/alertmanager.yml:/etc/alertmanager/alertmanager.yml:ro
      - ./secrets/discord_webhook_url:/etc/alertmanager/secrets/discord_webhook_url:ro
      - alertmanager_data:/alertmanager
    ports:
      - "127.0.0.1:${ALERTMANAGER_PORT:-9093}:9093"
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:9093/-/healthy > /dev/null 2>&1 || exit 1"]
      start_period: 10s
      interval: 15s
      timeout: 5s
      retries: 3

  grafana:
    image: grafana/grafana:11.5.2
    restart: unless-stopped
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_USER:-admin}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:-admin123}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_SECURITY_ALLOW_EMBEDDING: "true"
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
    ports:
      - "127.0.0.1:${GRAFANA_PORT:-3000}:3000"
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://127.0.0.1:3000/api/health > /dev/null 2>&1 || exit 1"]
      start_period: 20s
      interval: 15s
      timeout: 5s
      retries: 5
    depends_on:
      prometheus:
        condition: service_healthy
```

### G. VERIFIKASI
- `http://localhost:9090/targets` → 5 job semuanya **`UP`**.
- `http://localhost:9090/alerts` → 5 alert rule terdaftar.
- `http://localhost:3000` (`admin` / `admin123`) → folder **Nadi Monitoring** → **8 panel** tampil real-time + tombol **Share → Link**.
- Notifikasi `[FIRING]` dan `[RESOLVED]` nyata masuk ke channel Discord.

### H. TROUBLESHOOTING
- **`cAdvisor` tidak ada label `name` (`No data` di Panel 2 & 3):** Gunakan **`ghcr.io/google/cadvisor:0.55.1`** (*tanpa huruf `v`!*) + `--docker_only=true` + mount `/var/run/docker.sock:ro` (bug pada `v0.49.2` dengan Docker Engine 29+).
- **False alarm `DiskSpaceCritical` di `/parent-distro/...`:** Sudah ditangani dengan filter `fstype` & `mountpoint` di `alert.rules.yml`.
- **`Invoke-WebRequest` memunculkan Security Warning di PowerShell 5.1:** Gunakan `curl.exe -X POST http://localhost:9090/-/reload`.

### I. CHECKLIST
- [ ] 5 scrape target Prometheus semuanya **`UP`**.
- [ ] 5 alert rule wajib aktif.
- [ ] Notifikasi nyata terkirim ke Discord via Alertmanager (`secrets/` tidak masuk Git).
- [ ] Grafana dashboard provisioning YAML menampilkan **8 panel real-time** & share link.
- [ ] Merge PR `feature/monitoring-prometheus-grafana` → `develop`.

---

## Tahap 4 — Manajemen Log dengan ELK Stack & Filebeat *(Komponen g)*

### A. TUJUAN
Membangun sistem **log terpusat**:
1. **Elasticsearch** (`discovery.type=single-node`), **Logstash** (`logstash.conf`: input port `5044`, Grok Nginx & App, output terpisah `nginx-logs-*` dan `app-logs-*`), dan **Kibana**.
2. **Filebeat autodiscover** membaca log container berlabel `co.elastic.logs/enabled: "true"`.
3. **Kibana Dashboard** minimal **5 visualisasi** + **1 Kibana Alert** (> 10 error log dalam 5 menit).

### B. PERSIAPAN
- Service `app` dan `nginx` memakai **`logging.driver: "json-file"`** + rotasi log di `docker-compose.yml` (wajib di Docker Desktop modern karena driver default `local` membuat `.LogPath` kosong!).
- JVM memory dibatasi hemat (`ES_JAVA_OPTS=-Xms512m -Xmx512m`, `LS_JAVA_OPTS=-Xms384m -Xmx384m`).

### C. LANGKAH PENGERJAAN
1. Pastikan PR Tahap 3 sudah di-merge ke `develop`, lalu buat branch **`feature/elk-logging-stack`**.
2. Buat `elk/logstash/pipeline/logstash.conf`, `elk/filebeat/filebeat.yml`, dan tambahkan 4 service ELK ber-profile `logging` di `docker-compose.yml` (**Bagian F**).
3. Jalankan stack ELK (`docker compose --profile logging up -d`) dan pastikan semua sehat.
4. Kirim trafik uji (`200` dan `404`), lalu verifikasi indeks **`nginx-logs-*`** & **`app-logs-*`** dengan `GET /_cat/indices?v`.
5. Buka **Kibana** (`http://localhost:5601`), buat **2 Data View** (`nginx-logs-*` & `app-logs-*`, timestamp `@timestamp`).
6. Buat **Kibana Dashboard** (`Nadi — Log Analytics Dashboard`) berisi **5 visualisasi wajib**:
   1. **Pie chart** distribusi HTTP status code (`nginx-logs-*`, *Slice by*: `status_code`, *Size*: `Count`).
   2. **Line chart** request per menit (`nginx-logs-*`, `@timestamp` per 1 minute vs `Count`).
   3. **Bar chart** top 10 URL terbanyak diakses (`nginx-logs-*`, Top 10 `url.keyword` vs `Count`).
   4. **Data table** error log (`ERROR`/`WARN`) + timestamp (`app-logs-*`, filter KQL `log_level: "ERROR" or log_level: "WARN"`, kolom `@timestamp`, `log_level`, `status_code`, `message`).
   5. **Metric tile** total request 24 jam terakhir (`nginx-logs-*`, time range **Last 24 hours**, metrik `Count`).
7. Buat **1 Kibana Alert**:
   - **Stack Management → Rules → Create rule → Elasticsearch query**.
   - Nama: `Nadi High Error Log Alert`, Index: `nginx-logs-*, app-logs-*`.
   - KQL: `log_level: "ERROR" or log_level: "WARN"`.
   - Kondisi: **`IS ABOVE 10`** untuk **`for the last 5 minutes`**.
   - Action: pilih **Server log** atau **Webhook** (Discord), lalu **Save**.

### D. PERINTAH TERMINAL
> Lokasi: **Windows PowerShell** di `C:\Kuliah\Nadi\Nadi`.

```powershell
# Jalankan stack ELK (tunggu ±1–2 menit sampai healthy)
docker compose --profile logging up -d
docker compose --profile logging ps

# Pastikan .LogPath terisi (jika baru mengubah logging.driver)
docker compose up -d --force-recreate app nginx
docker compose --profile logging restart filebeat
docker inspect nadi-nginx-1 --format "{{.LogPath}}"

# Kirim trafik normal (200) & error (404)
Start-Sleep -Seconds 15
1..15 | ForEach-Object { curl.exe -s http://localhost:5000/ > $null; curl.exe -s http://localhost:5000/health > $null }
1..15 | ForEach-Object { curl.exe -s http://localhost:5000/tes-error-404 > $null }
Start-Sleep -Seconds 15

# Verifikasi indeks Elasticsearch (wajib untuk Laporan UAS!)
curl.exe "http://localhost:9200/_cat/indices/nginx-logs-*,app-logs-*?v"

# Verifikasi hasil Grok (client_ip, method, url, status_code, response_time)
curl.exe "http://localhost:9200/nginx-logs-*/_search?size=1&pretty"

# Commit & Push (pada branch feature/elk-logging-stack)
git checkout develop
git pull origin develop
git checkout -b feature/elk-logging-stack
git add docker-compose.yml elk/
git commit -m "feat(elk): configure json-file logging, logstash grok, filebeat autodiscover, and kibana stack"
git push -u origin feature/elk-logging-stack
```

### E. STRUKTUR FILE
```text
C:\Kuliah\Nadi\Nadi\
├── docker-compose.yml
└── elk/
    ├── logstash/pipeline/logstash.conf
    └── filebeat/filebeat.yml
```

### F. KONFIGURASI KODE

#### 1. `elk/logstash/pipeline/logstash.conf`
```text
input {
  beats {
    port => 5044
  }
}

filter {
  # Identifikasi sumber log dari nama container / label service.
  if [container][labels][service_name] == "nginx" or [container][name] =~ /nginx/ {
    mutate { add_field => { "log_source" => "nginx" } }

    grok {
      match => {
        "message" => '%{IPORHOST:client_ip} - %{DATA:remote_user} \[%{HTTPDATE:nginx_timestamp}\] "%{WORD:method} %{URIPATHPARAM:url} HTTP/%{NUMBER:http_version}" %{NUMBER:status_code:int} %{NUMBER:bytes:int} "%{DATA:referrer}" "%{DATA:user_agent}" rt=%{NUMBER:response_time:float}'
      }
      tag_on_failure => ["_nginx_grokparsefailure"]
    }

    if [status_code] {
      if [status_code] >= 500 {
        mutate { add_field => { "log_level" => "ERROR" } }
      } else if [status_code] >= 400 {
        mutate { add_field => { "log_level" => "WARN" } }
      } else {
        mutate { add_field => { "log_level" => "INFO" } }
      }
    }
  } else {
    mutate { add_field => { "log_source" => "app" } }

    # Deteksi log akses Gunicorn atau level error Python/Gunicorn.
    grok {
      match => {
        "message" => '%{IPORHOST:client_ip} - %{DATA:remote_user} \[%{HTTPDATE:app_timestamp}\] "%{WORD:method} %{URIPATHPARAM:url} HTTP/%{NUMBER:http_version}" %{NUMBER:status_code:int} %{NUMBER:bytes:int}'
      }
      tag_on_failure => ["_app_non_access_log"]
    }

    if [message] =~ /(?i)(ERROR|CRITICAL|Traceback|Exception)/ {
      mutate { add_field => { "log_level" => "ERROR" } }
    } else if [message] =~ /(?i)WARN/ or ([status_code] and [status_code] >= 400 and [status_code] < 500) {
      mutate { add_field => { "log_level" => "WARN" } }
    } else if [status_code] and [status_code] >= 500 {
      mutate { add_field => { "log_level" => "ERROR" } }
    } else {
      mutate { add_field => { "log_level" => "INFO" } }
    }
  }
}

output {
  if [log_source] == "nginx" {
    elasticsearch {
      hosts => ["http://elasticsearch:9200"]
      index => "nginx-logs-%{+YYYY.MM.dd}"
    }
  } else {
    elasticsearch {
      hosts => ["http://elasticsearch:9200"]
      index => "app-logs-%{+YYYY.MM.dd}"
    }
  }
}
```

#### 2. `elk/filebeat/filebeat.yml`
```yaml
filebeat.autodiscover:
  providers:
    - type: docker
      host: "unix:///var/run/docker.sock"
      templates:
        - condition:
            equals:
              docker.container.labels.co.elastic.logs/enabled: "true"
          config:
            - type: container
              paths:
                - "/var/lib/docker/containers/${data.docker.container.id}/*.log"

processors:
  - add_docker_metadata:
      host: "unix:///var/run/docker.sock"

output.logstash:
  hosts: ["logstash:5044"]

logging.level: info
logging.to_files: false
```

#### 3. Service ELK di `docker-compose.yml` (`profiles: ["logging"]`)
*(Tambahkan juga `es_data: { name: nadi_es_data }` pada bagian `volumes:`.)*
```yaml
  elasticsearch:
    profiles: ["logging"]
    image: docker.elastic.co/elasticsearch/elasticsearch:8.17.1
    restart: unless-stopped
    mem_limit: 1536m
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
      - ES_JAVA_OPTS=-Xms512m -Xmx512m
    volumes:
      - es_data:/usr/share/elasticsearch/data
    ports:
      - "127.0.0.1:${ES_PORT:-9200}:9200"
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:9200/_cluster/health | grep -qE '\"status\":\"(green|yellow)\"' || exit 1"]
      start_period: 40s
      interval: 15s
      timeout: 10s
      retries: 10

  logstash:
    profiles: ["logging"]
    image: docker.elastic.co/logstash/logstash:8.17.1
    restart: unless-stopped
    mem_limit: 1024m
    environment:
      - LS_JAVA_OPTS=-Xms384m -Xmx384m
      - xpack.monitoring.enabled=false
    volumes:
      - ./elk/logstash/pipeline/logstash.conf:/usr/share/logstash/pipeline/logstash.conf:ro
    ports:
      - "127.0.0.1:5044:5044"
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:9600/_node/stats > /dev/null 2>&1 || exit 1"]
      start_period: 45s
      interval: 15s
      timeout: 10s
      retries: 10
    depends_on:
      elasticsearch:
        condition: service_healthy

  kibana:
    profiles: ["logging"]
    image: docker.elastic.co/kibana/kibana:8.17.1
    restart: unless-stopped
    mem_limit: 1024m
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
      - XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY=${KIBANA_ENCRYPTION_KEY:-nadi_devsecops_kibana_key_32chars_ok}
    ports:
      - "127.0.0.1:${KIBANA_PORT:-5601}:5601"
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:5601/api/status | grep -q 'available' || exit 1"]
      start_period: 60s
      interval: 20s
      timeout: 10s
      retries: 10
    depends_on:
      elasticsearch:
        condition: service_healthy

  filebeat:
    profiles: ["logging"]
    image: docker.elastic.co/beats/filebeat:8.17.1
    user: root
    restart: unless-stopped
    mem_limit: 256m
    command: ["--strict.perms=false", "-e"]
    volumes:
      - ./elk/filebeat/filebeat.yml:/usr/share/filebeat/filebeat.yml:ro
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro
    networks:
      - nadi_net
    depends_on:
      logstash:
        condition: service_healthy
```

### G. VERIFIKASI
- `GET /_cat/indices` menampilkan **`nginx-logs-*`** dan **`app-logs-*`** (`docs.count > 0`).
- Screenshot hasil Grok `_search` menampilkan `client_ip`, `method`, `url`, `status_code`, `response_time`.
- Screenshot **Kibana Dashboard (5 visualisasi)** dan **Kibana Alert**.

### H. TROUBLESHOOTING
- **`.LogPath` kosong:** Tambahkan `logging.driver: "json-file"` di `docker-compose.yml`, lalu `docker compose up -d --force-recreate app nginx`.
- **`open_files: 0` di Filebeat:** Cek `docker logs nadi-filebeat-1 --tail 20` dan pastikan `filebeat.yml` memakai **explicit `templates` autodiscover** (bukan `hints.default_config.enabled: false`).
- **Elasticsearch mati (exit `137`):** RAM penuh; matikan sementara service lain atau naikkan RAM WSL2 lewat `%USERPROFILE%\.wslconfig`.

### I. CHECKLIST
- [ ] Elasticsearch (`single-node`), Logstash, Kibana, Filebeat berjalan sehat.
- [ ] `logstash.conf` memiliki `input` (5044), `filter` (Grok Nginx & App), `output` (`nginx-logs-*` & `app-logs-*`).
- [ ] `GET /_cat/indices` menampilkan kedua indeks terisi.
- [ ] Kibana Dashboard (5 visualisasi) + 1 Kibana Alert aktif.
- [ ] Merge PR `feature/elk-logging-stack` → `develop`.

---

## Tahap 5 — Continuous Integration dengan Jenkins & SonarQube *(Komponen b)*

### A. TUJUAN
1. Menjalankan **Jenkins** & **SonarQube Community** di **`docker-compose.cicd.yml`**.
2. Mengatur **Quality Gate** wajib: **0** isu/bug baru **BLOCKER/CRITICAL**, **coverage ≥ 70%**, **duplikasi < 15%**.
3. Membuat **`Jenkinsfile`** 5 stage berurutan dengan **`post { failure { ... } }`** di setiap stage.
4. Mengaktifkan **GitHub Webhook** (`cloudflared` gratis) + **notifikasi Discord** (via Jenkins Credentials).
5. Mendemokan **Quality Gate GAGAL** + remediasi minimal **3 temuan** untuk Laporan UAS.

### B. PERSIAPAN
- Tutup sementara ELK jika RAM penuh (`docker compose --profile logging stop`).
- Siapkan **Discord Webhook URL** (boleh memakai channel server `Allert-Nadi`).

### C. LANGKAH PENGERJAAN
1. Buat branch baru **`feature/jenkins-sonarqube-ci`** dari `develop`.
2. Buat `cicd/Dockerfile.jenkins`, `docker-compose.cicd.yml`, dan `Jenkinsfile` (**Bagian F**).
3. Jalankan `docker compose -f docker-compose.cicd.yml up -d --build`.
4. **Setup SonarQube (`http://localhost:9000`):**
   - Login `admin` / `admin` → ganti password.
   - Buat **Token**: *Administration → Security → Users → Tokens* → `jenkins-sonar-token`.
   - Buat **Quality Gate** `Nadi-UAS-Gate` (0 blocker/critical baru, coverage ≥ 70%, duplikasi < 15%) → set Default.
   - Buat Project lokal: Project Key **`nadi-devsecops`**.
   - Buat **Webhook**: *Administration → Configuration → Webhooks → Create* → URL: **`http://jenkins:8080/sonarqube-webhook/`** *(wajib `/` di akhir!)*.
5. **Setup Jenkins (`http://localhost:8081`):**
   - Ambil password awal → *Install suggested plugins*.
   - Instal plugin **`SonarQube Scanner`** & **`Pipeline: Stage View`**.
   - Tambah 2 Credentials (*Secret text*):
     - ID: `sonar-token` (token SonarQube)
     - ID: `discord-webhook-url` (URL Webhook Discord)
   - *Manage Jenkins → System → SonarQube servers*: Name **`SonarQubeServer`**, URL **`http://sonarqube:9000`**, Token `sonar-token`.
   - *New Item → `nadi-devsecops-ci` → Pipeline* → centang *GitHub hook trigger for GITScm polling* → *Pipeline script from SCM (Git)* → URL repo GitHub → branch `*/develop` → Script Path `Jenkinsfile` → Save & **Build Now**.
6. **Pasang GitHub Webhook** menggunakan `cloudflared tunnel --url http://localhost:8081`:
   - GitHub *Settings → Webhooks → Add webhook* → Payload URL: `https://xxxx.trycloudflare.com/github-webhook/` → `application/json` → event **Pushes** & **Pull requests**.
7. **Demo Quality Gate gagal:** sengaja tambahkan bug/duplikasi/turunkan coverage → push → screenshot pipeline berhenti merah di stage 4 → perbaiki → push → hijau kembali. Catat **minimal 3 remediasi** untuk Laporan PDF!

### D. PERINTAH TERMINAL
> Lokasi: **Windows PowerShell** di `C:\Kuliah\Nadi\Nadi`.

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/jenkins-sonarqube-ci

# (Opsional hemat RAM) pause ELK sementara
docker compose --profile logging stop

# Jalankan Jenkins & SonarQube
docker compose -f docker-compose.cicd.yml up -d --build
docker compose -f docker-compose.cicd.yml ps

# Ambil password admin awal Jenkins
docker exec nadi-jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# Tunnel gratis GitHub Webhook (buka terminal baru & biarkan tetap nyala saat demo)
winget install --id Cloudflare.cloudflared -e
cloudflared tunnel --url http://localhost:8081
```

### E. STRUKTUR FILE
```text
C:\Kuliah\Nadi\Nadi\
├── cicd/Dockerfile.jenkins
├── docker-compose.cicd.yml
└── Jenkinsfile
```

### F. KONFIGURASI KODE

#### 1. `cicd/Dockerfile.jenkins`
```dockerfile
FROM jenkins/jenkins:lts-jdk17

USER root

ENV SONAR_SCANNER_VERSION=6.2.1.4610

RUN apt-get update && apt-get install -y --no-install-recommends \
      python3 python3-venv python3-pip \
      curl unzip ca-certificates gnupg openssh-client sshpass ansible \
    && install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
    && chmod a+r /etc/apt/keyrings/docker.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian bookworm stable" > /etc/apt/sources.list.d/docker.list \
    && apt-get update && apt-get install -y --no-install-recommends docker-ce-cli docker-compose-plugin \
    && curl -fsSL "https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-${SONAR_SCANNER_VERSION}-linux-x64.zip" -o /tmp/sonar-scanner.zip \
    && unzip -q /tmp/sonar-scanner.zip -d /opt \
    && mv "/opt/sonar-scanner-${SONAR_SCANNER_VERSION}-linux-x64" /opt/sonar-scanner \
    && ln -s /opt/sonar-scanner/bin/sonar-scanner /usr/local/bin/sonar-scanner \
    && rm -rf /tmp/sonar-scanner.zip /var/lib/apt/lists/*

USER jenkins
```

#### 2. `docker-compose.cicd.yml`
```yaml
services:
  jenkins:
    build:
      context: ./cicd
      dockerfile: Dockerfile.jenkins
    container_name: nadi-jenkins
    user: root
    restart: unless-stopped
    mem_limit: 1536m
    ports:
      - "127.0.0.1:8081:8080"
      - "127.0.0.1:50000:50000"
    volumes:
      - jenkins_home:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
    networks:
      - nadi_net

  sonarqube:
    image: sonarqube:lts-community
    container_name: nadi-sonarqube
    restart: unless-stopped
    mem_limit: 2048m
    environment:
      - SONAR_ES_BOOTSTRAP_CHECKS_DISABLE=true
    ports:
      - "127.0.0.1:9000:9000"
    volumes:
      - sonarqube_data:/opt/sonarqube/data
      - sonarqube_extensions:/opt/sonarqube/extensions
      - sonarqube_logs:/opt/sonarqube/logs
    networks:
      - nadi_net
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:9000/api/system/status | grep -q UP || exit 1"]
      start_period: 60s
      interval: 15s
      timeout: 10s
      retries: 10

networks:
  nadi_net:
    external: true
    name: nadi_net

volumes:
  jenkins_home:
    name: nadi_jenkins_home
  sonarqube_data:
    name: nadi_sonarqube_data
  sonarqube_extensions:
    name: nadi_sonarqube_extensions
  sonarqube_logs:
    name: nadi_sonarqube_logs
```

#### 3. `Jenkinsfile` (Versi CI — Tahap 5)
```groovy
pipeline {
    agent any

    environment {
        APP_NAME          = 'nadi-app'
        VENV_DIR          = '.venv'
        SONAR_PROJECT_KEY = 'nadi-devsecops'
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
            post {
                failure { echo 'ERROR: Stage Checkout gagal. Cek URL repository, branch, atau akses GitHub.' }
            }
        }

        stage('2. Build') {
            steps {
                sh '''
                    python3 -m venv ${VENV_DIR}
                    . ${VENV_DIR}/bin/activate
                    pip install --upgrade pip
                    pip install -r app/requirements.txt
                    pip install -r requirements-test.txt
                    python -m compileall app/
                '''
            }
            post {
                failure { echo 'ERROR: Stage Build gagal. Periksa dependency atau syntax Python.' }
            }
        }

        stage('3. Unit Test') {
            steps {
                sh '''
                    . ${VENV_DIR}/bin/activate
                    pytest --cov=app --cov-branch --cov-report=xml:coverage.xml --cov-report=term-missing --cov-fail-under=70
                '''
            }
            post {
                failure { echo 'ERROR: Stage Unit Test gagal atau code coverage < 70%.' }
            }
        }

        stage('4. SAST - SonarQube') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                          -Dsonar.sources=app \
                          -Dsonar.tests=tests \
                          -Dsonar.python.version=3.12 \
                          -Dsonar.python.coverage.reportPaths=coverage.xml
                    '''
                }
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
            post {
                failure { echo 'ERROR: Stage SAST gagal. Quality Gate SonarQube tidak lulus.' }
            }
        }

        stage('5. Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'app/**, docker/**, docker-compose.yml, coverage.xml', fingerprint: true
            }
            post {
                failure { echo 'ERROR: Stage Archive Artifact gagal.' }
            }
        }
    }

    post {
        success {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[SUCCESS] Jenkins CI ${JOB_NAME} #${BUILD_NUMBER} BERHASIL\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
        failure {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[FAILED] Jenkins CI ${JOB_NAME} #${BUILD_NUMBER} GAGAL — cek console output Jenkins\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
    }
}
```

### G. VERIFIKASI
- 5 stage Jenkins **HIJAU** & artifact tersimpan.
- Dashboard SonarQube `nadi-devsecops` **PASSED** (dan screenshot **FAILED** saat demo).
- Notifikasi Discord `[SUCCESS]` & `[FAILED]` masuk.
- GitHub Webhook *Recent Deliveries* centang hijau.

### H. TROUBLESHOOTING
- **`waitForQualityGate` timeout:** Pastikan SonarQube Webhook mengarah ke `http://jenkins:8080/sonarqube-webhook/` (port internal `8080`, bukan `8081`).
- **SonarQube gagal start (`vm.max_map_count`):** Jalankan `wsl -d docker-desktop sysctl -w vm.max_map_count=262144`.
- **`network nadi_net not found`:** Jalankan dulu `docker compose up -d` di root proyek.

### I. CHECKLIST
- [ ] Jenkins & SonarQube berjalan.
- [ ] Quality Gate (0 blocker/critical baru, cov ≥ 70%, dup < 15%) aktif.
- [ ] 5 stage `Jenkinsfile` berurutan + blok `post failure` di tiap stage.
- [ ] GitHub Webhook & notifikasi Discord berjalan.
- [ ] Bukti Quality Gate gagal + tabel remediasi minimal 3 temuan siap.
- [ ] Merge PR `feature/jenkins-sonarqube-ci` → `develop`.

---

## Tahap 6 — Configuration Management dengan Ansible & Vault *(Komponen c)*

### A. TUJUAN
1. Mensimulasikan 2 server target Linux SSH lokal gratis (`target-staging` & `target-prod`).
2. Membuat **`ansible/provision.yml`** dan **`ansible/deploy.yml`** yang **idempotent**.
3. Memisahkan konfigurasi **`staging`** dan **`production`** lewat **`group_vars/`** & **`host_vars/`** (`app_port`, `app_version`, `db_name`, `deploy_env`).
4. Mengenkripsi seluruh secret memakai **Ansible Vault** (0 credential plaintext di Git).

### B. PERSIAPAN
- **WSL2 Ubuntu** terpasang.
- File `secrets/vault_pass.txt` dan SSH keypair `secrets/ansible_ed25519` tetap lokal (**tidak masuk Git**).

> **Catatan keamanan lab lokal:** Mounting `/var/run/docker.sock` ke container target SSH khusus untuk simulasi lokal gratis (hemat RAM dibanding *Docker-in-Docker*). Di server production nyata, staging & production berada di VM terpisah.

### C. LANGKAH PENGERJAAN
1. Buat branch **`feature/ansible-vault`** dari `develop`.
2. Instal Ansible di WSL2 Ubuntu, buat SSH keypair & `secrets/vault_pass.txt`.
3. Buat `cicd/Dockerfile.target` dan tambahkan `target-staging` & `target-prod` ke `docker-compose.cicd.yml`.
4. Buat file-file `ansible/` (**Bagian F**).
5. Enkripsi `ansible/group_vars/all/vault.yml` dengan **`ansible-vault encrypt`**.
6. Jalankan `provision.yml` **2× berturut-turut** (buktikan run ke-2 **`changed=0`**!) dan `deploy.yml` ke staging & production.

### D. PERINTAH TERMINAL
```powershell
# PowerShell di C:\Kuliah\Nadi\Nadi:
git checkout develop
git pull origin develop
git checkout -b feature/ansible-vault
```

```bash
# WSL2 Ubuntu (jalankan: wsl -d Ubuntu):
sudo apt update && sudo apt install -y ansible sshpass openssh-client

cd /mnt/c/Kuliah/Nadi/Nadi
mkdir -p secrets
ssh-keygen -t ed25519 -N "" -f secrets/ansible_ed25519 -C "ansible-nadi"
echo "GantiDenganPasswordVaultKuat123!" > secrets/vault_pass.txt

# Salin key ke filesystem Linux agar chmod 600 selalu berlaku
cp secrets/ansible_ed25519 ~/.ssh/ansible_ed25519
chmod 600 ~/.ssh/ansible_ed25519
```

```powershell
# PowerShell di C:\Kuliah\Nadi\Nadi:
docker compose -f docker-compose.cicd.yml up -d --build target-staging target-prod
```

```bash
# WSL2 Ubuntu di /mnt/c/Kuliah/Nadi/Nadi:
ansible-vault encrypt ansible/group_vars/all/vault.yml --vault-password-file secrets/vault_pass.txt
head -n 2 ansible/group_vars/all/vault.yml

# Ping SSH
ansible all -i ansible/inventory/staging --private-key ~/.ssh/ansible_ed25519 -m ping -e "ansible_host=127.0.0.1 ansible_port=2221"
ansible all -i ansible/inventory/production --private-key ~/.ssh/ansible_ed25519 -m ping -e "ansible_host=127.0.0.1 ansible_port=2222"

# Idempotency check provision.yml (jalankan 2x — run ke-2 wajib changed=0!)
ansible-playbook ansible/provision.yml -i ansible/inventory/staging --private-key ~/.ssh/ansible_ed25519 --vault-password-file secrets/vault_pass.txt -e "ansible_host=127.0.0.1 ansible_port=2221"
ansible-playbook ansible/provision.yml -i ansible/inventory/staging --private-key ~/.ssh/ansible_ed25519 --vault-password-file secrets/vault_pass.txt -e "ansible_host=127.0.0.1 ansible_port=2221"

# Deploy staging & production
ansible-playbook ansible/deploy.yml -i ansible/inventory/staging --private-key ~/.ssh/ansible_ed25519 --vault-password-file secrets/vault_pass.txt -e "ansible_host=127.0.0.1 ansible_port=2221"
ansible-playbook ansible/deploy.yml -i ansible/inventory/production --private-key ~/.ssh/ansible_ed25519 --vault-password-file secrets/vault_pass.txt -e "ansible_host=127.0.0.1 ansible_port=2222"
```

### E. STRUKTUR FILE
```text
C:\Kuliah\Nadi\Nadi\
├── cicd/Dockerfile.target
├── ansible/
│   ├── ansible.cfg
│   ├── provision.yml
│   ├── deploy.yml
│   ├── inventory/{staging,production}
│   ├── group_vars/{all/vault.yml, staging.yml, production.yml}
│   └── host_vars/{staging-srv.yml, prod-srv.yml}
└── secrets/{ansible_ed25519, ansible_ed25519.pub, vault_pass.txt}  (LOKAL!)
```

### F. KONFIGURASI KODE

#### 1. `cicd/Dockerfile.target`
```dockerfile
FROM ubuntu:24.04

RUN apt-get update && apt-get install -y --no-install-recommends \
      openssh-server python3 curl ca-certificates gnupg \
    && install -m 0755 -d /etc/apt/keyrings \
    && curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg \
    && chmod a+r /etc/apt/keyrings/docker.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu noble stable" > /etc/apt/sources.list.d/docker.list \
    && apt-get update && apt-get install -y --no-install-recommends docker-ce-cli \
    && mkdir -p /var/run/sshd /root/.ssh \
    && chmod 700 /root/.ssh \
    && sed -i 's/#PermitRootLogin.*/PermitRootLogin prohibit-password/' /etc/ssh/sshd_config \
    && sed -i 's/#PubkeyAuthentication.*/PubkeyAuthentication yes/' /etc/ssh/sshd_config \
    && rm -rf /var/lib/apt/lists/*

EXPOSE 22
CMD ["/usr/sbin/sshd", "-D"]
```

Tambahan di `services:` pada **`docker-compose.cicd.yml`**:
```yaml
  target-staging:
    build:
      context: ./cicd
      dockerfile: Dockerfile.target
    container_name: nadi-target-staging
    restart: unless-stopped
    ports:
      - "127.0.0.1:2221:22"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./secrets/ansible_ed25519.pub:/root/.ssh/authorized_keys:ro
    networks:
      - nadi_net

  target-prod:
    build:
      context: ./cicd
      dockerfile: Dockerfile.target
    container_name: nadi-target-prod
    restart: unless-stopped
    ports:
      - "127.0.0.1:2222:22"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - ./secrets/ansible_ed25519.pub:/root/.ssh/authorized_keys:ro
    networks:
      - nadi_net
```

#### 2. `ansible/ansible.cfg`
```ini
[defaults]
host_key_checking = False
retry_files_enabled = False
interpreter_python = auto_silent
```

#### 3. `ansible/inventory/staging` & `ansible/inventory/production`
```ini
# ansible/inventory/staging
[staging]
staging-srv ansible_host=target-staging ansible_port=22 ansible_user=root
```
```ini
# ansible/inventory/production
[production]
prod-srv ansible_host=target-prod ansible_port=22 ansible_user=root
```

#### 4. `ansible/group_vars/staging.yml`, `production.yml` & `host_vars/`
```yaml
# ansible/group_vars/staging.yml
deploy_env: staging
app_port: 5001
app_version: "prod"
db_name: nadi
container_name: nadi-staging-app
```
```yaml
# ansible/group_vars/production.yml
deploy_env: production
app_port: 5002
app_version: "prod"
db_name: nadi
container_name: nadi-prod-app
```
```yaml
# ansible/host_vars/staging-srv.yml
server_role: staging-app-node
healthcheck_retries: 3
```
```yaml
# ansible/host_vars/prod-srv.yml
server_role: production-app-node
healthcheck_retries: 3
```

#### 5. `ansible/group_vars/all/vault.yml` *(WAJIB dienkripsi `ansible-vault encrypt` sebelum commit!)*
```yaml
vault_mysql_user: "nadi"
vault_mysql_password: "nadi_demo_local"
vault_api_key: "ganti-dengan-api-key-rahasia"
vault_deploy_token: "ganti-dengan-token-rahasia"
```

#### 6. `ansible/provision.yml`
```yaml
---
- name: Provision target server untuk Nadi App
  hosts: all
  become: true
  tasks:
    - name: Pastikan cache apt diperbarui (valid 1 jam agar idempotent)
      ansible.builtin.apt:
        update_cache: true
        cache_valid_time: 3600

    - name: Pastikan dependensi dasar terpasang
      ansible.builtin.apt:
        name:
          - python3
          - curl
          - ca-certificates
        state: present

    - name: Pastikan direktori konfigurasi aplikasi tersedia
      ansible.builtin.file:
        path: /opt/nadi
        state: directory
        mode: "0755"

    - name: Verifikasi Docker CLI tersedia di server target
      ansible.builtin.command: docker --version
      register: docker_version_out
      changed_when: false

    - name: Tampilkan status kesiapan server
      ansible.builtin.debug:
        msg: "Environment {{ deploy_env }} siap ({{ docker_version_out.stdout }})"
```

#### 7. `ansible/deploy.yml`
```yaml
---
- name: Deploy aplikasi Nadi ke environment {{ deploy_env }}
  hosts: all
  become: true
  vars:
    image_name: "nadi-app:{{ app_version }}"
    docker_network: "nadi_net"
  tasks:
    - name: Pastikan image {{ image_name }} tersedia di Docker Engine
      ansible.builtin.command: "docker image inspect {{ image_name }}"
      changed_when: false

    - name: Cek apakah container {{ container_name }} sudah ada
      ansible.builtin.command: "docker ps -a --filter name=^/{{ container_name }}$ --format '{{ '{{' }}.Image{{ '}}' }}|{{ '{{' }}.State.Status{{ '}}' }}'"
      register: current_container
      changed_when: false

    - name: Hentikan container lama secara graceful
      ansible.builtin.command: "docker stop --time 15 {{ container_name }}"
      when: >
        current_container.stdout != "" and
        current_container.stdout != (image_name + "|running")
      changed_when: true

    - name: Hapus container lama sebelum menjalankan versi terbaru
      ansible.builtin.command: "docker rm {{ container_name }}"
      when: >
        current_container.stdout != "" and
        current_container.stdout != (image_name + "|running")
      changed_when: true

    - name: Jalankan container {{ container_name }} versi {{ app_version }}
      ansible.builtin.command: >
        docker run -d
        --name {{ container_name }}
        --restart unless-stopped
        --network {{ docker_network }}
        -p 127.0.0.1:{{ app_port }}:5000
        -e MYSQL_HOST=db
        -e MYSQL_PORT=3306
        -e MYSQL_DATABASE={{ db_name }}
        -e MYSQL_USER={{ vault_mysql_user }}
        -e MYSQL_PASSWORD={{ vault_mysql_password }}
        --label co.elastic.logs/enabled=true
        --label service.name={{ container_name }}
        --log-driver json-file
        --log-opt max-size=10m
        --log-opt max-file=3
        {{ image_name }}
      when: current_container.stdout != (image_name + "|running")
      changed_when: true

    - name: Tunggu endpoint /health pada port {{ app_port }} mengembalikan HTTP 200
      ansible.builtin.uri:
        url: "http://127.0.0.1:{{ app_port }}/health"
        status_code: 200
      register: health_check
      retries: 6
      delay: 5
      until: health_check.status == 200
      delegate_to: localhost
```
*(Catatan: saat dijalankan dari **container Jenkins** di Tahap 7, lewatkan `-e "health_url=http://nadi-staging-app:5000/health"` atau pakai `http://{{ container_name }}:5000/health` karena Jenkins memanggil lewat `nadi_net`, bukan `127.0.0.1`! Pada Tahap 7 kita sudah memverifikasi health check langsung di `Jenkinsfile`.)*

### G. VERIFIKASI
- `head -n 1 ansible/group_vars/all/vault.yml` → **`$ANSIBLE_VAULT;1.1;AES256`**.
- Run ke-2 `provision.yml` dan `deploy.yml` → **`changed=0  failed=0`**.
- `curl.exe http://localhost:5001/health` → HTTP `200` (staging).
- `curl.exe http://localhost:5002/health` → HTTP `200` (production).

### H. TROUBLESHOOTING
- **`UNPROTECTED PRIVATE KEY FILE`:** Gunakan salinan key di `~/.ssh/ansible_ed25519` dengan `chmod 600`.
- **`Permission denied (publickey)`:** Pastikan `secrets/ansible_ed25519.pub` ter-mount ke `/root/.ssh/authorized_keys` lalu restart target container.

### I. CHECKLIST
- [ ] `provision.yml` & `deploy.yml` terpisah dan idempotent.
- [ ] `group_vars/` & `host_vars/` memisahkan staging & production (`app_port`, `app_version`, `db_name`, `deploy_env`).
- [ ] Seluruh secret terenkripsi **Ansible Vault**.
- [ ] Merge PR `feature/ansible-vault` → `develop`.

---

## Tahap 7 — Continuous Deployment, Production Gate & Auto-Rollback *(Komponen d)*

### A. TUJUAN
Memperluas `Jenkinsfile` menjadi pipeline **CI/CD penuh**: Deploy Staging → Health Check `/health` (3× retry, jeda 30 detik) → **Production Gate** (manual input) → Deploy Production → **Automatic Rollback** jika deploy/health check gagal.

### B. PERSIAPAN
- Tahap 5 & 6 berhasil.
- Tambah 2 Credentials bertipe **Secret file** di Jenkins:
  1. ID: `ansible-vault-pass` → upload `secrets/vault_pass.txt`.
  2. ID: `ansible-ssh-key` → upload `secrets/ansible_ed25519`.
- *(Catatan penting: di `ansible/deploy.yml` task terakhir `delegate_to: localhost`, jika dijalankan dari Jenkins container ubah URL-nya menjadi `url: "{{ health_url | default('http://127.0.0.1:' ~ app_port ~ '/health') }}"` agar `Jenkinsfile` bisa mengirim `-e "health_url=http://nadi-staging-app:5000/health"`!)*

### C. LANGKAH PENGERJAAN
1. Buat branch **`feature/jenkins-cd-rollback`** dari `develop`.
2. Perbarui `ansible/deploy.yml` (dukung variabel `health_url`) dan ganti `Jenkinsfile` dengan versi lengkap di **Bagian F**.
3. Commit, push, PR → `develop`.
4. Uji **jalur sukses** (push → CI → Staging 200 → berhenti di Gate → klik **Approve & Deploy Production** → Prod 200).
5. Uji **jalur gagal** (uji Auto-Rollback saat health check production dibuat gagal → buktikan container kembali ke `PREV_IMAGE`).

### D. PERINTAH TERMINAL
> Lokasi: **Windows PowerShell** di `C:\Kuliah\Nadi\Nadi`.

```powershell
git checkout develop
git pull origin develop
git checkout -b feature/jenkins-cd-rollback

git add Jenkinsfile ansible/deploy.yml
git commit -m "feat(cd): extend Jenkinsfile with staging deploy, healthcheck, manual gate, prod deploy, and auto-rollback"
git push -u origin feature/jenkins-cd-rollback
```

### E. STRUKTUR FILE
File yang diperbarui: `Jenkinsfile` dan `ansible/deploy.yml`.

### F. KONFIGURASI KODE (`Jenkinsfile` Lengkap CI/CD)
```groovy
pipeline {
    agent any

    environment {
        APP_NAME          = 'nadi-app'
        VENV_DIR          = '.venv'
        SONAR_PROJECT_KEY = 'nadi-devsecops'
        STAGING_HEALTH    = 'http://nadi-staging-app:5000/health'
        PROD_HEALTH       = 'http://nadi-prod-app:5000/health'
        IMAGE_TAG         = "${env.BUILD_NUMBER}"
    }

    stages {
        stage('1. Checkout') {
            steps { checkout scm }
            post { failure { echo 'ERROR: Stage Checkout gagal.' } }
        }

        stage('2. Build') {
            steps {
                sh '''
                    python3 -m venv ${VENV_DIR}
                    . ${VENV_DIR}/bin/activate
                    pip install --upgrade pip
                    pip install -r app/requirements.txt
                    pip install -r requirements-test.txt
                    python -m compileall app/
                '''
            }
            post { failure { echo 'ERROR: Stage Build gagal.' } }
        }

        stage('3. Unit Test') {
            steps {
                sh '''
                    . ${VENV_DIR}/bin/activate
                    pytest --cov=app --cov-branch --cov-report=xml:coverage.xml --cov-report=term-missing --cov-fail-under=70
                '''
            }
            post { failure { echo 'ERROR: Stage Unit Test gagal atau coverage < 70%.' } }
        }

        stage('4. SAST - SonarQube') {
            steps {
                withSonarQubeEnv('SonarQubeServer') {
                    sh '''
                        sonar-scanner \
                          -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                          -Dsonar.sources=app \
                          -Dsonar.tests=tests \
                          -Dsonar.python.version=3.12 \
                          -Dsonar.python.coverage.reportPaths=coverage.xml
                    '''
                }
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
            post { failure { echo 'ERROR: Stage SAST gagal. Quality Gate tidak lulus.' } }
        }

        stage('5. Archive Artifact & Build Image') {
            steps {
                archiveArtifacts artifacts: 'app/**, docker/**, docker-compose.yml, coverage.xml', fingerprint: true
                sh "docker build --target runtime -t ${APP_NAME}:${IMAGE_TAG} -t ${APP_NAME}:prod -f docker/Dockerfile ."
            }
            post { failure { echo 'ERROR: Stage Archive / Build Image gagal.' } }
        }

        stage('6. Deploy Staging') {
            steps {
                withCredentials([
                    file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS'),
                    file(credentialsId: 'ansible-ssh-key', variable: 'SSH_KEY')
                ]) {
                    sh '''
                        cp "${SSH_KEY}" /tmp/ansible_key && chmod 600 /tmp/ansible_key
                        ANSIBLE_CONFIG=ansible/ansible.cfg ansible-playbook ansible/deploy.yml \
                          -i ansible/inventory/staging \
                          --private-key /tmp/ansible_key \
                          --vault-password-file "${VAULT_PASS}" \
                          -e "app_version=${IMAGE_TAG} health_url=${STAGING_HEALTH}"
                        rm -f /tmp/ansible_key
                    '''
                }
            }
            post { failure { echo 'ERROR: Deploy Staging via Ansible gagal.' } }
        }

        stage('7. Health Check Staging') {
            steps {
                sh '''
                    for i in 1 2 3; do
                        CODE=$(curl -s -o /dev/null -w "%{http_code}" "${STAGING_HEALTH}" || echo "000")
                        echo "Percobaan ${i}/3 -> HTTP ${CODE}"
                        if [ "${CODE}" = "200" ]; then exit 0; fi
                        if [ "${i}" -lt 3 ]; then sleep 30; fi
                    done
                    echo "ERROR: Staging tidak mengembalikan HTTP 200 setelah 3x percobaan."
                    exit 1
                '''
            }
            post { failure { echo 'ERROR: Health Check Staging gagal.' } }
        }

        stage('8. Production Gate') {
            steps {
                timeout(time: 30, unit: 'MINUTES') {
                    input message: "Deploy ${APP_NAME}:${IMAGE_TAG} ke PRODUCTION?",
                          ok: 'Approve & Deploy Production',
                          submitterParameter: 'APPROVER'
                }
            }
            post { failure { echo 'ERROR: Production Gate ditolak atau timeout.' } }
        }

        stage('9. Deploy Production & Auto-Rollback') {
            steps {
                script {
                    def prevImage = sh(
                        script: "docker inspect --format '{{.Config.Image}}' nadi-prod-app 2>/dev/null || echo 'none'",
                        returnStdout: true
                    ).trim()
                    env.PREV_IMAGE = prevImage

                    try {
                        withCredentials([
                            file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS'),
                            file(credentialsId: 'ansible-ssh-key', variable: 'SSH_KEY')
                        ]) {
                            sh '''
                                cp "${SSH_KEY}" /tmp/ansible_key && chmod 600 /tmp/ansible_key
                                ANSIBLE_CONFIG=ansible/ansible.cfg ansible-playbook ansible/deploy.yml \
                                  -i ansible/inventory/production \
                                  --private-key /tmp/ansible_key \
                                  --vault-password-file "${VAULT_PASS}" \
                                  -e "app_version=${IMAGE_TAG} health_url=${PROD_HEALTH}"
                                rm -f /tmp/ansible_key

                                for i in 1 2 3; do
                                    CODE=$(curl -s -o /dev/null -w "%{http_code}" "${PROD_HEALTH}" || echo "000")
                                    echo "Prod Health Check ${i}/3 -> HTTP ${CODE}"
                                    if [ "${CODE}" = "200" ]; then exit 0; fi
                                    if [ "${i}" -lt 3 ]; then sleep 30; fi
                                done
                                exit 1
                            '''
                        }
                    } catch (err) {
                        echo "PERINGATAN: Deploy/Health Check Production gagal! Memulai Automatic Rollback..."
                        if (env.PREV_IMAGE != 'none' && env.PREV_IMAGE.contains(':')) {
                            def prevTag = env.PREV_IMAGE.split(':')[-1]
                            withCredentials([
                                file(credentialsId: 'ansible-vault-pass', variable: 'VAULT_PASS'),
                                file(credentialsId: 'ansible-ssh-key', variable: 'SSH_KEY')
                            ]) {
                                sh """
                                    cp "\${SSH_KEY}" /tmp/ansible_key && chmod 600 /tmp/ansible_key
                                    ANSIBLE_CONFIG=ansible/ansible.cfg ansible-playbook ansible/deploy.yml \
                                      -i ansible/inventory/production \
                                      --private-key /tmp/ansible_key \
                                      --vault-password-file "\${VAULT_PASS}" \
                                      -e "app_version=${prevTag} health_url=${PROD_HEALTH}"
                                    rm -f /tmp/ansible_key
                                """
                            }
                            echo "ROLLBACK BERHASIL ke versi ${env.PREV_IMAGE}."
                        }
                        error("Deployment production gagal dan telah di-rollback: ${err.message}")
                    }
                }
            }
            post { failure { echo 'ERROR: Deploy Production gagal — rollback otomatis dieksekusi.' } }
        }
    }

    post {
        success {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[SUCCESS] Pipeline CI/CD ${JOB_NAME} #${BUILD_NUMBER} selesai sampai PRODUCTION\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
        failure {
            withCredentials([string(credentialsId: 'discord-webhook-url', variable: 'DISCORD_URL')]) {
                sh '''
                    curl -fsS -H "Content-Type: application/json" \
                      -d "{\\"content\\": \\"[FAILED] Pipeline CI/CD ${JOB_NAME} #${BUILD_NUMBER} GAGAL (cek rollback & console log)\\"}" \
                      "${DISCORD_URL}"
                '''
            }
        }
    }
}
```

### G. VERIFIKASI
- Screenshot Stage 7 (`Percobaan 1/3 -> HTTP 200`).
- Screenshot Stage 8 (`Production Gate` menunggu klik manual).
- Screenshot Stage 9 sukses (`http://localhost:5002/health` → 200).
- Screenshot **Auto-Rollback** (`Memulai Automatic Rollback...` → `ROLLBACK BERHASIL`).

### H. TROUBLESHOOTING
- **`Could not resolve host: nadi-staging-app`:** Pastikan container `nadi-staging-app` & `nadi-jenkins` sama-sama terhubung ke network `nadi_net`.
- **Gagal membaca `ansible-ssh-key`:** Pastikan bertipe **Secret file** di Jenkins Credentials.

### I. CHECKLIST
- [ ] `Deploy Staging` memakai `ansible-playbook deploy.yml -i inventory/staging`.
- [ ] `Health Check Staging` 3× retry jeda 30 detik.
- [ ] `Production Gate` manual input Jenkins.
- [ ] `Deploy Production` + **`Automatic Rollback`** teruji.
- [ ] Merge PR `feature/jenkins-cd-rollback` → `develop`.

---

## Tahap 8 — Integrasi End-to-End, Simulasi Kegagalan & Persiapan UAS

### 1. Uji Alur End-to-End (1× Push → Semua Berjalan!)
1. Pastikan seluruh stack berjalan dan tunnel `cloudflared` aktif.
2. Buat perubahan kecil di `app/` pada branch `feature/final-demo`, PR → Merge ke `develop`.
3. Tunjukkan urutan nyata: **GitHub Webhook → Jenkins CI → SonarQube → Staging Deploy & Health Check → Manual Gate → Prod Deploy → Metrik Grafana → Log Kibana**.

### 2. Skenario Demo Kegagalan Live
```powershell
docker compose stop db
# -> http://localhost:5000/health mengembalikan HTTP 503
# -> Prometheus /alerts menunjukkan alert FIRING setelah > 1 menit
# -> Notifikasi merah masuk ke Discord!
# -> Kibana menampilkan log error/warn!

docker compose start db
# -> Kembali HTTP 200 & notifikasi [RESOLVED] masuk ke Discord!
```

### 3. Checklist Final H-1 & Pengumpulan
- [ ] Repository GitHub **Public** paling lambat **H-1** sebelum presentasi.
- [ ] Cek ketentuan **nama repository** dengan dosen (prefiks kelompok bila diwajibkan).
- [ ] Minimal **5 commit bermakna per anggota** (bukan merge commit).
- [ ] **0 credential plaintext** di repo (`git grep -i "discord.com/api/webhooks"` harus kosong!).
- [ ] Semua perubahan final di-PR & di-merge dari `develop` ke **`main`**.
- [ ] **Laporan PDF** lengkap 7 bab: Cover, Pendahuluan + diagram, Implementasi (a–g) + kendala/solusi, Alur End-to-End, Analisis Keamanan SonarQube + **minimal 3 remediasi**, Kesimpulan, Lampiran (link GitHub + video demo opsional).
- [ ] **Slide presentasi** siap: Pembukaan (3m), Demo Live (12–15m), Pembahasan Teknis (5m), Tanya Jawab Individual (5–7m).
- [ ] Setelah UAS selesai, **hapus/reset Webhook Discord** lama jika sempat terlihat di screenshot latihan.
