# BAB III: DOCKER NETWORK, VOLUME, BIND MOUNT, TMPFS, DAN COMPOSE

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 3.1 Lingkungan Kerja

Praktikum Bab 3 dijalankan pada host Debian 13 dengan Docker Engine 29.10.1 dan Docker Compose v5.8.1. Stack terdiri atas tiga service: Nginx sebagai reverse proxy, aplikasi Flask, dan PostgreSQL. Direktori kerja berada di `docker-lab/bab-03` dan seluruh perintah dijalankan dari direktori tersebut.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Pengguna eksekusi | `danis` (non-root, grup `docker`) |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Image web | `nginx:alpine` (Nginx 1.31.5) |
| Image database | `postgres:16-alpine` (PostgreSQL 16.15) |
| Aplikasi | Flask 3.1.2, psycopg 3.2.9, gunicorn 23.0.0 |
| Port publik | `127.0.0.1:8080` |

---

## 3.2 Langkah Kerja dan Hasil Implementasi

### 3.2.1 Struktur Direktori Praktikum

Direktori praktikum dibuat dengan pemisahan yang jelas: `app/` untuk source Flask dan Dockerfile, `html/` untuk halaman statis, `nginx.conf` untuk konfigurasi reverse proxy, serta `compose.yaml` sebagai model aplikasi. Berkas `static.html` diberi nama sesuai lokasi yang dilayani Nginx, yaitu `location = /static.html`.

```bash
mkdir -p app html
find . -maxdepth 3 -type f | sort
```

<img src="../assets/bab-03/image1.png" alt="image1.png" width="800">

*Gambar 3.1 Struktur berkas praktikum Bab 3.*

### 3.2.2 Konfigurasi `compose.yaml`

Compose mendefinisikan tiga service. `web` menjalankan Nginx dan hanya dipublikasikan ke loopback `127.0.0.1:8080`. `app` dibangun dari `app/Dockerfile`, terhubung ke `frontend` dan `backend`, serta menerima konfigurasi database melalui environment. `db` hanya berada pada network `backend`, menggunakan named volume `pg-data`, dan memiliki healthcheck `pg_isready`. Service `app` menunggu database berstatus sehat melalui `condition: service_healthy`.

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./html:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
    networks: [frontend]
    depends_on: [app]

  app:
    build: ./app
    environment:
      DB_HOST: db
      DB_PORT: "5432"
      DB_NAME: labdb
      DB_USER: labuser
      DB_PASS: labpass123
    networks: [frontend, backend]
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: labdb
      POSTGRES_USER: labuser
      POSTGRES_PASSWORD: labpass123
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U labuser -d labdb"]
      interval: 5s
      timeout: 5s
      retries: 5

volumes:
  pg-data:

networks:
  frontend:
  backend:
```

<img src="../assets/bab-03/image2.png" alt="image2.png" width="800">

*Gambar 3.2 Definisi service web, app, dan db pada compose.yaml.*

<img src="../assets/bab-03/image3.png" alt="image3.png" width="800">

*Gambar 3.3 Volume, network, dan healthcheck database.*

### 3.2.3 Aplikasi Flask

Aplikasi Flask menyediakan endpoint `/` yang menjalankan `SELECT version()` dan endpoint `/health` yang menjalankan `SELECT 1`. Koneksi database dibentuk dari environment `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, dan `DB_PASS`. Nama host `db` adalah nama service Compose yang diresolusikan oleh DNS internal Docker.

```python
def database_connection():
    return psycopg.connect(
        host=os.environ["DB_HOST"],
        port=os.getenv("DB_PORT", "5432"),
        dbname=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASS"],
    )
```

<img src="../assets/bab-03/image4.png" alt="image4.png" width="800">

*Gambar 3.4 Konfigurasi koneksi database dan endpoint utama aplikasi.*

<img src="../assets/bab-03/image5.png" alt="image5.png" width="800">

*Gambar 3.5 Endpoint `/health` dan penanganan kegagalan database.*

Dockerfile aplikasi menggunakan `python:3.12-slim`, memasang dependensi sebelum menyalin source agar cache build efisien, lalu membuat pengguna `appuser` dengan UID 10001. Proses gunicorn dijalankan sebagai `appuser`, bukan root.

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
RUN useradd --system --uid 10001 appuser
USER appuser
EXPOSE 5000
CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "app:app"]
```

<img src="../assets/bab-03/image6.png" alt="image6.png" width="800">

*Gambar 3.6 Dependensi Python dan Dockerfile non-root.*

### 3.2.4 Konfigurasi Nginx

Nginx berfungsi sebagai reverse proxy. Upstream `flask_backend` mengarah ke `app:5000`, sehingga Nginx tidak perlu mengetahui alamat IP container. Halaman statis dilayani langsung dari bind mount `html/` pada lokasi `/static.html`.

```nginx
upstream flask_backend {
    server app:5000;
}

server {
    listen 80;
    location / {
        proxy_pass http://flask_backend;
    }
    location = /static.html {
        root /usr/share/nginx/html;
    }
}
```

<img src="../assets/bab-03/image7.png" alt="image7.png" width="800">

*Gambar 3.7 Konfigurasi reverse proxy dan halaman statis.*

### 3.2.5 Validasi Compose

Konfigurasi divalidasi sebelum container dijalankan. `docker compose config --quiet` tidak menghasilkan galat, dan daftar service menunjukkan `db`, `app`, serta `web`. Validasi ini penting karena Compose menginterpolasi environment dan menggabungkan konfigurasi sebelum runtime.

```bash
docker compose config --quiet
docker compose config --services
```

<img src="../assets/bab-03/image8.png" alt="image8.png" width="800">

*Gambar 3.8 Validasi model Compose dan daftar service.*

### 3.2.6 Build dan Menjalankan Stack

Stack dibangun dan dijalankan dengan `docker compose up -d`. Container database lebih dahulu mencapai status `healthy`, kemudian aplikasi dan web dijalankan. Status akhir menunjukkan `bab-03-db-1` healthy, `bab-03-app-1` dan `bab-03-web-1` berjalan, dengan port web terikat ke `127.0.0.1:8080`.

```bash
docker compose build
docker compose up -d
docker compose ps
```

<img src="../assets/bab-03/image9.png" alt="image9.png" width="800">

*Gambar 3.9 Build image aplikasi dan penyalaan stack.*

<img src="../assets/bab-03/image10.png" alt="image10.png" width="800">

*Gambar 3.10 Status ketiga service beserta port dan healthcheck.*

### 3.2.7 Pengujian API dan Health

Endpoint `/` mengembalikan status `ok`, pesan keberhasilan, dan versi PostgreSQL 16.15. Endpoint `/health` mengembalikan HTTP 200 dengan `{"status":"healthy"}`. Respons ini membuktikan bahwa Nginx meneruskan request ke Flask dan Flask benar-benar dapat membuka koneksi ke database, bukan hanya bahwa container hidup.

```bash
curl -s http://localhost:8080/ | python3 -m json.tool
curl -s -i http://localhost:8080/health | head -n 5
```

<img src="../assets/bab-03/image11.png" alt="image11.png" width="800">

*Gambar 3.11 Respons API yang membuktikan koneksi Nginx–Flask–PostgreSQL.*

### 3.2.8 Pengujian Halaman Statis dan Bind Mount

Halaman statis diuji melalui `/static.html` dan menghasilkan HTTP 200. Pada implementasi awal, berkas dinamai `index.html` mengikuti cheatsheet sehingga `/static.html` menghasilkan 404. Penyebabnya adalah direktif `location = /static.html` mencari berkas dengan nama `static.html`, bukan `index.html`. Perbaikan dilakukan dengan mengganti nama berkas menjadi `static.html`; konfigurasi Nginx tidak diubah.

```bash
curl -s -o /dev/null -w 'static.html -> HTTP %{http_code}\n' http://localhost:8080/static.html
curl -s http://localhost:8080/static.html | sed -n '1,8p'
```

<img src="../assets/bab-03/image12.png" alt="image12.png" width="800">

*Gambar 3.12 Halaman statis berhasil dilayani melalui bind mount.*

### 3.2.9 Verifikasi melalui Browser

Halaman utama dan halaman statis diakses melalui browser. Halaman utama menampilkan JSON hasil integrasi, sedangkan `/static.html` menampilkan halaman HTML dari bind mount. Keduanya diakses melalui `127.0.0.1:8080` sehingga hanya tersedia dari host lokal.

```bash
# Akses http://localhost:8080/ dan http://localhost:8080/static.html
```

<img src="../assets/bab-03/image13.png" alt="image13.png" width="800">

*Gambar 3.13 Respons integrasi pada browser.*

<img src="../assets/bab-03/image14.png" alt="image14.png" width="800">

*Gambar 3.14 Halaman statis pada browser.*

### 3.2.10 User-Defined Bridge Network dan DNS Internal

Dibuat network `lab-net` dengan subnet `172.20.0.0/16`. Dua container Nginx dijalankan pada network tersebut, lalu `server-a` melakukan ping ke `server-b` menggunakan nama container. Resolusi nama berhasil dan ping menerima tiga balasan tanpa packet loss. Pemeriksaan `docker network inspect` menunjukkan alamat `172.20.0.2` dan `172.20.0.3`, membuktikan bahwa Docker menyediakan DNS internal pada user-defined bridge.

```bash
docker network create --driver bridge --subnet 172.20.0.0/16 lab-net
docker run -d --name server-a --network lab-net nginx:alpine
docker run -d --name server-b --network lab-net nginx:alpine
docker exec server-a ping -c 3 server-b
docker network inspect lab-net
```

<img src="../assets/bab-03/image15.png" alt="image15.png" width="800">

*Gambar 3.15 Resolusi nama antar container pada user-defined bridge.*

Setelah pengujian, container dan network dihapus agar tidak meninggalkan resource. Pada percobaan pertama, `lab-net` sudah ada dari sesi sebelumnya sehingga pembuatan network ditolak; hal ini menunjukkan sifat resource Docker yang persisten dan perlunya cleanup.

```bash
docker rm -f server-a server-b
docker network rm lab-net
```

<img src="../assets/bab-03/image16.png" alt="image16.png" width="800">

*Gambar 3.16 Cleanup container dan network uji.*

### 3.2.11 Named Volume, Backup, dan Restore

Dibuat volume `data-vol` dan container `writer` yang menulis timestamp setiap lima detik. Setelah 15 detik, container dihapus, lalu volume dibaca oleh container baru. Data tetap tersedia, membuktikan bahwa named volume melampaui lifecycle container. Selanjutnya volume dibackup menjadi `data-vol-backup.tar.gz` dan direstore ke volume baru `data-vol-restore`; isi berkas tetap sama.

```bash
docker volume create data-vol
docker run -d --name writer -v data-vol:/app/data alpine:3.20 \
  sh -c 'while true; do date >> /app/data/log.txt; sleep 5; done'
sleep 15
docker rm -f writer
docker run --rm -v data-vol:/data alpine:3.20 cat /data/log.txt
```

<img src="../assets/bab-03/image17.png" alt="image17.png" width="800">

*Gambar 3.17 Data named volume tetap ada setelah container dihapus.*

```bash
docker run --rm -v data-vol:/source:ro -v "$PWD:/backup" alpine:3.20 \
  tar czf /backup/data-vol-backup.tar.gz -C /source .
docker volume create data-vol-restore
docker run --rm -v data-vol-restore:/target -v "$PWD:/backup:ro" alpine:3.20 \
  tar xzf /backup/data-vol-backup.tar.gz -C /target
docker run --rm -v data-vol-restore:/data alpine:3.20 cat /data/log.txt
```

<img src="../assets/bab-03/image18.png" alt="image18.png" width="800">

*Gambar 3.18 Backup volume ke arsip tar.gz.*

<img src="../assets/bab-03/image19.png" alt="image19.png" width="800">

*Gambar 3.19 Restore arsip ke volume baru dan verifikasi isi.*

### 3.2.12 Bind Mount: Perubahan Tanpa Rebuild

Berkas `html/static.html` diubah langsung di host, kemudian diakses kembali melalui Nginx. Perubahan langsung terlihat tanpa rebuild image karena direktori `html/` dipasang sebagai bind mount read-only. Mekanisme ini memudahkan pengembangan, tetapi membuat isi container bergantung pada filesystem host.

```bash
sed -i 's/Bind mount Nginx berhasil digunakan./Bind mount berubah tanpa rebuild image./' html/static.html
curl -s http://localhost:8080/static.html | grep -o 'Bind mount[^<]*'
```

<img src="../assets/bab-03/image20.png" alt="image20.png" width="800">

*Gambar 3.20 Perubahan bind mount langsung terlihat tanpa rebuild.*

### 3.2.13 tmpfs: Data Hilang Setelah Restart

Container dijalankan dengan `--tmpfs /tmp:rw,size=32m`. Berkas ditulis ke `/tmp`, lalu container di-restart. Setelah restart, `/tmp` dibentuk ulang sebagai tmpfs kosong sehingga berkas tidak ditemukan. Hasil ini membuktikan bahwa tmpfs tidak cocok untuk data yang harus bertahan.

```bash
docker run -d --name tmpfs-test --tmpfs /tmp:rw,size=32m alpine:3.20 sleep 600
docker exec tmpfs-test sh -c 'echo data-temporer > /tmp/data.txt && cat /tmp/data.txt'
docker restart tmpfs-test
docker exec tmpfs-test ls -l /tmp/data.txt
docker rm -f tmpfs-test
```

<img src="../assets/bab-03/image21.png" alt="image21.png" width="800">

*Gambar 3.21 Data tmpfs hilang setelah container restart.*

<img src="../assets/bab-03/image22.png" alt="image22.png" width="800">

*Gambar 3.22 Penghapusan container tmpfs uji.*

### 3.2.14 Persistensi Database Setelah `down` dan `up`

Untuk membuktikan persistensi volume PostgreSQL, dibuat tabel `evidence` dan satu baris data. Stack kemudian dihentikan dengan `docker compose down` (tanpa `-v`) dan dinyalakan kembali. Query setelah `up` menunjukkan jumlah baris tetap 1, membuktikan bahwa `pg-data` tidak terhapus oleh `down`.

```bash
docker compose exec -T db psql -U labuser -d labdb -c \
  "CREATE TABLE IF NOT EXISTS evidence(id serial primary key, note text);
   INSERT INTO evidence(note) VALUES ('sebelum down');"
docker compose down
docker compose up -d
docker compose exec -T db psql -U labuser -d labdb -c 'SELECT count(*) AS rows FROM evidence;'
```

<img src="../assets/bab-03/image23.png" alt="image23.png" width="800">

*Gambar 3.23 Data PostgreSQL tetap ada setelah stack dihentikan dan dijalankan ulang.*

### 3.2.15 Cleanup

Stack dihentikan dan dihapus beserta network-nya. Volume demo `data-vol` dan `data-vol-restore` dihapus, sedangkan volume `bab-03_pg-data` dipertahankan. `docker compose down` tidak menghapus named volume, berbeda dengan `docker compose down -v` yang bersifat destruktif.

```bash
docker compose down
docker volume rm data-vol data-vol-restore
docker volume ls
```

<img src="../assets/bab-03/image24.png" alt="image24.png" width="800">

*Gambar 3.24 Cleanup stack dan volume demo; volume pg-data dipertahankan.*

---

## 3.3 Matriks Verifikasi

| Kriteria | Hasil | Bukti |
| --- | --- | --- |
| Container pada user-defined bridge dapat resolve nama | PASS | Gambar 3.15 |
| Data named volume bertahan setelah container dihapus | PASS | Gambar 3.17 |
| Bind mount menunjukkan perubahan tanpa rebuild | PASS | Gambar 3.20 |
| tmpfs kehilangan data setelah restart | PASS | Gambar 3.21 |
| Stack web–app–db berjalan dan health menunjukkan koneksi database | PASS | Gambar 3.11, 3.23 |

---

## 3.4 Analisis Masalah, Risiko, dan Rekomendasi

### 3.4.1 Masalah yang Muncul dan Cara Diagnosisnya

**1. `/static.html` menghasilkan 404.**
Implementasi awal mengikuti cheatsheet yang membuat berkas `html/index.html`, tetapi URL yang diuji adalah `/static.html`. Nginx dengan `location = /static.html` mencari berkas `/usr/share/nginx/html/static.html`, sehingga respons yang muncul adalah 404. Diagnosis dilakukan dengan memeriksa blok `location` pada `nginx.conf` dan mencocokkannya dengan nama berkas pada bind mount. Perbaikan: berkas diganti nama menjadi `static.html`. Alternatif lain adalah mengubah lokasi menjadi `location = /index.html` atau memakai `try_files`, tetapi mengganti nama berkas lebih sederhana dan sesuai URL yang dimaksud.

**2. Network `lab-net` sudah ada saat pengujian diulang.**
Percobaan pertama pembuatan network gagal dengan pesan `network with name lab-net already exists`. Resource Docker bersifat persisten antar sesi, sehingga network dari praktikum sebelumnya masih tersisa. Diagnosis dilakukan dengan `docker network ls`; perbaikan dilakukan dengan menghapus container dan network lama sebelum membuat ulang. Pada evidence akhir, pembuatan network berhasil dan ID network baru tercetak.

**3. Build ulang membuat `docker compose ps` menampilkan image ID, bukan tag.**
Setelah `docker compose build`, image `bab-03-app` diperbarui, tetapi container lama masih memakai image sebelumnya. Compose menampilkan ID image karena tag sudah menunjuk image baru. Perbaikan: `docker compose up -d --force-recreate app web` agar container memakai image terbaru; status kemudian menampilkan tag `bab-03-app` dan `nginx:alpine`.

### 3.4.2 Risiko Keamanan dan Operasional

1. **Password database ditulis di `compose.yaml`.** `POSTGRES_PASSWORD` dan `DB_PASS` terlihat melalui file dan `docker inspect`. Untuk produksi, gunakan secret Compose, secret manager, atau file terpisah dengan permission ketat.
2. **Bind mount dapat menulis ke host.** Arsip backup pada praktikum ini terbentuk sebagai `root:root` karena container berjalan sebagai root dan menulis ke direktori host. Mount read-only (`:ro`) sudah dipakai untuk `html/` dan `nginx.conf`, tetapi direktori backup tetap writable.
3. **Container Nginx dan PostgreSQL berjalan sebagai root.** Aplikasi Flask sudah non-root (`appuser`), tetapi service lain belum. Root di container memperbesar dampak jika terjadi eksploitasi.
4. **`depends_on` bukan readiness penuh.** `app` menunggu `db` sehat, tetapi `web` hanya menunggu `app` dimulai. Nginx dapat sesaat menampilkan 502 sebelum aplikasi siap. Solusi: healthcheck pada `app` dan `condition: service_healthy`, ditambah retry pada proxy.
5. **`docker compose down -v` destruktif.** Perintah tersebut menghapus volume `pg-data`. Perlu prosedur backup dan konfirmasi sebelum dijalankan pada data penting.
6. **Volume bukan backup.** Volume tetap dapat terhapus atau korup. Backup ke arsip seperti pada praktikum harus disertai jadwal, retensi, enkripsi, dan uji restore.
7. **Port sudah dibatasi ke loopback.** Ini kontrol yang baik; jika diubah menjadi `8080:80`, layanan terbuka ke seluruh antarmuka host.

### 3.4.3 Rekomendasi Production-Like

1. Pindahkan seluruh kredensial ke secret Compose atau secret manager; jangan menyimpan password di repository.
2. Jalankan semua container sebagai non-root, aktifkan `read_only`, `cap_drop: ALL`, `no-new-privileges`, serta batas CPU/memori/PID.
3. Tambahkan healthcheck pada service `app` dan gunakan `condition: service_healthy` pada `web`.
4. Batasi bind mount ke read-only dan hindari menulis arsip backup ke direktori yang dapat diubah container.
5. Gunakan network terpisah untuk frontend, backend, dan manajemen; jangan publikasikan database.
6. Terapkan TLS pada ingress dan batasi akses administratif.
7. Siapkan backup terjadwal untuk volume database, uji restore, dan dokumentasikan RPO/RTO.
8. Pin image dengan digest dan lakukan pemindaian kerentanan sebelum deployment.

---

## 3.5 Evaluasi dan Latihan Mandiri

**1. Mengapa user-defined bridge lebih baik daripada default bridge untuk aplikasi multi-container?**

User-defined bridge menyediakan DNS internal berdasarkan nama container atau alias, sehingga aplikasi dapat menggunakan `db:5432` atau `app:5000` tanpa mencatat alamat IP. Isolasi juga lebih jelas karena hanya container yang bergabung ke network tersebut yang dapat berkomunikasi langsung. Default bridge tidak menyediakan resolusi nama otomatis dan memiliki pengaturan yang kurang fleksibel, sehingga lebih rentan terhadap kesalahan konfigurasi ketika jumlah container bertambah.

**2. Apa risiko bind mount terhadap keamanan host?**

Bind mount memberi container akses langsung ke path host. Jika mount writable dan proses container berjalan sebagai root, container dapat mengubah atau menghapus berkas host, bahkan menulis berkas dengan kepemilikan root. Mount ke direktori sensitif seperti `/etc` atau Docker socket dapat menyebabkan eskalasi hak akses. Mitigasi: gunakan `:ro`, jalankan container non-root, batasi path yang dipasang, dan hindari mount socket Docker ke container yang tidak tepercaya.

**3. Apa perbedaan `docker compose down` dan `docker compose down -v`?**

`docker compose down` menghentikan dan menghapus container serta network proyek, tetapi mempertahankan named volume. `docker compose down -v` juga menghapus volume yang dideklarasikan pada proyek, sehingga data database hilang. Perintah kedua bersifat destruktif dan hanya boleh dijalankan setelah backup atau ketika data laboratorium memang tidak diperlukan.

**4. Kapan `depends_on` dengan healthcheck lebih tepat daripada `depends_on` biasa?**

`depends_on` biasa hanya mengatur urutan start container, bukan kesiapan layanan. Database bisa sudah berjalan tetapi belum menerima koneksi. Dengan `condition: service_healthy`, Compose menunggu healthcheck dependency lulus sebelum memulai service lain, sehingga mengurangi kegagalan koneksi saat startup. Namun healthcheck tetap bukan jaminan; aplikasi perlu retry dengan backoff karena dependency dapat gagal setelah startup.

**5. Bagaimana strategi backup volume untuk database produksi?**

Backup harus konsisten secara aplikasi. Untuk PostgreSQL, gunakan `pg_dump` atau `pg_basebackup` dari dalam container, bukan menyalin file data secara langsung saat database aktif. Simpan hasil ke lokasi terpisah dan terenkripsi, tetapkan retensi, dan uji restore secara berkala. Untuk kebutuhan RPO rendah, gunakan WAL archiving atau replikasi. Backup juga harus mencatat versi image, waktu, dan checksum agar dapat diverifikasi.

---

## 3.6 Kesimpulan

Praktikum Bab 3 berhasil membangun stack Nginx–Flask–PostgreSQL dengan Compose, membuktikan resolusi DNS pada user-defined bridge, persistensi named volume, mekanisme backup/restore, perilaku bind mount, dan sifat tmpfs yang tidak persisten. Stack berjalan dengan port yang dibatasi ke loopback, aplikasi Flask berjalan sebagai non-root, dan database hanya berada pada network backend.

Pengujian juga menemukan beberapa masalah nyata: berkas statis yang salah nama sehingga menghasilkan 404, network lama yang tertinggal antar sesi, serta tampilan image ID setelah rebuild. Perbaikan dan diagnosisnya didokumentasikan. Risiko utama yang tersisa adalah kredensial database di file Compose, container Nginx/PostgreSQL yang masih root, dan backup yang belum terjadwal. Rekomendasi hardening dan prosedur operasi telah disusun agar stack dapat dibawa ke lingkungan production-like secara lebih aman.

---

## 3.7 Referensi

1. Ferry Astika Saputra, “Bab 3 — Docker Network, Volume, Bind Mount, tmpfs, dan Compose,” repository DevSecOps PENS, `bab-03.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-03.md
2. Docker Inc., *Networking Overview* dan *Bridge Network Driver*.
3. Docker Inc., *Volumes*, *Bind Mounts*, dan *tmpfs Mounts*.
4. Docker Inc., *Compose Specification* dan *Compose File Reference*.
5. PostgreSQL Global Development Group, *pg_dump* dan *Backup and Restore*.
