# BAB VII: MONITORING RESOURCE DENGAN PROMETHEUS, CADVISOR, NODE EXPORTER, DAN GRAFANA

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 7.1 Lingkungan Kerja

Praktikum Bab 7 membangun stack monitoring dengan Prometheus sebagai scraper dan time-series database, Node Exporter untuk metrik host, cAdvisor untuk metrik container, serta Grafana untuk visualisasi. Endpoint exporter tidak dipublikasikan ke host; hanya Prometheus dan Grafana yang dapat diakses dari loopback. Karena port 9090 dan 3000 sudah dipakai stack lain pada host yang sama, port Bab 7 digeser ke 9091 dan 3001.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Prometheus | `prom/prometheus:v3.14.0` |
| Grafana | `grafana/grafana:13.1.4` |
| Node Exporter | `prom/node-exporter:v1.12.1` |
| cAdvisor | `ghcr.io/google/cadvisor:v0.60.5` |
| Port host | `127.0.0.1:9091` (Prometheus), `127.0.0.1:3001` (Grafana) |
| Volume | `bab-07_prom-data`, `bab-07_grafana-data` |
| Network | `bab7-monitoring-net` |

---

## 7.2 Langkah Kerja dan Hasil Implementasi

### 7.2.1 Struktur Direktori

Direktori dipisahkan menjadi `prometheus/` untuk konfigurasi, rule, dan unit test, `grafana/` untuk provisioning datasource dan dashboard, serta `scripts/` untuk verifikasi dan integrasi Bab 6.

```bash
mkdir -p prometheus/rules prometheus/tests grafana/provisioning/datasources \
  grafana/provisioning/dashboards grafana/dashboards scripts reports
find . -maxdepth 4 -type f | sort
```

<img src="../assets/bab-07/image1.png" alt="image1.png" width="800">

*Gambar 7.1 Struktur berkas praktikum Bab 7.*

### 7.2.2 Konfigurasi Environment

Kredensial Grafana dan akun pembaca PostgreSQL disimpan pada `.env` dengan permission `600` dan dikecualikan dari Git. Nama variabel ditampilkan dengan nilai disensor.

```bash
cp .env.example .env
chmod 600 .env
ls -l .env .env.example
grep -v '^$' .env | cut -d= -f1 | sed 's/$/=<REDACTED>/'
```

<img src="../assets/bab-07/image2.png" alt="image2.png" width="800">

*Gambar 7.2 Permission `.env` dan daftar variabel tersensor.*

### 7.2.3 Konfigurasi Compose

Compose mendefinisikan empat service utama. Prometheus hanya dipublikasikan ke loopback dan menyimpan TSDB pada `prom-data`. Grafana menyimpan state pada `grafana-data` dan memasang provisioning read-only. Node Exporter memakai `pid: host` dan mount root filesystem read-only dengan propagasi `rslave`. cAdvisor memerlukan `privileged: true` untuk membaca metadata runtime. Generator beban berada pada profile `load` sehingga tidak berjalan secara default.

```yaml
services:
  prometheus:
    image: prom/prometheus:v3.14.0
    ports: ["127.0.0.1:9091:9090"]

  grafana:
    image: grafana/grafana:13.1.4
    ports: ["127.0.0.1:3001:3000"]

  node-exporter:
    image: prom/node-exporter:v1.12.1
    pid: host
    volumes: ["/:/host:ro,rslave"]

  cadvisor:
    image: ghcr.io/google/cadvisor:v0.60.5
    privileged: true
```

<img src="../assets/bab-07/image3.png" alt="image3.png" width="800">

*Gambar 7.3 Definisi Prometheus, Grafana, dan port loopback.*

<img src="../assets/bab-07/image4.png" alt="image4.png" width="800">

*Gambar 7.4 Node Exporter, cAdvisor, generator beban, dan network.*

### 7.2.4 Konfigurasi Prometheus

`prometheus.yml` menetapkan interval scrape 15 detik dan timeout 10 detik, memuat dua file rule, serta mendefinisikan tiga target: Prometheus, Node Exporter, dan cAdvisor. Label eksternal menandai environment `lab` dan bab `7`.

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: [prometheus:9090]
  - job_name: node-exporter
    static_configs:
      - targets: [node-exporter:9100]
  - job_name: cadvisor
    static_configs:
      - targets: [cadvisor:8080]
```

<img src="../assets/bab-07/image5.png" alt="image5.png" width="800">

*Gambar 7.5 Konfigurasi scrape Prometheus.*

### 7.2.5 Recording Rules

Recording rule membuat time series turunan untuk utilisasi CPU host, memori host, rasio filesystem, CPU container, dan memori container. Nama rule menyatakan agregasi dan jendela waktu sehingga semantiknya jelas.

```yaml
- record: instance:node_cpu_utilisation:ratio_rate5m
  expr: 1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))
- record: container:cpu_usage_cores:rate1m
  expr: sum by (name) (rate(container_cpu_usage_seconds_total{name!=""}[1m]))
```

<img src="../assets/bab-07/image6.png" alt="image6.png" width="800">

*Gambar 7.6 Recording rules untuk metrik host dan container.*

### 7.2.6 Alert Rules

Alert yang didefinisikan mencakup `TargetDown`, `HostHighCPU`, `HostLowAvailableMemory`, `ContainerHighCPU`, dan kegagalan evaluasi rule. Setiap alert memiliki `for`, severity, kategori, dan anotasi yang menjelaskan dampak.

```yaml
- alert: TargetDown
  expr: up == 0
  for: 1m
  labels:
    severity: warning
- alert: ContainerHighCPU
  expr: container:cpu_usage_cores:rate1m > 0.30
  for: 1m
```

<img src="../assets/bab-07/image7.png" alt="image7.png" width="800">

*Gambar 7.7 Alert rules dan anotasi.*

### 7.2.7 Unit Test Rule

`rules.test.yml` menguji logika `TargetDown` secara deterministik menggunakan deret `up` bernilai `1 0 0 0`. Test mengevaluasi alert pada menit ke-2 dan memeriksa label serta anotasi yang diharapkan.

<img src="../assets/bab-07/image8.png" alt="image8.png" width="800">

*Gambar 7.8 Unit test alert TargetDown.*

### 7.2.8 Provisioning Datasource Grafana

Grafana diprovisikan dengan dua datasource: Prometheus `prometheus-bab7` sebagai default, dan PostgreSQL `postgres-logs-bab6` untuk integrasi log Bab 6. Datasource PostgreSQL memakai akun pembaca dan `sslmode: disable` khusus jaringan lab.

```yaml
datasources:
  - name: Prometheus Bab 7
    uid: prometheus-bab7
    type: prometheus
    url: http://prometheus:9090
  - name: PostgreSQL Logs Bab 6
    uid: postgres-logs-bab6
    type: postgres
    url: postgres-db:5432
```

<img src="../assets/bab-07/image9.png" alt="image9.png" width="800">

*Gambar 7.9 Provisioning datasource Prometheus dan PostgreSQL.*

### 7.2.9 Dashboard sebagai Kode

Dashboard `bab-7-overview.json` berisi lima panel: jumlah target up, utilisasi CPU host, utilisasi memori host, Top 5 CPU container, dan Top 5 memori container. Dashboard tidak dapat diedit melalui UI sehingga sumber kebenaran tetap pada JSON yang terversi.

<img src="../assets/bab-07/image10.png" alt="image10.png" width="800">

*Gambar 7.10 Struktur JSON dashboard dan panel.*

### 7.2.10 Script Verifikasi

`verify-stack.sh` menunggu kesiapan Prometheus dan Grafana, menghitung target `up`/`down`, menjalankan empat query PromQL, lalu memvalidasi konfigurasi dan rule dengan `promtool`. Script mengembalikan kegagalan jika ada target down atau query tidak valid.

<img src="../assets/bab-07/image11.png" alt="image11.png" width="800">

*Gambar 7.11 Script verifikasi stack.*

### 7.2.11 Validasi Konfigurasi dan Rule

Validasi dilakukan sebelum stack dijalankan. Compose valid, JSON dashboard valid, `promtool check config` menyatakan konfigurasi Prometheus valid dengan dua rule file, dan `promtool test rules` menghasilkan `SUCCESS`.

```bash
docker compose config --quiet
python3 -m json.tool grafana/dashboards/bab-7-overview.json >/dev/null
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus \
  check config /etc/prometheus/prometheus.yml
docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus \
  test rules /etc/prometheus/tests/rules.test.yml
```

<img src="../assets/bab-07/image12.png" alt="image12.png" width="800">

*Gambar 7.12 Validasi Compose, JSON, konfigurasi, dan unit test rule.*

### 7.2.12 Menjalankan Stack

Seluruh service dijalankan dan berstatus `Up`. cAdvisor melaporkan `healthy`, sedangkan Prometheus, Grafana, dan Node Exporter berjalan dengan port internal. Hanya Prometheus dan Grafana yang dipublikasikan ke loopback.

```bash
docker compose up -d
docker compose ps
```

<img src="../assets/bab-07/image13.png" alt="image13.png" width="800">

*Gambar 7.13 Status keempat service monitoring.*

### 7.2.13 Verifikasi Stack

`verify-stack.sh` lulus seluruh pemeriksaan: Prometheus dan Grafana siap, sedikitnya tiga target `up`, empat query PromQL valid, serta konfigurasi dan rule Prometheus valid.

```bash
./scripts/verify-stack.sh
```

<img src="../assets/bab-07/image14.png" alt="image14.png" width="800">

*Gambar 7.14 Hasil verifikasi stack monitoring.*

### 7.2.14 Status Target Scrape

API target menunjukkan tiga target berstatus `up`: `prometheus:9090`, `node-exporter:9100`, dan `cadvisor:8080`. Status `up` membuktikan scrape berhasil, bukan bahwa fungsi bisnis sehat.

```bash
curl -s http://127.0.0.1:9091/api/v1/targets
```

<img src="../assets/bab-07/image15.png" alt="image15.png" width="800">

*Gambar 7.15 Tiga target Prometheus berstatus up.*

### 7.2.15 Query PromQL Host

Query `up` mengembalikan nilai 1 untuk ketiga target. Recording rule CPU menghasilkan sekitar 56,75 persen dan memori sekitar 51,26 persen pada saat pengamatan. Nilai ini adalah snapshot pada jendela 5 menit, bukan angka kapasitas absolut.

```promql
up
instance:node_cpu_utilisation:ratio_rate5m * 100
instance:node_memory_utilisation:ratio * 100
```

<img src="../assets/bab-07/image16.png" alt="image16.png" width="800">

*Gambar 7.16 Nilai target, utilisasi CPU, dan memori host.*

### 7.2.16 Metrik Container

cAdvisor mengekspos metrik container dari Docker host. Query `topk` menampilkan container dengan pemakaian CPU dan memori tertinggi. Terlihat bahwa container dari stack lain pada host yang sama juga teramati, sehingga cakupan monitoring perlu dipahami sebagai level host, bukan level proyek Compose.

```promql
topk(4, container:cpu_usage_cores:rate1m)
topk(4, container:memory_working_set_bytes:sum)
```

<img src="../assets/bab-07/image17.png" alt="image17.png" width="800">

*Gambar 7.17 Top container berdasarkan CPU dan memori.*

### 7.2.17 Uji Beban dan Alert ContainerHighCPU

Generator beban dijalankan dengan batas 0,5 core. Setelah 75 detik, query menunjukkan pemakaian sekitar 0,5003 core dan alert `ContainerHighCPU` aktif. Ini membuktikan limit cgroup bekerja dan alert berubah state sesuai threshold.

```bash
docker compose --profile load up -d load-generator
# tunggu 75 detik
container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}
ALERTS{alertname="ContainerHighCPU"}
```

<img src="../assets/bab-07/image18.png" alt="image18.png" width="800">

*Gambar 7.18 Beban 0,5 core dan alert ContainerHighCPU aktif.*

### 7.2.18 Negative Test TargetDown

Node Exporter dihentikan, lalu ditunggu 90 detik. Query `up{job="node-exporter"}` berubah menjadi 0 dan alert `TargetDown` aktif. Ini membuktikan deteksi kegagalan target bekerja, bukan hanya dashboard statis.

```bash
docker compose stop node-exporter
# tunggu 90 detik
up{job="node-exporter"}
ALERTS{alertname="TargetDown"}
```

<img src="../assets/bab-07/image19.png" alt="image19.png" width="800">

*Gambar 7.19 Target down dan alert TargetDown firing.*

### 7.2.19 Pemulihan Target

Node Exporter dinyalakan kembali dan generator beban dihentikan. Setelah 25 detik, `up{job="node-exporter"}` kembali bernilai 1. Pemulihan ini menunjukkan siklus alert dapat kembali normal tanpa intervensi manual pada Prometheus.

```bash
docker compose start node-exporter
docker compose --profile load stop load-generator
docker compose --profile load rm -f load-generator
```

<img src="../assets/bab-07/image20.png" alt="image20.png" width="800">

*Gambar 7.20 Target kembali up setelah pemulihan.*

### 7.2.20 Login Grafana

Grafana diakses pada `http://127.0.0.1:3001`. Halaman login menggunakan kredensial administrator dari `.env`; pendaftaran mandiri dan akses anonim dinonaktifkan pada konfigurasi.

<img src="../assets/bab-07/image21.png" alt="image21.png" width="800">

*Gambar 7.21 Halaman login Grafana.*

### 7.2.21 Dashboard Resource Monitoring

Dashboard terprovisi pada folder **DevSecOps Lab** menampilkan lima panel: jumlah target up (3), utilisasi CPU host, utilisasi memori host, Top 5 CPU container, dan Top 5 memori container. Grafik memperlihatkan lonjakan CPU container saat uji beban, sesuai dengan query PromQL yang digunakan.

```bash
# Buka http://127.0.0.1:3001/d/bab7-resource-monitoring
```

<img src="../assets/bab-07/image22.png" alt="image22.png" width="800">

*Gambar 7.22 Dashboard Bab 7 dengan data host dan container.*

### 7.2.22 Integrasi Log PostgreSQL Bab 6

Integrasi opsional dijalankan dengan menyalakan database Bab 6 dan menjalankan `connect-bab6.sh`. Script menghubungkan container database ke network monitoring dengan alias `postgres-db`, membuat role `grafana_reader`, memberikan hak `CONNECT`, `USAGE`, dan `SELECT` pada schema `logs`, lalu me-restart Grafana. Query datasource PostgreSQL melalui API Grafana mengembalikan status 200 dan mengeksekusi `SELECT count(*) FROM logs.fluentbit`, sehingga log Bab 6 dapat ditampilkan pada Grafana tanpa memberikan akun administrator database.

```bash
docker compose --project-directory ../bab-06 up -d postgres-db
BAB6_DIR=../bab-06 ./scripts/connect-bab6.sh
```

<img src="../assets/bab-07/image23.png" alt="image23.png" width="800">

*Gambar 7.23 Integrasi datasource PostgreSQL Bab 6 dengan role read-only.*

### 7.2.23 Cleanup

Stack monitoring dihentikan dan container dihapus. Database Bab 6 yang dipakai untuk integrasi juga dihentikan dan dihapus container-nya, lalu network `bab7-monitoring-net` dihapus. Volume Prometheus dan Grafana dipertahankan. Pada percobaan pertama, network gagal dihapus karena masih dipakai container Bab 6; masalah ini dibahas pada Bagian 7.4.

```bash
docker compose --profile load down --remove-orphans
docker compose --project-directory ../bab-06 down
docker network rm bab7-monitoring-net
```

<img src="../assets/bab-07/image24.png" alt="image24.png" width="800">

*Gambar 7.24 Cleanup stack dan network monitoring.*

---

## 7.3 Matriks Verifikasi

| No. | Skenario | Hasil | Bukti |
| ---: | --- | --- | --- |
| 1 | Validasi Compose | PASS | Gambar 7.12 |
| 2 | Unit test rule | PASS (`SUCCESS`) | Gambar 7.12 |
| 3 | Kesiapan Prometheus | PASS | Gambar 7.14 |
| 4 | Kesiapan Grafana | PASS | Gambar 7.14 |
| 5 | Target scrape | PASS (3 target up) | Gambar 7.15 |
| 6 | Host metrics | PASS (CPU dan memori bernilai) | Gambar 7.16 |
| 7 | Container metrics | PASS | Gambar 7.17 |
| 8 | Dashboard | PASS (lima panel berisi data) | Gambar 7.22 |
| 9 | Load test | PASS (0,5 core, alert aktif) | Gambar 7.18 |
| 10 | Negative test | PASS (`TargetDown` firing) | Gambar 7.19 |
| 11 | Recovery | PASS (`up` kembali 1) | Gambar 7.20 |
| 12 | Integrasi Bab 6 | PASS (query datasource 200) | Gambar 7.23 |

---

## 7.4 Analisis Masalah, Risiko, dan Rekomendasi

### 7.4.1 Masalah yang Muncul dan Cara Diagnosisnya

**1. Port 9090 dan 3000 sudah dipakai stack lain.**
`docker compose up` gagal dengan pesan `Bind for 127.0.0.1:9090 failed: port is already allocated`. Pemeriksaan `ss -ltnp` dan `docker ps` menunjukkan stack lain (`axon`) menggunakan Prometheus dan Grafana pada port tersebut. Perbaikan: port Bab 7 digeser ke `9091` dan `3001`, lalu URL pada `verify-stack.sh` disesuaikan. Stack lain tidak dihentikan karena bukan bagian dari praktikum. Konsekuensi: dokumentasi harus mencatat port aktual agar pembaca tidak bingung.

**2. Network monitoring gagal dihapus saat cleanup.**
`docker compose down` melaporkan `Network bab7-monitoring-net Resource is still in use`. Penyebabnya, container PostgreSQL Bab 6 masih terhubung ke network tersebut untuk integrasi. Diagnosis dilakukan dengan melihat pesan error dan `docker network inspect`. Perbaikan: jalankan `docker compose --project-directory ../bab-06 down` untuk menghapus container Bab 6, lalu hapus network. Urutan cleanup menjadi penting ketika dua stack berbagi network.

**3. Dashboard sempat kosong sebelum rule dievaluasi.**
Recording rule membutuhkan setidaknya satu siklus evaluasi dan jendela `rate` yang cukup. Jika dashboard dibuka terlalu cepat, panel dapat menampilkan `No data` meskipun query valid. Diagnosis dilakukan dengan menunggu beberapa scrape dan memeriksa menu Rules. Perbaikan operasional: tunggu minimal 30-60 detik setelah startup sebelum menilai dashboard, dan jangan mengganti nilai kosong menjadi nol tanpa alasan.

**4. Container dari proyek lain terlihat pada metrik cAdvisor.**
Query container menampilkan container `axon-*` selain container Bab 7. Ini bukan bug: cAdvisor membaca runtime Docker host secara keseluruhan. Diagnosis dilakukan dengan membandingkan nama container pada hasil query dan `docker ps`. Implikasinya, monitoring bersifat host-level dan dapat memperlihatkan metadata proyek lain; pada lingkungan multi-tenant, hal ini perlu dipertimbangkan sebagai risiko privasi.

### 7.4.2 Risiko Keamanan dan Operasional

1. **cAdvisor berjalan privileged.** Container ini memiliki visibilitas luas terhadap host dan runtime. Kompromi pada cAdvisor berpotensi besar.
2. **Endpoint metric tidak diautentikasi.** Prometheus, Node Exporter, dan cAdvisor hanya dapat diakses melalui network internal, tetapi tidak memiliki autentikasi. Siapa pun yang berada di network tersebut dapat membaca metrik.
3. **Grafana admin default pada `.env`.** Password laboratorium mudah ditebak dan tersimpan plaintext. Untuk produksi, gunakan secret manager dan rotasi.
4. **Datasource PostgreSQL memakai `sslmode: disable`.** Trafik database tidak terenkripsi; hanya dapat diterima pada loopback/network internal lab.
5. **Kredensial datasource disimpan pada provisioning.** Nilai diinterpolasi dari environment Grafana dan dapat terlihat melalui `docker inspect`.
6. **Cardinality label container tinggi.** Nama container berubah setiap recreate, sehingga series lama menumpuk dan memperbesar TSDB.
7. **Retensi 7 hari dan kapasitas volume.** Pertumbuhan series dapat memenuhi disk; belum ada alert kapasitas.
8. **`up = 1` bukan jaminan layanan sehat.** Scrape berhasil tidak berarti aplikasi memenuhi SLO.
9. **Visibilitas lintas proyek.** cAdvisor pada host bersama memperlihatkan metrik container lain.

### 7.4.3 Rekomendasi Production-Like

1. Ganti cAdvisor privileged dengan integrasi metrik platform (misalnya kubelet metrics atau node-level collector) dan terapkan least privilege.
2. Batasi endpoint metric dengan network policy, autentikasi, atau reverse proxy TLS.
3. Lindungi Grafana dengan SSO/MFA, password kuat, dan akses berbasis peran; jangan aktifkan akses anonim.
4. Simpan kredensial datasource di secret manager dan aktifkan TLS untuk koneksi database.
5. Kendalikan cardinality dengan label service yang stabil; hindari label berdimensi tinggi.
6. Tetapkan retensi dan alert kapasitas TSDB berdasarkan kapasitas disk dan kebutuhan audit.
7. Perlakukan dashboard dan alert rule sebagai kode (sudah diterapkan) dan uji melalui CI.
8. Tambahkan alert berbasis SLO, bukan hanya resource threshold, serta hubungkan dengan log untuk analisis akar masalah.
9. Pisahkan host monitoring dari host workload bila memungkinkan untuk mengurangi dampak dan kebocoran metadata.

---

## 7.5 Evaluasi dan Latihan Mandiri

**1. Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?**

Model pull membuat server monitoring mengendalikan jadwal, timeout, dan target yang diukur. Status `up` menjadi sinyal langsung tentang kesehatan endpoint, dan konfigurasi target dapat direview sebagai kode. Push model tetap berguna untuk job singkat atau jaringan tertutup, dan Prometheus menyediakan Pushgateway untuk kasus tersebut, tetapi penggunaan umumnya menambah kompleksitas dan risiko data basi. Pull lebih sederhana untuk service yang selalu aktif.

**2. Apa dampak scrape_interval terlalu kecil terhadap storage dan network?**

Interval yang lebih kecil meningkatkan jumlah sampel per menit, sehingga kebutuhan storage, memori, dan CPU untuk kompresi serta query meningkat. Trafik jaringan ke exporter juga bertambah. Resolusi tinggi dapat menangkap spike singkat, tetapi biayanya harus dibandingkan dengan kebutuhan deteksi. Interval harus dipilih berdasarkan karakteristik workload dan SLO, bukan seminimal mungkin.

**3. Mengapa `rate` diperlukan untuk counter seperti `node_cpu_seconds_total`?**

Counter hanya bertambah dan dapat reset ketika proses restart. Nilai absolutnya tidak menunjukkan throughput saat ini. `rate()` menghitung laju perubahan per detik dalam jendela waktu, sehingga menghasilkan utilisasi yang bermakna. Tanpa `rate`, grafik akan terus naik dan tidak dapat digunakan untuk keputusan operasional.

**4. Apa indikator awal container mengalami memory pressure?**

Indikatornya meliputi `container_memory_working_set_bytes` yang mendekati limit, kenaikan `container_memory_failcnt` atau event OOM, restart container, dan latency aplikasi yang meningkat. Working set lebih relevan daripada cache karena menunjukkan memori yang sulit diklaim kembali. Limit yang terlalu ketat dapat memicu OOM kill; limit yang terlalu longgar dapat mengganggu container lain.

**5. Bagaimana menghubungkan alert metrics dengan pencarian log?**

Gunakan timestamp alert dan label seperti service, container, atau instance sebagai kunci pencarian pada sistem log. Misalnya, ketika `ContainerHighCPU` aktif pada rentang waktu tertentu, cari log container yang sama pada rentang tersebut untuk melihat error atau pola request. Korelasi waktu dan label membantu membedakan sebab-akibat dari kebetulan; alert menunjukkan gejala, log menjelaskan konteks.

---

## 7.6 Kesimpulan

Praktikum Bab 7 berhasil membangun stack monitoring dengan Prometheus 3.14.0, Grafana 13.1.4, Node Exporter 1.12.1, dan cAdvisor 0.60.5. Tiga target berstatus `up`, query host dan container menghasilkan nilai, dashboard Grafana menampilkan lima panel berisi data, dan unit test alert lulus. Uji beban membuktikan limit 0,5 core dan alert `ContainerHighCPU` aktif, sedangkan negative test menunjukkan `TargetDown` firing ketika Node Exporter dihentikan dan kembali normal setelah pemulihan.

Praktikum juga mengidentifikasi masalah nyata: konflik port dengan stack lain, network yang tidak dapat dihapus karena masih dipakai container integrasi, dan visibilitas container lintas proyek melalui cAdvisor. Risiko utama mencakup cAdvisor privileged, endpoint metrik tanpa autentikasi, kredensial pada `.env`, serta cardinality label. Rekomendasi hardening dan operasi telah disusun agar stack ini dapat dikembangkan menuju lingkungan production-like.

---

## 7.7 Referensi

1. Ferry Astika Saputra, “Bab 7 — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana,” repository DevSecOps PENS, `bab-07.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-07.md
2. Prometheus, *Configuration*, *Query Functions*, *Recording Rules*, dan *Alerting Rules*.
3. Grafana, *Provisioning* dan *Data Sources*.
4. Prometheus, *Node Exporter*.
5. Google, *cAdvisor*.
6. Docker Inc., *Compose Specification*.
