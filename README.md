# Nadi | Flask + MySQL

Aplikasi pemantauan endpoint untuk tugas Dev App dan Unit Test Andi & Dzikra.
Panduan instalasi dan pengujian tersedia di **Panduan_Instalasi_Nadi_MySQL.pdf**.

## Mulai dari Windows

1. Buka Docker Desktop dan tunggu sampai mesinnya siap. Gunakan mode Linux containers.
2. Ekstrak ZIP. Buka folder **Nadi** yang berisi **compose.yaml** di VS Code.
3. Klik **Terminal > New Terminal**. Jalankan perintah berikut di PowerShell.

```powershell
docker compose up -d --build --wait
docker compose ps
```

4. Buka [dasbor Nadi](http://localhost:5000). Semua endpoint seharusnya menampilkan 200 OK.
   Saat pertama kali berjalan, Docker mengunduh image dan paket Python, lalu menyiapkan database.
   XAMPP, server MySQL lokal, instalasi Python di Windows, dan impor SQL manual tidak diperlukan.

## Endpoint wajib

| Metode | Alamat | Fungsi |
| --- | --- | --- |
| GET | [/](http://localhost:5000/) | Menampilkan dasbor. Sapaan Hello World! ada di Panduan. |
| GET | [/health](http://localhost:5000/health) | Membuka koneksi MySQL dan menjalankan `SELECT 1`. Hasil 200 jika berhasil atau 503 jika gagal. |
| GET | [/metrics](http://localhost:5000/metrics) | Menghasilkan data format teks Prometheus. Tetap mengembalikan 200 saat MySQL gagal. |

Nama endpoint di dasbor membuka alamat tersebut. **Detail** menampilkan respons terakhir.
**Riwayat** menyimpan maksimal 100 pemeriksaan di browser. Filter lalu unduh CSV sesuai kebutuhan.
Waktu aktif mengikuti umur proses Gunicorn. Durasi di dasbor termasuk perjalanan data ke browser.
Durasi di Prometheus diukur di server. Angka bisa berbeda.

## Menjalankan unit test

```powershell
docker compose --profile test run --rm --build test
```

Unit test memakai Flask test client dan simulasi PyMySQL. Docker membuat image pengujian
terpisah. Tidak perlu menyalakan layanan lain. Pytest akan gagal jika coverage kode Python
di folder `app/` kurang dari 70%. Hasil pengukuran mencakup baris dan cabang Python.
HTML, CSS, dan JavaScript berada di luar pengukuran ini.

Untuk menjalankan unit test langsung dari Windows dengan Python 3.12, gunakan alternatif berikut.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-test.txt
.\.venv\Scripts\python.exe -m pytest
```

## Menguji saat database terputus

Lakukan hanya pada salinan tugas di laptop sendiri. Perintah ini menghentikan layanan MySQL Nadi sebentar.

1. Jalankan `docker compose stop db`. Klik **Periksa sekarang** pada dasbor. Baris `/health` akan menampilkan 503. Cari `db_up 0.0` di halaman metrik.
2. Jalankan `docker compose start db`. Tunggu sampai MySQL siap, lalu klik **Periksa sekarang** lagi. Status kembali 200 dan `db_up 1.0`.

## Prometheus opsional

Metrik tersedia tanpa memasang server Prometheus. Untuk melihatnya dari server Prometheus juga, jalankan berikut.

```powershell
docker compose --profile monitoring up -d --wait
```

Buka [Targets](http://localhost:9090/targets) lalu periksa job `nadi` setelah satu interval pengambilan.
Contoh kueri di [Prometheus](http://localhost:9090) adalah `db_up`, `app_uptime_seconds`,
`sum(http_requests_total)` dan `sum(rate(http_requests_total[2m]))`. Metrik
`http_request_duration_seconds` bertipe histogram. Nilai counter diambil sebelum permintaan
`/metrics` saat ini selesai. Aset statis dikecualikan.

## Struktur dan konfigurasi

- `app/__init__.py` memuat tiga endpoint Flask, pemeriksaan database, dan instrumentasi Prometheus.
- `app/templates/` dan `app/static/` memuat halaman, JavaScript, CSS, ilustrasi, ikon, dan font lokal.
- `tests/test_app.py` berisi 12 unit test. Batas coverage ada di `pytest.ini`.
- `docker/Dockerfile` menggunakan tahap builder, test, dan runtime. Image runtime berjalan dengan pengguna non-root serta HEALTHCHECK ke /health.
- `docker/nginx.conf` meneruskan permintaan ke layanan app pada port 5000.
- `docker/prometheus.yml` mengatur pengambilan metrik dari nginx setiap 15 detik.
- `compose.yaml` menghubungkan Nginx, Flask/Gunicorn dan MySQL 8.4. Satu worker dengan empat thread digunakan agar metrik proses konsisten.
- `bukti/` berisi keluaran pytest dan uji integrasi HTTP langsung melalui Gunicorn dengan MySQL Community 5.7.29 lokal. Pengujian Docker Compose dan MySQL 8.4 perlu dilakukan di laptop dengan Docker Engine.

Akses web dibatasi ke komputer sendiri. Nginx memetakan port 5000 di host ke port 80 di container.
MySQL hanya memakai port internal 3306 dengan database dan pengguna `nadi`.
Basis data dibuat saat inisialisasi volume baru. Pemeriksaan `SELECT 1` tidak memerlukan tabel.

Kata sandi bawaan hanya untuk demonstrasi lokal. Untuk menetapkan kata sandi sendiri,
salin `.env.example` ke `.env` sebelum menjalankan MySQL pertama kali, lalu ganti
`MYSQL_PASSWORD` dan `MYSQL_ROOT_PASSWORD` dengan dua nilai unik. Jangan masukkan `.env` ke Git.
Mengubah file tersebut tidak otomatis mengubah kata sandi pada volume MySQL yang sudah ada.

## Kendala umum

- Jika port 5000 terpakai, jalankan `$env:WEB_PORT="5001"` di PowerShell, ulangi perintah mulai, lalu gunakan [port 5001](http://localhost:5001). Gunakan terminal yang sama.
- Jika Docker belum aktif, buka Docker Desktop. Jika Compose tidak menemukan konfigurasi, pastikan `Get-ChildItem compose.yaml` menampilkan file.
- Untuk membaca log, jalankan `docker compose logs --tail 50 db app nginx`.
- Hentikan seluruh layanan dengan `docker compose --profile monitoring down`. Data volume MySQL tetap tersimpan.

## Lisensi aset

Ikon berasal dari Lucide. Font Inter dan Plus Jakarta Sans disertakan untuk penggunaan lokal.
Teks lisensi ada di folder `app/static/`.
