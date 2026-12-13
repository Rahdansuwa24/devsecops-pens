# Laporan Praktikum Bab 9 — IAM, OIDC, PKCE, dan RBAC dengan Keycloak

> Disusun berdasarkan `cheatsheets/bab-09-cs.md` dan modul `bab-09.md` pada direktori kerja `~/docker-lab/bab-9`.

Aktivitas laboratorium membangun Keycloak dan PostgreSQL sebagai layanan IAM, kemudian menghubungkannya dengan aplikasi Flask melalui OpenID Connect Authorization Code Flow dan PKCE S256.

> **Batas penggunaan.** Konfigurasi ini dirancang untuk laboratorium lokal pada satu laptop. Keycloak dijalankan dengan `start-dev` dan HTTP hanya pada antarmuka loopback. Mode tersebut tidak boleh dipindahkan langsung ke lingkungan produksi. Deployment lingkungan produksi memerlukan mode `start`, TLS, hostname publik yang tervalidasi, secret manager, backup, high availability, monitoring, dan prosedur upgrade.

## Hasil Belajar

Setelah menyelesaikan praktikum, mahasiswa mampu:

1. menjelaskan perbedaan autentikasi, otorisasi, OAuth 2.0, dan OpenID Connect;
2. menjalankan Keycloak 26.7.2 dengan PostgreSQL 17.11 dalam Docker Compose;
3. mengelola realm, confidential client, pengguna, realm role, dan scope mapping sebagai kode;
4. menerapkan Authorization Code Flow dengan PKCE S256 pada aplikasi Flask;
5. membuktikan penerapan RBAC melalui pengujian positif dan negatif;
6. mengumpulkan evidence yang tidak membocorkan password, client secret, atau token utuh.

## Arsitektur Ringkas

```mermaid
flowchart TD
    U["Browser pengguna"] -->|"HTTP loopback"| A["Flask relying party"]
    U -->|"Login dan consent"| K["Keycloak identity provider"]
    A -->|"Code ditukar dengan token"| K
    K -->|"JDBC pada jaringan internal"| D["PostgreSQL"]
    A -->|"Role viewer/admin"| P["Endpoint terlindungi"]
```

Trust boundary laboratorium terdiri atas browser, relying party, identity provider, dan database. Browser hanya mengakses port `5000` dan `8080` melalui `127.0.0.1`; port manajemen `9000` juga dibatasi ke loopback untuk pengujian readiness. PostgreSQL tidak dipublikasikan ke host. `db` berada hanya di `iam-net` (`internal: true`); Keycloak juga berada di `app-net` bersama Flask agar port loopback dapat diterbitkan pada runtime Docker ini. Nama `keycloak.localhost` digunakan sebagai issuer yang konsisten dan menjadi network alias Keycloak pada kedua network.

| Komponen | Alamat | Fungsi keamanan |
| --- | --- | --- |
| Flask | `http://localhost:5000` | OIDC relying party dan enforcement RBAC |
| Keycloak | `http://keycloak.localhost:8080` | Autentikasi, sesi SSO, penerbit token, dan role |
| Management | `http://localhost:9000/health/ready` | Readiness lokal; jangan dipublikasikan pada lingkungan produksi |
| PostgreSQL | `db:5432` pada `iam-net` | Penyimpanan state Keycloak tanpa port host |
| Realm | `devsecops-lab` | Batas administrasi identitas laboratorium |

## Versi yang Digunakan

Versi berikut dipin agar hasil praktikum dapat direlingkungan produksi. Versi ini diverifikasi pada 22 Agustus 2026; lakukan verifikasi ulang sebelum semester berikutnya.

| Komponen | Versi/tag | Catatan |
| --- | --- | --- |
| Keycloak | `26.7.2` | Rilis server yang ditampilkan pada halaman unduhan resmi saat verifikasi |
| PostgreSQL | `17.11-alpine3.24` | Tag image resmi PostgreSQL |
| Python | `3.11.16-slim` | Base image aplikasi |
| Flask | `3.1.3` | Framework aplikasi |
| Authlib | `1.7.2` | OIDC/OAuth client dan validasi ID Token |
| Gunicorn | `26.1.0` | WSGI server aplikasi |
| Requests | `2.32.5` | Transport HTTP untuk integrasi Flask Authlib |

## Kotak Perintah A — Menyiapkan Direktori Bab 9

Jalankan perintah berikut dari terminal Bash, Git Bash, WSL, atau terminal Linux. PowerShell juga dapat digunakan untuk perintah Docker, tetapi script `.sh` pada bab ini lebih mudah dijalankan melalui Git Bash atau WSL.

```bash
$ mkdir -p ~/docker-lab/bab-09/{app,realm,scripts,reports}
$ cd ~/docker-lab/bab-09
$ pwd
```

Struktur akhir yang diharapkan:

```text
bab-09/
├── .dockerignore
├── .env.example
├── .gitignore
├── compose.yaml
├── app/
│   ├── Dockerfile
│   ├── app.py
│   └── requirements.txt
├── realm/
│   └── devsecops-lab-realm.json
├── reports/
└── scripts/
    ├── collect-evidence.sh
    ├── generate-env.sh
    ├── negative-tests.sh
    └── validate-lab.sh
```

### Penjelasan Detail Kotak Perintah A
- **Fungsi dan Tujuan:** Menyiapkan struktur direktori kerja yang terpisah dan terorganisir untuk praktikum Bab 9 agar artefak aplikasi (`app/`), deklarasi realm (`realm/`), skrip otomasi (`scripts/`), dan bukti audit (`reports/`) tidak bercampur.
- **Bedah Alur Perintah:**
  - `mkdir -p .../{app,realm,scripts,reports}`: membuat seluruh direktori sekaligus secara idempoten.
  - `cd` & `pwd`: berpindah ke direktori proyek dan memverifikasi lokasi kerja aktif.
- **Analisis Keamanan & Prinsip DevSecOps:** Isolasi direktori per bab memudahkan penerapan `.gitignore` dan `.dockerignore` yang presisi sehingga konfigurasi realm maupun laporan bukti tidak ikut terbawa ke build context container.

## Kotak Script 1 — File `.env.example`

File contoh ini mendokumentasikan variabel yang diperlukan. Nilainya bukan kredensial operasional dan tidak digunakan langsung oleh Compose.

```dotenv
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=GANTI_DENGAN_NILAI_ACAK

KC_BOOTSTRAP_ADMIN_USERNAME=kcadmin
KC_BOOTSTRAP_ADMIN_PASSWORD=GANTI_DENGAN_NILAI_ACAK

FLASK_CLIENT_ID=flask-app
FLASK_CLIENT_SECRET=GANTI_DENGAN_NILAI_ACAK
FLASK_SESSION_SECRET=GANTI_DENGAN_NILAI_ACAK

MAHASISWA_PASSWORD=GANTI_DENGAN_NILAI_ACAK
ADMINLAB_PASSWORD=GANTI_DENGAN_NILAI_ACAK
```

### Penjelasan Detail Kotak Script 1
- **Fungsi dan Tujuan:** Mendokumentasikan seluruh variabel lingkungan yang dibutuhkan oleh PostgreSQL, Keycloak, dan aplikasi Flask tanpa menyertakan nilai rahasia aktif.
- **Bedah Parameter Konfigurasi:**
  - `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`: kredensial basis data state Keycloak.
  - `KC_BOOTSTRAP_ADMIN_USERNAME`, `KC_BOOTSTRAP_ADMIN_PASSWORD`: akun administrator server Keycloak saat inisialisasi awal.
  - `FLASK_CLIENT_ID`, `FLASK_CLIENT_SECRET`: identitas *confidential client* OIDC untuk aplikasi Flask.
  - `FLASK_SESSION_SECRET`: kunci penandatanganan cookie sesi Flask.
  - `MAHASISWA_PASSWORD`, `ADMINLAB_PASSWORD`: kata sandi akun uji `mahasiswa1` (viewer) dan `adminlab` (admin aplikasi).
- **Analisis Keamanan & Prinsip DevSecOps:** Memisahkan konfigurasi dari kode (*12-Factor App*) dan mencegah *hardcoded secret* di repositori Git.

## Kotak Script 2 — File `.gitignore`

```gitignore
.env
reports/*
!reports/.gitkeep
__pycache__/
*.py[cod]
.pytest_cache/
```

Buat placeholder agar direktori laporan tetap dapat dilacak tanpa memasukkan evidence sensitif.

```bash
$ touch reports/.gitkeep
```

### Penjelasan Detail Kotak Script 2
- **Fungsi dan Tujuan:** Mencegah file kredensial aktif (`.env`), artefak hasil audit (`reports/*`), dan file bytecode Python masuk ke riwayat commit Git.
- **Bedah Parameter Konfigurasi:**
  - `.env`: mengecualikan seluruh secret runtime lokal.
  - `reports/*` dan `!reports/.gitkeep`: mengabaikan seluruh isi laporan yang mungkin mengandung informasi sensitif/topologi, namun tetap melacak folder `reports/` yang kosong.
- **Analisis Keamanan & Prinsip DevSecOps:** Kontrol preventif *shift-left* untuk menghindari *secret sprawl* dan kebocoran *security posture* ke repositori kode sumber.

## Kotak Script 3 — File `.dockerignore`

```dockerignore
.env
.git
.gitignore
reports
realm
scripts
__pycache__
*.pyc
*.pyo
```

### Penjelasan Detail Kotak Script 3
- **Fungsi dan Tujuan:** Mengecualikan berkas yang tidak diperlukan saat mengirim *build context* aplikasi Flask ke Docker daemon.
- **Bedah Parameter Konfigurasi:**
  - `.env`, `.git`, `reports`, `realm`, `scripts`: memastikan kredensial, konfigurasi realm, dan skrip host tidak pernah dikirim ke builder.
- **Analisis Keamanan & Prinsip DevSecOps:** Memperkecil *attack surface* image dan mencegah kebocoran secret ke layer image secara tidak sengaja.

## Kotak Script 4 — File `realm/devsecops-lab-realm.json`

Realm diimpor sebagai kode. Placeholder `${...}` diselesaikan Keycloak dari environment container pada saat import. Client hanya mengaktifkan Standard Flow, mewajibkan PKCE S256, menolak Direct Access Grant, dan menggunakan redirect URI eksak.

```json
{
  "realm": "devsecops-lab",
  "displayName": "Laboratorium DevSecOps",
  "enabled": true,
  "registrationAllowed": false,
  "resetPasswordAllowed": false,
  "rememberMe": false,
  "verifyEmail": false,
  "bruteForceProtected": true,
  "accessTokenLifespan": 300,
  "ssoSessionIdleTimeout": 900,
  "ssoSessionMaxLifespan": 28800,
  "roles": {
    "realm": [
      {
        "name": "viewer",
        "description": "Membaca resource yang telah diautentikasi"
      },
      {
        "name": "admin",
        "description": "Mengakses endpoint administrasi aplikasi lab"
      }
    ]
  },
  "clients": [
    {
      "clientId": "${FLASK_CLIENT_ID}",
      "name": "Flask DevSecOps Lab",
      "enabled": true,
      "protocol": "openid-connect",
      "publicClient": false,
      "secret": "${FLASK_CLIENT_SECRET}",
      "clientAuthenticatorType": "client-secret",
      "standardFlowEnabled": true,
      "implicitFlowEnabled": false,
      "directAccessGrantsEnabled": false,
      "serviceAccountsEnabled": false,
      "fullScopeAllowed": false,
      "rootUrl": "http://localhost:5000",
      "baseUrl": "http://localhost:5000/",
      "redirectUris": [
        "http://localhost:5000/callback"
      ],
      "webOrigins": [
        "http://localhost:5000"
      ],
      "attributes": {
        "pkce.code.challenge.method": "S256",
        "post.logout.redirect.uris": "http://localhost:5000/logged-out"
      },
      "defaultClientScopes": [
        "web-origins",
        "acr",
        "roles",
        "profile",
        "basic",
        "email"
      ],
      "protocolMappers": [
        {
          "name": "realm roles in identity claims",
          "protocol": "openid-connect",
          "protocolMapper": "oidc-usermodel-realm-role-mapper",
          "consentRequired": false,
          "config": {
            "user.attribute": "foo",
            "claim.name": "realm_access.roles",
            "jsonType.label": "String",
            "multivalued": "true",
            "access.token.claim": "true",
            "id.token.claim": "true",
            "userinfo.token.claim": "true"
          }
        }
      ]
    }
  ],
  "scopeMappings": [
    {
      "client": "${FLASK_CLIENT_ID}",
      "roles": [
        "viewer",
        "admin"
      ]
    }
  ],
  "users": [
    {
      "username": "mahasiswa1",
      "enabled": true,
      "emailVerified": true,
      "firstName": "Mahasiswa",
      "lastName": "Viewer",
      "email": "mahasiswa1@example.invalid",
      "realmRoles": [
        "viewer"
      ],
      "credentials": [
        {
          "type": "password",
          "value": "${MAHASISWA_PASSWORD}",
          "temporary": false
        }
      ]
    },
    {
      "username": "adminlab",
      "enabled": true,
      "emailVerified": true,
      "firstName": "Administrator",
      "lastName": "Laboratorium",
      "email": "adminlab@example.invalid",
      "realmRoles": [
        "viewer",
        "admin"
      ],
      "credentials": [
        {
          "type": "password",
          "value": "${ADMINLAB_PASSWORD}",
          "temporary": false
        }
      ]
    }
  ]
}
```

> Akun `adminlab` hanya memiliki role `admin` pada aplikasi laboratorium. Akun ini berbeda dari administrator server Keycloak `kcadmin`. Pemisahan tersebut mencegah kekeliruan antara kewenangan aplikasi dan kewenangan administrasi identity provider.

### Penjelasan Detail Kotak Script 4
- **Fungsi dan Tujuan:** Mendeklarasikan konfigurasi Identity Provider (realm `devsecops-lab`, client OIDC, role, scope mapping, dan user) sebagai kode (*IAM-as-Code*).
- **Bedah Parameter Konfigurasi:**
  - `bruteForceProtected: true`, `registrationAllowed: false`, `accessTokenLifespan: 300`: mengaktifkan proteksi brute-force, menonaktifkan registrasi mandiri, dan membatasi umur access token menjadi 5 menit.
  - `publicClient: false`, `standardFlowEnabled: true`, `implicitFlowEnabled: false`, `directAccessGrantsEnabled: false`: hanya mengizinkan *Authorization Code Flow* untuk confidential client dan mematikan aliran warisan yang rentan (Implicit & ROPC/Direct Grant).
  - `fullScopeAllowed: false` + `scopeMappings`: membatasi claim role yang masuk ke token hanya untuk `viewer` dan `admin` (*least privilege*).
  - `redirectUris: ["http://localhost:5000/callback"]` & `pkce.code.challenge.method: "S256"`: mewajibkan URI eksak (tanpa wildcard) serta PKCE SHA-256.
  - Protocol mapper `realm roles in identity claims`: menerbitkan `realm_access.roles` pada ID Token dan UserInfo agar aplikasi dapat membaca role setelah validasi OIDC.
- **Analisis Keamanan & Prinsip DevSecOps:** Mengikuti RFC 9700 (OAuth 2.0 Security Best Current Practice) dan memisahkan peran admin aplikasi (`adminlab`) dari admin IdP (`kcadmin`) untuk menerapkan *separation of duties*.

## Kotak Script 5 — File `app/requirements.txt`

```text
Flask==3.1.3
Authlib==1.7.2
gunicorn==26.1.0
requests==2.32.5
```

### Penjelasan Detail Kotak Script 5
- **Fungsi dan Tujuan:** Mengunci versi dependensi Python untuk aplikasi web (`Flask`), klien OIDC/OAuth2 (`Authlib`), server WSGI (`gunicorn`), dan transport HTTP yang digunakan integrasi Flask Authlib (`requests`).
- **Bedah Parameter Konfigurasi:**
  - `Authlib==1.7.2`: menangani *OIDC discovery*, PKCE S256, validasi `state`/`nonce`, serta verifikasi kriptografis ID Token via JWKS secara otomatis.
  - `requests==2.32.5`: diperlukan backend integrasi Flask Authlib; tanpa dependency ini proses Gunicorn gagal dengan `ModuleNotFoundError`.
- **Analisis Keamanan & Prinsip DevSecOps:** *Version pinning* memastikan build yang konsisten (*reproducible build*) dan memudahkan pelacakan kerentanan dependensi.

## Kotak Script 6 — File `app/app.py`

Aplikasi mempercayai metadata OIDC, signature, issuer, audience, expiration, `state`, dan `nonce` melalui integrasi Authlib. Aplikasi hanya menyimpan profil minimum dan role dalam cookie sesi; access token, refresh token, dan ID Token tidak ditampilkan atau ditulis ke log.

```python
import os
from functools import wraps
from authlib.integrations.base_client.errors import OAuthError
from authlib.integrations.flask_client import OAuth
from flask import Flask, jsonify, redirect, render_template_string, session, url_for


ISSUER = os.getenv(
    "OIDC_ISSUER",
    "http://keycloak.localhost:8080/realms/devsecops-lab",
).rstrip("/")
CLIENT_ID = os.environ["OIDC_CLIENT_ID"]

app = Flask(__name__)
app.secret_key = os.environ["FLASK_SESSION_SECRET"]
app.config.update(
    SESSION_COOKIE_NAME="devsecops_lab_session",
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    SESSION_COOKIE_SECURE=False,
    PERMANENT_SESSION_LIFETIME=900,
)

oauth = OAuth(app)
oauth.register(
    name="keycloak",
    client_id=CLIENT_ID,
    client_secret=os.environ["OIDC_CLIENT_SECRET"],
    server_metadata_url=f"{ISSUER}/.well-known/openid-configuration",
    client_kwargs={
        "scope": "openid profile email roles",
        "code_challenge_method": "S256",
        "token_endpoint_auth_method": "client_secret_basic",
    },
)


def current_user():
    return session.get("user")


def require_role(required_role):
    def decorator(view):
        @wraps(view)
        def wrapped(*args, **kwargs):
            user = current_user()
            if not user:
                return redirect(url_for("login"))
            if required_role not in user.get("roles", []):
                return jsonify(
                    error="forbidden",
                    required_role=required_role,
                ), 403
            return view(*args, **kwargs)

        return wrapped

    return decorator


@app.get("/")
def home():
    return render_template_string(
        """
        <!doctype html>
        <html lang="id">
        <head>
          <meta charset="utf-8">
          <title>DevSecOps IAM Lab</title>
          <style>
            body { font: 16px system-ui; max-width: 820px; margin: 3rem auto; }
            nav a { margin-right: 1rem; }
            code, pre { background: #f3f4f6; padding: .2rem .4rem; }
            pre { padding: 1rem; overflow: auto; }
          </style>
        </head>
        <body>
          <h1>Laboratorium IAM dan RBAC</h1>
          <nav>
            <a href="{{ url_for('login') }}">Login</a>
            <a href="{{ url_for('viewer') }}">Viewer</a>
            <a href="{{ url_for('admin') }}">Admin</a>
            <a href="{{ url_for('local_logout') }}">Logout lokal</a>
            <a href="{{ url_for('sso_logout') }}">Logout SSO</a>
          </nav>
          {% if user %}
            <h2>Identitas tervalidasi</h2>
            <pre>{{ user | tojson(indent=2) }}</pre>
          {% else %}
            <p>Belum terdapat sesi lokal. Gunakan tautan <strong>Login</strong>.</p>
          {% endif %}
        </body>
        </html>
        """,
        user=current_user(),
    )


@app.get("/login")
def login():
    redirect_uri = url_for("callback", _external=True)
    return oauth.keycloak.authorize_redirect(redirect_uri)


@app.get("/callback")
def callback():
    token = oauth.keycloak.authorize_access_token()
    claims = token.get("userinfo", {})
    roles = claims.get("realm_access", {}).get("roles", [])
    session.clear()
    session["user"] = {
        "sub": claims.get("sub"),
        "preferred_username": claims.get("preferred_username"),
        "email": claims.get("email"),
        "roles": sorted(set(roles)),
    }
    return redirect(url_for("home"))


@app.get("/viewer")
@require_role("viewer")
def viewer():
    return jsonify(
        result="PASS",
        message="Role viewer diterima.",
        user=current_user()["preferred_username"],
    )


@app.get("/admin")
@require_role("admin")
def admin():
    return jsonify(
        result="PASS",
        message="Role admin diterima.",
        user=current_user()["preferred_username"],
    )


@app.get("/logout")
def local_logout():
    session.clear()
    return redirect(url_for("home"))


@app.get("/logout-sso")
def sso_logout():
    session.clear()
    return oauth.keycloak.logout_redirect(
        post_logout_redirect_uri=url_for("logged_out", _external=True),
        client_id=CLIENT_ID,
    )


@app.get("/logged-out")
def logged_out():
    oauth.keycloak.validate_logout_response()
    session.clear()
    return redirect(url_for("home"))


@app.get("/healthz")
def healthz():
    return jsonify(status="UP")


@app.errorhandler(OAuthError)
def oauth_error(error):
    app.logger.warning("OIDC request rejected: %s", error.error)
    return jsonify(error="oidc_request_rejected"), 400
```

`SESSION_COOKIE_SECURE=False` digunakan karena lab berjalan melalui HTTP loopback. Pada lingkungan HTTPS, nilai ini wajib diubah menjadi `True`. Jangan menambahkan token ke objek `session` karena Flask menyimpan session default di cookie yang berada pada browser.

### Penjelasan Detail Kotak Script 6
- **Fungsi dan Tujuan:** Aplikasi *relying party* Flask yang mendelegasikan autentikasi ke Keycloak via OIDC + PKCE S256 dan menegakkan otorisasi RBAC pada endpoint `/viewer` dan `/admin`.
- **Bedah Alur Kode:**
  - `SESSION_COOKIE_HTTPONLY=True`, `SAMESITE="Lax"`, `PERMANENT_SESSION_LIFETIME=900`: melindungi cookie sesi dari akses JavaScript (XSS) dan CSRF dasar, dengan masa hidup 15 menit.
  - `oauth.register(...)`: mengambil metadata otomatis dari `.well-known/openid-configuration`, mengaktifkan `code_challenge_method: "S256"`, dan mengirim kredensial client via `client_secret_basic`.
  - `callback()`: menukar authorization code dengan token via `authorize_access_token()`, lalu membersihkan sesi lama (`session.clear()` untuk mencegah *session fixation*) dan hanya menyimpan klaim minimum (`sub`, `preferred_username`, `email`, `roles`).
  - `require_role()`: mengarahkan ke `/login` jika belum terautentikasi, dan mengembalikan HTTP `403 Forbidden` jika role tidak memenuhi syarat.
  - `local_logout()` vs `sso_logout()`: membedakan penghapusan cookie sesi lokal dengan *RP-Initiated Logout* ke Keycloak.
- **Analisis Keamanan & Prinsip DevSecOps:** Menerapkan *centralized authentication*, *server-side RBAC enforcement* (*default deny*), *session fixation mitigation*, serta *token minimization* (token tidak pernah disimpan di cookie klien atau dicetak di log error).

## Kotak Script 7 — File `app/Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.11.16-slim AS builder

ENV PIP_DISABLE_PIP_VERSION_CHECK=1 \
    PIP_NO_CACHE_DIR=1 \
    PYTHONDONTWRITEBYTECODE=1

WORKDIR /build
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:${PATH}"

COPY requirements.txt .
RUN pip install --no-cache-dir --requirement requirements.txt

FROM python:3.11.16-slim AS runtime

ENV PATH="/opt/venv/bin:${PATH}" \
    HOME=/tmp \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN groupadd --gid 10001 appgroup \
    && useradd --uid 10001 --gid appgroup --no-create-home --shell /usr/sbin/nologin appuser

WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=10001:10001 app.py .

USER 10001:10001
EXPOSE 5000

HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=5 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:5000/healthz', timeout=2)"]

CMD ["gunicorn", "--bind=0.0.0.0:5000", "--workers=2", "--threads=2", "--timeout=30", "app:app"]
```

### Penjelasan Detail Kotak Script 7
- **Fungsi dan Tujuan:** Membangun image container aplikasi Flask yang ramping dan terhardening menggunakan *multi-stage build* serta user non-root UID `10001`.
- **Bedah Parameter Konfigurasi:**
  - `builder` & `runtime`: memisahkan instalasi virtualenv dari runtime akhir sehingga pip cache dan build artifact tidak menumpuk di image produksi.
  - `PYTHONDONTWRITEBYTECODE=1` & `PYTHONUNBUFFERED=1`: kompatibel dengan rootfs *read-only* (tidak menulis `.pyc`) dan memastikan log langsung mengalir ke stdout.
  - `USER 10001:10001` & `--shell /usr/sbin/nologin`: menjalankan Gunicorn tanpa hak root dan tanpa shell interaktif.
  - `HEALTHCHECK`: memantau ketersediaan endpoint `/healthz`.
- **Analisis Keamanan & Prinsip DevSecOps:** Mengurangi *attack surface* image dan menerapkan *least privilege* di level container image, melanjutkan praktik hardening dari Bab 8.

## Kotak Script 8 — File `compose.yaml`

```yaml
name: devsecops-bab09

services:
  db:
    image: postgres:17.11-alpine3.24
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:?POSTGRES_DB wajib diisi}
      POSTGRES_USER: ${POSTGRES_USER:?POSTGRES_USER wajib diisi}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?POSTGRES_PASSWORD wajib diisi}
    volumes:
      - keycloak-db-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 20
    networks:
      - iam-net
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    cap_add:
      - CHOWN
      - DAC_OVERRIDE
      - FOWNER
      - SETGID
      - SETUID
    pids_limit: 200
    mem_limit: 512m

  keycloak:
    image: quay.io/keycloak/keycloak:26.7.2
    restart: unless-stopped
    command:
      - start-dev
      - --import-realm
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      KC_DB_USERNAME: ${POSTGRES_USER}
      KC_DB_PASSWORD: ${POSTGRES_PASSWORD}
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KC_BOOTSTRAP_ADMIN_USERNAME}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KC_BOOTSTRAP_ADMIN_PASSWORD}
      KC_HOSTNAME: http://keycloak.localhost:8080
      KC_HEALTH_ENABLED: "true"
      KC_METRICS_ENABLED: "true"
      FLASK_CLIENT_ID: ${FLASK_CLIENT_ID}
      FLASK_CLIENT_SECRET: ${FLASK_CLIENT_SECRET}
      MAHASISWA_PASSWORD: ${MAHASISWA_PASSWORD}
      ADMINLAB_PASSWORD: ${ADMINLAB_PASSWORD}
    volumes:
      - ./realm/devsecops-lab-realm.json:/opt/keycloak/data/import/devsecops-lab-realm.json:ro
    ports:
      - "127.0.0.1:8080:8080"
      - "127.0.0.1:9000:9000"
    depends_on:
      db:
        condition: service_healthy
    networks:
      iam-net:
        aliases:
          - keycloak.localhost
      app-net:
        aliases:
          - keycloak.localhost
    security_opt:
      - no-new-privileges:true
    pids_limit: 400
    mem_limit: 1024m

  app:
    build:
      context: ./app
    image: devsecops-bab09-flask:1.0
    restart: unless-stopped
    environment:
      FLASK_SESSION_SECRET: ${FLASK_SESSION_SECRET}
      OIDC_CLIENT_ID: ${FLASK_CLIENT_ID}
      OIDC_CLIENT_SECRET: ${FLASK_CLIENT_SECRET}
      OIDC_ISSUER: http://keycloak.localhost:8080/realms/devsecops-lab
    ports:
      - "127.0.0.1:5000:5000"
    depends_on:
      - keycloak
    networks:
      - app-net
    read_only: true
    tmpfs:
      - /tmp:rw,noexec,nosuid,size=32m
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    pids_limit: 100
    mem_limit: 256m

networks:
  iam-net:
    internal: true
  app-net:

volumes:
  keycloak-db-data:
```

`cap_add` pada PostgreSQL merupakan pengecualian terukur karena entrypoint image perlu menyiapkan ownership direktori data dan berpindah ke user database. Keycloak tidak diberi `cap_drop: ALL` dalam lab ini karena kompatibilitas runtime harus diuji per versi. Aplikasi Flask, yang merupakan kode buatan praktikan, dijalankan non-root dengan seluruh capability dihapus dan root filesystem read-only.

### Penjelasan Detail Kotak Script 8
- **Fungsi dan Tujuan:** Mengorkestrasi tiga layanan dengan `db` pada jaringan internal `iam-net`, sedangkan `keycloak` dan `app` berbagi `app-net` agar port loopback dapat diakses dari host. Database tidak dipublikasikan.
- **Bedah Parameter Konfigurasi:**
  - `db`: PostgreSQL 17.11 tanpa `ports` ke host, `cap_drop: ALL` dengan pengecualian terukur (`CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETGID`, `SETUID`), serta batas `pids_limit: 200` dan `mem_limit: 512m`.
  - `keycloak`: menjalankan `start-dev --import-realm`, memasang `devsecops-lab-realm.json` secara `:ro`, mendefinisikan network alias `keycloak.localhost` agar komunikasi internal `app` → `keycloak` memakai issuer yang persis sama dengan browser.
  - `app`: `read_only: true`, `tmpfs` `/tmp` dengan `noexec,nosuid`, `cap_drop: ALL`, `no-new-privileges:true`, `pids_limit: 100`, `mem_limit: 256m`.
  - `networks.iam-net.internal: true`: memutus akses internet keluar (egress) dari seluruh container lab. *(Catatan: pada beberapa versi Docker Engine yang memblokir port publish pada network internal, perlu verifikasi dengan `docker port` atau pemisahan network seperti catatan pada Bab 8).*
- **Analisis Keamanan & Prinsip DevSecOps:** *Network Segmentation* (PostgreSQL tidak pernah terekspos ke host), *DNS Issuer Consistency* (`keycloak.localhost`), dan *Defense-in-Depth* melalui pembatasan resource dan capability.

## Kotak Script 9 — File `scripts/generate-env.sh`

Script membuat `.env` dengan mode file ketat dan nilai acak berbentuk heksadesimal. Script menolak menimpa file yang sudah ada agar rotasi tidak terjadi tanpa sengaja ketika realm telah tersimpan pada database.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."
umask 077

if [[ -e .env ]]; then
  echo "ERROR: .env sudah ada; file tidak ditimpa." >&2
  exit 1
fi

command -v openssl >/dev/null 2>&1 || {
  echo "ERROR: openssl tidak ditemukan." >&2
  exit 1
}

random_hex() {
  openssl rand -hex 24
}

cat > .env <<EOF
POSTGRES_DB=keycloak
POSTGRES_USER=keycloak
POSTGRES_PASSWORD=$(random_hex)

KC_BOOTSTRAP_ADMIN_USERNAME=kcadmin
KC_BOOTSTRAP_ADMIN_PASSWORD=$(random_hex)

FLASK_CLIENT_ID=flask-app
FLASK_CLIENT_SECRET=$(random_hex)
FLASK_SESSION_SECRET=$(random_hex)

MAHASISWA_PASSWORD=$(random_hex)
ADMINLAB_PASSWORD=$(random_hex)
EOF

chmod 600 .env 2>/dev/null || true
echo "PASS: .env dibuat. Simpan kredensial di password manager; jangan commit file ini."
```

### Penjelasan Detail Kotak Script 9
- **Fungsi dan Tujuan:** Membangkitkan file `.env` secara otomatis berisi kredensial acak 48 karakter hex (24 byte entropi) untuk seluruh komponen lab.
- **Bedah Alur Perintah:**
  - `umask 077` & `chmod 600 .env`: memastikan file `.env` langsung tercipta hanya bisa dibaca/tulis oleh pemiliknya.
  - Guard `if [[ -e .env ]]`: mencegah penimpaan tidak sengaja yang dapat menyebabkan ketidaksinkronan dengan database PostgreSQL yang sudah terinisialisasi.
- **Analisis Keamanan & Prinsip DevSecOps:** Menghilangkan penggunaan password lemah/default (`admin123`, `keycloakpass`) yang sering menjadi target eksploitasi pada deployment awal.

## Kotak Script 10 — File `scripts/validate-lab.sh`

Validasi statis dilakukan sebelum image dibangun. Script memeriksa JSON, kontrol client OIDC, role, placeholder secret, redirect URI eksak, Dockerfile non-root, dan sintaks Compose.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."

python3 - <<'PY'
import json
from pathlib import Path

realm_path = Path("realm/devsecops-lab-realm.json")
realm = json.loads(realm_path.read_text(encoding="utf-8"))

assert realm["realm"] == "devsecops-lab"
assert realm["bruteForceProtected"] is True

clients = realm["clients"]
assert len(clients) == 1
client = clients[0]
assert client["publicClient"] is False
assert client["standardFlowEnabled"] is True
assert client["implicitFlowEnabled"] is False
assert client["directAccessGrantsEnabled"] is False
assert client["serviceAccountsEnabled"] is False
assert client["fullScopeAllowed"] is False
assert client["redirectUris"] == ["http://localhost:5000/callback"]
assert all("*" not in uri for uri in client["redirectUris"])
assert client["attributes"]["pkce.code.challenge.method"] == "S256"
assert client["secret"] == "${FLASK_CLIENT_SECRET}"
role_mappers = [
    mapper
    for mapper in client["protocolMappers"]
    if mapper["name"] == "realm roles in identity claims"
]
assert len(role_mappers) == 1
assert role_mappers[0]["config"]["id.token.claim"] == "true"
assert role_mappers[0]["config"]["userinfo.token.claim"] == "true"

roles = {item["name"] for item in realm["roles"]["realm"]}
assert roles == {"viewer", "admin"}
users = {item["username"]: set(item["realmRoles"]) for item in realm["users"]}
assert users["mahasiswa1"] == {"viewer"}
assert users["adminlab"] == {"viewer", "admin"}

print("PASS: JSON realm dan kebijakan OIDC/RBAC valid.")
PY

python3 -m py_compile app/app.py

grep -q '^USER 10001:10001$' app/Dockerfile
grep -q 'read_only: true' compose.yaml
grep -q 'cap_drop:' compose.yaml

if [[ -f .env ]]; then
  docker compose config --quiet
else
  echo "INFO: .env belum ada; jalankan scripts/generate-env.sh sebelum validasi Compose."
fi

echo "PASS: validasi statis selesai."
```

### Penjelasan Detail Kotak Script 10
- **Fungsi dan Tujuan:** Menjalankan *policy-as-code* dan validasi sintaks statis terhadap definisi realm JSON, kode Python, Dockerfile, dan `compose.yaml` sebelum build dijalankan.
- **Bedah Alur Perintah:**
  - Blok Python inline mem-parsing `devsecops-lab-realm.json` dan memverifikasi *security invariants* OIDC/RBAC (`bruteForceProtected`, `pkce.code.challenge.method == "S256"`, larangan wildcard URI, larangan Implicit/Direct Grant, pemisahan role `mahasiswa1` vs `adminlab`).
  - `python3 -m py_compile`, `grep` kontrol hardening pada `Dockerfile` & `compose.yaml`, serta `docker compose config --quiet`.
- **Analisis Keamanan & Prinsip DevSecOps:** *Shift-left policy testing*; memastikan konfigurasi IAM yang lemah (seperti wildcard redirect URI atau public client tanpa sengaja) tertolak sebelum container dinyalakan.

## Kotak Script 11 — File `scripts/negative-tests.sh`

Pengujian negatif membuktikan bahwa kontrol menolak akses tanpa sesi, redirect URI tak terdaftar, permintaan Authorization Code tanpa PKCE, dan Resource Owner Password Grant. Password pengguna nyata tidak digunakan pada pengujian Direct Grant.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."
mkdir -p reports

set -a
# shellcheck disable=SC1091
source .env
set +a

failures=0

expect_status() {
  local name="$1"
  local expected="$2"
  local url="$3"
  local actual
  actual="$(curl --silent --output /dev/null --write-out '%{http_code}' "$url")"
  if [[ "$actual" == "$expected" ]]; then
    printf 'PASS: %s menghasilkan HTTP %s\n' "$name" "$actual"
  else
    printf 'FAIL: %s menghasilkan HTTP %s; diharapkan %s\n' "$name" "$actual" "$expected" >&2
    failures=$((failures + 1))
  fi
}

expect_status "viewer tanpa sesi" "302" "http://localhost:5000/viewer"
expect_status "admin tanpa sesi" "302" "http://localhost:5000/admin"
expect_status "callback dengan state tidak sah" "400" \
  "http://localhost:5000/callback?state=invalid-state&code=invalid-code"

bad_redirect_status="$(curl --silent --output reports/invalid-redirect.html \
  --write-out '%{http_code}' \
  --get 'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/auth' \
  --data-urlencode "client_id=${FLASK_CLIENT_ID}" \
  --data-urlencode 'response_type=code' \
  --data-urlencode 'scope=openid' \
  --data-urlencode 'redirect_uri=http://attacker.invalid/callback' \
  --data-urlencode 'code_challenge=AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA' \
  --data-urlencode 'code_challenge_method=S256')"

if [[ "$bad_redirect_status" == "400" ]]; then
  echo "PASS: redirect URI tidak terdaftar ditolak dengan HTTP 400."
else
  echo "FAIL: redirect URI tidak sah menghasilkan HTTP ${bad_redirect_status}." >&2
  failures=$((failures + 1))
fi

missing_pkce_response="$(curl --silent --output reports/missing-pkce.html \
  --write-out '%{http_code}\n%{redirect_url}' \
  --get 'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/auth' \
  --data-urlencode "client_id=${FLASK_CLIENT_ID}" \
  --data-urlencode 'response_type=code' \
  --data-urlencode 'scope=openid' \
  --data-urlencode 'redirect_uri=http://localhost:5000/callback')"
missing_pkce_status="${missing_pkce_response%%$'\n'*}"
missing_pkce_location="${missing_pkce_response#*$'\n'}"

if [[ "$missing_pkce_status" == "302" \
  && "$missing_pkce_location" == http://localhost:5000/callback\?error=invalid_request* \
  && "$missing_pkce_location" == *code_challenge_method* ]]; then
  echo "PASS: permintaan tanpa PKCE ditolak dengan error invalid_request pada callback terdaftar."
else
  echo "FAIL: permintaan tanpa PKCE tidak ditolak dengan error invalid_request pada callback terdaftar (HTTP ${missing_pkce_status})." >&2
  failures=$((failures + 1))
fi

direct_grant_status="$(curl --silent --output reports/direct-grant.json \
  --write-out '%{http_code}' \
  --request POST \
  --user "${FLASK_CLIENT_ID}:${FLASK_CLIENT_SECRET}" \
  --data-urlencode 'grant_type=password' \
  --data-urlencode 'username=nonexistent-user' \
  --data-urlencode 'password=not-a-real-password' \
  'http://keycloak.localhost:8080/realms/devsecops-lab/protocol/openid-connect/token')"

if [[ "$direct_grant_status" == "400" || "$direct_grant_status" == "401" ]]; then
  echo "PASS: Direct Access Grant dinonaktifkan dan permintaan ditolak."
else
  echo "FAIL: Direct Access Grant menghasilkan HTTP ${direct_grant_status}." >&2
  failures=$((failures + 1))
fi

printf 'Jumlah kegagalan: %d\n' "$failures"
exit "$failures"
```

> Perintah `curl --user` dapat membuat client secret terlihat sesaat pada daftar proses sistem. Jalankan hanya pada laptop laboratorium pengguna tunggal. Pada pipeline bersama, gunakan file konfigurasi sementara dengan permission ketat atau secret-aware test runner.

### Penjelasan Detail Kotak Script 11
- **Fungsi dan Tujuan:** Mengotomatiskan pengujian negatif terhadap aplikasi Flask dan endpoint OIDC Keycloak untuk membuktikan bahwa jalur serangan umum ditolak secara konsisten.
- **Bedah Alur Pengujian:**
  1. Akses `/viewer` dan `/admin` tanpa cookie sesi: harus di-redirect (`HTTP 302`) ke `/login`; callback dengan `state` palsu harus ditolak (`HTTP 400`).
  2. Request `/auth` dengan `redirect_uri=http://attacker.invalid/callback`: harus ditolak (`HTTP 400`).
  3. Request `/auth` tanpa parameter PKCE: Keycloak mengembalikan `HTTP 302` ke callback yang terdaftar dengan `error=invalid_request` dan pesan parameter PKCE yang hilang.
  4. Request `/token` dengan `grant_type=password`: harus ditolak (`HTTP 400/401`) karena Direct Access Grant dimatikan.
- **Analisis Keamanan & Prinsip DevSecOps:** *Security Verification as Code*. Membuktikan bahwa kontrol keamanan bekerja pada kondisi gagal/serangan (*fail-closed*), bukan sekadar menguji *happy path* login berhasil.

## Kotak Script 12 — File `scripts/collect-evidence.sh`

Script mengumpulkan evidence teknis tanpa mengekspor `.env`, cookie browser, atau token. Tetap tinjau seluruh berkas sebelum membagikannya.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "${BASH_SOURCE[0]}")/.."
mkdir -p reports

docker compose ps > reports/compose-ps.txt
docker compose images > reports/compose-images.txt
docker compose config --no-interpolate > reports/compose-no-interpolate.yaml
docker compose logs --no-color --tail 200 > reports/service-logs.txt

set -a
# shellcheck disable=SC1091
source .env
set +a

curl --fail --silent --show-error \
  http://localhost:9000/health/ready \
  > reports/keycloak-readiness.json

curl --fail --silent --show-error \
  http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration \
  > reports/openid-configuration.json

curl --fail --silent --show-error \
  http://localhost:5000/healthz \
  > reports/app-health.json

sha256sum \
  compose.yaml \
  realm/devsecops-lab-realm.json \
  app/Dockerfile \
  app/app.py \
  app/requirements.txt \
  > reports/source-sha256.txt

python3 - <<'PY'
from pathlib import Path

sensitive_names = {
    "POSTGRES_PASSWORD",
    "KC_BOOTSTRAP_ADMIN_PASSWORD",
    "FLASK_CLIENT_SECRET",
    "FLASK_SESSION_SECRET",
    "MAHASISWA_PASSWORD",
    "ADMINLAB_PASSWORD",
}
secrets = {}
for line in Path(".env").read_text(encoding="utf-8").splitlines():
    name, separator, value = line.partition("=")
    if separator and name in sensitive_names and value:
        secrets[name] = value.encode()

violations = []
for path in Path("reports").rglob("*"):
    if path.is_file():
        content = path.read_bytes()
        violations.extend((path, name) for name, value in secrets.items() if value in content)

if violations:
    for path, name in violations:
        print(f"FAIL: nilai {name} ditemukan di {path}")
    raise SystemExit(1)

print("PASS: pemindaian nilai kredensial pada reports/ bersih.")
PY

echo "PASS: evidence tersimpan pada reports/. Tinjau ulang sebelum dibagikan."
```

### Penjelasan Detail Kotak Script 12
- **Fungsi dan Tujuan:** Mengumpulkan bukti status layanan, konfigurasi Compose tanpa interpolasi secret, metadata OIDC discovery, status kesehatan, dan checksum source code ke direktori `reports/`.
- **Bedah Alur Perintah:**
  - `docker compose config --no-interpolate`: menyimpan struktur `compose.yaml` dengan mempertahankan placeholder `${...}` agar nilai secret dari `.env` tidak ikut terekspor.
  - `curl` ke `/health/ready`, `.well-known/openid-configuration`, dan `/healthz`: menangkap bukti kesiapan dan konfigurasi OIDC efektif.
  - `sha256sum ... > reports/source-sha256.txt`: mencatat integritas berkas sumber.
  - Pemindaian kredensial membandingkan nilai rahasia dari `.env` dengan semua file evidence, termasuk screenshot, tanpa mencetak nilainya.
- **Analisis Keamanan & Prinsip DevSecOps:** *Sanitized Audit Evidence*; memastikan bukti praktikum/audit dapat diverifikasi keasliannya tanpa menciptakan kebocoran kredensial sekunder di folder laporan.

## Kotak Perintah B — Memberikan Izin Eksekusi dan Membuat `.env`

```bash
$ chmod +x scripts/*.sh
$ ./scripts/generate-env.sh
$ ls -l .env
$ sed -n 's/^\([^=]*\)=.*/\1=<REDACTED>/p' .env
```

Simpan password `MAHASISWA_PASSWORD` dan `ADMINLAB_PASSWORD` ke password manager lokal. Jangan menyalinnya ke laporan. Perintah terakhir hanya menampilkan nama variabel dan harus mempertahankan nilai sebagai `<REDACTED>`.

### Penjelasan Detail Kotak Perintah B
- **Fungsi dan Tujuan:** Memberikan izin eksekusi pada skrip otomasi, membangkitkan file `.env` berisi secret acak, serta memverifikasi nama variabel tanpa mencetak nilai rahasianya.
- **Bedah Alur Perintah:**
  - `chmod +x scripts/*.sh`: menandai seluruh skrip Bash agar dapat dijalankan langsung.
  - `./scripts/generate-env.sh`: membuat `.env` berizin `0600`.
  - `sed -n 's/^\([^=]*\)=.*/\1=<REDACTED>/p' .env`: menyensor nilai di sebelah kanan `=` agar aman dilihat di terminal atau tangkapan layar.
- **Analisis Keamanan & Prinsip DevSecOps:** *Secret Masking* dan *Credential Hygiene* saat operasionalisasi lokal.

## Kotak Perintah C — Validasi Statis

```bash
$ ./scripts/validate-lab.sh
$ docker compose config --services
$ docker compose config --images
```

Keluaran minimum yang diharapkan:

```text
PASS: JSON realm dan kebijakan OIDC/RBAC valid.
PASS: validasi statis selesai.
db
keycloak
app
postgres:17.11-alpine3.24
quay.io/keycloak/keycloak:26.7.2
devsecops-bab09-flask:1.0
```

### Penjelasan Detail Kotak Perintah C
- **Fungsi dan Tujuan:** Memvalidasi seluruh konfigurasi statis (JSON realm, kode Python, Dockerfile, Compose) dan memastikan daftar service serta tag image yang ter-render sesuai spesifikasi.
- **Bedah Alur Perintah:**
  - `./scripts/validate-lab.sh`: menjalankan serangkaian *assertion* kebijakan OIDC/RBAC dan validasi sintaks.
  - `docker compose config --services` & `--images`: memverifikasi tidak ada *typo* pada nama layanan atau versi image yang dipin.
- **Analisis Keamanan & Prinsip DevSecOps:** *Fail-fast validation* sebelum proses *image pull* dan *container startup* yang memakan waktu.

## Kotak Perintah D — Build dan Menjalankan Laboratorium

```bash
$ docker compose pull
$ docker compose build --pull app
$ docker compose up -d
$ docker compose ps
$ docker compose logs --tail 100 keycloak
```

Tunggu sampai endpoint readiness dan aplikasi memberikan respons sukses.

```bash
$ until curl --fail --silent http://localhost:9000/health/ready >/dev/null; do sleep 3; done
$ curl --fail http://localhost:5000/healthz
$ curl --fail http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration | python3 -m json.tool | sed -n '1,30p'
```

Keluaran health yang sahih:

```json
{"status":"UP"}
```

### Hasil Eksekusi Aktual

- `docker compose pull` berhasil menarik PostgreSQL dan Keycloak, tetapi berakhir dengan status `1` karena Compose juga mencoba menarik image lokal `devsecops-bab09-flask:1.0` dari registry. Image aplikasi kemudian berhasil dibangun dengan `docker compose build --pull app`.
- Ringkasan output pull/build/up:

```text
Image postgres:17.11-alpine3.24 Pulled
Image quay.io/keycloak/keycloak:26.7.2 Pulled
Error response from daemon: pull access denied for devsecops-bab09-flask, repository does not exist or may require 'docker login'
Image devsecops-bab09-flask:1.0 Built
Container devsecops-bab09-db-1 Started
Container devsecops-bab09-db-1 Healthy
Container devsecops-bab09-keycloak-1 Started
Container devsecops-bab09-app-1 Started
```

- Startup pertama menemukan dua masalah yang diperbaiki sebelum pengujian: dependency `requests` belum ada pada image Flask, dan port layanan tidak dapat diakses dari host ketika layanan hanya terhubung ke network `internal: true`. `requests==2.32.5` ditambahkan; network dipisah menjadi `iam-net` internal untuk database dan `app-net` untuk aplikasi/Keycloak.
- Pada start berikutnya, ketiga service sehat/aktif. Cuplikan `docker compose ps` aktual:

```text
NAME                         IMAGE                              COMMAND                  SERVICE    CREATED          STATUS                    PORTS
devsecops-bab09-app-1        devsecops-bab09-flask:1.0          "gunicorn --bind=0.0…"   app        14 minutes ago   Up 14 minutes (healthy)   127.0.0.1:5000->5000/tcp
devsecops-bab09-db-1         postgres:17.11-alpine3.24          "docker-entrypoint.s…"   db         50 minutes ago   Up 50 minutes (healthy)   5432/tcp
devsecops-bab09-keycloak-1   quay.io/keycloak/keycloak:26.7.2   "/opt/keycloak/bin/k…"   keycloak   41 minutes ago   Up 38 seconds             127.0.0.1:8080->8080/tcp, 127.0.0.1:9000->9000/tcp, 8443/tcp
```

- Endpoint readiness Keycloak (`:9000/health/ready`) dan aplikasi (`:5000/healthz`) mengembalikan HTTP 200. Discovery memuat issuer `http://keycloak.localhost:8080/realms/devsecops-lab`; ringkasan tersimpan di `reports/openid-configuration.json`.
- JSON readiness aktual:

```json
{
  "status": "UP",
  "checks": [
    {"name": "Graceful Shutdown", "status": "UP"},
    {"name": "Keycloak database connections async health check", "status": "UP"},
    {"name": "Keycloak Initialized", "status": "UP"}
  ]
}
```

- Health aplikasi aktual: `{"status":"UP"}`. Discovery juga mengumumkan `code_challenge_methods_supported` berisi `plain` dan `S256`; client aplikasi tetap mewajibkan `S256`.
- Cuplikan log Keycloak:

```text
2026-12-12 23:44:33,753 INFO  [org.keycloak.exportimport.util.ImportUtils] (main) Realm 'devsecops-lab' imported
2026-12-12 23:44:33,764 INFO  [org.keycloak.services] (main) KC-SERVICES0032: Import finished successfully
2026-12-12 23:44:34,551 INFO  [io.quarkus] (main) Keycloak 26.7.2 on JVM ... started ... Listening on: http://0.0.0.0:8080. Management interface listening on http://0.0.0.0:9000.
```

Port container mendengarkan pada interface internalnya; port host tetap dipetakan hanya ke `127.0.0.1`. Output service lengkap ada di `reports/compose-ps.txt` dan `reports/service-logs.txt`.

### Penjelasan Detail Kotak Perintah D
- **Fungsi dan Tujuan:** Menarik image resmi PostgreSQL dan Keycloak, membangun image Flask dengan base image terbaru, menyalakan seluruh stack, dan memverifikasi readiness serta OIDC discovery endpoint.
- **Bedah Alur Perintah:**
  - `docker compose pull` & `build --pull app`: memastikan image terbaru sesuai tag yang dipin digunakan.
  - `until curl ... /health/ready`: menunggu Keycloak selesai melakukan migrasi database dan impor realm.
  - `curl ... /.well-known/openid-configuration`: memastikan metadata issuer (`keycloak.localhost:8080`) dapat diakses dan valid.
- **Analisis Keamanan & Prinsip DevSecOps:** Memastikan *service readiness* dan konsistensi `issuer` sebelum pengujian autentikasi dimulai.

## Kotak Perintah E — Menguji Login dan RBAC

1. Buka `http://localhost:5000`.
2. Pilih **Login** dan autentikasikan `mahasiswa1` menggunakan password yang tersimpan pada `.env`.
3. Pastikan halaman utama hanya menampilkan claim minimum yang telah disanitasi.
4. Buka endpoint **Viewer**; hasil harus HTTP 200.
5. Buka endpoint **Admin**; hasil harus HTTP 403 karena `mahasiswa1` tidak memiliki role `admin`.
6. Jalankan **Logout SSO**, kemudian login sebagai `adminlab`.
7. Ulangi akses Viewer dan Admin; keduanya harus HTTP 200.

Screenshot bukti aktual ditanam langsung di laporan. Tidak ada password, cookie sesi, client secret, atau token utuh yang terlihat.

**1. Halaman sebelum login**

![Halaman aplikasi sebelum login](./screenshots/01-home-before-login.png)

**2. Form login Keycloak**

![Form login Keycloak tanpa kredensial terisi](./screenshots/02-keycloak-login.png)

**3. Klaim minimum mahasiswa1**

![Klaim OIDC mahasiswa1 dengan role viewer](./screenshots/03-mahasiswa1-claims.png)

**4. mahasiswa1 — Viewer HTTP 200**

![Akses viewer berhasil untuk mahasiswa1](./screenshots/04-mahasiswa1-viewer-200.png)

**5. mahasiswa1 — Admin HTTP 403**

![Akses admin ditolak untuk mahasiswa1](./screenshots/05-mahasiswa1-admin-403.png)

**6. adminlab — Admin HTTP 200**

![Akses admin berhasil untuk adminlab](./screenshots/06-adminlab-admin-200.png)

Klaim tersanitasi aktual untuk `mahasiswa1` (subject disamarkan pada laporan):

```json
{
  "email": "mahasiswa1@example.invalid",
  "preferred_username": "mahasiswa1",
  "roles": ["viewer"],
  "sub": "<UUID disamarkan>"
}
```

Respons viewer yang diharapkan:

```json
{
  "message": "Role viewer diterima.",
  "result": "PASS",
  "user": "mahasiswa1"
}
```

Respons negatif admin untuk `mahasiswa1`:

```json
{
  "error": "forbidden",
  "required_role": "admin"
}
```

Hasil aktual: `mahasiswa1` menerima HTTP 200 pada `/viewer` dan HTTP 403 `forbidden` pada `/admin`. Setelah **Logout SSO**, `adminlab` menerima HTTP 200 pada `/viewer` dan `/admin`. Logout lokal juga diuji terpisah: login berikutnya langsung memakai sesi SSO Keycloak, sedangkan Logout SSO mengakhiri sesi terpusat.

Pengujian ini membedakan authentication success dari authorization success. `mahasiswa1` adalah identitas valid, tetapi konteks role-nya tidak memenuhi kebijakan endpoint `/admin`; respons 403 merupakan hasil yang benar.

### Penjelasan Detail Kotak Perintah E
- **Fungsi dan Tujuan:** Menguji alur OIDC Authorization Code + PKCE S256 secara end-to-end melalui browser serta memverifikasi pemisahan hak akses RBAC (`viewer` vs `admin`) dan fungsi SSO Logout.
- **Bedah Alur Pengujian:**
  - Login sebagai `mahasiswa1`: membuktikan autentikasi berhasil (HTTP 200 pada `/viewer`), namun otorisasi ditolak pada `/admin` (HTTP 403).
  - Logout SSO lalu login sebagai `adminlab`: membuktikan sesi SSO di Keycloak benar-benar terhapus sehingga pergantian akun berjalan bersih dan `/admin` mengembalikan HTTP 200.
- **Analisis Keamanan & Prinsip DevSecOps:** Menguji pemisahan *Authentication (AuthN)* dan *Authorization (AuthZ)* serta prinsip *Least Privilege*.

## Kotak Perintah F — Menjalankan Negative Test Otomatis

Keluar dari sesi browser sebelum pengujian agar cookie tidak memengaruhi observasi.

```bash
$ set -o pipefail
$ ./scripts/negative-tests.sh | tee reports/negative-tests.txt
```

Keluaran minimum:

```text
PASS: viewer tanpa sesi menghasilkan HTTP 302
PASS: admin tanpa sesi menghasilkan HTTP 302
PASS: callback dengan state tidak sah menghasilkan HTTP 400
PASS: redirect URI tidak terdaftar ditolak dengan HTTP 400.
PASS: permintaan tanpa PKCE ditolak dengan error invalid_request pada callback terdaftar.
PASS: Direct Access Grant dinonaktifkan dan permintaan ditolak.
Jumlah kegagalan: 0
```

### Penjelasan Detail Kotak Perintah F
- **Fungsi dan Tujuan:** Menjalankan pengujian negatif otomatis terhadap endpoint Flask dan Keycloak serta menyimpan hasilnya ke `reports/negative-tests.txt`.
- **Bedah Alur Perintah:**
  - `./scripts/negative-tests.sh | tee reports/negative-tests.txt`: menampilkan status setiap uji di layar sekaligus merekamnya sebagai artefak bukti.
- **Analisis Keamanan & Prinsip DevSecOps:** *Automated Negative Testing*; memastikan tidak ada regresi keamanan pada konfigurasi client OIDC maupun proteksi sesi aplikasi.

Hasil aktual tersimpan di `reports/negative-tests.txt`: keenam uji lulus dan jumlah kegagalan `0`. Untuk PKCE, Keycloak secara tepat mengembalikan redirect HTTP 302 ke callback terdaftar dengan `error=invalid_request`; test memeriksa tujuan dan error tersebut, bukan mengasumsikan respons HTTP 400.

## Kotak Perintah G — Memeriksa Hardening dan Persistensi

```bash
$ docker compose exec app id
$ docker inspect devsecops-bab09-app-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
$ docker compose exec app sh -c 'touch /should-fail'
$ docker compose exec app sh -c 'touch /tmp/allowed && test -f /tmp/allowed'
$ docker compose exec db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
$ docker compose restart keycloak
$ curl --fail http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration >/dev/null
```

Interpretasi:

- `id` pada app harus menunjukkan UID/GID `10001`.
- `ReadOnly=true`, `CapDrop=["ALL"]`, PID `100`, dan memory `268435456` membuktikan batas runtime aplikasi.
- Penulisan `/should-fail` harus gagal; penulisan `/tmp/allowed` harus berhasil.
- Realm tetap tersedia setelah restart karena state tersimpan pada volume PostgreSQL.

Hasil aktual (`reports/hardening-results.txt`):

```text
uid=10001(appuser) gid=10001(appgroup) groups=10001(appgroup)
ReadOnly=true CapDrop=["ALL"] Pids=100 Memory=268435456
touch /should-fail: Read-only file system (sesuai harapan)
touch /tmp/allowed: PASS
realm_count = 2
Keycloak restart: berhasil; endpoint discovery kembali HTTP 200
```

Nama container yang dibuat Compose dapat berbeda. Jika `devsecops-bab09-app-1` tidak ditemukan, peroleh nama aktual dengan `docker compose ps --format json` atau gunakan `docker compose ps`.

### Penjelasan Detail Kotak Perintah G
- **Fungsi dan Tujuan:** Memverifikasi kontrol hardening runtime pada container aplikasi Flask dan membuktikan persistensi data realm di volume PostgreSQL saat container Keycloak di-restart.
- **Bedah Alur Perintah:**
  - `exec app id` & `docker inspect`: memverifikasi UID `10001`, `ReadonlyRootfs`, `CapDrop`, `PidsLimit`, dan `Memory`.
  - `touch /should-fail` vs `touch /tmp/allowed`: uji negatif/positif filesystem *read-only* dan `tmpfs`.
  - `psql ... SELECT COUNT(*) FROM realm` + `docker compose restart keycloak`: membuktikan state IAM tersimpan persisten di database.
- **Analisis Keamanan & Prinsip DevSecOps:** Menggabungkan prinsip *container runtime hardening* (Bab 8) dengan *stateful data persistence* untuk layanan IAM.

## Kotak Perintah H — Mengumpulkan Evidence

```bash
$ ./scripts/collect-evidence.sh
$ find reports -type f -printf '%p\n' | sort
$ find reports -type f -print0 | sort -z | xargs -0 sha256sum > reports-manifest-sha256.txt
```

Hasil aktual:

```text
PASS: pemindaian nilai kredensial pada reports/ bersih.
PASS: evidence tersimpan pada reports/. Tinjau ulang sebelum dibagikan.
```

File yang terkumpul mencakup `compose-ps.txt`, `compose-images.txt`, `compose-no-interpolate.yaml`, `service-logs.txt`, readiness/app-health/discovery JSON, `negative-tests.txt`, `hardening-results.txt`, file hasil negative request, source checksum, laporan, dan enam screenshot. Manifest SHA-256 berisi 21 file dan lolos `sha256sum -c`; manifest bersifat rekursif agar semua screenshot ikut di-hash serta disimpan di luar `reports/` agar tidak meng-hash dirinya sendiri. Lihat [reports-manifest-sha256.txt](../reports-manifest-sha256.txt).

Pada PowerShell, pengganti perintah `find` adalah:

```powershell
PS> Get-ChildItem .\reports -File | Select-Object -ExpandProperty Name
PS> Get-FileHash .\reports\* -Algorithm SHA256
```

### Penjelasan Detail Kotak Perintah H
- **Fungsi dan Tujuan:** Mengarsipkan seluruh bukti eksekusi praktikum secara tersanitasi dan menghasilkan manifest hash SHA-256 untuk integritas laporan.
- **Bedah Alur Perintah:**
  - `./scripts/collect-evidence.sh`: mengumpulkan status container, konfigurasi non-interpolasi, metadata OIDC, dan memeriksa semua nilai kredensial sensitif dari `.env` pada `reports/`.
  - `find ... | xargs sha256sum`: mencatat hash kriptografis semua file evidence, termasuk screenshot.
- **Analisis Keamanan & Prinsip DevSecOps:** *Tamper-evident Audit Trail* yang bebas dari kebocoran token, password, dan secret.

## Tabel Verifikasi PASS/FAIL

| ID | Kontrol atau skenario | Evidence aktual | PASS | FAIL |
| --- | --- | --- | --- | --- |
| IAM-01 | PostgreSQL tidak memiliki port host | `reports/compose-ps.txt`; hanya port container `5432/tcp` | PASS — tidak ada mapping host | — |
| IAM-02 | Keycloak dan app hanya pada loopback | `reports/compose-ps.txt`; port host `127.0.0.1` | PASS — binding loopback | — |
| IAM-03 | Realm tersedia | Log import aktual dan discovery realm | PASS — realm berhasil diimpor dan discovery 200 | — |
| IAM-04 | Redirect URI eksak | Negative test: URI penyerang menghasilkan 400 | PASS — redirect tak terdaftar ditolak | — |
| IAM-05 | PKCE S256 diwajibkan | Negative test: request tanpa PKCE menerima `invalid_request` | PASS — request tanpa challenge ditolak | — |
| IAM-06 | Direct Access Grant dimatikan | `reports/direct-grant.json` (`unauthorized_client`); HTTP 400 | PASS — grant password ditolak | — |
| IAM-07 | State/nonce diverifikasi | Callback dengan state tidak sah menghasilkan 400; Authlib memvalidasi OIDC callback | PASS — state palsu ditolak; nonce divalidasi Authlib | — |
| IAM-08 | Viewer berhak membaca | Screenshot 04 dan hasil browser | PASS — `/viewer` HTTP 200 untuk `mahasiswa1` | — |
| IAM-09 | Viewer tidak menjadi admin | Screenshot 05 dan hasil browser | PASS — `/admin` HTTP 403 `forbidden` | — |
| IAM-10 | Admin aplikasi memperoleh akses minimum | Hasil browser dan screenshot 06 | PASS — `/viewer` dan `/admin` HTTP 200 untuk `adminlab` | — |
| IAM-11 | Token/secret bukan evidence | Pemindaian nilai kredensial lulus; tinjauan screenshot/log | PASS — tidak ada password, client/session secret, cookie, atau token utuh | — |
| IAM-12 | Aplikasi diperkeras | `reports/hardening-results.txt` | PASS — UID 10001, read-only, `CapDrop=ALL`, PID/memory limit | — |
| IAM-13 | State persisten | `realm_count=2` setelah restart; discovery 200 | PASS — realm tetap tersedia | — |
| IAM-14 | Logout dipahami secara tepat | Uji browser logout lokal dan SSO | PASS — logout lokal mempertahankan SSO; Logout SSO mengakhiri sesi | — |

## Troubleshooting dan Analisis Hasil

| Gejala | Penyebab yang mungkin | Diagnosis | Tindakan korektif |
| --- | --- | --- | --- |
| `keycloak.localhost` tidak dapat diakses | Resolver atau browser tidak menangani subdomain `.localhost` | `curl -v http://keycloak.localhost:8080` | Tambahkan `127.0.0.1 keycloak.localhost` ke hosts file; jangan mengganti issuer hanya pada satu komponen |
| Port loopback host tidak merespons saat service berada di network `internal: true` | Pada runtime ini, network internal saja tidak menyediakan port-forward host yang dapat digunakan | `docker compose ps` tidak menampilkan mapping dan `curl` menghasilkan HTTP 000 | Tempatkan `db` hanya pada `iam-net` internal; hubungkan `keycloak` dan `app` ke network `app-net` terpisah, tetap bind host ke `127.0.0.1` |
| Keycloak berulang kali restart | Database belum siap, kredensial berbeda dari volume lama, atau memory kurang | `docker compose logs db keycloak` | Pastikan DB healthy; bila data lab boleh dihapus, lakukan cleanup dengan `-v`, lalu buat ulang `.env` |
| Realm tidak berubah setelah JSON diedit | Import startup melewati realm yang sudah ada | Periksa log import dan Admin Console | Hapus volume hanya jika data lab boleh hilang, atau gunakan Admin API/migrasi terkontrol |
| `invalid_redirect_uri` saat browser membuka app | Browser helper mula-mula mengubah `localhost` menjadi `127.0.0.1`, sehingga callback tidak lagi cocok dengan URI eksak | Bandingkan parameter `redirect_uri` dan log Keycloak | Buka app dengan host `http://localhost:5000`; pertahankan allowlist eksak dan jangan menambahkan wildcard |
| Callback menghasilkan `mismatching_state` | Cookie hilang, login diulang pada tab lain, host berubah, atau callback direplay | Periksa host awal dan cookie tanpa mencetak token | Mulai flow baru pada host yang sama; jangan mematikan pemeriksaan state |
| Callback gagal memvalidasi issuer | Browser dan container memakai issuer berbeda | Periksa field `issuer` pada discovery | Pertahankan `keycloak.localhost` pada `KC_HOSTNAME` dan `OIDC_ISSUER` |
| Role tidak muncul pada klaim aplikasi | Mapper default `roles` hanya menambahkan realm role ke access token, bukan klaim ID Token/UserInfo yang dibaca aplikasi | Periksa klaim role yang tersanitasi dan protocol mapper `roles` | Tambahkan mapper realm role pada client dengan `id.token.claim=true` dan `userinfo.token.claim=true`; jangan menampilkan token untuk diagnosis |
| Gunicorn mencatat `Read-only file system: '/home/appuser'` | HOME user tidak tersedia saat root filesystem read-only | Periksa log awal app dan `HOME` dalam container | Arahkan `HOME=/tmp` pada tmpfs; verifikasi control socket Gunicorn berada di `/tmp` |
| Gunicorn gagal import `requests` | Integrasi Flask Authlib memerlukan transport HTTP Requests | Periksa traceback `ModuleNotFoundError: No module named 'requests'` | Pin `requests==2.32.5` di `app/requirements.txt`, lalu build ulang |
| `/admin` memberi 200 kepada `mahasiswa1` | Role assignment salah atau decorator tidak diterapkan | Periksa profil dan kode endpoint | Hapus role admin dari user viewer; pastikan `@require_role("admin")` aktif |
| Keycloak readiness 404 | Health belum aktif atau port manajemen salah | Periksa `KC_HEALTH_ENABLED` dan log | Gunakan image/konfigurasi terpin dan port 9000; rebuild bila build option berubah |
| Aplikasi `unhealthy` saat awal start | Keycloak belum siap, tetapi app sudah hidup | `docker compose ps` dan log kedua service | Tunggu readiness; tambahkan retry pada integrasi lingkungan produksi, jangan hanya mengandalkan startup order |
| Login otomatis terjadi setelah logout lokal | Sesi aplikasi terhapus, tetapi sesi SSO Keycloak masih aktif | Bandingkan `/logout` dengan `/logout-sso` | Gunakan RP-Initiated Logout bila tujuan pengguna adalah mengakhiri sesi SSO |
| `Permission denied` saat PostgreSQL start | Capability atau ownership volume tidak memadai | Baca log entrypoint database | Pertahankan capability minimum yang diperlukan image; jangan memberi `privileged: true` |

### Analisis Keamanan

1. **PKCE tidak menggantikan validasi redirect URI.** PKCE mengikat authorization code pada pembuat request, sedangkan redirect URI membatasi lokasi pengiriman respons. Keduanya menangani risiko berbeda dan harus diterapkan bersama.
2. **JWT yang dapat didekode belum tentu valid.** Keputusan akses hanya boleh memakai claim dari token yang signature, issuer, audience, waktu berlaku, algoritma, state, dan nonce-nya telah diverifikasi.
3. **RBAC harus diterapkan di resource server.** Keycloak menerbitkan role, tetapi endpoint Flask tetap wajib memeriksa role pada setiap request. Menyembunyikan menu Admin pada antarmuka tidak merupakan kontrol otorisasi.
4. **Logout memiliki beberapa lapisan.** Menghapus cookie aplikasi tidak otomatis menghapus sesi SSO atau mencabut access token yang telah diterbitkan. Token lokal umumnya tetap valid sampai expiry apabila tidak ada introspection atau mekanisme revocation tambahan.
5. **Realm import bukan pengganti backup.** JSON realm mendukung reproducibility konfigurasi, sedangkan database menyimpan state yang lebih luas. lingkungan produksi memerlukan backup terenkripsi dan uji restore versi-kompatibel.
6. **`start-dev` sengaja tidak aman untuk lingkungan produksi.** Kemudahan HTTP dan startup dinamis sesuai untuk eksplorasi lokal, tetapi tidak memenuhi kontrol lingkungan produksi.

## Catatan Windows dan Linux

| Lingkungan | Catatan |
| --- | --- |
| Windows + Docker Desktop | Jalankan script melalui Git Bash atau WSL. Pastikan drive tempat proyek berada dapat diakses Docker Desktop. |
| Windows PowerShell | Perintah Docker dapat dijalankan langsung, tetapi script Bash memerlukan Git Bash/WSL. Gunakan `Get-Content .env` dengan hati-hati agar secret tidak terekam. |
| Linux native | User harus menjadi anggota grup yang berhak mengakses Docker socket; keanggotaan grup `docker` setara dengan hak istimewa tinggi. |
| Semua platform | Bila `keycloak.localhost` tidak resolve, tambahkan mapping hosts secara administratif: `127.0.0.1 keycloak.localhost`. |

Lokasi hosts file:

- Linux: `/etc/hosts`
- Windows: `C:\Windows\System32\drivers\etc\hosts`

Perubahan hosts file memerlukan hak administrator. Pastikan hanya nama `keycloak.localhost` yang ditambahkan, bukan wildcard.

## Kotak Perintah I — Cleanup

Cleanup biasa mempertahankan volume database:

```bash
$ docker compose down --remove-orphans
```

Cleanup penuh berikut menghapus container, network, volume database, realm yang telah diimpor, dan image aplikasi lokal. Jalankan hanya apabila evidence sudah disimpan dan data laboratorium tidak lagi diperlukan.

```bash
$ docker compose down --volumes --remove-orphans
$ docker image rm devsecops-bab09-flask:1.0
```

File `.env` mengandung kredensial. Hapus melalui mekanisme aman yang tersedia pada sistem setelah laporan selesai, atau simpan terenkripsi bila laboratorium akan dilanjutkan.

### Penjelasan Detail Kotak Perintah I
- **Fungsi dan Tujuan:** Menghentikan dan membersihkan seluruh resource Docker Bab 9 setelah praktikum selesai, dengan opsi mempertahankan atau menghapus volume database PostgreSQL.
- **Bedah Alur Perintah:**
  - `docker compose down --remove-orphans`: menghentikan container dan menghapus network tanpa menghapus `keycloak-db-data`.
  - Tambahan `--volumes` dan `docker image rm`: menghapus seluruh state realm di database dan image aplikasi lokal.
- **Analisis Keamanan & Prinsip DevSecOps:** *Clean teardown* mencegah konflik port (`5000`, `8080`, `9000`) dan memastikan kredensial uji di `.env` tidak dibiarkan tanpa pengawasan.

## Latihan Mandiri

1. **Role `auditor` dan endpoint `/audit`:**
   Tambahkan role `auditor` pada `roles.realm` dan `scopeMappings` di `devsecops-lab-realm.json`, buat user `auditor1` dengan role `auditor`, dan tambahkan route `@app.get("/audit")` berdekorator `@require_role("auditor")`. Matriks hasil: `auditor1` → `/audit` HTTP 200, `/viewer` & `/admin` HTTP 403; `mahasiswa1` & `adminlab` → `/audit` HTTP 403.

2. **Access token lifespan 60 detik vs sesi Flask vs sesi SSO Keycloak:**
   *Access token lifespan* (60s) menentukan masa berlaku token untuk memanggil API/resource server. *Sesi Flask* (`PERMANENT_SESSION_LIFETIME=900` = 15 menit) menentukan berapa lama cookie sesi lokal di browser tetap valid tanpa login ulang ke Flask. *Sesi SSO Keycloak* (`ssoSessionIdleTimeout=900`, `ssoSessionMaxLifespan=28800`) menentukan berapa lama pengguna tetap login di IdP untuk mendapatkan token baru tanpa memasukkan password ulang.

3. **Group `kelas-a` dan kemudahan audit:**
   Menetapkan role ke group `kelas-a` lalu memasukkan user ke group tersebut memudahkan *role lifecycle* (joiner/mover/leaver) dibanding *direct role assignment*. Saat audit, cukup memeriksa keanggotaan group alih-alih mengaudit daftar role per individu satu per satu.

4. **Callback dengan nilai `state` acak:**
   Mengakses `/callback?state=random_invalid&code=fake` menghasilkan penolakan oleh Authlib (`OAuthError: mismatching_state`) dengan respons HTTP `400 Bad Request` (`{"error":"oidc_request_rejected"}`), membuktikan proteksi CSRF pada callback aktif.

5. **Mengubah 1 karakter pada ID Token:**
   Mengubah 1 karakter pada header, payload, atau signature JWT menyebabkan verifikasi kriptografis tanda tangan asimetris (RS256 menggunakan public key dari endpoint JWKS Keycloak) gagal (`BadSignatureError`), sehingga token wajib ditolak.

6. **Rancangan migrasi dari `start-dev` ke lingkungan produksi:**
   Jalankan Keycloak dengan mode `start`, letakkan di belakang *reverse proxy* TLS (Nginx/Traefik/Envoy) dengan `KC_PROXY_HEADERS=xforwarded`, gunakan secret manager (Vault/KMS) untuk DB password dan client secret, aktifkan backup PostgreSQL terenkripsi berkala, ekspos metrik `/metrics` hanya ke jaringan monitoring internal, dan jalankan minimal 2 replika Keycloak dengan *distributed cache* (Infinispan/JDBC_PING) untuk *High Availability*.

7. **Risiko miskonfigurasi OIDC:**
   *Wildcard redirect URI* memungkinkan *open redirect* / pencurian authorization code ke domain penyerang. `fullScopeAllowed: true` membocorkan seluruh role realm ke token client (*over-privileged token*). *Direct Access Grant* mengekspos password pengguna langsung ke aplikasi dan melewati MFA/SSO. *Client secret bersama* antar aplikasi menghilangkan akuntabilitas audit dan memperluas *blast radius* jika satu aplikasi bocor.

8. **Contoh Access Review Sederhana:**
   | User | Group | Direct Role | Inherited Role | Owner | Waktu Tinjau | Keputusan |
   |---|---|---|---|---|---|---|
   | `mahasiswa1` | `-` | `viewer` | `-` | Dosen Pengampu | 2026-12-08 | **Retain** (aktif semester berjalan) |
   | `adminlab` | `-` | `viewer, admin` | `-` | Admin Lab | 2026-12-08 | **Retain** (pantau berkala, MFA wajib) |

## Analisis Wajib Laporan

### 1. Masalah yang Muncul dan Cara Mendiagnosisnya
- **Image aplikasi dan dependency:** `docker compose pull` berakhir nonzero karena `devsecops-bab09-flask:1.0` adalah image lokal, bukan image registry; image Keycloak/PostgreSQL tetap berhasil ditarik. Build pertama berhasil, tetapi container app restart dengan `ModuleNotFoundError: No module named 'requests'`. Menambahkan pin `requests==2.32.5` lalu membangun ulang membuat Gunicorn sehat.
- **Port publish dan isolasi network:** Pada konfigurasi awal, semua service hanya berada di `iam-net` (`internal: true`); host tidak dapat mencapai readiness/app (HTTP 000) meski Keycloak berjalan. Solusi yang diuji: database tetap hanya di `iam-net`, sedangkan app dan Keycloak juga berbagi `app-net`; port host masih diikat ke `127.0.0.1`, dan port PostgreSQL tetap tidak dipublikasikan.
- **Role tidak hadir pada klaim aplikasi:** Login pertama berhasil, tetapi `mahasiswa1` memiliki `roles: []` dan `/viewer` memberi 403. Pemeriksaan Keycloak menunjukkan mapper realm-role default pada scope `roles` hanya mengaktifkan `access.token.claim`. Mapper client ditambahkan dengan klaim untuk ID Token dan UserInfo. Login baru menghasilkan `roles: ["viewer"]`; hasil viewer/admin kemudian sesuai matriks RBAC. Perubahan juga dicatat di `realm/devsecops-lab-realm.json` agar dapat direproduksi.
- **Callback browser dan URI eksak:** Browser helper sempat mengubah alamat app dari `localhost` menjadi `127.0.0.1`; Keycloak menolak `http://127.0.0.1:5000/callback` sebagai `invalid_redirect_uri`. Membuka halaman melalui `http://localhost:5000` membuat callback kembali ke URI terdaftar, tanpa menambah redirect alias atau wildcard.
- **Semantik uji PKCE:** Request tanpa PKCE tidak menghasilkan HTTP 400; Keycloak mengirim HTTP 302 ke callback terdaftar dengan `error=invalid_request` dan keterangan parameter PKCE yang hilang. Negative test diperbaiki untuk memeriksa tujuan redirect dan error semantik tersebut.
- **Root filesystem read-only:** Gunicorn sempat mencatat error saat mencoba membuat home di `/home/appuser`; healthcheck tetap UP. Menetapkan `HOME=/tmp` menggunakan tmpfs membuat control socket tersedia di `/tmp/.gunicorn/gunicorn.ctl` dan menghilangkan error startup.
- **Log pemeriksaan database saat inisialisasi:** PostgreSQL mencatat query `aurora_version()` dan beberapa tabel migration yang belum ada ketika Keycloak mulai memeriksa/membuat schema. Keycloak kemudian menyelesaikan inisialisasi, mengimpor realm, dan readiness menjadi UP; tidak ada perubahan manual pada database. Pesan tersebut dicatat sebagai non-blocking pada run ini, bukan bukti kegagalan persistensi.
- **Issuer OIDC:** Tidak ditemukan issuer mismatch setelah alamat browser dibetulkan. Discovery aktual dan `OIDC_ISSUER` sama-sama menggunakan `http://keycloak.localhost:8080/realms/devsecops-lab`.
- **Logout lokal vs SSO:** Pengujian aktual membuktikan `/logout` menghapus sesi Flask tetapi login selanjutnya menggunakan kembali sesi SSO tanpa password. `/logout-sso` meminta konfirmasi Keycloak dan setelahnya sesi lokal/SSO berakhir.

### 2. Risiko Keamanan dan Operasional yang Relevan
- **Risiko Keamanan:**
  1. *Penggunaan `start-dev` dan HTTP Plaintext:* Mengirimkan authorization code, cookie sesi (`SESSION_COOKIE_SECURE=False`), dan kredensial login tanpa enkripsi TLS rentan terhadap penyadapan (*MITM*) jika keluar dari antarmuka loopback.
  2. *Konsentrasi Identitas (Single Point of Compromise):* Dengan SSO terpusat, kompromi akun administrator IdP (`kcadmin`) atau kebocoran kunci privat realm berdampak ke seluruh aplikasi yang terhubung.
  3. *Sesi Token Statis:* Access token JWT tetap berlaku hingga `exp` (300 detik) meskipun user sudah logout lokal, kecuali ada mekanisme *token introspection* atau *back-channel logout*.
- **Risiko Operasional:**
  1. *Realm Import Idempotency:* Mengubah `devsecops-lab-realm.json` tidak otomatis memperbarui realm yang sudah tersimpan di volume PostgreSQL `keycloak-db-data`.
  2. *Dependency Startup Order:* `depends_on` tanpa `condition: service_healthy` pada layanan Keycloak membuat `app` bisa gagal mengambil metadata OIDC saat startup awal jika Keycloak belum siap.

### 3. Rekomendasi Menuju *Production-Like Environment*
1. **Transport & Mode Produksi:** Jalankan Keycloak dengan perintah `start` (bukan `start-dev`), aktifkan HTTPS end-to-end di balik *reverse proxy* TLS dengan sertifikat CA valid, dan set `SESSION_COOKIE_SECURE=True` pada Flask.
2. **Manajemen Rahasia & Kredensial:** Pindahkan kredensial `.env` ke *Secret Manager* (Vault/AWS Secrets Manager/Kubernetes Secrets) dan aktifkan MFA wajib untuk seluruh akun administratif (`kcadmin` dan `adminlab`).
3. **Arsitektur Jaringan & High Availability:** Pisahkan `db` pada network `internal: true` tanpa akses internet, jalankan minimal 2 instance Keycloak di belakang load balancer, serta aktifkan backup database terenkripsi dengan uji *restore* berkala.
4. **Audit & Monitoring Terpusat:** Kirimkan event audit login/kegagalan Keycloak dan log akses Gunicorn ke SIEM terpusat tanpa mencatat token/cookie, serta terapkan *automated negative tests* di pipeline CI/CD sebelum deployment.

## Rujukan Utama

1. Keycloak, *Running Keycloak in a Container*: https://www.keycloak.org/server/containers
2. Keycloak, *Downloads*: https://www.keycloak.org/downloads
3. Keycloak, *Importing and Exporting Realms*: https://www.keycloak.org/server/importExport
4. Keycloak, *Tracking Instance Status with Health Checks*: https://www.keycloak.org/observability/health
5. Keycloak, *Securing Applications and Services with OpenID Connect*: https://www.keycloak.org/securing-apps/oidc-layers
6. Keycloak, *Server Administration Guide*: https://www.keycloak.org/docs/latest/server_admin/
7. OpenID Foundation, *OpenID Connect Core 1.0 incorporating errata set 2*: https://openid.net/specs/openid-connect-core-1_0.html
8. IETF, *RFC 9700 — Best Current Practice for OAuth 2.0 Security*: https://www.rfc-editor.org/rfc/rfc9700
9. IETF, *RFC 7636 — Proof Key for Code Exchange*: https://www.rfc-editor.org/rfc/rfc7636
10. IETF, *RFC 6761 — Special-Use Domain Names*: https://www.rfc-editor.org/rfc/rfc6761
11. Authlib, *Web OAuth Clients*: https://docs.authlib.org/en/stable/oauth2/client/web/index.html
12. PostgreSQL Official Image: https://hub.docker.com/_/postgres
13. Flask on PyPI: https://pypi.org/project/Flask/
14. Authlib on PyPI: https://pypi.org/project/Authlib/
15. Gunicorn on PyPI: https://pypi.org/project/gunicorn/

> **Prinsip evidence:** hasil yang dianggap PASS harus menunjukkan bukan hanya keberhasilan login, tetapi juga penolakan konsisten terhadap identitas, alur, redirect, dan role yang tidak memenuhi kebijakan. Token, cookie sesi, password, dan client secret bukan evidence yang boleh dimasukkan ke laporan.
