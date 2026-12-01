# Laporan Praktikum DevSecOps — Bab 7
## Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

- **Mata Kuliah:** Praktikum DevSecOps
- **Topik:** Resource Monitoring, Time-Series Metrics, Recording Rules, Alerting, and Observability
- **Lokasi Kerja:** `/home/rahadyan/docker-lab/bab-7`
- **Tanggal Penyusunan:** 17 November 2026

---

# Cheatsheet Bab 7 — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

Seluruh contoh terminal menggunakan Bash pada Linux atau WSL 2 di Windows.

> **Batas interpretasi.** Pada Linux, Node Exporter dan cAdvisor dapat mengamati resource host Linux dan container Docker. Pada Docker Desktop Windows/WSL 2, keduanya terutama mengamati mesin virtual Linux tempat Docker Engine berjalan, bukan seluruh resource native Windows. Perbedaan ini wajib dicatat dalam laporan.

| Kotak | Nama file | Fungsi |
|---:|---|---|
| 1 | `.env.example` | Template akun Grafana dan integrasi opsional Bab 6 |
| 2 | `.gitignore` | Mencegah credential dan evidence lokal masuk repository |
| 3 | `compose.yaml` | Menjalankan Prometheus, Grafana, Node Exporter, cAdvisor, dan generator beban |
| 4 | `prometheus/prometheus.yml` | Mendefinisikan interval, target scrape, dan rule files |
| 5 | `prometheus/rules/recording-rules.yml` | Membuat time series turunan untuk dashboard |
| 6 | `prometheus/rules/alert-rules.yml` | Mendefinisikan alert target dan resource |
| 7 | `prometheus/tests/rules.test.yml` | Unit test untuk alert `TargetDown` |
| 8 | `grafana/provisioning/datasources/datasources.yml` | Provisioning Prometheus dan PostgreSQL Bab 6 |
| 9 | `grafana/provisioning/dashboards/provider.yml` | Provisioning direktori dashboard |
| 10 | `grafana/dashboards/bab-7-overview.json` | Dashboard resource yang dapat direproduksi |
| 11 | `scripts/verify-stack.sh` | Verifikasi endpoint, target, rule, dan query PromQL |
| 12 | `scripts/connect-bab6.sh` | Integrasi opsional log PostgreSQL Bab 6 dengan role read-only |

## Arsitektur Ringkas

```mermaid
flowchart TD
    N["Node Exporter"] -->|"host metrics"| P["Prometheus"]
    C["cAdvisor"] -->|"container metrics"| P
    P -->|"PromQL"| G["Grafana"]
    D["PostgreSQL Bab 6"] -.->|"log query opsional"| G
    L["Load generator"] -->|"resource pressure"| C
```

Endpoint exporter tidak dipublikasikan ke host. Prometheus mengaksesnya melalui jaringan internal Compose. Hanya antarmuka Prometheus (`127.0.0.1:9090`) dan Grafana (`127.0.0.1:3000`) yang dapat diakses dari laptop.

## Kotak Perintah A — Menyiapkan Direktori Bab 7

```bash
mkdir -p ~/docker-lab/bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd ~/docker-lab/bab-7
```

Struktur akhir:

```text
bab-7/
├── .env.example
├── .env
├── .gitignore
├── compose.yaml
├── prometheus/
│   ├── prometheus.yml
│   ├── rules/
│   │   ├── recording-rules.yml
│   │   └── alert-rules.yml
│   └── tests/
│       └── rules.test.yml
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/datasources.yml
│   │   └── dashboards/provider.yml
│   └── dashboards/
│       └── bab-7-overview.json
├── scripts/
│   ├── verify-stack.sh
│   └── connect-bab6.sh
└── reports/
```

## Kotak Script 1 — File `.env.example`

> **Nama file:** `.env.example`  
> **Lokasi:** `~/docker-lab/bab-7/.env.example`  
> **Buka editor:** `nano .env.example`

```dotenv
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=grafanaadmin123
GRAFANA_DB_USER=grafana_reader
GRAFANA_DB_PASSWORD=grafanareaderpass123
POSTGRES_DB=labdb
```

Aktifkan konfigurasi lokal:

```bash
cp .env.example .env
chmod 600 .env
```

Credential tersebut bersifat sintetis. Pada lingkungan produksi, gunakan secret manager, TLS, rotasi credential, dan kontrol akses berdasarkan peran.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 1
1. **Fungsi dan Tujuan File:**
   - File `.env.example` merupakan cetak biru (template) konfigurasi lingkungan lokal yang aman. Berisi variabel autentikasi Grafana serta kredensial pembacaan database PostgreSQL Bab 6.
   - Dengan menduplikasi template ini menjadi `.env` (`cp .env.example .env`) dan mengunci izinnya (`chmod 600 .env`), kredensial tidak pernah ditulis mentah (*hardcoded*) di dalam `compose.yaml` maupun terekspos ke repositori Git.
2. **Bedah Konfigurasi:**
   - `GRAFANA_ADMIN_USER=admin` & `GRAFANA_ADMIN_PASSWORD=grafanaadmin123`: Akun administratif awal untuk mengakses dasbor Grafana.
   - `GRAFANA_DB_USER=grafana_reader` & `GRAFANA_DB_PASSWORD=grafanareaderpass123`: Akun database terisolasi dengan hak akses read-only yang dirancang khusus untuk datasource Grafana, mematuhi prinsip *Least Privilege*.
   - `POSTGRES_DB=labdb`: Basis data target tempat schema tabel log disimpan.
3. **Analisis Keamanan & DevSecOps:**
   - Penggunaan `chmod 600 .env` membatasi izin baca-tulis eksklusif hanya untuk pemilik proses (*file owner*), mencegah *information disclosure* antar pengguna pada sistem multi-user.
   - Untuk lingkungan produksi (*production-like*), manajemen rahasia wajib dialihkan ke vault eksternal (misal: HashiCorp Vault, AWS Secrets Manager) atau mekanisme runtime secrets (Docker/K8s Secrets) dengan rotasi kredensial otomatis.

## Kotak Script 2 — File `.gitignore`

> **Nama file:** `.gitignore`  
> **Lokasi:** `~/docker-lab/bab-7/.gitignore`  
> **Buka editor:** `nano .gitignore`

```gitignore
.env
reports/*
!reports/.gitkeep
*.log
```



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 2
1. **Fungsi dan Tujuan File:**
   - File `.gitignore` menginstruksikan Git untuk mengecualikan berkas sensitif, artefak sementara, dan log lokal agar tidak terunggah ke *remote repository*.
2. **Bedah Konfigurasi:**
   - `.env`: Menghalangi kebocoran kata sandi dan token lingkungan lokal.
   - `reports/*` & `!reports/.gitkeep`: Mencegah file luaran sementara (hasil tangkapan layar, file PDF) mengotori commit Git, namun tetap menjaga direktori `reports/` tetap ada dalam pohon repositori.
   - `*.log`: Mengabaikan berkas riwayat log eksekusi proses lokal.
3. **Analisis Keamanan & DevSecOps:**
   - Kebocoran file `.env` di repositori publik/privat merupakan salah satu vektor serangan awal paling fatal (*credential exposure*). Aturan ini adalah kontrol preventif lapis pertama dalam siklus CI/CD DevSecOps.

## Kotak Script 3 — File `compose.yaml`

> **Nama file:** `compose.yaml`  
> **Lokasi:** `~/docker-lab/bab-7/compose.yaml`  
> **Buka editor:** `nano compose.yaml`  
> **Petunjuk:** image dipin ke release stabil yang diverifikasi pada 22 Agustus 2026. Pin digest tetap disarankan sebelum pelaksanaan kelas.

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.14.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.path=/prometheus
      - --storage.tsdb.retention.time=7d
      - --web.console.libraries=/usr/share/prometheus/console_libraries
      - --web.console.templates=/usr/share/prometheus/consoles
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    networks:
      - monitoring-net
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  grafana:
    image: grafana/grafana:13.1.4
    environment:
      GF_SECURITY_ADMIN_USER: ${GRAFANA_ADMIN_USER}
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_ADMIN_PASSWORD}
      GF_USERS_ALLOW_SIGN_UP: "false"
      GF_AUTH_ANONYMOUS_ENABLED: "false"
      GRAFANA_DB_USER: ${GRAFANA_DB_USER}
      GRAFANA_DB_PASSWORD: ${GRAFANA_DB_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks:
      - monitoring-net
    depends_on:
      - prometheus
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  node-exporter:
    image: prom/node-exporter:v1.12.1
    command:
      - --path.rootfs=/host
      - --collector.filesystem.mount-points-exclude=^/(dev|proc|sys|var/lib/docker/.+|var/lib/containers/storage/.+)($|/)
    pid: host
    volumes:
      - /:/host:ro
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped

  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    privileged: true
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker:/var/lib/docker:ro
    networks:
      - monitoring-net
    restart: unless-stopped

  load-generator:
    image: alpine:3.20
    command:
      - /bin/sh
      - -c
      - while :; do :; done
    cpus: 0.50
    mem_limit: 64m
    profiles:
      - load
    networks:
      - monitoring-net
    read_only: true
    security_opt:
      - no-new-privileges:true

volumes:
  prom-data:
  grafana-data:

networks:
  monitoring-net:
    name: bab7-monitoring-net
    driver: bridge
```

`privileged: true` pada cAdvisor merupakan pengecualian berisiko karena collector membaca metadata host dan runtime container. Konfigurasi ini hanya untuk laptop lab terisolasi. Pada lingkungan produksi, gunakan integrasi monitoring yang sesuai platform dan kurangi privilege berdasarkan hasil pengujian nyata.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 3
1. **Fungsi dan Tujuan File:**
   - `compose.yaml` adalah orkestrator deklaratif (*Infrastructure as Code*) yang menyusun seluruh ekosistem monitoring: database metrik Prometheus, visualisasi Grafana, pengekspor metrik host (Node Exporter), pengekspor metrik container (cAdvisor), dan simulasi generator beban kerja (*Load Generator*).
2. **Bedah Konfigurasi & Layanan:**
   - **Prometheus (`prom/prometheus:v3.14.0`)**: 
     - `--storage.tsdb.retention.time=7d`: Membatasi retensi penyimpanan time-series selama 7 hari agar konsumsi disk terkendali.
     - Volume `./prometheus:/etc/prometheus:ro`: Membaca konfigurasi dan aturan rules secara aman (*read-only*).
   - **Grafana (`grafana/grafana:13.1.4`)**:
     - `GF_USERS_ALLOW_SIGN_UP: "false"` & `GF_AUTH_ANONYMOUS_ENABLED: "false"`: Mematikan pendaftaran mandiri dan akses anonim demi menegakkan autentikasi wajib.
     - `./grafana/provisioning:/etc/grafana/provisioning:ro`: Otomatisasi datasource dan dashboard tanpa campur tangan antarmuka grafis (*gitops-ready*).
   - **Node Exporter (`prom/node-exporter:v1.12.1`)**:
     - `pid: host`: Memetakan namespace PID ke host Linux agar pengekspor dapat melihat utilisasi proses sistem secara utuh.
     - `/:/host:ro,rslave`: Mount root host secara read-only dengan propagasi slave agar aman dari mutasi file.
     - `read_only: true`: Mengunci filesystem container sendiri.
   - **cAdvisor (`ghcr.io/google/cadvisor:v0.60.5`)**:
     - Membaca metadata `/var/run`, `/sys`, dan `/var/lib/docker` untuk mengukur CPU, RAM, I/O per cgroup container.
   - **Load Generator (`alpine:3.20`)**:
     - Dibatasi secara ketat (`cpus: 0.50`, `mem_limit: 64m`) dan menggunakan Compose profile `load` agar hanya menyala saat pengujian beban dijalankan secara eksplisit.
3. **Analisis Keamanan & DevSecOps:**
   - **Isolasi Jaringan (Network Binding)**: Hanya port Prometheus (`127.0.0.1:9090`) dan Grafana (`127.0.0.1:3000`) yang dipublikasikan ke host lokal. Port Node Exporter (9100) dan cAdvisor (8080) **tidak dipublikasikan keluar**, melainkan hanya bisa dicapai oleh Prometheus di dalam virtual network `bab7-monitoring-net`.
   - **Hardening Container**: Semua service dilengkapi `security_opt: ["no-new-privileges:true"]` untuk mencegah eskalasi privilege melalui eksekusi SUID/SGID.
   - **Risiko cAdvisor Privileged**: `privileged: true` pada cAdvisor memberikan izin kernel tingkat tinggi untuk mengakses cgroups. Pada lingkungan produksi, disarankan memakai solusi agent platform bawaan (misal Kubelet summary API pada Kubernetes).

## Kotak Script 4 — File `prometheus/prometheus.yml`

> **Nama file:** `prometheus.yml`  
> **Lokasi:** `~/docker-lab/bab-7/prometheus/prometheus.yml`  
> **Buka editor:** `nano prometheus/prometheus.yml`

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
  external_labels:
    environment: lab
    chapter: "7"

rule_files:
  - /etc/prometheus/rules/recording-rules.yml
  - /etc/prometheus/rules/alert-rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets:
          - prometheus:9090

  - job_name: node-exporter
    static_configs:
      - targets:
          - node-exporter:9100

  - job_name: cadvisor
    static_configs:
      - targets:
          - cadvisor:8080
```

Timeout dibuat lebih pendek daripada interval scrape. Nilai 15 detik sesuai untuk observasi laboratorium, tetapi bukan angka universal untuk lingkungan produksi karena resolusi yang lebih rapat meningkatkan trafik, CPU, dan kebutuhan storage.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 4
1. **Fungsi dan Tujuan File:**
   - File `prometheus/prometheus.yml` mengontrol mekanisme penarikan metrik (*scraping engine*), siklus evaluasi alert/recording rules, serta daftar endpoint target yang dipantau.
2. **Bedah Konfigurasi:**
   - `scrape_interval: 15s`: Interval reguler penarikan data dari setiap target.
   - `scrape_timeout: 10s`: Batas waktu maksimum HTTP request per scrape. Dibuat lebih pendek daripada interval (15s) untuk mencegah penumpukan thread scraping ketika target mengalami latensi tinggi (*scraping congestion*).
   - `evaluation_interval: 15s`: Frekuensi evaluasi matematis pada seluruh recording rules dan alert rules.
   - `external_labels`: Menambahkan dimensi identifikasi global (`environment: lab`, `chapter: "7"`) pada setiap deret waktu.
   - `scrape_configs`: Mengarahkan Prometheus ke hostname internal Docker Compose:
     1. `prometheus:9090` (self-monitoring)
     2. `node-exporter:9100` (metrik host Linux)
     3. `cadvisor:8080` (metrik container Docker)
3. **Analisis Keamanan & DevSecOps:**
   - Penggunaan nama host Compose internal memanfaatkan Docker Embedded DNS, mengeliminasi kebutuhan mencatat IP statis dan menjaga komunikasi tetap tertutup di dalam bridge network.

## Kotak Script 5 — File `prometheus/rules/recording-rules.yml`

> **Nama file:** `recording-rules.yml`  
> **Lokasi:** `~/docker-lab/bab-7/prometheus/rules/recording-rules.yml`  
> **Buka editor:** `nano prometheus/rules/recording-rules.yml`

```yaml
groups:
  - name: bab7-resource-recording
    interval: 15s
    rules:
      - record: instance:node_cpu_utilisation:ratio_rate5m
        expr: |
          1 - avg by (instance) (
            rate(node_cpu_seconds_total{mode="idle"}[5m])
          )

      - record: instance:node_memory_utilisation:ratio
        expr: |
          1 - (
            node_memory_MemAvailable_bytes
            /
            node_memory_MemTotal_bytes
          )

      - record: instance:node_filesystem_avail:ratio
        expr: |
          node_filesystem_avail_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }
          /
          node_filesystem_size_bytes{
            fstype!~"tmpfs|overlay|squashfs|nsfs"
          }

      - record: container:cpu_usage_cores:rate1m
        expr: |
          sum by (name) (
            rate(container_cpu_usage_seconds_total{name!=""}[1m])
          )

      - record: container:memory_working_set_bytes:sum
        expr: |
          sum by (name) (
            container_memory_working_set_bytes{name!=""}
          )
```

Recording rule mengurangi pengulangan query dashboard. Nama rule menyatakan agregasi, rasio, dan jendela waktu agar semantiknya tidak ambigu.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 5
1. **Fungsi dan Tujuan File:**
   - `prometheus/rules/recording-rules.yml` mendefinisikan ekspresi kalkulasi time-series turunan (*pre-computed metrics*) yang dievaluasi secara periodik oleh Prometheus.
2. **Bedah Konfigurasi Rules:**
   - `instance:node_cpu_utilisation:ratio_rate5m`:
     - Menghitung utilisasi CPU host sebenarnya: `1 - (idle CPU rate 5m)`. Menggunakan `rate()` pada counter `node_cpu_seconds_total` mode idle, bukan membaca counter mentah yang terus bertambah.
   - `instance:node_memory_utilisation:ratio`:
     - Menghitung rasio pemakaian memori host: `1 - (MemAvailable / MemTotal)`. `MemAvailable` lebih akurat daripada `MemFree` karena memperhitungkan memori cache/buffer yang dapat direklamasi kernel.
   - `instance:node_filesystem_avail:ratio`:
     - Menghitung sisa kapasitas disk dengan memfilter filesystem semu (`tmpfs|overlay|squashfs|nsfs`).
   - `container:cpu_usage_cores:rate1m`:
     - Mengagregasikan penggunaan core CPU tiap container dalam rentang jendela 1 menit.
   - `container:memory_working_set_bytes:sum`:
     - Menghitung memori *working set* container (memori yang tidak dapat dilepaskan kernel tanpa swap atau OOM kill).
3. **Analisis Keamanan & DevSecOps:**
   - **Efisiensi & Anti-DoS Grafana**: Tanpa recording rules, setiap kali dasbor Grafana di-refresh oleh banyak pengguna, Prometheus harus melakukan parsing dan agregasi berat ke ribuan deret waktu secara real-time. Recording rule menyimpan hasil agregasi menjadi satu series baru, menghemat beban CPU dan I/O database secara drastis.

## Kotak Script 6 — File `prometheus/rules/alert-rules.yml`

> **Nama file:** `alert-rules.yml`  
> **Lokasi:** `~/docker-lab/bab-7/prometheus/rules/alert-rules.yml`  
> **Buka editor:** `nano prometheus/rules/alert-rules.yml`

```yaml
groups:
  - name: bab7-resource-alerts
    interval: 15s
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 1m
        labels:
          severity: warning
          category: availability
        annotations:
          summary: "Target {{ $labels.instance }} tidak dapat discrape"
          description: "Job {{ $labels.job }} gagal discrape selama sedikitnya satu menit."

      - alert: HostHighCPU
        expr: instance:node_cpu_utilisation:ratio_rate5m > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Utilisasi CPU host melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."

      - alert: HostLowAvailableMemory
        expr: instance:node_memory_utilisation:ratio > 0.90
        for: 5m
        labels:
          severity: warning
          category: saturation
        annotations:
          summary: "Memori host yang digunakan melampaui 90 persen"
          description: "Nilai saat ini adalah {{ $value | humanizePercentage }}."

      - alert: ContainerHighCPU
        expr: container:cpu_usage_cores:rate1m > 0.30
        for: 1m
        labels:
          severity: info
          category: saturation
        annotations:
          summary: "Container {{ $labels.name }} memakai CPU tinggi"
          description: "Rata-rata satu menit adalah {{ $value }} core CPU."

      - alert: PrometheusRuleEvaluationFailure
        expr: increase(prometheus_rule_evaluation_failures_total[5m]) > 0
        for: 1m
        labels:
          severity: warning
          category: monitoring
        annotations:
          summary: "Evaluasi rule Prometheus mengalami kegagalan"
          description: "Periksa status rule, ekspresi PromQL, dan log Prometheus."
```

Threshold merupakan parameter eksperimen, bukan standar lingkungan produksi. Baseline, kapasitas host, karakter workload, dan SLO harus menentukan nilai operasional yang sebenarnya.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 6
1. **Fungsi dan Tujuan File:**
   - `prometheus/rules/alert-rules.yml` mendefinisikan logika ambang batas (*threshold*) kondisi anomali atau kegagalan sistem untuk memicu notifikasi peringatan (*firing alerts*).
2. **Bedah Konfigurasi Alert:**
   - `TargetDown`:
     - Pemicu: `up == 0` selama durasi `for: 1m`.
     - Kategori: `availability`, Severity: `warning`.
     - Fungsi: Mendeteksi exporter atau service yang mati/tidak dapat dihubungi.
   - `HostHighCPU`:
     - Pemicu: Utilisasi CPU host melampaui 90% (`> 0.90`) selama `for: 5m`.
     - Kategori: `saturation`.
   - `HostLowAvailableMemory`:
     - Pemicu: Pemakaian RAM host melampaui 90% selama `for: 5m`.
   - `ContainerHighCPU`:
     - Pemicu: Container mengonsumsi lebih dari 0.30 core CPU selama `for: 1m`.
   - `PrometheusRuleEvaluationFailure`:
     - Pemicu: Adanya kegagalan evaluasi rule PromQL dalam 5 menit terakhir.
3. **Analisis Keamanan & DevSecOps:**
   - **Pencegahan Alert Fatigue**: Klausul `for` (misal `1m` atau `5m`) sangat krusial agar lonjakan transien singkat (*transient spike*) tidak langsung membunyikan alarm ke tim operasi.
   - **Standar Golden Signals**: Aturan alert mencakup pilar utama keandalan (Availability dan Saturation).

## Kotak Script 7 — File `prometheus/tests/rules.test.yml`

> **Nama file:** `rules.test.yml`  
> **Lokasi:** `~/docker-lab/bab-7/prometheus/tests/rules.test.yml`  
> **Buka editor:** `nano prometheus/tests/rules.test.yml`

```yaml
rule_files:
  - /etc/prometheus/rules/alert-rules.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'up{job="node-exporter",instance="node-exporter:9100"}'
        values: '1 0 0 0'

    alert_rule_test:
      - eval_time: 2m
        alertname: TargetDown
        exp_alerts:
          - exp_labels:
              job: node-exporter
              instance: node-exporter:9100
              severity: warning
              category: availability
            exp_annotations:
              summary: "Target node-exporter:9100 tidak dapat discrape"
              description: "Job node-exporter gagal discrape selama sedikitnya satu menit."
```

Unit test memeriksa logika rule secara deterministik tanpa menunggu kegagalan nyata. Runtime test tetap diperlukan karena unit test tidak membuktikan target, jaringan, atau notifikasi berfungsi.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 7
1. **Fungsi dan Tujuan File:**
   - `prometheus/tests/rules.test.yml` adalah berkas pengujian unit (*Unit Test*) berbasis tool resmi `promtool` untuk menguji kebenaran logika firing alert secara deterministik.
2. **Bedah Konfigurasi Test:**
   - `input_series`: Mensimulasikan kondisi sintetis target `node-exporter` dengan deret nilai metrik `1 0 0 0` pada interval 1 menit (artinya target normal pada menit 0, lalu mati pada menit 1, 2, dan 3).
   - `alert_rule_test`:
     - Pada `eval_time: 2m`, karena target telah down selama 1 menit penuh (memenuhi durasi `for: 1m`), alert `TargetDown` diharapkan berstatus aktif (*firing*) dengan label dan anotasi yang sesuai.
3. **Analisis Keamanan & DevSecOps (Shift-Left Testing):**
   - Menguji logika alert sebelum diterapkan di production (*shift-left testing*). Jika ada kesalahan pengetikan sintaks, salah nama label, atau ambang waktu keliru, proses CI/CD akan gagal (*break the build*) sebelum file rule di-deploy.

## Kotak Script 8 — File `grafana/provisioning/datasources/datasources.yml`

> **Nama file:** `datasources.yml`  
> **Lokasi:** `~/docker-lab/bab-7/grafana/provisioning/datasources/datasources.yml`  
> **Buka editor:** `nano grafana/provisioning/datasources/datasources.yml`

```yaml
apiVersion: 1

deleteDatasources:
  - name: Prometheus Bab 7
    orgId: 1
  - name: PostgreSQL Logs Bab 6
    orgId: 1

datasources:
  - name: Prometheus Bab 7
    uid: prometheus-bab7
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: false
    jsonData:
      httpMethod: POST
      timeInterval: 15s

  - name: PostgreSQL Logs Bab 6
    uid: postgres-logs-bab6
    type: postgres
    access: proxy
    url: postgres-db:5432
    user: ${GRAFANA_DB_USER}
    editable: false
    secureJsonData:
      password: ${GRAFANA_DB_PASSWORD}
    jsonData:
      database: ${POSTGRES_DB}
      sslmode: disable
      postgresVersion: 1600
      timescaledb: false
```

Datasource PostgreSQL akan berstatus gagal sampai prosedur integrasi opsional Bab 6 dijalankan. `sslmode: disable` hanya dapat diterima pada jaringan lab lokal; koneksi lingkungan produksi memerlukan verifikasi TLS.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 8
1. **Fungsi dan Tujuan File:**
   - `grafana/provisioning/datasources/datasources.yml` secara deklaratif mendaftarkan datasource ke Grafana saat container boot pertama kali.
2. **Bedah Konfigurasi:**
   - `Prometheus Bab 7` (`uid: prometheus-bab7`):
     - Diarahkan ke `http://prometheus:9090` dengan metode HTTP POST (untuk mendukung query PromQL panjang tanpa batasan panjang URL).
     - Ditetapkan sebagai data source bawaan (`isDefault: true`).
     - `editable: false`: Mencegah perubahan manual melalui UI Grafana.
   - `PostgreSQL Logs Bab 6` (`uid: postgres-logs-bab6`):
     - Diarahkan ke container `postgres-db:5432` dengan menggunakan kredensial non-admin dari environment variable (`${GRAFANA_DB_USER}`, `${GRAFANA_DB_PASSWORD}`).
3. **Analisis Keamanan & DevSecOps:**
   - **Immutabilitas Konfigurasi**: Parameter `editable: false` menjamin konsistensi konfigurasi (*infrastructure immutability*) dan mencegah *configuration drift*.
   - **Pencegahan Overprivileged Credentials**: Menghubungkan Grafana ke database menggunakan user khusus yang tidak memiliki hak DDL atau akses ke skema lain di luar log.

## Kotak Script 9 — File `grafana/provisioning/dashboards/provider.yml`

> **Nama file:** `provider.yml`  
> **Lokasi:** `~/docker-lab/bab-7/grafana/provisioning/dashboards/provider.yml`  
> **Buka editor:** `nano grafana/provisioning/dashboards/provider.yml`

```yaml
apiVersion: 1

providers:
  - name: DevSecOps Lab
    orgId: 1
    folder: DevSecOps Lab
    type: file
    disableDeletion: false
    allowUiUpdates: false
    updateIntervalSeconds: 30
    options:
      path: /var/lib/grafana/dashboards
      foldersFromFilesStructure: false
```

Dashboard dibuat tidak dapat diedit melalui UI agar sumber konfigurasi tetap jelas. Perubahan dilakukan pada JSON dan dikaji melalui version control.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 9
1. **Fungsi dan Tujuan File:**
   - `grafana/provisioning/dashboards/provider.yml` menginstruksikan Grafana untuk memuat seluruh file dashboard JSON dari direktori lokal `/var/lib/grafana/dashboards` ke dalam folder UI "DevSecOps Lab".
2. **Bedah Konfigurasi:**
   - `name: DevSecOps Lab`: Nama folder pada antarmuka dasbor Grafana.
   - `updateIntervalSeconds: 30`: Grafana secara otomatis memindai perubahan file JSON setiap 30 detik.
   - `allowUiUpdates: false`: Pengguna dilarang mengubah panel langsung dari browser; setiap perubahan dasbor wajib dikomit ke repositori kode (*Dashboard as Code*).
3. **Analisis Keamanan & DevSecOps:**
   - Menghindari modifikasi tanpa audit (*untracked changes*) dan memastikan seluruh tim melihat tampilan metriks yang seragam sesuai versi di Git.

## Kotak Script 10 — File `grafana/dashboards/bab-7-overview.json`

> **Nama file:** `bab-7-overview.json`  
> **Lokasi:** `~/docker-lab/bab-7/grafana/dashboards/bab-7-overview.json`  
> **Buka editor:** `nano grafana/dashboards/bab-7-overview.json`

```json
{
  "annotations": {
    "list": []
  },
  "editable": false,
  "graphTooltip": 1,
  "id": null,
  "links": [],
  "panels": [
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "red",
                "value": null
              },
              {
                "color": "green",
                "value": 3
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 5,
        "w": 6,
        "x": 0,
        "y": 0
      },
      "id": 1,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "auto",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "textMode": "auto"
      },
      "targets": [
        {
          "expr": "sum(up)",
          "legendFormat": "target up",
          "refId": "A"
        }
      ],
      "title": "Jumlah Target Up",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "max": 100,
          "min": 0,
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 8,
        "w": 9,
        "x": 6,
        "y": 0
      },
      "id": 2,
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "instance:node_cpu_utilisation:ratio_rate5m * 100",
          "legendFormat": "{{instance}}",
          "refId": "A"
        }
      ],
      "title": "Utilisasi CPU Host",
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "max": 100,
          "min": 0,
          "unit": "percent"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 8,
        "w": 9,
        "x": 15,
        "y": 0
      },
      "id": 3,
      "options": {
        "legend": {
          "displayMode": "list",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "instance:node_memory_utilisation:ratio * 100",
          "legendFormat": "{{instance}}",
          "refId": "A"
        }
      ],
      "title": "Utilisasi Memori Host",
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "min": 0,
          "unit": "cores"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 9,
        "w": 12,
        "x": 0,
        "y": 8
      },
      "id": 4,
      "options": {
        "legend": {
          "displayMode": "table",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "topk(5, container:cpu_usage_cores:rate1m)",
          "legendFormat": "{{name}}",
          "refId": "A"
        }
      ],
      "title": "Top 5 CPU Container",
      "type": "timeseries"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "prometheus-bab7"
      },
      "fieldConfig": {
        "defaults": {
          "min": 0,
          "unit": "bytes"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 9,
        "w": 12,
        "x": 12,
        "y": 8
      },
      "id": 5,
      "options": {
        "legend": {
          "displayMode": "table",
          "placement": "bottom",
          "showLegend": true
        },
        "tooltip": {
          "mode": "multi",
          "sort": "desc"
        }
      },
      "targets": [
        {
          "expr": "topk(5, container:memory_working_set_bytes:sum)",
          "legendFormat": "{{name}}",
          "refId": "A"
        }
      ],
      "title": "Top 5 Memori Container",
      "type": "timeseries"
    }
  ],
  "refresh": "15s",
  "schemaVersion": 42,
  "tags": [
    "devsecops",
    "bab-7",
    "monitoring"
  ],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-30m",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "browser",
  "title": "Bab 7 — Resource Monitoring",
  "uid": "bab7-resource-monitoring",
  "version": 1
}
```



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 10
1. **Fungsi dan Tujuan File:**
   - `grafana/dashboards/bab-7-overview.json` adalah kode deklaratif dasbor monitoring "Bab 7 — Resource Monitoring" yang terdiri dari 5 panel pengamatan utama.
2. **Bedah 5 Panel Dasbor:**
   - **Panel 1: "Jumlah Target Up" (`type: stat`)**:
     - Query: `sum(up)`.
     - Ambang warna: Merah jika < 3, Hijau jika >= 3. Memberikan status ketersediaan instan atas 3 target utama.
   - **Panel 2: "Utilisasi CPU Host" (`type: timeseries`)**:
     - Query: `instance:node_cpu_utilisation:ratio_rate5m * 100` (satuan persen).
     - Menampilkan tren utilisasi CPU mesin host Linux.
   - **Panel 3: "Utilisasi Memori Host" (`type: timeseries`)**:
     - Query: `instance:node_memory_utilisation:ratio * 100` (satuan persen).
     - Memantau penggunaan RAM aktual host.
   - **Panel 4: "Top 5 CPU Container" (`type: timeseries`)**:
     - Query: `topk(5, container:cpu_usage_cores:rate1m)`.
     - Menampilkan 5 container dengan konsumsi core CPU tertinggi.
   - **Panel 5: "Top 5 Memori Container" (`type: timeseries`)**:
     - Query: `topk(5, container:memory_working_set_bytes:sum)` (satuan bytes).
     - Mengamati 5 container dengan alokasi memori *working set* terbesar.
3. **Analisis Keamanan & DevSecOps:**
   - Penggunaan fungsi `topk()` membatasi jumlah deret data yang dirender (*cardinality control*), menjaga responsivitas browser operator dan server Grafana saat jumlah container di host bertambah banyak.

## Kotak Script 11 — File `scripts/verify-stack.sh`

> **Nama file:** `verify-stack.sh`  
> **Lokasi:** `~/docker-lab/bab-7/scripts/verify-stack.sh`  
> **Buka editor:** `nano scripts/verify-stack.sh`

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

wait_http() {
    local name="$1"
    local url="$2"

    for attempt in {1..30}; do
        if curl -fsS "$url" >/dev/null; then
            echo "[PASS] $name siap: $url"
            return 0
        fi
        sleep 2
    done

    echo "[FAIL] $name tidak siap: $url" >&2
    return 1
}

wait_http "Prometheus" "http://127.0.0.1:9090/-/ready"
wait_http "Grafana" "http://127.0.0.1:3000/api/health"

targets="$(curl -fsS http://127.0.0.1:9090/api/v1/targets)"
up_count="$(grep -o '"health":"up"' <<<"$targets" | wc -l | tr -d ' ' || true)"
down_count="$(grep -o '"health":"down"' <<<"$targets" | wc -l | tr -d ' ' || true)"

if (( up_count >= 3 && down_count == 0 )); then
    echo "[PASS] Sedikitnya tiga target berstatus up."
else
    echo "[FAIL] Target up=$up_count, down=$down_count." >&2
    exit 1
fi

for expression in \
    'up' \
    'instance:node_cpu_utilisation:ratio_rate5m' \
    'instance:node_memory_utilisation:ratio' \
    'container_memory_working_set_bytes'; do
    response="$(
        curl -fsS --get \
            --data-urlencode "query=$expression" \
            http://127.0.0.1:9090/api/v1/query
    )"

    if [[ "$response" == *'"status":"success"'* ]]; then
        echo "[PASS] PromQL valid: $expression"
    else
        echo "[FAIL] PromQL gagal: $expression" >&2
        exit 1
    fi
done

docker compose exec -T prometheus \
    promtool check config /etc/prometheus/prometheus.yml

docker compose exec -T prometheus \
    promtool check rules \
    /etc/prometheus/rules/recording-rules.yml \
    /etc/prometheus/rules/alert-rules.yml

echo "[PASS] Verifikasi dasar stack selesai."
```

Status sukses query belum membuktikan result vector berisi data. Karena itu, mahasiswa tetap harus memeriksa nilai dan label melalui Prometheus atau Grafana.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 11
1. **Fungsi dan Tujuan File:**
   - `scripts/verify-stack.sh` adalah skrip pengujian penerimaan otomatis (*automated acceptance test / smoke test*) untuk memverifikasi kesiapan seluruh stack monitoring.
2. **Bedah Alur Eksekusi Skrip:**
   - `wait_http`: Melakukan *polling* berkala ke endpoint kesiapan Prometheus (`/-/ready`) dan Grafana (`/api/health`) hingga mengembalikan status HTTP 200.
   - Pemeriksaan Target: Memanggil API Prometheus `/api/v1/targets` dan memastikan `up >= 3` serta `down == 0`.
   - Pemeriksaan Query: Mengeksekusi 4 query PromQL kunci via API Prometheus untuk memastikan recording rules menghasilkan status sukses.
   - Pemeriksaan Sintaksis: Menjalankan `promtool check config` dan `promtool check rules` langsung di dalam container Prometheus.
3. **Analisis Keamanan & DevSecOps:**
   - Menyediakan gerbang verifikasi (*health gate*) otomatis dalam pipeline CI/CD. Deployment monitoring dianggap selesai hanya jika skrip ini keluar dengan status kode 0 (*PASS*).

## Kotak Script 12 — File `scripts/connect-bab6.sh`

> **Nama file:** `connect-bab6.sh`  
> **Lokasi:** `~/docker-lab/bab-7/scripts/connect-bab6.sh`  
> **Buka editor:** `nano scripts/connect-bab6.sh`  
> **Tujuan:** menghubungkan Grafana ke PostgreSQL Bab 6 tanpa memberi akun administrator kepada dashboard.

```bash
#!/usr/bin/env bash
set -Eeuo pipefail

cd "$(dirname "$0")/.."

bab6_dir="${BAB6_DIR:-../bab-6}"

if [[ ! -f .env || ! -f "$bab6_dir/.env" ]]; then
    echo "[FAIL] File .env Bab 7 atau Bab 6 tidak ditemukan." >&2
    exit 1
fi

set -a
source .env
set +a

reader_user="$GRAFANA_DB_USER"
reader_password="$GRAFANA_DB_PASSWORD"

set -a
source "$bab6_dir/.env"
set +a

db_container="$(
    docker compose --project-directory "$bab6_dir" ps -q postgres-db
)"

if [[ -z "$db_container" ]]; then
    echo "[FAIL] Container PostgreSQL Bab 6 tidak berjalan." >&2
    exit 1
fi

if ! docker network inspect bab7-monitoring-net >/dev/null 2>&1; then
    echo "[FAIL] Network Bab 7 belum tersedia. Jalankan stack Bab 7 dahulu." >&2
    exit 1
fi

if ! docker inspect "$db_container" \
    --format '{{json .NetworkSettings.Networks}}' \
    | grep -q 'bab7-monitoring-net'; then
    docker network connect \
        --alias postgres-db \
        bab7-monitoring-net \
        "$db_container"
fi

docker compose --project-directory "$bab6_dir" exec -T postgres-db \
    psql \
    --set=ON_ERROR_STOP=1 \
    --username "$POSTGRES_USER" \
    --dbname "$POSTGRES_DB" \
    --set=reader_user="$reader_user" \
    --set=reader_password="$reader_password" <<'SQL'
SELECT format(
    'CREATE ROLE %I LOGIN PASSWORD %L',
    :'reader_user',
    :'reader_password'
)
WHERE NOT EXISTS (
    SELECT 1 FROM pg_roles WHERE rolname = :'reader_user'
)
\gexec

SELECT format(
    'ALTER ROLE %I PASSWORD %L',
    :'reader_user',
    :'reader_password'
)
\gexec

SELECT format(
    'GRANT CONNECT ON DATABASE %I TO %I',
    current_database(),
    :'reader_user'
)
\gexec

SELECT format('GRANT USAGE ON SCHEMA logs TO %I', :'reader_user')
\gexec

SELECT format(
    'GRANT SELECT ON ALL TABLES IN SCHEMA logs TO %I',
    :'reader_user'
)
\gexec

SELECT format(
    'ALTER DEFAULT PRIVILEGES IN SCHEMA logs GRANT SELECT ON TABLES TO %I',
    :'reader_user'
)
\gexec
SQL

docker compose restart grafana
echo "[PASS] PostgreSQL Bab 6 terhubung dengan role read-only."
```

Script menggunakan network tambahan dan role baca khusus. Hal ini lebih aman daripada memublikasikan port PostgreSQL atau memberikan credential admin kepada Grafana, tetapi trafik database pada lab ini masih tanpa TLS.



### Penjelasan Detail untuk Laporan Praktikum — Kotak Script 12
1. **Fungsi dan Tujuan File:**
   - `scripts/connect-bab6.sh` adalah skrip integrasi aman antara Grafana Bab 7 dengan database PostgreSQL dari praktikum Bab 6 tanpa membuka celah keamanan.
2. **Bedah Alur Eksekusi Skrip:**
   - Menghubungkan container PostgreSQL Bab 6 ke bridge network `bab7-monitoring-net` dengan network alias `postgres-db`.
   - Menginisiasi role khusus `grafana_reader` di database PostgreSQL secara otomatis via SQL script `psql`.
   - Menetapkan hak akses minimum (*GRANT USAGE ON SCHEMA logs*, *GRANT SELECT ON ALL TABLES IN SCHEMA logs*).
   - Me-restart container Grafana agar koneksi datasource PostgreSQL aktif.
3. **Analisis Keamanan & DevSecOps:**
   - **Prinsip Least Privilege**: Pengguna `grafana_reader` hanya diizinkan membaca skema `logs`. Dilarang melakukan operasi mutasi data (`INSERT`, `UPDATE`, `DELETE`) maupun eksekusi DDL (`DROP`, `ALTER`), menjaga integritas data audit log dari risiko manipulasi atau eksploitasi SQL Injection via dasbor.

## Kotak Perintah B — Memberi Izin dan Memvalidasi Konfigurasi

```bash
chmod +x scripts/verify-stack.sh scripts/connect-bab6.sh

bash -n scripts/verify-stack.sh
bash -n scripts/connect-bab6.sh
docker compose config --quiet
```

**Bukti Eksekusi (`chmod`, `bash -n`, dan `docker compose config --quiet`):**

![Validasi permission script dan compose config](images/change%20moderator.png)

Validasi JSON dashboard:

```bash
python3 -m json.tool \
  grafana/dashboards/bab-7-overview.json \
  >/dev/null
```

**Bukti Eksekusi (Validasi JSON Dashboard):**

![Validasi JSON dashboard Grafana](images/checking%20json.png)

Validasi konfigurasi dan rule Prometheus sebelum stack dinyalakan:

```bash
docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  check config /etc/prometheus/prometheus.yml

docker compose run --rm --no-deps \
  --entrypoint /bin/promtool \
  prometheus \
  test rules /etc/prometheus/tests/rules.test.yml
```

**Bukti Eksekusi (`promtool check config` dan `promtool test rules`):**

![Validasi konfigurasi Prometheus dan rules dengan promtool](images/checking%20prometheus%201.png)

![Unit test alert rules Prometheus dengan promtool](images/checking%20prometheus%202.png)

## Kotak Perintah C — Menjalankan Stack Monitoring

```bash
docker compose pull
docker compose up -d
docker compose ps
./scripts/verify-stack.sh
```

**Bukti Eksekusi (`docker compose pull`, `docker compose up -d`, dan `verify-stack.sh`):**

![Pull image monitoring stack](images/docker%20pull.png)

![Compose up dan verifikasi stack](images/compose%20up%20and%20verify%20stack.png)

Antarmuka lokal:

- Prometheus: `http://127.0.0.1:9090`
- Grafana: `http://127.0.0.1:3000`
- Dashboard Grafana: folder **DevSecOps Lab**, dashboard **Bab 7 — Resource Monitoring**

Masuk ke Grafana menggunakan nilai `GRAFANA_ADMIN_USER` dan `GRAFANA_ADMIN_PASSWORD` dari `.env`.

**Bukti Antarmuka Lokal (Prometheus UI, Grafana UI, dan Dashboard Overview):**

![Antarmuka web Prometheus](images/prometheus%20ui.png)

![Antarmuka web Grafana](images/grafana%20ui.png)

![Dashboard Grafana Bab 7 Resource Monitoring](images/grafana_dashboard.png)

## Kotak Perintah D — Query PromQL Dasar

Jalankan melalui menu **Prometheus → Graph** atau Grafana Explore:

```promql
up
```

**Bukti Eksekusi Query `up` (Prometheus & Grafana Explore):**

![Hasil query up di Prometheus](images/up%20prometheus.png)

![Hasil query up di Grafana Explore](images/up%20grafana.png)

```promql
instance:node_cpu_utilisation:ratio_rate5m * 100
```

**Bukti Eksekusi Query Utilisasi CPU Host:**

![Grafik utilisasi CPU host](images/node_cpu.png)

```promql
instance:node_memory_utilisation:ratio * 100
```

**Bukti Eksekusi Query Utilisasi Memori Host:**

![Grafik utilisasi memori host](images/node_memory.png)

```promql
topk(5, container:cpu_usage_cores:rate1m)
```

**Bukti Eksekusi Query Top 5 CPU Container:**

![Grafik Top 5 CPU container](images/cpu_usage.png)

```promql
topk(5, container:memory_working_set_bytes:sum)
```

**Bukti Eksekusi Query Top 5 Memori Container:**

![Grafik Top 5 memori working set container](images/memory_working.png)

`rate()` digunakan pada counter CPU karena nilai counter mentah terus bertambah. Untuk dashboard dan alert yang relatif stabil, `rate()` lebih tepat daripada `irate()`, yang hanya menggunakan dua sampel terakhir dan lebih sensitif terhadap lonjakan.

## Kotak Perintah E — Menguji Beban Container

Jalankan generator dengan batas setengah core CPU:

```bash
docker compose --profile load up -d load-generator
```

Amati query berikut selama sedikitnya dua menit:

```promql
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
```

```promql
ALERTS{alertname="ContainerHighCPU"}
```

**Bukti Eksekusi Alert `ContainerHighCPU` (Status `FIRING`):**

![Alert ContainerHighCPU firing pada Prometheus](images/HighCpu.png)

Hentikan generator setelah evidence diperoleh:

```bash
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

## Kotak Perintah F — Negative Test Target Down

```bash
docker compose stop node-exporter
```

Setelah sedikitnya 75 detik, periksa:

```promql
up{job="node-exporter"}
```

```promql
ALERTS{alertname="TargetDown",alertstate="firing"}
```

**Bukti Eksekusi Transisi Alert `TargetDown` (`PENDING` → `FIRING`):**

![Alert TargetDown dalam status PENDING](images/node_exporter_pending.png)

![Alert TargetDown dalam status FIRING](images/node_exporter_firing.png)

Pulihkan target:

```bash
docker compose start node-exporter
```

Dalam satu atau dua interval scrape, `up` harus kembali menjadi `1`. Alert akan kembali nonaktif setelah kondisi tidak lagi terpenuhi.

**Bukti Eksekusi Pemulihan (`up` kembali bernilai `1`):**

![Verifikasi seluruh target kembali up bernilai 1](images/node_exporter_restart_up_1.png)

## Kotak Perintah G — Integrasi Opsional Log Bab 6

Pastikan Bab 6 dan Bab 7 berjalan, lalu jalankan dari direktori Bab 7:

```bash
./scripts/connect-bab6.sh
```

Pada Grafana Explore, pilih datasource **PostgreSQL Logs Bab 6** dan gunakan query:

```sql
SELECT
    time AS "time",
    tag,
    replace(data ->> 'container_name', '/', '') AS container_name,
    data ->> 'source' AS source,
    data ->> 'log' AS log_message
FROM logs.fluentbit
WHERE $__timeFilter(time)
ORDER BY time DESC
LIMIT 200;
```

**Bukti Eksekusi Query Log PostgreSQL Bab 6 pada Grafana Explore:**

![Hasil query log PostgreSQL Bab 6 di Grafana Explore](images/grafana_querry_bab_6.png)

Macro `$__timeFilter(time)` membuat query mengikuti rentang waktu Grafana. Untuk data besar, query harus tetap didukung indeks waktu dan pembatasan baris.

## Tabel Verifikasi PASS/FAIL

| No. | Skenario | Evidence yang sahih | PASS | FAIL |
|---:|---|---|---|---|
| 1 | Validasi Compose | `docker compose config --quiet` | Exit code 0 | Galat YAML atau interpolasi |
| 2 | Unit test rule | Output `promtool test rules` | `SUCCESS` | Test gagal atau rule tidak termuat |
| 3 | Kesiapan Prometheus | `/-/ready` | HTTP 200 | Timeout atau non-2xx |
| 4 | Kesiapan Grafana | `/api/health` | HTTP 200 dan database `ok` | Service belum sehat |
| 5 | Target scrape | Halaman Targets atau API | 3 target `UP` | Salah satu target `DOWN` |
| 6 | Host metrics | Query CPU dan memori | Result vector berisi nilai | Query sukses tetapi result kosong |
| 7 | Container metrics | Query cAdvisor | Nama container dan nilai muncul | cAdvisor kosong/tidak dapat membaca runtime |
| 8 | Dashboard | Dashboard terprovisi | Lima panel berisi data sesuai unit | Panel `No data` atau unit salah |
| 9 | Load test | Query CPU load generator | Pemakaian naik secara terukur | Tidak ada perubahan/limit tidak berlaku |
| 10 | Negative test | `TargetDown` | Pending lalu firing | Alert tidak berubah state |
| 11 | Recovery | `up{job="node-exporter"}` | Kembali `1` | Tetap `0`/series hilang |
| 12 | Integrasi Bab 6 | Query Grafana PostgreSQL | Log tampil dengan role read-only | Koneksi atau privilege gagal |

## Troubleshooting dan Analisis Hasil

| Gejala | Diagnosis yang mungkin | Pemeriksaan | Tindakan korektif |
|---|---|---|---|
| cAdvisor gagal pada Windows/WSL 2 | Mount atau kapabilitas Linux VM berbeda | `docker compose logs cadvisor` | Catat keterbatasan platform; uji di host Linux bila pengamatan host penuh diperlukan |
| Galat mount propagation `rslave` | Docker Desktop tidak mendukung opsi yang sama | Log startup Node Exporter | Ubah sementara `/:/host:ro,rslave` menjadi `/:/host:ro` dan dokumentasikan dampaknya |
| Target `DOWN` | DNS, service, port, atau exporter gagal | Prometheus Targets; `docker compose logs` | Uji endpoint dari jaringan internal dan periksa nama target |
| Query sukses tetapi kosong | Metric/label tidak tersedia atau jendela `rate` belum cukup | Cari nama metric tanpa filter; tunggu beberapa scrape | Sesuaikan selector berdasarkan label aktual, jangan mengganti nilai kosong menjadi nol tanpa alasan |
| CPU host tampak kecil saat load tinggi | Beban 0,5 core dibandingkan banyak core host | Bandingkan CPU container dan CPU host | Jelaskan denominator; jangan menyamakan core usage dengan persentase seluruh host |
| Grafana menampilkan `No data` | UID datasource, rule, atau rentang waktu salah | Grafana Explore; log Grafana; Prometheus Rules | Verifikasi datasource `prometheus-bab7`, rule sehat, dan rentang waktu dashboard |
| Alert tidak firing | Kondisi belum melewati threshold selama durasi `for` | Query ekspresi alert; menu Alerts | Tunggu durasi penuh dan pastikan evaluation interval berjalan |
| PostgreSQL datasource gagal | Bab 6 belum terhubung, role salah, atau database tidak berjalan | Log Grafana; `docker network inspect`; `\du`/`\dp` | Jalankan `connect-bab6.sh`, verifikasi alias jaringan dan GRANT |
| Panel container memiliki cardinality tinggi | Label container berubah setiap recreate | Hitung series per label | Gunakan label service stabil dan batasi label yang dipertahankan |
| Penggunaan disk Prometheus tumbuh | Retensi dan jumlah series terlalu besar | Status TSDB; cardinality; volume | Kurangi cardinality, sesuaikan interval dan retensi berdasarkan kapasitas |

## Analisis Wajib Laporan Praktikum (Sesuai Ketentuan Bab 7)

### 1. Masalah yang Muncul, Diagnosis, dan Dampaknya
- **Masalah yang Terjadi:**  
  Saat pertama kali menjalankan `docker compose up -d`, container `node-exporter` gagal menyala (*failed to start*) dengan pesan galat dari Docker daemon:
  ```text
  Error response from daemon: path / is mounted on / but it is not a shared or slave mount
  ```
- **Langkah Diagnosis:**  
  1. Memeriksa status container menggunakan `docker compose ps` yang menunjukkan `bab-7-node-exporter-1` gagal masuk ke state *Up*.
  2. Mendiagnosis konfigurasi volume bind mount di `compose.yaml`:
     ```yaml
     volumes:
       - /:/host:ro,rslave
     ```
  3. Mengidentifikasi bahwa opsi `rslave` (*recursive slave mount*) mensyaratkan filesystem root host (`/`) harus berstatus *shared mount* di level kernel Linux. Pada lingkungan VM / host lab ini, root mount bersifat *private mount*, sehingga Docker menolak konfigurasi propagasi tersebut.
- **Tindakan Korektif:**  
  Mengubah konfigurasi bind mount pada service `node-exporter` di `compose.yaml` dari `/:/host:ro,rslave` menjadi `/:/host:ro`.
- **Analisis Dampak Operasional:**  
  - *Fungsi `rslave`:* Opsi ini sejatinya dirancang agar jika ada filesystem atau partisi baru yang di-mount di host saat sistem berjalan (*runtime mounting*), container Node Exporter dapat mendeteksi mount baru tersebut secara dinamis.
  - *Dampak Penggantian ke `ro`:* Node Exporter tetap membaca 100% metrik CPU, RAM, network, dan partisi disk yang sudah ada saat container start. Dampaknya hanya satu: jika host memasang partisi baru di kemudian hari, Node Exporter memerlukan restart container agar partisi baru tersebut terbaca. Untuk lingkungan laboratorium dan server produksi dengan partisi statis, batasan ini sepenuhnya aman dan dapat diterima.

### 2. Analisis Risiko Keamanan dan Operasional Relevan
1. **Risiko Privileged Container pada cAdvisor:**  
   Penggunaan `privileged: true` pada cAdvisor memberikan kontainer akses hampir tak terbatas ke perangkat keras host, subsistem cgroups, dan socket Docker (`/var/run/docker.sock`). Jika container cAdvisor memiliki celah kerentanan (misalnya RCE), penyerang dapat melakukan pelarian kontainer (*container breakout*) ke host OS.
2. **Risiko Kebocoran Informasi (Information Disclosure):**  
   Endpoint `/metrics` pada exporter memaparkan informasi sensitif mengenai topologi infrastruktur, versi kernel, nama volume, dan beban kerja proses. Oleh karena itu, port 9100 dan 8080 **wajib tidak dipublikasikan ke publik/host**, melainkan hanya diisolasi pada bridge network internal.
3. **Risiko Kardinalitas Tinggi (High Cardinality) & Saturasi Disk:**  
   Metrik container yang terus berubah (misalnya container yang sering dibuat ulang dengan ID/nama acak) menghasilkan jutaan time-series baru (*high churn rate*). Hal ini berisiko menghabiskan RAM TSDB dan memenuhi kapasitas volume penyimpanan Prometheus.

### 3. Rekomendasi Perbaikan Menuju Production-like Environment
1. **Penerapan Enterprise Secret Manager & Enkripsi TLS:**  
   Kredensial Grafana dan database tidak boleh disimpan dalam file plaintext `.env`. Gunakan HashiCorp Vault atau Docker/Kubernetes Secrets, serta terapkan Mutual TLS (mTLS) pada endpoint scraping Prometheus dan koneksi datasource PostgreSQL.
2. **Dynamic Service Discovery:**  
   Gantikan konfigurasi target statis (`static_configs`) dengan Service Discovery dinamis (seperti Kubernetes SD atau Consul) agar instance aplikasi dan exporter yang mengalami *auto-scaling* otomatis terdaftar ke Prometheus.
3. **Mereduksi Hak Akses (Eliminasi Privileged Mode):**  
   Pada lingkungan Kubernetes produksi, ganti cAdvisor mandiri dengan Kubelet summary metrics bawaan atau agen observabilitas modern berbasis eBPF (seperti Pixie atau Cilium Tetragon) yang tidak memerlukan hak akses `privileged: true`.

---

## Catatan Keamanan

- Endpoint metric dapat mengungkap hostname, mount point, versi, nama service, dan pola beban. Jangan memublikasasikan exporter langsung ke jaringan publik.
- Akun anonim Grafana dinonaktifkan, tetapi password lab tetap harus diganti bila lingkungan dapat diakses pihak lain.
- cAdvisor yang privileged memiliki visibilitas luas terhadap host. Hindari menjalankannya pada laptop yang menangani data sensitif tanpa persetujuan dan isolasi yang memadai.
- `up = 1` hanya membuktikan scrape berhasil; nilai tersebut tidak membuktikan fungsi bisnis sehat.
- Tidak adanya series berbeda dari nilai nol. Alert dan dashboard harus memperlakukan missing data secara eksplisit.

## Kotak Perintah H — Cleanup

Menghentikan stack sambil mempertahankan data Prometheus dan Grafana:

```bash
docker compose --profile load down --remove-orphans
```

Menghapus stack beserta seluruh time series dan konfigurasi lokal Grafana yang tersimpan dalam volume:

```bash
docker compose --profile load down --volumes --remove-orphans
```

Perintah kedua bersifat destruktif terhadap evidence. Ekspor data atau dashboard yang diperlukan sebelum menghapus volume.

## Latihan Mandiri (Hasil Pengerjaan & Analisis)

### 1. Perbandingan Penggunaan CPU Host Tanpa vs. Dengan Recording Rule
- **Query tanpa recording rule:**
  ```promql
  (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))) * 100
  ```
  Hasil observasi langsung: **`22.44%`** (`22.4368...`).
- **Query dengan recording rule:**
  ```promql
  instance:node_cpu_utilisation:ratio_rate5m * 100
  ```
  Hasil observasi langsung: **`21.24%`** (`21.2377...`).
- **Perbandingan Hasil & Biaya Query:**  
  Selisih tipis (~1,2%) terjadi karena *recording rule* dievaluasi secara periodik tiap 15 detik oleh Prometheus, sedangkan kueri mentah dihitung tepat pada saat *evaluation time*. Dari sisi biaya komputasi, *recording rule* jauh lebih efisien karena hasil agregasi `rate()` dan `avg()` sudah dihitung sebelumnya (*pre-computed*) dan disimpan sebagai satu time-series tunggal, sehingga tidak membebani CPU Prometheus ketika dashboard Grafana di-refresh oleh banyak pengguna.

![Perbandingan query CPU host tanpa dan dengan recording rule](images/mandiri_1.png)

---

### 2. Dampak Perubahan `scrape_interval` (5 Detik vs. 30 Detik)
- **Pengukuran baseline (`scrape_interval: 15s`):**  
  Query `count_over_time(up[1m])` menghasilkan **`4` sampel/menit** per target.
- **Perbandingan teoretis & operasional:**
  - **`scrape_interval: 5s`** (`scrape_timeout: 3s`): Menghasilkan **`12` sampel/menit** (3× lebih rapat dari baseline, 6× lebih rapat dari 30s). Keunggulannya, *spike* beban CPU singkat berdurasi 10–15 detik dapat tertangkap dengan jelas; kekurangannya, konsumsi RAM, CPU scraper, dan ukuran storage TSDB meningkat signifikan.
  - **`scrape_interval: 30s`** (`scrape_timeout: 10s`): Menghasilkan **`2` sampel/menit**. Lebih hemat storage dan trafik jaringan, tetapi *spike* singkat di bawah 30 detik berisiko terlewat atau terhaluskan oleh agregasi `rate()`.

---

### 3. Pembuatan Alert Filesystem `< 10%` dan Unit Test `promtool`
- **Implementasi Alert Rule** pada [prometheus/rules/alert-rules.yml](file:///home/rahadyan/docker-lab/bab-7/prometheus/rules/alert-rules.yml):
  ```yaml
  - alert: HostLowDiskSpace
    expr: instance:node_filesystem_avail:ratio < 0.10
    for: 5m
    labels:
      severity: warning
      category: saturation
    annotations:
      summary: "Sisa ruang disk pada {{ $labels.instance }} di bawah 10 persen"
      description: "Tersisa {{ $value | humanizePercentage }} pada mountpoint {{ $labels.mountpoint }}."
  ```
- **Implementasi Unit Test** pada [prometheus/tests/rules.test.yml](file:///home/rahadyan/docker-lab/bab-7/prometheus/tests/rules.test.yml) dengan skenario `input_series` bernilai `0.15 0.08 0.08 0.08 0.08 0.08 0.08` dan `eval_time: 6m`.
- **Hasil Pengujian `promtool`:**
  ```text
  Checking /etc/prometheus/rules/alert-rules.yml
    SUCCESS: 6 rules found

  SUCCESS
  ```

![Hasil unit test promtool untuk alert HostLowDiskSpace](images/mandiri_3.png)

---

### 4. Identifikasi Label cAdvisor dengan Cardinality Tertinggi
- Berdasarkan pemeriksaan TSDB Prometheus (`/api/v1/status/tsdb`), head TSDB mencatat **`5311` series** dan **`1320` label pairs**.
- Label dengan nilai unik terbanyak antara lain `__name__` (693), `le` (88), `device` (77), `handler` (63), `collector` (49), dan **`id` (44)**.
- Pada cAdvisor, label `id` (berisi path cgroup/hash container 64 karakter seperti `/system.slice/docker-<hash>.scope`) memiliki *cardinality* paling berbahaya karena nilainya terus berubah setiap kali container di-*recreate*.
- **Keputusan Desain:** Label yang stabil dan berdimensi terbatas seperti **`name`** atau **`job`** layak dipertahankan pada metrik untuk keperluan agregasi dashboard; sedangkan detail hash container, `request_id`, atau ID unik per eksekusi wajib dipindahkan ke **centralized log** (Bab 6).

![Pemeriksaan cardinality label cAdvisor pada Prometheus](images/mandiri_4.png)

---

### 5. Penambahan Panel Network Receive / Transmit pada Dashboard Grafana
- **Implementasi:** Menambahkan **Panel ke-6 (`Network Receive / Transmit Host`)** pada [grafana/dashboards/bab-7-overview.json](file:///home/rahadyan/docker-lab/bab-7/grafana/dashboards/bab-7-overview.json) bertipe `timeseries` dengan satuan `Bps` (*Bytes/sec*) menggunakan dua target:
  - Target A: `rate(node_network_receive_bytes_total{device!="lo"}[5m])` (`RX {{device}}`)
  - Target B: `rate(node_network_transmit_bytes_total{device!="lo"}[5m])` (`TX {{device}}`)
- **Verifikasi:** Validasi JSON menggunakan `python3 -m json.tool` berhasil tanpa galat, dan query API Prometheus mengembalikan nilai throughput aktif pada interface `eth0` (`46.47 Bps` receive saat idle).

![Panel Network Receive Transmit Host pada dashboard Grafana](images/mandiri_5.png)

---

### 6. Korelasi Kenaikan CPU Container dengan Log Bab 6
- Dengan integrasi `connect-bab6.sh`, Grafana Explore (mode *Split*) dapat menampilkan grafik `topk(5, container:cpu_usage_cores:rate1m)` bersisian dengan tabel log `logs.fluentbit` pada rentang waktu yang identik (misal saat `bab-6-generator-worker-1` aktif mengirim batch log).
- **Analisis Kausalitas:** Korelasi waktu (*temporal correlation*) **belum cukup untuk menyatakan hubungan sebab-akibat (*causation*)**. Lonjakan CPU dan munculnya log pada menit yang sama bisa terjadi akibat proses latar belakang lain (misal *garbage collection*, backup volume, atau container tetangga). Pembuktian sebab-akibat memerlukan analisis isi pesan log terstruktur (`event`, `error_code`, `request_id`) atau *distributed tracing*.

![Korelasi metrik CPU container dan log PostgreSQL Bab 6 di Grafana Explore](images/mandiri_6.png)

---

### 7. Perancangan SLI/SLO Sederhana & Analisis CPU vs. Availability
- **Rancangan SLI (*Service Level Indicator*) & SLO (*Service Level Objective*):**
  1. **Availability:**
     - *SLI:* Rasio HTTP request sukses (`2xx`/`3xx`) dibanding total request masuk.
     - *SLO:* ≥ **99,9%** request sukses dalam periode 30 hari (*error budget* = 0,1%).
  2. **Latency:**
     - *SLI:* Proporsi HTTP request yang selesai dalam waktu ≤ `300 ms`.
     - *SLO:* ≥ **95%** request merespons di bawah `300 ms`.
- **Mengapa CPU Tidak Dapat Menggantikan Availability Pengguna:**  
  CPU adalah metrik *resource/infrastruktur*, bukan metrik pengalaman pengguna. Aplikasi yang mengalami *deadlock* atau koneksi database terputus dapat mencatat utilisasi CPU sangat rendah (< 5%) namun seluruh pengguna menerima error `500` (*availability* 0%). Sebaliknya, proses *batch* di latar belakang dapat membuat CPU naik hingga 85% sementara seluruh request pengguna tetap terlayani `200 OK`.

## Rujukan Utama

1. [Prometheus — Configuration](https://prometheus.io/docs/prometheus/latest/configuration/configuration/).
2. [Prometheus — Query functions](https://prometheus.io/docs/prometheus/latest/querying/functions/).
3. [Prometheus — Recording rules](https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/).
4. [Prometheus — Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/).
5. [Grafana — Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/).
6. [Grafana — Data sources](https://grafana.com/docs/grafana/latest/datasources/).
7. [Prometheus Node Exporter releases](https://github.com/prometheus/node_exporter/releases).
8. [Google cAdvisor releases](https://github.com/google/cadvisor/releases).

Versi perangkat lunak berubah dari waktu ke waktu. Sebelum praktikum kelas, verifikasi tag image, catat `docker version` dan `docker compose version`, jalankan unit test rule, serta simpan digest image yang telah dinyatakan kompatibel.
