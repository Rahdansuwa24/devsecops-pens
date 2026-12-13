# Laporan Praktikum Bab 8 — Hardening Container, Secrets, Trivy, dan Private Registry

> Disusun berdasarkan `cheatsheets/bab-08-cs.md` dan modul `bab-08.md` pada direktori kerja `~/docker-lab/bab-8`.

Cheatsheet ini mengikuti pola Bab 3–7. Setiap berkas yang perlu dibuat ditempatkan dalam **Kotak Script**. Perintah setup, validasi, pemindaian, pengujian negatif, distribusi image, dan cleanup ditempatkan dalam **Kotak Perintah** tersendiri.

> **Perbaikan keamanan terhadap draf awal.** Registry tidak dijalankan menggunakan HTTP anonim. Lab ini menggunakan TLS, autentikasi `htpasswd` bcrypt, dan port loopback. Trivy memindai arsip image sehingga container scanner tidak memerlukan mount `/var/run/docker.sock`.

> **Revisi November 2026.** (1) Network aplikasi dan registry tidak lagi `internal: true`, karena Docker tidak memasang port publish untuk container yang hanya terhubung ke network internal. (2) Secret dan aset registry dilindungi oleh direktori `0700`, sedangkan filenya `0444` dan di-bind-mount satu per satu, sehingga proses non-root dan proses tanpa capability DAC tetap dapat membacanya. (3) Health check membaca secret, bukan hanya memeriksa keberadaan file. (4) Push ke `localhost` tidak lagi dianggap bukti validasi TLS. (5) Negative test read-only, seccomp, swap, identitas image, dan pencarian nilai secret diperketat.

| Kotak | Nama file | Fungsi |
|---:|---|---|
| 1 | `.env.example` | Template identitas dan credential sintetis registry |
| 2 | `.gitignore` | Mencegah secret, private key, dan laporan lokal masuk Git |
| 3 | `.dockerignore` | Mengecilkan build context dan mencegah data sensitif masuk image |
| 4 | `app/requirements.txt` | Dependency Python yang dipin |
| 5 | `app/app.py` | Aplikasi Flask untuk pengujian hardening dan secret mount |
| 6 | `app/Dockerfile` | Multi-stage build dan user non-root |
| 7 | `secrets/app_secret.txt.example` | Contoh format secret tanpa nilai aktif |
| 8 | `compose.yaml` | Hardening runtime aplikasi dan registry TLS |
| 9 | `scripts/generate-registry-assets.sh` | Membuat sertifikat serta akun registry bcrypt |
| 10 | `scripts/scan-image.sh` | Scan image, konfigurasi, secret, SBOM, dan security gate |
| 11 | `scripts/push-registry.sh` | Push hanya setelah gate lulus dan verifikasi registry |
| 12 | `scripts/verify-hardening.sh` | Negative test terhadap identity, filesystem, capability, secret, dan registry |

## Arsitektur Ringkas

```mermaid
flowchart TD
    S["Source + Dockerfile"] -->|"build"| I["pens-web:1.0"]
    I -->|"save archive"| T["Trivy gate"]
    T -->|"PASS"| R["Registry TLS + auth"]
    I -->|"Compose hardening"| A["App non-root"]
    F["Secret file"] -->|"/run/secrets"| A
```

Image hanya dipromosikan ke registry apabila security gate menyatakan `PASS`. Hasil scan lengkap tetap harus ditriase karena severity scanner tidak otomatis sama dengan risiko aktual aplikasi.

## Kotak Perintah A — Menyiapkan Direktori Bab 8

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
```

Direktori `secrets/` dan `registry/` bermode `0700` sehingga akun lain di host tidak dapat menelusuri isinya. Mode file di dalamnya diatur pada Kotak Script 7 dan 9.

Struktur akhir:

```text
bab-8/
├── .env.example
├── .env
├── .gitignore
├── .dockerignore
├── compose.yaml
├── app/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── secrets/
│   ├── app_secret.txt.example
│   └── app_secret.txt
├── registry/
│   ├── auth/htpasswd
│   └── certs/
│       ├── domain.crt
│       └── domain.key
├── scripts/
│   ├── generate-registry-assets.sh
│   ├── scan-image.sh
│   ├── push-registry.sh
│   └── verify-hardening.sh
└── reports/
```

### Penjelasan Detail Kotak Perintah A
- **Fungsi dan Tujuan:** Menyiapkan hierarki direktori kerja terisolasi untuk Bab 8 agar kode aplikasi, secret, sertifikat/autentikasi registry, skrip otomasi, dan artefak laporan terpisah rapi.
- **Bedah Alur Perintah:**
  - `mkdir -p ...{app,secrets,registry/certs,registry/auth,scripts,reports}`: membuat seluruh struktur folder sekaligus tanpa gagal bila folder induk belum ada.
  - `chmod 700 secrets registry registry/certs registry/auth`: mengunci izin direktori sensitif hanya untuk pemilik (`rwx------`).
  - `touch reports/.gitkeep`: memastikan folder `reports/` tetap terlacak struktur kosongnya di Git meskipun seluruh isi laporannya diabaikan oleh `.gitignore`.
- **Analisis Keamanan & Prinsip DevSecOps:** Menerapkan *least privilege* pada level filesystem host sejak awal (*secure by default*). Membatasi direktori `0700` mencegah pengguna non-root lain di host melakukan *directory traversal* untuk membaca secret atau private key, sekaligus memisahkan *blast radius* antar bab praktikum.

## Kotak Script 1 — File `.env.example`

> **Nama file:** `.env.example`  
> **Lokasi:** `~/docker-lab/bab-8/.env.example`  
> **Buka editor:** `nano .env.example`

```dotenv
APP_IMAGE=pens-web:1.0
REGISTRY_HOST=localhost:5000
REGISTRY_USER=labpublisher
REGISTRY_PASSWORD=registrypass123
```

Aktifkan konfigurasi lokal:

```bash
cp .env.example .env
chmod 600 .env
```

Credential tersebut hanya untuk laptop lab. `.env` bukan secret manager dan nilainya tidak boleh digunakan pada lingkungan nyata.

### Penjelasan Detail Kotak Script 1
- **Fungsi dan Tujuan:** Menyediakan templat variabel lingkungan non-rahasia (atau nilai sintetis khusus lab) untuk menyuntikkan konfigurasi nama image dan kredensial registry ke Docker Compose serta skrip shell.
- **Bedah Parameter Konfigurasi:**
  - `APP_IMAGE=pens-web:1.0`: nama dan tag image aplikasi yang akan dibangun, dipindai, dan didistribusikan.
  - `REGISTRY_HOST=localhost:5000`: alamat registry lokal pada port loopback.
  - `REGISTRY_USER` & `REGISTRY_PASSWORD`: identitas dan kata sandi sintetis untuk autentikasi `htpasswd` registry lab.
  - `chmod 600 .env`: membatasi file `.env` aktif agar hanya dapat dibaca dan ditulis oleh pemiliknya di host.
- **Analisis Keamanan & Prinsip DevSecOps:** Memisahkan konfigurasi dari kode (*12-Factor App*). Dengan menyediakan `.env.example` yang aman untuk di-commit dan mengecualikan `.env` aktif dari Git, risiko kebocoran kredensial ke riwayat VCS (*secret sprawl*) dapat ditekan.

## Kotak Script 2 — File `.gitignore`

> **Nama file:** `.gitignore`  
> **Lokasi:** `~/docker-lab/bab-8/.gitignore`  
> **Buka editor:** `nano .gitignore`

```gitignore
.env
secrets/*.txt
!secrets/*.txt.example
registry/auth/*
registry/certs/*
reports/*
!reports/.gitkeep
*.tar
*.log
```

Private key TLS, password hash, secret aktif, arsip image, dan laporan scanner dapat memuat informasi sensitif sehingga tidak dimasukkan ke repository.

### Penjelasan Detail Kotak Script 2
- **Fungsi dan Tujuan:** Mencegah berkas sensitif, kredensial aktif, sertifikat, private key, arsip biner besar, dan laporan hasil pemindaian ikut tercatat ke dalam repositori Git.
- **Bedah Parameter Konfigurasi:**
  - `.env`, `secrets/*.txt`, `registry/auth/*`, `registry/certs/*`: mengecualikan seluruh kredensial aktif, hash bcrypt, dan kunci privat TLS.
  - `!secrets/*.txt.example` dan `!reports/.gitkeep`: negasi pengecualian agar file templat dan penanda direktori tetap dapat dilacak Git.
  - `reports/*`, `*.tar`, `*.log`: menjaga repositori tetap bersih dari artefak biner (`pens-web-1.0.tar`) dan log/laporan kerentanan yang dapat dimanfaatkan penyerang untuk *reconnaissance*.
- **Analisis Keamanan & Prinsip DevSecOps:** Kontrol preventif (*shift-left security*) pada siklus pengembangan untuk mencegah *hardcoded secret* dan kebocoran *security posture* (hasil scan CVE) ke repositori kode sumber.

## Kotak Script 3 — File `.dockerignore`

> **Nama file:** `.dockerignore`  
> **Lokasi:** `~/docker-lab/bab-8/.dockerignore`  
> **Buka editor:** `nano .dockerignore`

```dockerignore
.git
.gitignore
.env
secrets/
registry/
reports/
scripts/
compose.yaml
**/__pycache__/
**/*.py[cod]
**/*.log
**/*.tar
```

Karena build context pada Compose menggunakan root Bab 8, Dockerfile akan menyalin berkas aplikasi secara eksplisit dari `app/`. `.dockerignore` menjadi lapisan pencegahan tambahan agar secret tidak ikut terkirim ke builder.

### Penjelasan Detail Kotak Script 3
- **Fungsi dan Tujuan:** Menyaring direktori dan berkas yang tidak diperlukan agar tidak dikirim oleh Docker CLI ke Docker daemon (BuildKit) sebagai *build context*.
- **Bedah Parameter Konfigurasi:**
  - `.git`, `.env`, `secrets/`, `registry/`, `reports/`, `scripts/`, `compose.yaml`: memblokir seluruh aset sensitif, metadata VCS, dan konfigurasi orkestrasi dari *build context*.
  - `**/__pycache__/`, `**/*.py[cod]`, `**/*.log`, `**/*.tar`: mengecualikan artefak kompilasi lokal dan arsip besar.
- **Analisis Keamanan & Prinsip DevSecOps:** Menerapkan prinsip *minimal attack surface* dan *defense-in-depth* pada fase build. Meskipun `Dockerfile` hanya menyalin `app/requirements.txt` dan `app/app.py`, `.dockerignore` memastikan tidak ada kebocoran tidak sengaja bila instruksi `COPY` berubah di masa depan, sekaligus mempercepat build dan cache hit.

## Kotak Script 4 — File `app/requirements.txt`

> **Nama file:** `requirements.txt`  
> **Lokasi:** `~/docker-lab/bab-8/app/requirements.txt`  
> **Buka editor:** `nano app/requirements.txt`

```text
Flask==3.1.3
gunicorn==26.2.0
```

Versi dipin agar build lebih dapat direproduksi. Untuk pipeline produksi, gunakan lock file beserta hash paket dan proses pembaruan dependency terjadwal.

### Penjelasan Detail Kotak Script 4
- **Fungsi dan Tujuan:** Mendefinisikan daftar dependensi Python beserta versi pastinya (*pinned version*) untuk menjalankan aplikasi web Flask di atas server WSGI Gunicorn.
- **Bedah Parameter Konfigurasi:**
  - `Flask==3.1.3`: micro-framework web Python dengan versi terkunci.
  - `gunicorn==26.2.0`: WSGI HTTP server yang lebih tangguh untuk runtime container dibanding development server bawaan Flask.
- **Analisis Keamanan & Prinsip DevSecOps:** *Version pinning* mendukung *reproducible build* dan integritas rantai pasok perangkat lunak (*supply chain security*). Mengunci versi mencegah perubahan tak terduga saat build ulang, meski pada lingkungan produksi perlu ditingkatkan lagi dengan hash verification (`--require-hashes`).

## Kotak Script 5 — File `app/app.py`

> **Nama file:** `app.py`  
> **Lokasi:** `~/docker-lab/bab-8/app/app.py`  
> **Buka editor:** `nano app/app.py`

```python
import os
from pathlib import Path

from flask import Flask, jsonify


app = Flask(__name__)
SECRET_PATH = Path("/run/secrets/app_secret")
MIN_SECRET_BYTES = 32


def secret_ready() -> bool:
    """Secret siap bila dapat dibaca UID aplikasi dan cukup panjang."""
    try:
        return len(SECRET_PATH.read_bytes().strip()) >= MIN_SECRET_BYTES
    except OSError:
        return False


@app.get("/")
def index():
    return jsonify(
        service="pens-web",
        status="running",
        uid=os.getuid(),
        gid=os.getgid(),
        secret_ready=secret_ready(),
    )


@app.get("/health")
def health():
    if not secret_ready():
        return jsonify(status="degraded", reason="secret_unavailable"), 503
    return jsonify(status="ok"), 200
```

Aplikasi membaca secret untuk memastikan nilainya benar-benar tersedia bagi UID aplikasi, tetapi tidak pernah mengembalikan atau mencatat nilainya. Pemeriksaan `is_file()` saja tidak cukup: file dapat ada di `/run/secrets` tetapi tidak dapat dibaca karena mode file di host. Logging secret, hash secret, atau sebagian token tetap dapat memperluas informasi yang tersedia bagi penyerang.

### Penjelasan Detail Kotak Script 5
- **Fungsi dan Tujuan:** Aplikasi web minimal untuk memverifikasi secara langsung dari sisi aplikasi bahwa proses berjalan sebagai non-root UID/GID dan mampu membaca secret yang di-mount ke `/run/secrets/app_secret`.
- **Bedah Alur Kode:**
  - `SECRET_PATH = Path("/run/secrets/app_secret")` dan `MIN_SECRET_BYTES = 32`: menentukan lokasi mount secret Compose dan panjang minimum byte yang valid.
  - `secret_ready()`: mencoba membaca isi file (`read_bytes().strip()`) dan menangkap `OSError` (misal *PermissionError* jika mode file salah). Mengembalikan boolean tanpa pernah mencetak isi secret.
  - `GET /`: mengembalikan identitas `uid` (`os.getuid()`), `gid` (`os.getgid()`), dan status `secret_ready`.
  - `GET /health`: mengembalikan HTTP `200` bila secret siap dibaca, atau HTTP `503` (`degraded`) bila gagal.
- **Analisis Keamanan & Prinsip DevSecOps:** Menerapkan prinsip *fail-secure* dan *zero secret exposure*. Aplikasi tidak mengekspos secret lewat response API maupun log, dan memvalidasi keterbacaan aktual (bukan sekadar keberadaan path) agar kegagalan izin file segera terdeteksi oleh mekanisme *healthcheck*.

## Kotak Script 6 — File `app/Dockerfile`

> **Nama file:** `Dockerfile`  
> **Lokasi:** `~/docker-lab/bab-8/app/Dockerfile`  
> **Buka editor:** `nano app/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1

FROM python:3.11.18-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /build

COPY app/requirements.txt ./requirements.txt

RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt


FROM python:3.11.18-slim AS runtime

ARG APP_UID=10001
ARG APP_GID=10001

ENV PATH="/opt/venv/bin:${PATH}" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN groupadd --gid "${APP_GID}" appgroup \
    && useradd \
        --uid "${APP_UID}" \
        --gid "${APP_GID}" \
        --no-create-home \
        --shell /usr/sbin/nologin \
        appuser

WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app/app.py ./app.py

USER 10001:10001

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
    CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:8080", "--workers=2", "--threads=2", "--worker-tmp-dir=/tmp", "--access-logfile=-", "--error-logfile=-", "app:app"]
```

Multi-stage build memisahkan tahap pemasangan dependency dari runtime. User numerik mengurangi ambiguitas pemetaan akun, tetapi base image dan dependency tetap harus dipindai serta diperbarui.

Tag versi patch, misalnya `3.11.18-slim`, berhenti dibangun ulang setelah rilis patch berikutnya. Sebelum kelas, verifikasi rilis patch Python 3.11 terbaru, catat digest base image, dan perbarui kedua baris `FROM` bila perlu. Tanpa langkah ini, security gate dapat berstatus `BLOCKED` karena paket OS pada image lama, dan `docker compose build --pull` tidak mengubah hasilnya.

### Penjelasan Detail Kotak Script 6
- **Fungsi dan Tujuan:** Membangun image container `pens-web:1.0` yang ramping dan terhardening menggunakan *multi-stage build* serta berjalan dengan user non-root numerik.
- **Bedah Parameter Konfigurasi:**
  - `FROM python:3.11.18-slim AS builder` & `AS runtime`: memisahkan tahap instalasi `pip`/venv di `builder` dari image `runtime` akhir.
  - `PYTHONDONTWRITEBYTECODE=1` & `PYTHONUNBUFFERED=1`: mencegah pembuatan file `.pyc` (penting karena rootfs runtime nanti *read-only*) dan memastikan log langsung keluar ke stdout/stderr.
  - `groupadd` & `useradd` dengan UID/GID `10001`, `--no-create-home`, `--shell /usr/sbin/nologin`: membuat akun non-root tanpa shell interaktif.
  - `COPY --chown=10001:10001` & `USER 10001:10001`: menetapkan kepemilikan file dan user eksekusi numerik.
  - `HEALTHCHECK`: memeriksa endpoint `/health` secara berkala menggunakan library standar Python.
  - `CMD ["gunicorn", ..., "--worker-tmp-dir=/tmp", ...]`: mengarahkan file sementara worker Gunicorn ke `/tmp` agar kompatibel dengan `read_only: true`.
- **Analisis Keamanan & Prinsip DevSecOps:** Mengurangi *attack surface* (ukuran image kecil, tanpa build tool di runtime) dan menerapkan *least privilege* (UID > 10000 menghindari tabrakan dengan user sistem host, tidak ada shell login, dan kompatibel dengan root filesystem *read-only*).

## Kotak Script 7 — File `secrets/app_secret.txt.example`

> **Nama file:** `app_secret.txt.example`  
> **Lokasi:** `~/docker-lab/bab-8/secrets/app_secret.txt.example`  
> **Buka editor:** `nano secrets/app_secret.txt.example`

```text
GANTI_DENGAN_NILAI_ACAK_KHUSUS_LAB
```

Jangan menyalin nilai contoh sebagai secret aktif. Buat nilai acak:

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
```

Compose tanpa Swarm memasang secret berbasis file sebagai bind mount. Atribut `uid`, `gid`, dan `mode` pada service tidak diterapkan untuk sumber berupa file, sehingga mode file di host terbawa apa adanya ke `/run/secrets`. Mode `0600` milik akun host membuat UID 10001 di container tidak dapat membaca secret. Karena itu, file dibuat `0444` agar terbaca di container, sedangkan perlindungan terhadap akun lain di host diberikan oleh direktori induk `secrets/` bermode `0700`. Pendekatan ini sesuai untuk laptop lab satu pengguna; akun root host tetap dapat membaca secret.

### Penjelasan Detail Kotak Script 7
- **Fungsi dan Tujuan:** Menyediakan templat placeholder untuk file secret aplikasi serta instruksi pembangkitan nilai acak kriptografis.
- **Bedah Parameter & Alur:**
  - `openssl rand -hex 32`: menghasilkan 32 byte acak (64 karakter hex) yang aman secara kriptografis, memenuhi syarat `MIN_SECRET_BYTES = 32`.
  - `chmod 444 secrets/app_secret.txt`: memberikan izin *read-only* agar UID `10001` di dalam container dapat membacanya melalui bind mount Compose.
  - `chmod 700 secrets`: melindungi direktori induk agar akun non-root lain di host tetap tidak dapat mengakses file `0444` di dalamnya.
- **Analisis Keamanan & Prinsip DevSecOps:** Menunjukkan pemahaman mendalam tentang interaksi *POSIX file permissions* dan *Docker Compose bind-mount secrets*. Nilai acak dibangkitkan secara lokal dan tidak pernah dimasukkan ke Git.

## Kotak Script 8 — File `compose.yaml`

> **Nama file:** `compose.yaml`  
> **Lokasi:** `~/docker-lab/bab-8/compose.yaml`  
> **Buka editor:** `nano compose.yaml`  
> **Petunjuk:** gunakan spasi, bukan tab.

```yaml
services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
    image: ${APP_IMAGE}
    user: "10001:10001"
    init: true
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m,mode=1777
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    pids_limit: 100
    cpus: 0.50
    mem_limit: 256m
    memswap_limit: 256m
    secrets:
      - app_secret
    ports:
      - "127.0.0.1:8088:8080"
    networks:
      - app-net
    healthcheck:
      test:
        - CMD
        - python
        - -c
        - "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8080/health', timeout=2)"
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 5s
    restart: unless-stopped

  registry:
    image: registry:3.1.1
    environment:
      REGISTRY_HTTP_ADDR: 0.0.0.0:5000
      REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
      REGISTRY_HTTP_TLS_KEY: /certs/domain.key
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: DevSecOps Registry
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "false"
      OTEL_TRACES_EXPORTER: none
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - registry-data:/var/lib/registry
      - ./registry/certs/domain.crt:/certs/domain.crt:ro
      - ./registry/certs/domain.key:/certs/domain.key:ro
      - ./registry/auth/htpasswd:/auth/htpasswd:ro
    networks:
      - registry-net
    restart: unless-stopped

  trivy:
    image: aquasec/trivy:0.74.0
    profiles:
      - tools
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=64m
    volumes:
      - .:/workspace:ro
      - trivy-cache:/root/.cache
    security_opt:
      - no-new-privileges:true

secrets:
  app_secret:
    file: ./secrets/app_secret.txt

volumes:
  registry-data:
  trivy-cache:

networks:
  # Jangan memakai internal: true di sini. Docker tidak memasang port publish
  # untuk container yang hanya terhubung ke network internal.
  app-net: {}
  registry-net: {}
```

`cap_drop: ALL`, filesystem read-only, `no-new-privileges`, batas PID, CPU, memory, dan swap memperkecil blast radius. Kontrol tersebut harus diuji terhadap fungsi aplikasi; hardening yang membuat fungsi sah gagal bukan konfigurasi yang selesai.

Aplikasi dan registry tetap berada pada network terpisah sehingga keduanya tidak dapat saling menjangkau. Karena network tidak internal, keduanya memiliki akses jaringan keluar; port publish tetap hanya diikat ke `127.0.0.1`. Pembatasan egress memerlukan kontrol host atau platform dan dicatat sebagai residual risk.

Aset registry dipasang per file, bukan per direktori. Proses registry berjalan tanpa capability `DAC_OVERRIDE` sehingga tidak dapat menelusuri direktori host bermode `0700` milik akun lain; bind mount per file tidak memerlukan penelusuran tersebut. Konsekuensinya, penggantian file saat rotasi baru terlihat setelah container registry dibuat ulang.

### Penjelasan Detail Kotak Script 8
- **Fungsi dan Tujuan:** Mendefinisikan topologi layanan Compose (`app`, `registry`, `trivy`) lengkap dengan *runtime hardening*, isolasi jaringan, manajemen secret, dan batasan resource.
- **Bedah Parameter Konfigurasi:**
  - `user: "10001:10001"` & `init: true`: memastikan proses berjalan non-root dan menangani sinyal/reaping zombie process dengan PID 1 init.
  - `read_only: true` + `tmpfs: /tmp:rw,noexec,nosuid,size=64m,mode=1777`: mengunci rootfs agar imutabel dan hanya menyediakan `/tmp` di RAM tanpa izin eksekusi (`noexec`) atau SUID (`nosuid`).
  - `cap_drop: [ALL]` & `security_opt: [no-new-privileges:true]`: mencabut seluruh Linux capabilities dan mencegah eskalasi privilege via setuid/setgid.
  - `pids_limit: 100`, `cpus: 0.50`, `mem_limit: 256m`, `memswap_limit: 256m`: mencegah *fork bomb* dan *resource exhaustion* (swap efektif dinonaktifkan karena `memswap_limit == mem_limit`).
  - `ports: ["127.0.0.1:8088:8080"]` & `127.0.0.1:5000:5000`: mengikat port hanya pada antarmuka loopback agar tidak terekspos ke jaringan eksternal.
  - `registry`: mengaktifkan TLS (`domain.crt`, `domain.key`), autentikasi `htpasswd`, menonaktifkan penghapusan tag (`REGISTRY_STORAGE_DELETE_ENABLED: "false"`), dan me-mount aset per file secara `:ro`.
  - `trivy`: ditempatkan dalam `profiles: ["tools"]`, me-mount workspace secara `:ro` tanpa akses `/var/run/docker.sock`.
  - `networks`: memisahkan `app-net` dan `registry-net` (tanpa `internal: true` agar port publish tetap terpasang).
- **Analisis Keamanan & Prinsip DevSecOps:** Implementasi nyata *Defense-in-Depth* dan *Infrastructure-as-Code (IaC) Security*. Setiap layanan hanya mendapat hak, jaringan, dan resource minimum yang dibutuhkan (*blast radius containment*).

## Kotak Script 9 — File `scripts/generate-registry-assets.sh`

> **Nama file:** `generate-registry-assets.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/generate-registry-assets.sh`  
> **Buka editor:** `nano scripts/generate-registry-assets.sh`  
> **Tujuan:** membuat sertifikat self-signed dengan SAN `localhost` dan akun registry menggunakan bcrypt.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

command -v openssl >/dev/null || {
    echo "[FAIL] OpenSSL tidak tersedia." >&2
    exit 1
}

mkdir -p registry/certs registry/auth
umask 077

if [[ -e registry/certs/domain.key || -e registry/auth/htpasswd ]]; then
    echo "[FAIL] Aset registry sudah ada; rotasi harus dilakukan secara sadar." >&2
    exit 1
fi

openssl req \
    -newkey rsa:3072 \
    -nodes \
    -sha256 \
    -x509 \
    -days 365 \
    -keyout registry/certs/domain.key \
    -out registry/certs/domain.crt \
    -subj "/CN=localhost/O=DevSecOps Lab" \
    -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" \
    -addext "extendedKeyUsage=serverAuth"

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker run --rm -i \
        --entrypoint htpasswd \
        httpd:2.4-alpine \
        -Bni "$REGISTRY_USER" \
    > registry/auth/htpasswd

grep -qF "${REGISTRY_USER}:\$2y\$" registry/auth/htpasswd || {
    echo "[FAIL] htpasswd tidak berisi hash bcrypt untuk $REGISTRY_USER." >&2
    exit 1
}

# Direktori 0700 menutup akses akun lain di host. File 0444 diperlukan karena
# registry berjalan tanpa capability DAC dan tidak dapat membaca file 0600
# milik akun host.
chmod 700 registry registry/certs registry/auth
chmod 644 registry/certs/domain.crt
chmod 444 registry/certs/domain.key registry/auth/htpasswd

echo "[PASS] Sertifikat dan htpasswd berhasil dibuat."
echo "[INFO] Sertifikat berlaku 365 hari untuk localhost."
```

Sertifikat self-signed hanya untuk pembelajaran. Produksi harus memakai nama DNS nyata, CA yang dipercaya, prosedur rotasi, dan perlindungan private key yang sesuai.

### Penjelasan Detail Kotak Script 9
- **Fungsi dan Tujuan:** Mengotomasi pembuatan sertifikat TLS *self-signed* (`RSA 3072-bit`, `SHA-256`) dan berkas autentikasi `htpasswd` berformat `bcrypt` untuk private registry.
- **Bedah Alur Perintah:**
  - `set -Eeuo pipefail` & `umask 077`: mode ketat Bash dan memastikan file baru dibuat dengan izin ketat secara default.
  - Guard eksistensi file: menolak menimpa `domain.key` atau `htpasswd` yang sudah ada agar rotasi aset tidak terjadi secara tidak sengaja.
  - `openssl req ... -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"`: membuat sertifikat X.509 dengan ekstensi SAN modern yang diwajibkan klien HTTP/TLS masa kini.
  - `docker run --rm -i --entrypoint htpasswd httpd:2.4-alpine -Bni`: menjalankan utilitas `htpasswd` secara ephemeral untuk menghasilkan hash bcrypt (`$2y$`) sambil membaca password dari stdin (`-i`) agar tidak muncul di daftar proses (`ps`).
  - `chmod 700` direktori, `644` untuk `domain.crt`, dan `444` untuk `domain.key` & `htpasswd`.
- **Analisis Keamanan & Prinsip DevSecOps:** Menghindari transmisi kredensial lewat argumen CLI, memakai algoritma hashing modern (`bcrypt` alih-alih MD5/SHA1), serta menerapkan keamanan transport (TLS) dan autentikasi sejak di lingkungan lab.

## Kotak Script 10 — File `scripts/scan-image.sh`

> **Nama file:** `scan-image.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/scan-image.sh`  
> **Buka editor:** `nano scripts/scan-image.sh`  
> **Tujuan:** menghasilkan laporan lengkap, SBOM CycloneDX, scan konfigurasi, serta gate untuk temuan HIGH/CRITICAL yang sudah memiliki perbaikan.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${APP_IMAGE:?APP_IMAGE belum diatur}"

mkdir -p reports
archive_name="pens-web-1.0.tar"

# Identitas image yang dipindai; push-registry.sh menolak image dengan ID lain.
docker image inspect "$APP_IMAGE" --format '{{.Id}}' > reports/scanned-image-id.txt
docker image save --output "reports/$archive_name" "$APP_IMAGE"

run_trivy() {
    docker compose --profile tools run --rm --no-deps trivy "$@"
}

run_trivy --version > reports/trivy-version.txt

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln,secret \
    --image-config-scanners misconfig,secret \
    --format json \
    > reports/trivy-image.json

run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --format cyclonedx \
    > reports/pens-web-1.0.cdx.json

# Trivy memeriksa Dockerfile, tetapi tidak memiliki pemeriksaan bawaan untuk
# Docker Compose. Konfigurasi Compose diuji melalui verify-hardening.sh.
run_trivy config \
    --severity MEDIUM,HIGH,CRITICAL \
    /workspace/app \
    > reports/trivy-config.txt

run_trivy fs \
    --scanners secret \
    /workspace/app \
    > reports/trivy-secret.txt

set +e
run_trivy image \
    --input "/workspace/reports/$archive_name" \
    --scanners vuln \
    --severity HIGH,CRITICAL \
    --ignore-unfixed \
    --exit-code 1 \
    > reports/trivy-gate.txt
gate_status=$?
set -e

if [[ "$gate_status" -eq 0 ]]; then
    printf 'PASS\n' > reports/gate-status.txt
    echo "[PASS] Security gate lulus."
else
    printf 'BLOCKED\n' > reports/gate-status.txt
    echo "[BLOCKED] Temuan HIGH/CRITICAL yang dapat diperbaiki terdeteksi." >&2
    echo "[INFO] Tinjau reports/trivy-gate.txt dan perbarui image." >&2
    exit 1
fi

sha256sum \
    reports/scanned-image-id.txt \
    reports/trivy-version.txt \
    reports/trivy-image.json \
    reports/pens-web-1.0.cdx.json \
    reports/trivy-config.txt \
    reports/trivy-secret.txt \
    reports/trivy-gate.txt \
    > reports/SHA256SUMS

echo "[PASS] Laporan, SBOM, dan checksum berhasil dibuat."
```

`--ignore-unfixed` hanya digunakan pada keputusan gate agar lab tidak berhenti pada temuan yang belum mempunyai perbaikan. Temuan tanpa perbaikan tetap tercatat pada `trivy-image.json` dan tetap membutuhkan triage, mitigasi, atau penerimaan risiko yang terdokumentasi.

Image yang dibangun lokal belum memiliki `RepoDigests` sebelum di-push. Karena itu, identitas image yang dipindai dicatat sebagai image ID (`.Id`). Registry digest baru tersedia setelah push dan dicatat oleh `push-registry.sh`.

Trivy sendiri juga merupakan dependency rantai pasok. Pada Maret 2026, image `aquasec/trivy` versi 0.69.4, 0.69.5, dan 0.69.6 serta tag `latest` pada periode tertentu diketahui memuat malware. Gunakan versi yang dipin, catat digest image scanner setelah diverifikasi, dan jangan memasang Docker socket ke container scanner.

### Penjelasan Detail Kotak Script 10
- **Fungsi dan Tujuan:** Menjalankan pemindaian keamanan komprehensif terhadap image `pens-web:1.0` dan direktori `app/`, menghasilkan SBOM CycloneDX, menegakkan *security gate*, serta mencatat integritas seluruh artefak laporan.
- **Bedah Alur Perintah:**
  - `docker image inspect ... '{{.Id}}'` & `docker image save`: mengunci identitas unik image yang dipindai dan mengekspornya ke arsip `.tar` agar Trivy tidak perlu mengakses `/var/run/docker.sock`.
  - `run_trivy image --scanners vuln,secret --image-config-scanners misconfig,secret --format json`: menghasilkan laporan lengkap kerentanan, secret, dan miskonfigurasi image.
  - `run_trivy image --format cyclonedx`: menghasilkan *Software Bill of Materials (SBOM)* berstandar CycloneDX.
  - `run_trivy config` & `run_trivy fs --scanners secret`: memeriksa miskonfigurasi IaC (`Dockerfile`) dan kebocoran secret pada source `app/`.
  - `run_trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1`: mengevaluasi *security gate*; menulis `PASS` atau `BLOCKED` ke `reports/gate-status.txt`.
  - `sha256sum ... > reports/SHA256SUMS`: menghasilkan checksum kriptografis seluruh bukti scan untuk menjamin integritas audit.
- **Analisis Keamanan & Prinsip DevSecOps:** Menjalankan *Automated Security Gate*, *Supply Chain Transparency (SBOM)*, dan *Non-Repudiation / Auditability* (checksum SHA-256 + penguncian versi scanner akibat insiden kompromi rantai pasok Trivy 2026). Pemindaian via arsip `.tar` menghilangkan kebutuhan akses root-equivalent Docker socket pada container scanner.

## Kotak Script 11 — File `scripts/push-registry.sh`

> **Nama file:** `push-registry.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/push-registry.sh`  
> **Buka editor:** `nano scripts/push-registry.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

if [[ ! -f .env ]]; then
    echo "[FAIL] File .env tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

: "${APP_IMAGE:?APP_IMAGE belum diatur}"
: "${REGISTRY_HOST:?REGISTRY_HOST belum diatur}"
: "${REGISTRY_USER:?REGISTRY_USER belum diatur}"
: "${REGISTRY_PASSWORD:?REGISTRY_PASSWORD belum diatur}"

if [[ ! -f reports/gate-status.txt ]] \
    || [[ "$(< reports/gate-status.txt)" != "PASS" ]]; then
    echo "[BLOCKED] Image belum lulus security gate." >&2
    exit 1
fi

scanned_id="$(< reports/scanned-image-id.txt)"
current_id="$(docker image inspect "$APP_IMAGE" --format '{{.Id}}')"
if [[ "$current_id" != "$scanned_id" ]]; then
    echo "[BLOCKED] Image berubah sejak dipindai. Jalankan ulang scan-image.sh." >&2
    exit 1
fi

# Password dikirim melalui stdin agar tidak terlihat pada daftar proses.
registry_get() {
    printf 'user = "%s:%s"\n' "$REGISTRY_USER" "$REGISTRY_PASSWORD" \
        | curl --config - \
            --fail --silent --show-error \
            --cacert registry/certs/domain.crt \
            "https://$REGISTRY_HOST$1"
}

# Credential login dihapus walaupun script berhenti di tengah jalan.
trap 'docker logout "$REGISTRY_HOST" >/dev/null 2>&1 || true' EXIT

printf '%s\n' "$REGISTRY_PASSWORD" \
    | docker login "$REGISTRY_HOST" \
        --username "$REGISTRY_USER" \
        --password-stdin

remote_image="$REGISTRY_HOST/pens-web:1.0"

docker tag "$APP_IMAGE" "$remote_image"
docker push "$remote_image"

# Hapus tag registry lokal agar pull benar-benar mengambil manifest dari registry.
docker image rm "$remote_image" >/dev/null
docker pull "$remote_image"

pulled_id="$(docker image inspect "$remote_image" --format '{{.Id}}')"
if [[ "$pulled_id" != "$scanned_id" ]]; then
    echo "[FAIL] Image hasil pull berbeda dari image yang dipindai." >&2
    exit 1
fi

registry_get /v2/_catalog | tee reports/registry-catalog.json
registry_get /v2/pens-web/tags/list | tee reports/registry-tags.json

docker image inspect "$remote_image" \
    --format '{{json .RepoDigests}}' \
    | tee reports/registry-digests.json

echo "[PASS] Push, pull, identitas image, katalog, tag, dan digest telah diverifikasi."
```

Tanpa credential helper, `docker login` menyimpan credential pada `~/.docker/config.json`; `trap` memastikan credential tersebut dihapus ketika script selesai atau gagal. Format `user = "..."` pada konfigurasi curl tidak mendukung tanda kutip ganda di dalam password, sehingga password lab hanya memakai huruf, angka, dan tanda hubung.

### Penjelasan Detail Kotak Script 11
- **Fungsi dan Tujuan:** Mendistribusikan image ke private registry hanya jika *security gate* berstatus `PASS` dan identitas image belum berubah sejak dipindai, lalu memverifikasi integritas hasil *pull* serta mencatat katalog, tag, dan digest.
- **Bedah Alur Perintah:**
  - Pengecekan `reports/gate-status.txt == "PASS"` dan kecocokan `current_id == scanned_id`: mencegah *TOCTOU (Time-of-Check to Time-of-Use)* di mana image di-build ulang diam-diam setelah scan.
  - `trap 'docker logout ...' EXIT`: menjamin kredensial tidak tertinggal di `~/.docker/config.json` meski skrip gagal di tengah jalan.
  - `docker login --password-stdin` & `curl --config -`: mengirim kredensial via stdin agar aman dari intipan `ps aux`.
  - `docker image rm "$remote_image"` sebelum `docker pull`: memaksa Docker mengambil ulang manifest dan layer dari registry, lalu membandingkan `pulled_id` dengan `scanned_id`.
  - `registry_get /v2/_catalog` & `/v2/pens-web/tags/list` + `RepoDigests`: menyimpan bukti distribusi ke `reports/`.
- **Analisis Keamanan & Prinsip DevSecOps:** Menegakkan *Policy Enforcement Gate* sebelum promosi artefak, menjaga *artifact integrity* melalui verifikasi Image ID/digest, dan mempraktikkan *credential hygiene* otomatis.

## Kotak Script 12 — File `scripts/verify-hardening.sh`

> **Nama file:** `verify-hardening.sh`  
> **Lokasi:** `~/docker-lab/bab-8/scripts/verify-hardening.sh`  
> **Buka editor:** `nano scripts/verify-hardening.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

pass_count=0

pass() {
    echo "[PASS] $1"
    pass_count=$((pass_count + 1))
}

fail() {
    echo "[FAIL] $1" >&2
    exit 1
}

uid="$(docker compose exec -T app id -u)"
[[ "$uid" == "10001" ]] \
    && pass "Proses aplikasi berjalan sebagai UID 10001." \
    || fail "UID aplikasi adalah $uid."

# /app/app.py dimiliki UID 10001. Penulisan hanya ditolak bila rootfs read-only,
# sehingga uji ini membedakan read_only dari sekadar permission file.
ro_error="$(docker compose exec -T app sh -c 'touch /app/app.py 2>&1' || true)"
if [[ "$ro_error" == *"Read-only file system"* ]]; then
    pass "Penulisan ke filesystem root ditolak karena rootfs read-only."
else
    fail "Rootfs tidak read-only: ${ro_error:-penulisan berhasil}"
fi

docker compose exec -T app sh -c 'touch /tmp/allowed-write && rm /tmp/allowed-write' \
    && pass "tmpfs /tmp dapat digunakan aplikasi." \
    || fail "tmpfs /tmp tidak dapat digunakan."

cap_eff="$(
    docker compose exec -T app sh -c \
        "awk '/CapEff/ {print \$2}' /proc/1/status"
)"
[[ "$cap_eff" == "0000000000000000" ]] \
    && pass "Seluruh Linux capability efektif telah dihapus." \
    || fail "Capability efektif masih tersedia: $cap_eff"

no_new_privs="$(
    docker compose exec -T app sh -c \
        "awk '/NoNewPrivs/ {print \$2}' /proc/1/status"
)"
[[ "$no_new_privs" == "1" ]] \
    && pass "NoNewPrivs aktif." \
    || fail "NoNewPrivs tidak aktif."

seccomp_mode="$(
    docker compose exec -T app sh -c \
        "awk '/^Seccomp:/ {print \$2}' /proc/1/status"
)"
[[ "$seccomp_mode" == "2" ]] \
    && pass "Profil seccomp aktif (mode filter)." \
    || fail "Seccomp tidak aktif: mode $seccomp_mode."

docker compose exec -T app test -r /run/secrets/app_secret \
    && pass "Secret dapat dibaca UID aplikasi." \
    || fail "Secret tidak dapat dibaca UID aplikasi; periksa mode file di host."

if docker compose exec -T app env | grep -q '^APP_SECRET='; then
    fail "Secret ditemukan sebagai environment variable."
else
    pass "Secret tidak diekspos sebagai APP_SECRET."
fi

docker compose exec -T app test ! -S /var/run/docker.sock \
    && pass "Docker socket tidak tersedia di container aplikasi." \
    || fail "Docker socket terpasang ke container aplikasi."

container_id="$(docker compose ps -q app)"
read -r memory memory_swap nano_cpus pids readonly_root <<<"$(
    docker inspect "$container_id" \
        --format '{{.HostConfig.Memory}} {{.HostConfig.MemorySwap}} {{.HostConfig.NanoCpus}} {{.HostConfig.PidsLimit}} {{.HostConfig.ReadonlyRootfs}}'
)"

if (( memory > 0 && memory_swap == memory && nano_cpus > 0 && pids > 0 )) \
    && [[ "$readonly_root" == "true" ]]; then
    pass "Limit memory, swap, CPU, PID, dan read-only rootfs aktif."
else
    fail "Runtime limit tidak lengkap."
fi

app_ready="false"
for attempt in {1..30}; do
    if curl --fail --silent --show-error \
        http://127.0.0.1:8088/health >/dev/null 2>&1; then
        app_ready="true"
        break
    fi
    sleep 2
done

[[ "$app_ready" == "true" ]] \
    && pass "Health endpoint aplikasi merespons sukses." \
    || fail "Health endpoint aplikasi gagal."

unauth_code=""
for attempt in {1..30}; do
    unauth_code="$(
        curl --silent \
            --output /dev/null \
            --write-out '%{http_code}' \
            --cacert registry/certs/domain.crt \
            https://localhost:5000/v2/ \
            || true
    )"
    [[ "$unauth_code" == "401" ]] && break
    sleep 2
done
[[ "$unauth_code" == "401" ]] \
    && pass "Registry menolak akses anonim dengan HTTP 401." \
    || fail "Registry memberi status anonim $unauth_code."

# Klien tanpa CA lab harus menolak sertifikat self-signed (curl exit 60).
tls_rc=0
curl --silent --output /dev/null https://localhost:5000/v2/ || tls_rc=$?
[[ "$tls_rc" -eq 60 ]] \
    && pass "Klien tanpa CA lab menolak sertifikat registry." \
    || fail "Validasi sertifikat tidak berjalan sesuai harapan (curl exit $tls_rc)."

echo "[PASS] Total kontrol terverifikasi: $pass_count"
```

Pemeriksaan pada `/proc/1/status` membaca proses init container karena `init: true`. Proses aplikasi mewarisi user, capability, `NoNewPrivs`, dan seccomp yang sama; nilai `uid` pada response aplikasi menjadi evidence pelengkap.

### Penjelasan Detail Kotak Script 12
- **Fungsi dan Tujuan:** Menjalankan serangkaian *negative test* dan inspeksi runtime otomatis untuk membuktikan bahwa seluruh kontrol hardening di `compose.yaml` dan `registry` benar-benar aktif dan efektif.
- **Bedah Alur Pengujian:**
  1. `id -u == 10001`: memastikan proses tidak berjalan sebagai root.
  2. `touch /app/app.py`: menguji *read-only rootfs* pada file yang secara kepemilikan sebenarnya milik UID `10001`, sehingga penolakan (`Read-only file system`) murni membuktikan flag `read_only: true`.
  3. `touch /tmp/allowed-write && rm ...`: memastikan `tmpfs` `/tmp` tetap berfungsi untuk kebutuhan runtime sah.
  4. `awk` pada `/proc/1/status`: memverifikasi `CapEff == 0000000000000000`, `NoNewPrivs == 1`, dan `Seccomp == 2` (filter mode).
  5. `test -r /run/secrets/app_secret`, `env | grep -q '^APP_SECRET='`, dan `test ! -S /var/run/docker.sock`: menguji injeksi secret aman tanpa env var dan ketiadaan Docker socket.
  6. `docker inspect`: memvalidasi limit memori, swap (`memory_swap == memory`), CPU, PID, dan `ReadonlyRootfs`.
  7. Uji endpoint `/health` (HTTP 200), akses anonim `/v2/` (HTTP 401), dan akses HTTPS tanpa `--cacert` (harus gagal dengan exit code `60`).
- **Analisis Keamanan & Prinsip DevSecOps:** *Continuous Verification / Security Testing as Code*. Kontrol keamanan tidak cukup hanya dideklarasikan di YAML; ia harus diuji dengan skenario negatif (*fail-closed testing*) agar tidak ada regresi atau *configuration drift*.

## Kotak Perintah B — Izin Eksekusi dan Validasi Statis

```bash
chmod +x scripts/*.sh

bash -n scripts/generate-registry-assets.sh
bash -n scripts/scan-image.sh
bash -n scripts/push-registry.sh
bash -n scripts/verify-hardening.sh

python3 -m py_compile app/app.py
docker compose config --quiet
```

**Bukti Eksekusi:**

![Izin Eksekusi dan Validasi Statis](images/izin_eksekusi_dan_validasi_statis.png)

*Penjelasan Output:* Seluruh perintah `chmod +x`, `bash -n`, `py_compile`, dan `docker compose config --quiet` selesai tanpa pesan galat (exit code `0`), menandakan tidak ada kesalahan sintaks pada skrip maupun konfigurasi.

*Makna Output:* Seluruh artefak IaC dan otomasi valid secara statis sehingga aman untuk dieksekusi ke tahap pembuatan secret dan container tanpa risiko kegagalan akibat salah sintaks.

Validasi struktur Dockerfile dan Compose dengan Trivy dilakukan kembali setelah image dibangun karena database pemeriksaan Trivy dapat berubah.

### Penjelasan Detail Kotak Perintah B
- **Fungsi dan Tujuan:** Memberikan izin eksekusi pada skrip Bash dan melakukan validasi sintaks statis (*static syntax check*) sebelum ada container yang dibangun atau dijalankan.
- **Bedah Alur Perintah:**
  - `chmod +x scripts/*.sh`: menandai seluruh skrip di `scripts/` agar dapat dieksekusi langsung.
  - `bash -n <file>`: mem-parsing skrip shell tanpa mengeksekusinya untuk mendeteksi kesalahan sintaks.
  - `python3 -m py_compile app/app.py`: mengompilasi kode Python menjadi bytecode guna memastikan tidak ada *syntax error*.
  - `docker compose config --quiet`: memvalidasi skema YAML `compose.yaml` dan interpolasi variabel `.env` tanpa mencetak output bila valid.
- **Analisis Keamanan & Prinsip DevSecOps:** *Fail-fast* dan *shift-left validation* untuk menghindari eksekusi setengah jalan pada skrip otomasi yang berpotensi meninggalkan aset dalam kondisi tidak konsisten.

## Kotak Perintah C — Membuat Secret, Sertifikat, dan Akun Registry

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
```

**Bukti Eksekusi Pembuatan Secret, Sertifikat, dan Akun Registry:**

![Pembuatan Secret dan Aset Registry 1](images/secret_certificate_registry_1.png)

![Pembuatan Secret dan Aset Registry 2](images/secret_certificate_registry_2.png)

*Penjelasan Output:* Secret acak `app_secret.txt` berhasil dibuat, lalu `generate-registry-assets.sh` menarik `httpd:2.4-alpine` dan menghasilkan sertifikat serta `htpasswd` bcrypt (`[PASS]`, berlaku 365 hari untuk `localhost`).

*Makna Output:* Aset kriptografis dan kredensial registry terbentuk dengan standar modern (entropy tinggi dan hash bcrypt) tanpa meninggalkan plaintext password di skrip maupun argumen proses.

Periksa mode akhir:

```bash
stat -c '%a %n' secrets secrets/app_secret.txt \
  registry registry/certs registry/auth \
  registry/certs/domain.crt registry/certs/domain.key registry/auth/htpasswd
```

**Bukti Verifikasi Mode File:**

![Verifikasi Mode File Aset Registry dan Secret](images/secret_certificate_registry_verif.png)

*Penjelasan Output:* Seluruh direktori induk (`secrets`, `registry`, `registry/certs`, `registry/auth`) bermode `700`, `domain.crt` bermode `644`, dan file sensitif (`app_secret.txt`, `domain.key`, `htpasswd`) bermode `444`.

*Makna Output:* Akun lain di host terblokir oleh izin direktori `700`, sementara proses non-root/tanpa capability `DAC_OVERRIDE` di dalam container tetap dapat membaca file sensitif (`444`) melalui bind mount per file.

Hasil yang diharapkan: direktori `700`, `domain.crt` `644`, serta `app_secret.txt`, `domain.key`, dan `htpasswd` `444`.

Periksa SAN dan masa berlaku sertifikat:

```bash
openssl x509 \
  -in registry/certs/domain.crt \
  -noout \
  -subject \
  -issuer \
  -dates \
  -ext subjectAltName
```

**Bukti Verifikasi SAN dan Masa Berlaku Sertifikat:**

![Verifikasi SAN dan Masa Berlaku Sertifikat](images/secret_certificate_registry_SAN.png)

*Penjelasan Output:* Sertifikat self-signed (`CN=localhost, O=DevSecOps Lab`) berlaku 1 tahun (`Dec 1 2026`–`Dec 1 2027 GMT`) dengan SAN `DNS:localhost, IP Address:127.0.0.1`.

*Makna Output:* Identitas sertifikat cocok dengan alamat registry loopback (`localhost` / `127.0.0.1`) sehingga klien HTTPS modern (`curl`) dapat memvalidasi kesesuaian hostname saat menggunakan CA lab.

### Penjelasan Detail Kotak Perintah C
- **Fungsi dan Tujuan:** Membangkitkan seluruh aset kriptografis dan rahasia runtime (secret aplikasi, pasangan kunci/sertifikat TLS registry, serta akun `htpasswd`) lalu memverifikasi izin dan atribut sertifikatnya.
- **Bedah Alur Perintah:**
  - `openssl rand -hex 32 > secrets/app_secret.txt`: membuat secret acak 64 karakter hex.
  - `chmod 444 secrets/app_secret.txt`: agar terbaca oleh UID `10001` di container sambil tetap terlindungi oleh folder `secrets/` bermode `700`.
  - `./scripts/generate-registry-assets.sh`: mengeksekusi pembangkitan sertifikat & `htpasswd`.
  - `stat -c '%a %n' ...`: mengaudit mode oktal izin seluruh berkas dan direktori sensitif.
  - `openssl x509 ... -ext subjectAltName`: memastikan CN, masa berlaku, dan SAN (`DNS:localhost, IP:127.0.0.1`) sudah benar.
- **Analisis Keamanan & Prinsip DevSecOps:** Menjamin prinsip *least privilege* pada penyimpanan kunci dan secret di host serta memastikan identitas kriptografis TLS valid sebelum layanan dijalankan.

## Kotak Perintah D — Memahami Validasi TLS pada Docker Engine

Docker Engine memperlakukan registry pada `127.0.0.0/8` dan `::1/128` sebagai insecure secara default. Untuk registry insecure, Engine tetap mencoba HTTPS tetapi mengabaikan kesalahan sertifikat. Periksa konfigurasi efektif:

```bash
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

**Bukti Eksekusi:**

![Validasi TLS Docker Engine](images/validasi_tls.png)

*Penjelasan Output:* Output `["::1/128","127.0.0.0/8"]` membuktikan Docker Engine menganggap loopback sebagai *insecure registry*, sehingga validasi TLS harus dibuktikan lewat `curl` pada langkah F.

*Makna Output:* Keberhasilan `docker push`/`pull` ke `localhost:5000` tidak boleh dijadikan bukti trust chain TLS; pembuktian validasi sertifikat wajib dilakukan terpisah menggunakan klien yang memeriksa CA (`curl`).

Bila keluaran memuat `127.0.0.0/8`, push dan pull ke `localhost:5000` **bukan** bukti bahwa Docker memvalidasi sertifikat registry. Pada lab ini, validasi TLS dibuktikan dengan dua uji klien: `curl --cacert registry/certs/domain.crt` berhasil, dan `curl` tanpa CA lab gagal dengan exit code 60. Kedua uji dijalankan oleh `verify-hardening.sh`. Karena itu, lab ini tidak memerlukan penyalinan CA ke trust store Docker maupun restart daemon.

Untuk registry dengan nama DNS nyata, misalnya `registry.lab.example:5000`, Engine memvalidasi sertifikat. CA ditempatkan pada `/etc/docker/certs.d/<host:port>/ca.crt` untuk Engine native, atau `~/.config/docker/certs.d/<host:port>/ca.crt` untuk Engine rootless. Untuk Docker Desktop, ikuti panduan sertifikat Docker Desktop sesuai sistem operasi. Restart daemon menghentikan atau memengaruhi container lain; lakukan secara terencana.

### Penjelasan Detail Kotak Perintah D
- **Fungsi dan Tujuan:** Memeriksa konfigurasi *Insecure Registry CIDRs* pada Docker daemon untuk memahami perilaku validasi sertifikat TLS pada alamat loopback.
- **Bedah Alur Perintah:**
  - `docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'`: membaca konfigurasi efektif daemon Docker terkait rentang IP yang dikecualikan dari penolakan sertifikat tak tepercaya.
- **Analisis Keamanan & Prinsip DevSecOps:** Menghindari *false sense of security*. Praktisi DevSecOps harus memahami batas mekanisme validasi alatnya; keberhasilan `docker push` ke `localhost:5000` tidak membuktikan trust chain TLS berfungsi, sehingga pembuktian dipindahkan ke uji `curl` eksplisit dengan dan tanpa `--cacert`.

## Kotak Perintah E — Build dan Menjalankan Runtime yang Diperkeras

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
```

**Bukti Build dan Status Service:**

![Build Project dan Status Container](images/build_project.png)

*Penjelasan Output:* Image `pens-web:1.0` selesai dibangun, lalu `app` dan `registry` berjalan pada port loopback (`127.0.0.1:8088` dan `127.0.0.1:5000`) dengan status `bab-8-app-1` `Up (healthy)`.

*Makna Output:* Konfigurasi hardening di Dockerfile dan Compose (multi-stage, non-root, read-only, cap_drop, serta jaringan terpisah) tidak mengganggu fungsi layanan dan healthcheck berjalan normal.

Verifikasi response aplikasi:

```bash
curl --fail --silent --show-error \
  http://127.0.0.1:8088/ \
  | python3 -m json.tool
```

**Bukti Verifikasi Response Aplikasi:**

![Validasi Response Aplikasi](images/build_project_validasi.png)

*Penjelasan Output:* Endpoint `/` mengembalikan `uid: 10001`, `gid: 10001`, `secret_ready: true`, dan `status: "running"`.

*Makna Output:* Proses aplikasi terbukti berjalan sebagai user non-root (UID/GID `10001`) dan berhasil membaca secret runtime dari `/run/secrets/app_secret` tanpa mengekspos nilainya.

Output harus menunjukkan `uid` dan `gid` bernilai `10001`, serta `secret_ready` bernilai `true`. Bila `secret_ready` bernilai `false`, periksa mode `secrets/app_secret.txt` pada Kotak Perintah C sebelum mengubah konfigurasi lain.

### Penjelasan Detail Kotak Perintah E
- **Fungsi dan Tujuan:** Membangun image `pens-web:1.0` dengan menarik pembaruan base image terbaru, menjalankan layanan `app` dan `registry` di latar belakang, serta memverifikasi status kesehatan dan identitas runtime aplikasi.
- **Bedah Alur Perintah:**
  - `docker compose build --pull app`: memaksa Docker memeriksa dan menarik base image `python:3.11.18-slim` terbaru sebelum build.
  - `docker compose up -d app registry`: menyalakan dua layanan utama sesuai seluruh batasan hardening di `compose.yaml`.
  - `docker compose ps`: memastikan status container `Up` dan `healthy`.
  - `curl ... http://127.0.0.1:8088/ | python3 -m json.tool`: memverifikasi secara fungsional bahwa UID/GID adalah `10001` dan `secret_ready` bernilai `true`.
- **Analisis Keamanan & Prinsip DevSecOps:** Memastikan pembaruan base image diterapkan saat build (`--pull`) dan membuktikan bahwa hardening runtime tidak merusak fungsi bisnis dasar aplikasi.

## Kotak Perintah F — Menjalankan Negative Test Hardening

```bash
./scripts/verify-hardening.sh
```

**Bukti Eksekusi Negative Test Hardening:**

![Negative Test Hardening](images/negative_test_hardening.png)

*Penjelasan Output:* Seluruh 13 kontrol hardening di `verify-hardening.sh` berstatus `[PASS]`, dan file inspeksi JSON berhasil diekspor ke `reports/`.

*Makna Output:* Seluruh batas isolasi (rootfs read-only, zero capabilities, seccomp, NoNewPrivs, batas resource, tanpa Docker socket, serta penolakan TLS tanpa CA) terbukti aktif dan efektif menahan skenario pelanggaran.

Periksa konfigurasi runtime efektif sebagai evidence tambahan:

```bash
docker inspect "$(docker compose ps -q app)" \
  --format '{{json .HostConfig}}' \
  > reports/app-hostconfig.json

docker image inspect pens-web:1.0 \
  --format '{{json .Config}}' \
  > reports/app-image-config.json
```

**Bukti Output Konfigurasi Runtime & Image Efektif:**

![Output Inspect Konfigurasi Runtime dan Image](images/negative_test_hardening_output.png)

*Penjelasan Output:* `app-image-config.json` mengonfirmasi `User: "10001:10001"` dan `Healthcheck`, sedangkan `app-hostconfig.json` mengonfirmasi `CapDrop: ["ALL"]`, `ReadonlyRootfs: true`, `no-new-privileges:true`, `Tmpfs /tmp`, `Memory: 268435456`, dan `NanoCpus: 500000000`.

*Makna Output:* Menjadi bukti audit objektif (*ground truth*) langsung dari Docker daemon bahwa deklarasi hardening di `compose.yaml` dan `Dockerfile` benar-benar diterapkan pada runtime container.

### Penjelasan Detail Kotak Perintah F
- **Fungsi dan Tujuan:** Menjalankan pengujian negatif otomatis dan mengekspor konfigurasi runtime serta konfigurasi image efektif sebagai bukti audit JSON.
- **Bedah Alur Perintah:**
  - `./scripts/verify-hardening.sh`: mengeksekusi 12+ pemeriksaan kontrol keamanan (UID, read-only rootfs, tmpfs, CapEff, NoNewPrivs, Seccomp, secret, socket, limits, health, auth 401, TLS exit 60).
  - `docker inspect ... '{{json .HostConfig}}' > reports/app-hostconfig.json`: menyimpan bukti parameter kernel/runtime efektif container yang berjalan.
  - `docker image inspect ... '{{json .Config}}' > reports/app-image-config.json`: menyimpan bukti metadata konfigurasi image (User, Env, ExposedPorts, Healthcheck).
- **Analisis Keamanan & Prinsip DevSecOps:** *Evidence-based Security Verification*. Bukti diambil langsung dari state efektif Docker daemon (`docker inspect`), bukan sekadar asumsi dari isi `compose.yaml`.

## Kotak Perintah G — Trivy, SBOM, dan Security Gate

```bash
./scripts/scan-image.sh
```

Periksa status gate dan checksum:

```bash
cat reports/gate-status.txt
cat reports/trivy-version.txt
cat reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

**Bukti Eksekusi Trivy, SBOM, dan Security Gate:**

![Trivy SBOM dan Security Gate](images/trivy_sbom.png)

*Penjelasan Output:* Trivy v0.74.0 memindai image `sha256:deed05...` dan menghentikan proses dengan status `BLOCKED` karena terdeteksi temuan `HIGH` yang memiliki perbaikan (sehingga `SHA256SUMS` belum dibuat).

*Makna Output:* *Security gate* berfungsi sesuai rancangan (*fail-closed*): image yang masih memiliki CVE `HIGH`/`CRITICAL` *fixable* otomatis ditolak untuk dipromosikan ke tahap distribusi sebelum paket OS/dependensinya diperbarui.

Jika gate berstatus `BLOCKED`, jangan mengubah status secara manual. Perbarui base image atau dependency, bangun ulang image, dokumentasikan triage, lalu ulangi pemindaian.

### Penjelasan Detail Kotak Perintah G
- **Fungsi dan Tujuan:** Menjalankan pipeline pemindaian Trivy (kerentanan, secret, miskonfigurasi, SBOM) dan memverifikasi hasil keputusan *security gate* beserta keutuhan berkas laporan.
- **Bedah Alur Perintah:**
  - `./scripts/scan-image.sh`: menjalankan seluruh tahapan scan dan menghasilkan `gate-status.txt` serta `SHA256SUMS`.
  - `cat reports/gate-status.txt ...`: menampilkan status kelulusan (`PASS`/`BLOCKED`), versi Trivy yang digunakan, dan Image ID yang dikunci.
  - `sha256sum --check reports/SHA256SUMS`: memverifikasi bahwa seluruh berkas laporan tidak dimodifikasi atau korup setelah dibuat.
- **Analisis Keamanan & Prinsip DevSecOps:** Menegakkan *Policy-as-Code Gate* dan *Tamper-evident Reporting*. Jika `BLOCKED`, siklus harus kembali ke perbaikan base image/dependensi (Langkah E), bukan memanipulasi status laporan.

## Kotak Perintah H — Menguji dan Mengisi Private Registry

Sebelum login, buktikan bahwa endpoint anonim ditolak:

```bash
curl --silent \
  --output /dev/null \
  --write-out 'HTTP %{http_code}\n' \
  --cacert registry/certs/domain.crt \
  https://localhost:5000/v2/
```

Hasil yang diharapkan adalah `HTTP 401`. Setelah gate lulus:

```bash
./scripts/push-registry.sh
```

**Bukti Eksekusi Uji Akses Anonim (HTTP 401) dan Push Registry:**

![Uji dan Mengisi Private Registry](images/uji_dan_mengisi_registry.png)

*Penjelasan Output:* Akses anonim ke `/v2/` ditolak dengan `HTTP 401`, dan `push-registry.sh` menolak push (`[BLOCKED]`) karena image belum lulus security gate.

*Makna Output:* Membuktikan dua kontrol sekaligus: private registry tidak mengizinkan akses tanpa autentikasi, dan skrip distribusi menegakkan *policy enforcement* dengan menolak mengunggah image yang gagal gate.

Registry API tetap memakai path `/v2/` karena Distribution Registry 3 mempertahankan kompatibilitas Docker Registry HTTP API V2.

### Penjelasan Detail Kotak Perintah H
- **Fungsi dan Tujuan:** Memverifikasi penolakan akses anonim pada private registry, lalu mendistribusikan image yang telah lulus gate dan memvalidasi konsistensi manifest hasil pull.
- **Bedah Alur Perintah:**
  - `curl ... https://localhost:5000/v2/`: membuktikan endpoint API registry merespons `HTTP 401 Unauthorized` saat diakses tanpa kredensial.
  - `./scripts/push-registry.sh`: melakukan login, tag, push, hapus tag lokal, pull ulang, verifikasi ID identik, dan mencatat katalog/tag/digest.
- **Analisis Keamanan & Prinsip DevSecOps:** Menutup celah *unauthenticated registry* dan menjamin *artifact provenance/integrity* antara artefak yang dipindai di CI/lokal dengan artefak yang tersimpan di registry distribusi.

## Kotak Perintah I — Membuktikan Secret Tidak Masuk Image

Cari nilai secret aktif pada history dan filesystem image. Nilai dibaca dari file dan dikirim melalui stdin sehingga tidak muncul pada argumen perintah:

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt

if grep -qF -f secrets/app_secret.txt reports/docker-history.txt; then
  echo "[FAIL] Nilai secret ditemukan pada history image."
else
  echo "[PASS] Nilai secret tidak ditemukan pada history image."
fi

docker run --rm -i \
  --network none \
  --entrypoint sh \
  pens-web:1.0 \
  -c 'read -r s
      if grep -rqsF -- "$s" /app /opt /etc /usr/local; then
        echo "[FAIL] Nilai secret ditemukan pada filesystem image."; exit 1
      fi
      echo "[PASS] Nilai secret tidak ditemukan pada filesystem image."' \
  < secrets/app_secret.txt
```

**Bukti Eksekusi Verifikasi Secret Tidak Masuk Image:**

![Membuktikan Secret Tidak Masuk Image](images/membuktikan_secret_tidak_masuk_image.png)

*Penjelasan Output:* Kedua pengujian mengembalikan `[PASS]`, membuktikan nilai secret aktif tidak ditemukan pada history maupun filesystem image `pens-web:1.0`.

*Makna Output:* Menjamin secret tidak pernah ikut ter-bake ke dalam layer build maupun direktori statis image, sehingga aman didistribusikan ke registry tanpa membocorkan kredensial runtime.

PASS membuktikan nilai secret aktif tidak tertanam pada history image maupun direktori aplikasi, dependency, dan konfigurasi. Uji ini tidak mencakup file yang tidak dapat dibaca UID 10001 dan belum membuktikan seluruh riwayat build bebas secret; laporan secret scanner dan audit build context tetap diperlukan.

### Penjelasan Detail Kotak Perintah I
- **Fungsi dan Tujuan:** Membuktikan secara empiris bahwa nilai secret aktif (`secrets/app_secret.txt`) tidak bocor ke dalam layer history maupun filesystem statis image `pens-web:1.0`.
- **Bedah Alur Perintah:**
  - `docker history --no-trunc ... > reports/docker-history.txt`: mengekspor seluruh perintah build tanpa pemotongan teks, lalu diperiksa dengan `grep -qF -f`.
  - `docker run --rm -i --network none --entrypoint sh pens-web:1.0 ... < secrets/app_secret.txt`: menjalankan container terisolasi tanpa jaringan, membaca secret via stdin (`read -r s`), dan memindai direktori `/app`, `/opt`, `/etc`, `/usr/local`.
- **Analisis Keamanan & Prinsip DevSecOps:** Verifikasi akhir terhadap aturan emas container security: *never bake secrets into images*. Pengiriman nilai lewat stdin dan penggunaan `--network none` menjaga agar proses verifikasi itu sendiri tidak membocorkan secret ke log proses atau jaringan.

## Kotak Perintah J — Cleanup

Menghentikan service tanpa menghapus registry:

```bash
docker compose --profile tools down --remove-orphans
```

Menghapus container, network, registry, dan cache Trivy:

```bash
docker compose --profile tools down --volumes --remove-orphans
```

Perintah kedua menghapus artefak pada volume registry. Laporan di direktori `reports/` tetap berada pada host, tetapi dapat memuat informasi keamanan dan harus dilindungi.

Apabila sertifikat lab tidak lagi digunakan, hapus CA dari trust store Docker sesuai platform dan restart Docker secara terencana.

### Penjelasan Detail Kotak Perintah J
- **Fungsi dan Tujuan:** Membersihkan lingkungan laboratorium setelah praktikum selesai, baik secara non-destruktif (mempertahankan volume registry dan cache Trivy) maupun destruktif (menghapus seluruh volume).
- **Bedah Alur Perintah:**
  - `docker compose --profile tools down --remove-orphans`: menghentikan dan menghapus container serta network (termasuk layanan berprofil `tools` seperti Trivy).
  - Tambahan `--volumes`: turut menghapus `registry-data` dan `trivy-cache`.
- **Analisis Keamanan & Prinsip DevSecOps:** *Environment hygiene* dan pencegahan konflik port (`8088`, `5000`) untuk praktikum berikutnya, sambil mengingatkan agar artefak sensitif (`reports/`, `domain.key`, `htpasswd`) tetap diamankan atau dihapus bila tidak lagi diperlukan.

## Tabel Verifikasi PASS/FAIL

| No. | Kontrol | Evidence yang sahih | PASS | FAIL |
|---:|---|---|---|---|
| 1 | User non-root | `id -u` dan response aplikasi | UID `10001` | UID `0`/tidak sesuai |
| 2 | Read-only rootfs | Negative test `touch /app/app.py` pada file milik UID 10001 | Galat `Read-only file system` | Berhasil menulis atau galat lain |
| 3 | Writable path terkontrol | File sementara pada `/tmp` | Berhasil dan dapat dihapus | Aplikasi tidak dapat memakai `/tmp` |
| 4 | Capability | `CapEff` pada `/proc/1/status` | Seluruh bit nol | Masih ada capability |
| 5 | Privilege escalation | `NoNewPrivs` | Nilai `1` | Nilai `0` |
| 6 | Seccomp | `Seccomp` pada `/proc/1/status` | Nilai `2` | Nilai `0` |
| 7 | Secret injection | `test -r` dan `secret_ready` | Terbaca UID 10001; tidak ada `APP_SECRET` | Tidak terbaca, hilang, atau berada di env |
| 8 | Docker socket | Pemeriksaan socket | Tidak tersedia | Socket terpasang |
| 9 | Resource limit | `docker inspect` | Memory, CPU, PID terbatas; swap sama dengan memory | Salah satu tidak dibatasi |
| 10 | Healthcheck | `docker compose ps` dan `/health` | `healthy`, HTTP 200 | `unhealthy`/non-200 |
| 11 | Scan lengkap | Laporan JSON, konfigurasi, secret, SBOM, versi Trivy | Artefak ada dan checksum valid | Laporan hilang/tidak konsisten |
| 12 | Security gate | `gate-status.txt` dan `scanned-image-id.txt` | `PASS`; image ID sama saat push | `BLOCKED` atau image berubah |
| 13 | TLS registry | `curl` dengan dan tanpa CA lab | Dengan CA berhasil; tanpa CA exit 60 | Tanpa CA berhasil atau dengan CA gagal |
| 14 | Authentication | Request `/v2/` anonim | HTTP 401 | HTTP 200 anonim |
| 15 | Distribusi | Push, pull, image ID, katalog, dan digest | Image hasil pull identik dengan image yang dipindai | Push/pull/query gagal atau ID berbeda |
| 16 | Secret tidak tertanam | Kotak Perintah I | Nilai tidak ditemukan | Nilai ditemukan |

## Troubleshooting dan Analisis Hasil

| Gejala | Diagnosis yang mungkin | Pemeriksaan | Tindakan korektif |
|---|---|---|---|
| Build gagal saat memasang dependency | Tag base image, jaringan, atau versi paket tidak tersedia | Log BuildKit; PyPI; tag image | Verifikasi versi resmi, jaringan, dan bangun ulang tanpa memasukkan secret |
| `curl 127.0.0.1:8088` atau push ke `localhost:5000` gagal walaupun container `Up` | Service hanya terhubung ke network `internal: true` sehingga port tidak dipasang | `docker compose config`; `docker port <container>` | Hubungkan service yang dipublikasikan ke network non-internal |
| Aplikasi `unhealthy` | Secret belum dibuat, tidak terbaca UID 10001, atau `/tmp` tidak dapat ditulis | `docker compose logs app`; `stat -c '%a' secrets/app_secret.txt`; inspect health | Buat secret dengan mode `0444` di direktori `0700`, verifikasi tmpfs, dan uji endpoint dari dalam container |
| `permission denied` pada aplikasi | User non-root membutuhkan direktori tulis yang belum disediakan | Log aplikasi; `id`; mount efektif | Tambahkan tmpfs/volume pada jalur paling sempit; jangan mengubah container menjadi root |
| Trivy tidak menemukan image | Image belum dibangun atau nama berbeda | `docker image ls`; `.env` | Bangun image dan verifikasi `APP_IMAGE` |
| Gate berubah tanpa perubahan image | Database vulnerability Trivy diperbarui | Simpan versi Trivy, waktu, digest, dan laporan | Lakukan triage ulang; image yang sama dapat memperoleh temuan baru |
| Trivy kehabisan waktu saat pertama kali | Database scanner sedang diunduh | Log Trivy; konektivitas registry database | Ulangi setelah cache tersedia; jangan memakai database usang tanpa mencatatnya |
| Registry gagal startup dengan `permission denied` | `domain.key` atau `htpasswd` bermode `0600`, atau direktori dipasang alih-alih file | `docker compose logs registry`; `stat -c '%a %n' registry/*/*` | Gunakan mode `0444` di direktori `0700` dan bind mount per file |
| Registry gagal startup karena konfigurasi | `htpasswd` bukan bcrypt atau TLS salah | `docker compose logs registry` | Buat ulang aset secara sadar dan periksa path mount |
| `curl --cacert` gagal `SSL certificate problem` | Path CA salah atau SAN tidak memuat `localhost` | `openssl x509 -noout -ext subjectAltName` | Perbaiki path atau buat ulang sertifikat; Docker Engine sendiri mengabaikan galat sertifikat untuk `localhost` |
| Push ditolak karena image berubah | Image dibangun ulang setelah dipindai | `docker image inspect --format '{{.Id}}'`; `reports/scanned-image-id.txt` | Jalankan ulang `scan-image.sh` sebelum push |
| Registry memberi HTTP 200 tanpa login | Autentikasi tidak termuat | Log registry; environment efektif; file htpasswd | Hentikan registry dan perbaiki `REGISTRY_AUTH*`; jangan lanjutkan push |
| Push ditolak script | Gate belum `PASS` | `reports/gate-status.txt`; laporan gate | Perbarui image atau dependency; jangan mengedit status manual |
| Memory limit tampak tidak bekerja | Perbedaan dukungan cgroup/WSL 2 | `docker info`; inspect; metric Bab 7 | Catat platform dan uji pada host Linux bila validasi kernel penuh diperlukan |
| Docker Bench menghasilkan banyak temuan | Benchmark memeriksa host, bukan hanya aplikasi | Tinjau scope dan evidence setiap kontrol | Triage per kontrol; jangan menyamakan seluruh warning dengan exploit yang terkonfirmasi |

## Catatan Keamanan Windows dan Linux

- Pada Windows, jalankan perintah Bash melalui WSL 2. Docker Desktop menjalankan Linux containers di mesin virtual; bukti limit resource harus ditafsirkan terhadap VM tersebut.
- Lokasi trust store Docker berbeda antara Engine native, Engine rootless, dan Docker Desktop. Menyalin CA hanya ke browser tidak otomatis membuat Docker daemon mempercayainya. Untuk `localhost`, daemon tidak memvalidasi sertifikat sama sekali (Kotak Perintah D).
- Simpan direktori lab pada filesystem WSL, misalnya `~/docker-lab`, bukan `/mnt/c/...`. Pada filesystem Windows, `chmod` dapat tidak berpengaruh sehingga mode `0700` dan `0444` tidak dapat dijamin.
- Keanggotaan grup `docker`, akses Docker Desktop, atau akses ke Docker socket memberi kemampuan administratif yang kuat. Praktikum harus memakai laptop lab atau akun yang sesuai kebijakan institusi.
- Default seccomp Docker sengaja tidak dinonaktifkan. Kustomisasi profil hanya dilakukan setelah kebutuhan syscall diukur dan diuji.

## Latihan Mandiri

1. **Negative test `pids_limit` (100 proses) tanpa membuat host tidak stabil:**
   Jalankan uji terbatas di dalam container `app` menggunakan subshell dengan jumlah percabangan terkontrol (misalnya 120 proses `sleep 2` dalam loop berbatas, bukan *fork bomb* tak terbatas): `docker compose exec -T app sh -c 'for i in $(seq 1 120); do sleep 2 & done; wait'`. Ketika total proses mencapai batas cgroup `pids_limit: 100`, kernel akan menolak pembuatan proses baru dengan `fork: Resource temporarily unavailable` (`EAGAIN`), sementara host tetap aman karena batas terisolasi di cgroup container.

2. **Perbandingan Trivy dengan dan tanpa `--ignore-unfixed` & risiko menerima temuan tanpa perbaikan:**
   Tanpa `--ignore-unfixed`, Trivy melaporkan seluruh CVE termasuk yang belum memiliki patch dari vendor OS/upstream, yang dapat memblokir pipeline terus-menerus. Dengan `--ignore-unfixed`, gate hanya memblokir CVE yang *actionable* (sudah ada perbaikannya). Risikonya: CVE *unfixed* tetap dapat dieksploitasi (*zero-day/unpatched*), sehingga tidak boleh diabaikan begitu saja—harus dicatat di `trivy-image.json`, ditriase reachability-nya, dan diberi *compensating control* (seperti non-root, seccomp, network isolation, atau WAF).

3. **Dependency lock dengan hash dan reproduktibilitas build:**
   Gunakan `pip-compile --generate-hashes` (dari `pip-tools`) untuk menghasilkan `requirements.txt` berisi seluruh transitive dependency lengkap dengan hash SHA-256 (`--hash=sha256:...`), lalu instal di Dockerfile dengan `pip install --require-hashes -r requirements.txt`. Ini menjamin integritas byte-per-byte paket yang diunduh terhadap serangan *dependency confusion* atau *PyPI package tampering*.

4. **Digest base image vs tag:**
   Tag (seperti `python:3.11.18-slim`) bersifat *mutable* (dapat ditimpa oleh publisher), sedangkan digest (`sha256:...`) bersifat *immutable* dan terikat secara kriptografis ke konten manifest/layer. Mengunci `FROM python:3.11.18-slim@sha256:<digest>` menjamin build selalu memakai base image yang persis sama, dan mencatat `RepoDigests` hasil push menjamin artefak yang di-deploy identik dengan yang dipindai.

5. **Prosedur rotasi password registry dan sertifikat tanpa kehilangan image:**
   Data image tersimpan pada named volume `registry-data` yang terpisah dari bind mount `/certs` dan `/auth`. Untuk rotasi: (a) buat password/htpasswd baru atau sertifikat baru ke file sementara, (b) ganti file `registry/auth/htpasswd` (pertahankan mode `0444` di direktori `0700`) atau `domain.crt`/`domain.key`, (c) jalankan `docker compose up -d --force-recreate registry` agar container memuat file bind mount baru tanpa menghapus volume `registry-data`, dan (d) verifikasi login/pull serta cabut kredensial lama.

6. **Akun registry kedua & keterbatasan autentikasi basic:**
   Tambahkan akun kedua dengan `docker run --rm -i --entrypoint htpasswd httpd:2.4-alpine -Bni user2 >> registry/auth/htpasswd`. Namun, `htpasswd` pada Distribution Registry hanya menyediakan autentikasi (*authn*) global (semua user yang valid bisa pull dan push ke seluruh repository) tanpa otorisasi (*authz*) granular per repository atau read-only vs read-write. Untuk RBAC granular diperlukan token auth service eksternal (seperti Harbor atau CNCF Distribution Token Auth).

7. **Docker Bench for Security & pemisahan temuan:**
   Jalankan Docker Bench dari repositori resmi terverifikasi (`docker/docker-bench-security`) dengan membatasi scope audit. Temuan harus dipilah menjadi empat domain: **Host** (kernel, auditd, partisi `/var/lib/docker`), **Daemon** (TLS daemon, userns-remap, live-restore), **Image** (non-root `USER`, `HEALTHCHECK`), dan **Runtime** (`cap_drop`, `read_only`, `pids_limit`, `AppArmor/Seccomp`). Tidak semua warning host berarti celah yang dapat dieksploitasi dari container aplikasi.

8. **Dokumen exception CVE yang belum dapat diperbaiki:**
   - **ID & Komponen:** Misal `CVE-XXXX-YYYY` (HIGH, status `will_not_fix` / belum ada patch upstream pada `libssl` di Debian slim).
   - **Owner:** Tim DevSecOps / Maintainer `pens-web`.
   - **Alasan & Triage:** Fungsi rentan tidak dipanggil oleh aplikasi Flask/Gunicorn dan tidak terekspos pada endpoint publik.
   - **Mitigasi (*Compensating Control*):** Container berjalan sebagai UID `10001`, `cap_drop: ALL`, `read_only: true`, port terikat ke `127.0.0.1`.
   - **Masa Berlaku & Persetujuan:** Berlaku maksimal 30 hari (ditinjau ulang pada siklus scan berikutnya) dengan persetujuan Security Lead.

9. **Mengubah `app-net` menjadi `internal: true` & kontrol egress pengganti:**
   Saat `app-net` diset `internal: true`, `docker compose up` berjalan tetapi `docker port` kosong dan `curl http://127.0.0.1:8088/` gagal (*connection refused*) karena Docker tidak memasang aturan port publishing pada network internal. Solusi di lingkungan nyata: biarkan network non-internal untuk port publish (atau gunakan reverse proxy di network terpisah), lalu terapkan pembatasan egress di level host/platform menggunakan `iptables`/`nftables` (`DOCKER-USER` chain) atau Kubernetes `NetworkPolicy` yang hanya mengizinkan trafik keluar ke tujuan yang diizinkan.

10. **Mengubah `secrets/app_secret.txt` menjadi `0600` & kelemahan `is_file()`:**
    Dengan mode `0600` milik user host (misal UID `1000`), file tetap ter-mount di `/run/secrets/app_secret`, tetapi UID `10001` di container tidak memiliki izin baca. Akibatnya `/health` mengembalikan HTTP `503` (`secret_unavailable`), container menjadi `unhealthy`, dan `verify-hardening.sh` gagal pada uji `test -r /run/secrets/app_secret`. Jika aplikasi hanya mengecek `SECRET_PATH.is_file()`, pemeriksaan akan keliru menganggap secret siap karena `stat()` pada file yang ter-mount tetap mengembalikan `True` meskipun `open()`/`read()` gagal karena `PermissionError`.

## Analisis Wajib Laporan

### 1. Masalah yang Muncul dan Cara Mendiagnosisnya
- **Temuan Aktual Saat Eksekusi — `no space left on device` pada `/tmp` saat Trivy mengunduh `trivy-db:2`:**
  - *Gejala:* Eksekusi `./scripts/scan-image.sh` gagal dengan pesan `failed to download artifact from mirror.gcr.io/aquasec/trivy-db:2: oci download error: copy error: write /tmp/trivy-.../db.tar.gz: no space left on device`.
  - *Diagnosis:* Memeriksa kapasitas disk host dengan `df -h` menunjukkan ruang kosong masih sangat besar (~939 GB pada `/` dan `/var/lib/docker`). Artinya, kehabisan ruang terjadi di dalam *mount* `tmpfs` `/tmp` container `trivy` pada `compose.yaml`, yang pada konfigurasi awal dibatasi `size=64m`, sementara arsip `db.tar.gz` Trivy kini berukuran lebih dari 64 MB sebelum diekstrak ke `/root/.cache`.
  - *Tindakan Korektif:* Menaikkan batas `tmpfs` `/tmp` khusus pada service `trivy` di `compose.yaml` dari `size=64m` menjadi `size=512m` (tanpa mengubah batas `64m` pada `app` dan `32m` pada `registry`), memvalidasi ulang dengan `docker compose config --quiet`, lalu menjalankan ulang `./scripts/scan-image.sh`.
- **Masalah klasik pada secret dan aset registry (`permission denied` / aplikasi `unhealthy`):**
  - *Gejala:* Container `app` berstatus `unhealthy` dengan `secret_ready: false`, atau container `registry` gagal start dengan galat `permission denied` saat membaca `domain.key` atau `htpasswd`.
  - *Diagnosis:* Docker Compose tanpa Swarm me-mount file secret sebagai *bind mount* sehingga kepemilikan dan mode file host terbawa apa adanya. Karena container `app` berjalan sebagai UID `10001` dan `registry` berjalan tanpa capability `DAC_OVERRIDE` (`cap_drop: ALL`), mode `0600` milik user host (UID `1000`) menolak akses baca. Cara mendiagnosisnya adalah memeriksa `docker compose logs app` / `docker compose logs registry`, lalu memverifikasi izin file dan direktori induk di host dengan `stat -c '%a %u:%g %n'`.
- **Masalah port tidak dapat diakses saat network diset `internal: true`:**
  - *Gejala:* Container berstatus `Up`, namun `curl http://127.0.0.1:8088/` gagal terhubung.
  - *Diagnosis:* Memeriksa `docker compose config` dan `docker port <container_id>`. Pada Docker Engine (moby #36174), container yang hanya terhubung ke network `internal: true` tidak dipasangkan port publish oleh daemon.
- **Kesalahan asumsi validasi TLS pada `localhost:5000`:**
  - *Diagnosis:* Memeriksa `docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'` yang memuat `127.0.0.0/8`. Hal ini menjelaskan mengapa `docker push localhost:5000/...` tetap berhasil walau sertifikat self-signed belum dipasang di trust store Docker, sehingga pembuktian TLS wajib dilakukan melalui uji negatif `curl` tanpa `--cacert` (harus exit code `60`).

### 2. Risiko Keamanan dan Operasional yang Relevan
- **Risiko Keamanan:**
  1. *Docker Socket Exposure:* Memberikan akses `/var/run/docker.sock` ke container (misal container scanner) setara dengan memberikan kendali penuh (*root-equivalent*) atas host Docker. Bab 8 memitigasi ini dengan memindai arsip `.tar` secara offline.
  2. *Supply Chain Compromise pada Scanner & Base Image:* Insiden kompromi image `aquasec/trivy` (Maret 2026) dan kerentanan OS pada tag base image yang menua menunjukkan pentingnya *version/digest pinning* dan *periodic re-scanning*.
  3. *Residual Risk Egress & Secret di Host:* Karena `app-net` dan `registry-net` tidak bersifat `internal`, container masih memiliki akses jaringan keluar (*egress*). Selain itu, file secret bermode `0444` di dalam direktori `0700` tetap dapat dibaca oleh user `root` host.
- **Risiko Operasional:**
  1. *Configuration Drift & Gate Inconsistency:* Perubahan database CVE Trivy dapat membuat image yang sama tiba-tiba berstatus `BLOCKED` pada hari berikutnya, atau operator melonggarkan `read_only: true` saat troubleshooting tanpa mengembalikannya.
  2. *Rotasi Aset Bind Mount:* Karena aset registry dipasang per file, pembaruan sertifikat atau `htpasswd` di host tidak otomatis terbaca oleh proses registry yang sedang berjalan tanpa recreate container.

### 3. Rekomendasi Menuju *Production-Like Environment*
1. **Manajemen Secret & Kredensial:** Ganti bind-mount file `.env` dan `secrets/*.txt` dengan secret manager terpusat (HashiCorp Vault, AWS Secrets Manager, atau Kubernetes Secrets yang terenkripsi at-rest dengan KMS) yang mendukung *dynamic secrets*, audit akses, dan rotasi otomatis.
2. **Private Registry & Trust Chain:** Gunakan nama DNS nyata dengan sertifikat dari CA internal/publik (ACME/cert-manager), bukan self-signed `localhost`. Ganti `htpasswd` dengan registry enterprise (seperti Harbor) yang mendukung RBAC granular per proyek, OIDC/SSO, *vulnerability scanning* otomatis saat push, serta penandatanganan & verifikasi image (*Cosign/Sigstore* dan *OPA Gatekeeper/Kyverno* admission policy).
3. **Kontrol Jaringan & Kernel:** Terapkan pembatasan *egress* eksplisit (Kubernetes `NetworkPolicy` atau `iptables` di level host), aktifkan *User Namespaces* (`userns-remap`) atau *Rootless Docker*, dan pertahankan profil *AppArmor/SELinux* serta *seccomp* yang terukur.
4. **CI/CD & Observabilitas:** Integrasikan `scan-image.sh` dan `verify-hardening.sh` ke dalam pipeline CI/CD otomatis dengan *artifact digest promotion* (deploy berdasarkan `sha256` digest, bukan tag mutabel), penguncian dependensi menggunakan hash lockfile, serta pengumpulan log terpusat dan *runtime threat detection* (seperti Falco).

## Rujukan Utama

1. [NIST SP 800-190 — Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final).
2. [Docker — Building best practices](https://docs.docker.com/build/building/best-practices/).
3. [Docker — Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/).
4. [Docker — Seccomp profiles](https://docs.docker.com/engine/security/seccomp/).
5. [Docker — Manage secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/).
6. [Docker — Verify registry certificates](https://docs.docker.com/engine/security/certificates/).
7. [CNCF Distribution — Deploy a registry](https://distribution.github.io/distribution/about/deploying/).
8. [CNCF Distribution — Registry configuration](https://distribution.github.io/distribution/about/configuration/).
9. [Trivy — Container image scanning](https://trivy.dev/docs/latest/guide/target/container_image/).
10. [Trivy — Exit code and scanners](https://trivy.dev/docs/latest/guide/configuration/others/).
11. [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html).
12. [Compose Specification — Services: configs dan secrets](https://compose-spec.github.io/compose-spec/05-services.html).
13. [Docker Engine API — RegistryServiceConfig (insecure registry default)](https://docs.docker.com/reference/api/engine/version/v1.57/schemas/RegistryServiceConfig/).
14. [moby/moby #36174 — Container pada network internal tidak dapat mempublikasikan port](https://github.com/moby/moby/issues/36174).
15. [GHSA-69fq-xp46-6x23 — Trivy ecosystem supply chain compromise](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23).
