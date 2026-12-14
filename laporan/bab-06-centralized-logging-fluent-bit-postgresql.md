# BAB VI: CENTRALIZED LOGGING DENGAN FLUENT BIT DAN POSTGRESQL

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 6.1 Lingkungan Kerja

Praktikum Bab 6 membangun pipeline centralized logging: tiga container generator menulis log ke `stdout`, Docker logging driver `fluentd` mengirimkannya ke Fluent Bit, lalu Fluent Bit menyimpan record ke PostgreSQL dalam kolom `JSONB`. PostgreSQL tidak dipublikasikan ke host; Fluent Bit mengaksesnya melalui network internal. Endpoint Forward dan monitoring Fluent Bit diikat ke loopback.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Collector | `fluent/fluent-bit:4.2.8` |
| Database | `postgres:16-alpine` (PostgreSQL 16.15) |
| Port host | `127.0.0.1:24224` (Forward), `127.0.0.1:2020` (HTTP metrics) |
| Volume | `bab-06_pg-data`, `bab-06_flb-storage` |
| Skema log | `logs.fluentbit` (tag, time, data JSONB) |

---

## 6.2 Langkah Kerja dan Hasil Implementasi

### 6.2.1 Struktur Direktori

Direktori dipisahkan menjadi `init/` untuk inisialisasi database, `fluent-bit/` untuk konfigurasi collector, `queries/` untuk query analisis, dan `scripts/` untuk generator log serta uji buffering.

```bash
mkdir -p init fluent-bit queries scripts
find . -maxdepth 3 -type f | sort
```

<img src="../assets/bab-06/image1.png" alt="image1.png" width="800">

*Gambar 6.1 Struktur berkas praktikum Bab 6.*

### 6.2.2 Environment dan Pengabaian Git

Kredensial laboratorium disimpan pada `.env` dengan permission `600` dan dikecualikan dari Git. Akun database dipisahkan menjadi `labadmin` sebagai administrator dan `fluentbit_user` sebagai akun ingest khusus collector.

```bash
cp .env.example .env
chmod 600 .env
ls -l .env .env.example
grep -v '^$' .env | cut -d= -f1 | sed 's/$/=<REDACTED>/'
```

<img src="../assets/bab-06/image2.png" alt="image2.png" width="800">

*Gambar 6.2 Permission `.env` dan daftar variabel tersensor.*

### 6.2.3 Konfigurasi Compose

Compose mendefinisikan PostgreSQL, Fluent Bit, dan tiga generator. PostgreSQL menyimpan data pada `pg-data` dan menjalankan init script dari `init/`. Fluent Bit memasang konfigurasi read-only, menyimpan buffer pada `flb-storage`, dan menunggu database sehat. Setiap generator memakai logging driver `fluentd` dengan `fluentd-address` menunjuk port host `127.0.0.1:24224`, `fluentd-async: "true"`, dan tag `docker.{{.Name}}`.

```yaml
logging:
  driver: fluentd
  options:
    fluentd-address: "127.0.0.1:24224"
    fluentd-async: "true"
    tag: "docker.{{.Name}}"
```

<img src="../assets/bab-06/image3.png" alt="image3.png" width="800">

*Gambar 6.3 Definisi PostgreSQL dan Fluent Bit.*

<img src="../assets/bab-06/image4.png" alt="image4.png" width="800">

*Gambar 6.4 Konfigurasi network, volume, dan dependensi collector.*

<img src="../assets/bab-06/image5.png" alt="image5.png" width="800">

*Gambar 6.5 Tiga container generator dengan logging driver fluentd.*

### 6.2.4 Inisialisasi Database

Script init membuat role `fluentbit_user`, schema `logs`, tabel `logs.fluentbit` dengan kolom `tag`, `time`, dan `data JSONB`, indeks pada waktu/tag/GIN data, serta view `logs.recent_logs`. `search_path` role collector diarahkan ke `logs, public`, dan hak `USAGE, CREATE` pada schema serta `SELECT, INSERT` pada tabel diberikan. Hak `CREATE` diperlukan karena plugin PostgreSQL dapat melakukan bootstrap tabel.

```sql
CREATE TABLE IF NOT EXISTS logs.fluentbit (
    tag  TEXT NOT NULL,
    time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
    data JSONB NOT NULL
);
CREATE INDEX idx_fluentbit_data_gin ON logs.fluentbit USING GIN (data);
```

<img src="../assets/bab-06/image6.png" alt="image6.png" width="800">

*Gambar 6.6 Pembuatan role, schema, dan tabel log.*

<img src="../assets/bab-06/image7.png" alt="image7.png" width="800">

*Gambar 6.7 View recent_logs, search_path, dan grant untuk akun ingest.*

### 6.2.5 Konfigurasi Fluent Bit

Fluent Bit menerima protokol Forward pada port 24224 dengan buffer filesystem, menyimpan backlog di `/var/log/flb-storage`, mengaktifkan HTTP server pada port 2020, dan mengirim record ke PostgreSQL melalui plugin `pgsql`. Output `stdout` ditambahkan sebagai jalur observasi. Konfigurasi tidak memakai `Schema` maupun `Timestamp_Key`; schema dipilih melalui `search_path` role.

```ini
[INPUT]
    Name          forward
    Listen        0.0.0.0
    Port          24224
    storage.type  filesystem

[OUTPUT]
    Name     pgsql
    Match    *
    Host     postgres-db
    User     ${FLUENTBIT_DB_USER}
    Database ${POSTGRES_DB}
    Table    fluentbit
```

<img src="../assets/bab-06/image8.png" alt="image8.png" width="800">

*Gambar 6.8 Konfigurasi input, buffer, dan output Fluent Bit.*

### 6.2.6 Query Analisis

`queries/analysis.sql` menyediakan query jumlah event, distribusi tag, metadata container, pencarian severity ERROR di dalam `data.log`, ringkasan per menit, dan contoh retensi. Query memakai operator JSONB seperti `->>` dan `ILIKE` karena payload aplikasi masih berupa string JSON di dalam `data.log`.

<img src="../assets/bab-06/image9.png" alt="image9.png" width="800">

*Gambar 6.9 Query analisis log.*

### 6.2.7 Validasi Compose

Validasi konfigurasi berhasil tanpa galat dan menampilkan lima service: `postgres-db`, `fluent-bit`, dan tiga generator.

```bash
docker compose config --quiet
docker compose config --services
```

<img src="../assets/bab-06/image10.png" alt="image10.png" width="800">

*Gambar 6.10 Validasi konfigurasi Compose.*

### 6.2.8 Menjalankan PostgreSQL dan Fluent Bit

PostgreSQL mencapai status `healthy`, lalu Fluent Bit dijalankan. Endpoint kesehatan mengembalikan versi 4.2.8 dan log menunjukkan koneksi `pgsql` berhasil ke `postgres-db:5432` serta tabel `fluentbit` sudah tersedia.

```bash
docker compose up -d postgres-db fluent-bit
curl -fsS http://127.0.0.1:2020/api/v1/health
```

<img src="../assets/bab-06/image11.png" alt="image11.png" width="800">

*Gambar 6.11 Status PostgreSQL dan Fluent Bit.*

### 6.2.9 Menjalankan Generator Log

Script generator menyalakan collector, menunggu endpoint kesehatan, lalu membuat ulang tiga generator. Setelah sekitar 25 detik, ketiga generator berstatus `Exited (0)` karena prosesnya selesai normal, sedangkan PostgreSQL dan Fluent Bit tetap berjalan.

```bash
./scripts/generate-logs.sh
sleep 25
docker compose ps --all
```

<img src="../assets/bab-06/image12.png" alt="image12.png" width="800">

*Gambar 6.12 Eksekusi generator log.*

<img src="../assets/bab-06/image13.png" alt="image13.png" width="800">

*Gambar 6.13 Status generator setelah selesai (Exited 0).*

### 6.2.10 Monitoring Fluent Bit

Endpoint `/api/v1/health` menunjukkan collector sehat. Endpoint `/api/v1/metrics` menampilkan metrik input dan output, termasuk jumlah record yang diproses. Endpoint ini hanya diikat ke loopback.

```bash
curl -fsS http://127.0.0.1:2020/api/v1/health
curl -fsS http://127.0.0.1:2020/api/v1/metrics
```

<img src="../assets/bab-06/image14.png" alt="image14.png" width="800">

*Gambar 6.14 Health dan metrics Fluent Bit.*

### 6.2.11 Verifikasi Record di PostgreSQL

Query agregat menunjukkan 60 event dengan rentang waktu sekitar 19 detik. Distribusi tag menunjukkan tiga tag generator, masing-masing 20 event. Jumlah tersebut sesuai dengan 20 iterasi per container.

```sql
SELECT count(*) AS total, min(time) AS first, max(time) AS last FROM logs.fluentbit;
SELECT tag, count(*) AS total FROM logs.fluentbit GROUP BY tag ORDER BY total DESC;
```

<img src="../assets/bab-06/image15.png" alt="image15.png" width="800">

*Gambar 6.15 Total event dan distribusi per tag.*

### 6.2.12 View `recent_logs`

View menampilkan waktu, tag, nama container tanpa garis miring, sumber `stdout`, dan cuplikan pesan. Metadata Docker (`container_name`, `source`, `log`) tersimpan di dalam objek JSONB, sedangkan payload aplikasi masih berupa string JSON.

```sql
TABLE logs.recent_logs;
```

<img src="../assets/bab-06/image16.png" alt="image16.png" width="800">

*Gambar 6.16 Cuplikan log terbaru melalui view.*

### 6.2.13 Tipe JSONB dan Pencarian Severity

`pg_typeof(data)` bernilai `jsonb` untuk 60 baris, sehingga kolom benar-benar bertipe JSONB dan dapat diindeks dengan GIN. Pencarian severity ERROR menggunakan `data->>'log' ILIKE` dan menampilkan event `worker` dengan `severity: ERROR`.

```sql
SELECT pg_typeof(data) AS data_type, count(*) FROM logs.fluentbit GROUP BY 1;
SELECT left(data->>'log', 80) FROM logs.fluentbit
WHERE data->>'log' ILIKE '%"severity":"ERROR"%' ORDER BY time DESC LIMIT 5;
```

<img src="../assets/bab-06/image17.png" alt="image17.png" width="800">

*Gambar 6.17 Verifikasi tipe JSONB dan pencarian severity ERROR.*

### 6.2.14 Uji Buffering dan Pemulihan

`test-buffering.sh` mencatat jumlah awal 60, menghentikan PostgreSQL, menjalankan ulang generator selama 25 detik, lalu menyalakan kembali database. Setelah pemulihan, jumlah record naik menjadi 120, dengan kenaikan 60 event. Ini membuktikan bahwa Fluent Bit menahan backlog dan mengirimkannya kembali setelah backend tersedia.

```bash
./scripts/test-buffering.sh
```

<img src="../assets/bab-06/image18.png" alt="image18.png" width="800">

*Gambar 6.18 Uji buffering: 60 event menjadi 120 setelah PostgreSQL pulih.*

### 6.2.15 Log Internal Fluent Bit

Log internal Fluent Bit memperlihatkan record yang sama dikirim ke output `stdout` dalam format `json_lines`. Output ini berguna untuk observasi, tetapi menggandakan volume log internal dan sebaiknya dinonaktifkan atau dibatasi pada sistem sibuk.

```bash
docker compose logs fluent-bit --tail 12
```

<img src="../assets/bab-06/image19.png" alt="image19.png" width="800">

*Gambar 6.19 Record yang diteruskan ke output stdout Fluent Bit.*

### 6.2.16 Cleanup

Stack dihentikan dan container dihapus. Volume `pg-data` dan `flb-storage` dipertahankan agar data log dan backlog tidak hilang. Perintah `down --volumes` tidak dijalankan karena bersifat destruktif.

```bash
docker compose down --remove-orphans
docker compose ps --all
```

<img src="../assets/bab-06/image20.png" alt="image20.png" width="800">

*Gambar 6.20 Cleanup container tanpa menghapus volume.*

---

## 6.3 Matriks Verifikasi

| No. | Skenario | Hasil | Bukti |
| ---: | --- | --- | --- |
| 1 | Validasi Compose | PASS | Gambar 6.10 |
| 2 | Kesehatan backend PostgreSQL | PASS | Gambar 6.11 |
| 3 | Kesehatan collector | PASS | Gambar 6.11, 6.14 |
| 4 | Tiga sumber log | PASS (3 tag × 20) | Gambar 6.15 |
| 5 | Struktur record lengkap | PASS | Gambar 6.16 |
| 6 | Penyimpanan JSONB | PASS (`jsonb`) | Gambar 6.17 |
| 7 | Pemulihan output setelah database down | PASS (60 → 120) | Gambar 6.18 |
| 8 | PostgreSQL tidak memiliki published port | PASS | Compose, Gambar 6.3 |

---

## 6.4 Analisis Masalah, Risiko, dan Rekomendasi

### 6.4.1 Masalah yang Muncul dan Cara Diagnosisnya

**1. Generator berstatus `Exited (0)` sehingga terlihat seperti kegagalan.**
Setelah 20 iterasi, ketiga container generator berhenti. Jika hanya melihat `docker compose ps`, container tidak muncul dan dapat disimpulkan pipeline gagal. Diagnosis dilakukan dengan `docker compose ps --all` yang menunjukkan status `Exited (0)`; kode keluar 0 berarti proses selesai normal. Penyebabnya adalah desain generator yang memang berjalan selama 20 detik. Perbaikan persepsi: gunakan `ps --all`, periksa exit code, dan pastikan jumlah event di database bertambah.

**2. Payload JSON aplikasi tidak otomatis menjadi field terstruktur.**
Query severity harus memakai `data->>'log' ILIKE '%"severity":"ERROR"%'` karena isi pesan masih berupa string JSON di dalam `data.log`. Akibatnya, pencarian kurang efisien dan tidak dapat memakai indeks GIN secara optimal untuk field `severity`. Diagnosis dilakukan dengan memeriksa struktur `data` pada view dan `pg_typeof`. Perbaikan yang disarankan: tambahkan parser JSON pada Fluent Bit atau filter yang mengangkat field `service`, `severity`, dan `event` menjadi field tersendiri, lalu buat indeks tambahan.

**3. Output `stdout` menggandakan volume log internal.**
Log internal Fluent Bit dipenuhi record yang sama karena output `stdout` mencetak setiap event. Pada sistem sibuk, ini menambah beban I/O dan menyulitkan pencarian log internal collector. Diagnosis dilakukan dengan membaca `docker compose logs fluent-bit`. Perbaikan: nonaktifkan output `stdout` setelah pipeline stabil, atau batasi dengan filter dan level log yang sesuai.

**4. Backlog dan retry bersifat at-least-once.**
Uji buffering berhasil memulihkan 60 event, tetapi mekanisme retry tidak menjamin exactly-once. Jika output sempat menerima sebagian data lalu gagal, record dapat terkirim ulang. Ini adalah karakteristik yang perlu diketahui, bukan bug. Mitigasi: tambahkan event ID unik dan deduplikasi di sisi database atau consumer.

### 6.4.2 Risiko Keamanan dan Operasional

1. **Kredensial pada `.env` dan environment container.** Password `labadmin` dan `fluentbit_user` terlihat melalui `docker inspect` dan proses container. Permission `600` hanya melindungi berkas, bukan runtime.
2. **Akun ingest memiliki hak `CREATE` pada schema.** Ini memudahkan bootstrap plugin, tetapi memperbesar dampak jika kredensial bocor. Setelah schema stabil, hak DDL sebaiknya dicabut.
3. **Trafik Forward dan database tidak terenkripsi.** Port 24224 hanya loopback dan database berada pada network internal, tetapi pada topologi multi-host trafik ini perlu TLS.
4. **Log berpotensi memuat data sensitif.** Payload contoh bersifat sintetis, tetapi pipeline nyata harus menerapkan redaction dan minimisasi data.
5. **Retensi belum dijalankan.** Query retensi hanya tersedia sebagai komentar. Tanpa job berkala, tabel akan tumbuh tanpa batas.
6. **PostgreSQL bukan backend log skala besar.** Volume tinggi, ingest kontinu, dan pencarian teks dapat membebani database operasional.
7. **Endpoint monitoring tidak diautentikasi.** Port 2020 hanya loopback, tetapi tetap sebaiknya dibatasi dan dipantau.
8. **Buffer terbatas 256 MB.** Jika backend down lebih lama dari kapasitas buffer, event dapat dibuang.
9. **`down --volumes` destruktif.** Perintah tersebut menghapus seluruh log dan backlog.

### 6.4.3 Rekomendasi Production-Like

1. Gunakan secret manager dan pisahkan kredensial writer, reader, dan administrator.
2. Cabut hak `CREATE` dari akun ingest setelah bootstrap; gunakan role khusus migrasi.
3. Tambahkan parser JSON dan redaction di Fluent Bit, serta indeks pada field yang sering dicari.
4. Terapkan retensi berbasis partisi waktu dan job penghapusan/arsip, dengan pemantauan ukuran tabel.
5. Aktifkan TLS untuk Forward dan koneksi database bila melewati jaringan tidak tepercaya.
6. Batasi endpoint metrics dengan autentikasi atau network policy.
7. Untuk volume besar, pertimbangkan Loki, OpenSearch, atau ClickHouse; PostgreSQL tetap cocok untuk laboratorium dan volume terbatas.
8. Pantau metrik input/output, retry, dropped record, dan penggunaan buffer; buat alert untuk kegagalan output berkepanjangan.
9. Pin image dengan digest dan uji ulang konfigurasi setelah pembaruan versi.

---

## 6.5 Evaluasi dan Latihan Mandiri

**1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?**

Docker logging driver membuffer log secara terbatas. Dengan `fluentd-async: "true"`, container tidak langsung gagal, tetapi log dapat tertahan atau dibuang ketika buffer penuh atau container dihentikan. Fluent Bit juga memiliki buffer filesystem terbatas. Jika collector tidak tersedia lebih lama dari kapasitas buffer, event hilang. Karena itu, kapasitas buffer, retry, dan monitoring dropped record harus dirancang sesuai toleransi kehilangan.

**2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?**

Structured logging menyimpan field dengan nama dan tipe yang konsisten, sehingga query dapat memfilter `severity`, `service`, atau `request_id` tanpa parsing teks. Plain text memerlukan regex yang rapuh dan mahal. Struktur juga memudahkan agregasi, korelasi, dan visualisasi. Namun, struktur harus disepakati; JSON yang valid tanpa semantik konsisten tetap menyulitkan analisis.

**3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?**

Ketika volume event sangat tinggi, ingest kontinu, retensi panjang, dan kebutuhan pencarian teks besar. PostgreSQL dapat mengalami bottleneck pada write, indeks, dan autovacuum. Untuk skala tersebut, sistem khusus seperti Loki, OpenSearch, atau ClickHouse lebih sesuai. PostgreSQL tetap baik untuk volume laboratorium, audit terbatas, dan kebutuhan query relasional.

**4. Apa perbedaan log untuk observability dan log untuk forensik?**

Log observability berfokus pada kesehatan sistem: latency, error rate, throughput, dan tracing. Log forensik berfokus pada bukti yang tahan manipulasi: siapa melakukan apa, kapan, dari mana, dengan hasil apa, serta integritas dan retensi. Log forensik memerlukan akses terbatas, audit perubahan, checksum, dan penyimpanan yang tidak mudah diubah.

**5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir.**

```sql
SELECT date_trunc('minute', time) AS minute_bucket,
       count(*) AS total
FROM logs.fluentbit
WHERE time >= CURRENT_TIMESTAMP - INTERVAL '10 minutes'
GROUP BY minute_bucket
ORDER BY minute_bucket;
```

Query ini mengelompokkan event per menit sehingga laju ingest dapat dibandingkan dengan metrik collector.

---

## 6.6 Kesimpulan

Praktikum Bab 6 berhasil membangun pipeline centralized logging dari tiga container generator melalui Docker fluentd driver ke Fluent Bit 4.2.8, lalu menyimpan 60 event ke PostgreSQL dalam kolom JSONB. Tiga tag generator terverifikasi, view `recent_logs` menampilkan metadata container, tipe data `jsonb` terbukti, dan pencarian severity ERROR berhasil. Uji buffering menunjukkan jumlah event naik dari 60 menjadi 120 setelah PostgreSQL dihentikan sementara dan dipulihkan.

Praktikum juga menemukan keterbatasan nyata: payload JSON belum diparse menjadi field terstruktur, output `stdout` menggandakan volume log internal, dan mekanisme retry bersifat at-least-once. Risiko lain mencakup kredensial pada environment, hak `CREATE` pada akun ingest, retensi yang belum berjalan, dan kapasitas buffer yang terbatas. Rekomendasi hardening serta arsitektur untuk skala lebih besar telah disusun agar pipeline ini dapat dikembangkan menuju lingkungan production-like.

---

## 6.7 Referensi

1. Ferry Astika Saputra, “Bab 6 — Centralized Logging dengan Fluent Bit dan PostgreSQL,” repository DevSecOps PENS, `bab-06.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-06.md
2. Fluent Bit, *PostgreSQL Output*: https://docs.fluentbit.io/manual/data-pipeline/outputs/postgresql
3. Fluent Bit, *Buffering* dan *Monitoring*.
4. Docker Inc., *Fluentd Logging Driver* dan *Configure Logging Drivers*.
5. PostgreSQL Global Development Group, *JSON Types* dan *Indexes*.
