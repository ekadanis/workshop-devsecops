# BAB IV: WEB SERVICE CONTAINER — APACHE, NGINX, REVERSE PROXY, DAN TLS

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 4.1 Lingkungan Kerja

Praktikum Bab 4 dijalankan pada host Debian 13 dengan Docker Engine 29.10.1 dan Docker Compose v5.8.1. Stack terdiri atas Nginx sebagai reverse proxy sekaligus terminasi TLS, Apache httpd sebagai origin server halaman statis, dan Flask sebagai backend API. Hanya service `proxy` yang memiliki published port; Apache dan Flask berada pada network internal.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Pengguna eksekusi | `danis` (non-root, grup `docker`) |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Image proxy | `nginx:alpine` (Nginx 1.31.5) |
| Image Apache | `httpd:2.4-alpine` |
| Aplikasi | Flask 3.1.2, gunicorn 23.0.0 |
| OpenSSL | 3.5.10 |
| Port publik | `127.0.0.1:8080` (HTTP), `127.0.0.1:8443` (HTTPS) |

---

## 4.2 Langkah Kerja dan Hasil Implementasi

### 4.2.1 Struktur Direktori Praktikum

Direktori praktikum dipisahkan menurut fungsi: `apache/sites` untuk document root Apache, `nginx/conf` untuk konfigurasi reverse proxy, `certs` untuk sertifikat TLS laboratorium, `logs/nginx` untuk access dan error log, serta `app` untuk backend Flask.

```bash
mkdir -p apache/sites nginx/conf certs logs/nginx app
find . -maxdepth 3 -type f | sort
```

<img src="../assets/bab-04/image1.png" alt="image1.png" width="800">

*Gambar 4.1 Struktur berkas praktikum Bab 4.*

### 4.2.2 Sertifikat TLS Self-Signed

Sertifikat laboratorium dibuat dengan OpenSSL menggunakan algoritma RSA 2048 dan masa berlaku 365 hari. Subject Alternative Name diisi `DNS:localhost` dan `IP:127.0.0.1` agar sertifikat cocok saat diakses melalui kedua alamat tersebut. Private key dikunci dengan permission `600`, sedangkan sertifikat publik `644`.

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout certs/lab.key -out certs/lab.crt \
  -subj "/CN=localhost/O=DevSecOps Docker Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
chmod 600 certs/lab.key
chmod 644 certs/lab.crt
```

<img src="../assets/bab-04/image2.png" alt="image2.png" width="800">

*Gambar 4.2 Parameter sertifikat dan permission berkas TLS.*

### 4.2.3 Konfigurasi `compose.yaml`

Compose mendefinisikan tiga service pada network `web-net`. `proxy` memetakan port 80 dan 443 container ke `127.0.0.1:8080` dan `127.0.0.1:8443`, serta memasang konfigurasi dan sertifikat sebagai read-only. `apache-web` memasang document root read-only. `flask-app` dibangun dari `app/Dockerfile` dan memiliki healthcheck ke `/health`. Proxy menunggu `flask-app` berstatus sehat sebelum dijalankan.

```yaml
services:
  proxy:
    image: nginx:alpine
    ports:
      - "127.0.0.1:8080:80"
      - "127.0.0.1:8443:443"
    volumes:
      - ./nginx/conf:/etc/nginx/conf.d:ro
      - ./certs:/etc/nginx/certs:ro
      - ./logs/nginx:/var/log/nginx
    networks: [web-net]
    depends_on:
      apache-web:
        condition: service_started
      flask-app:
        condition: service_healthy

  apache-web:
    image: httpd:2.4-alpine
    volumes:
      - ./apache/sites:/usr/local/apache2/htdocs:ro
    networks: [web-net]

  flask-app:
    build: ./app
    networks: [web-net]

networks:
  web-net:
```

<img src="../assets/bab-04/image3.png" alt="image3.png" width="800">

*Gambar 4.3 Definisi service proxy, Apache, dan Flask.*

<img src="../assets/bab-04/image4.png" alt="image4.png" width="800">

*Gambar 4.4 Healthcheck Flask dan network internal.*

### 4.2.4 Konfigurasi Nginx

Nginx memiliki dua server block. Server block port 80 mengembalikan HTTP 301 ke HTTPS. Server block port 443 mengaktifkan TLS 1.2/1.3, memasang sertifikat, menambahkan header keamanan, dan meneruskan request ke dua upstream: `/` ke `apache-web:80` dan `/api/` ke `flask-app:5000`. Header `X-Forwarded-Proto`, `X-Forwarded-For`, dan `Host` diteruskan agar backend dapat mengetahui konteks request asli.

```nginx
server {
    listen 80;
    server_name localhost;
    return 301 https://$host:8443$request_uri;
}

server {
    listen 443 ssl;
    ssl_certificate     /etc/nginx/certs/lab.crt;
    ssl_certificate_key /etc/nginx/certs/lab.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://apache_backend;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /api/ {
        proxy_pass http://flask_backend/;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

<img src="../assets/bab-04/image5.png" alt="image5.png" width="800">

*Gambar 4.5 Upstream, redirect HTTP ke HTTPS, dan konfigurasi TLS.*

<img src="../assets/bab-04/image6.png" alt="image6.png" width="800">

*Gambar 4.6 Routing ke Apache dan Flask beserta header keamanan.*

### 4.2.5 Halaman Apache dan Aplikasi Flask

Apache menyajikan halaman statis dari bind mount `apache/sites`. Halaman tersebut memuat tautan ke `/api/` untuk pengujian backend. Aplikasi Flask menyediakan endpoint `/` yang mengembalikan status, nama service, pesan, dan nilai header `X-Forwarded-Proto`, serta endpoint `/health` untuk healthcheck container.

```python
@app.get("/")
def index():
    return jsonify(
        status="ok",
        service="flask-app",
        message="API Bab 4 berhasil diakses melalui Nginx",
        forwarded_proto=request.headers.get("X-Forwarded-Proto"),
    )
```

<img src="../assets/bab-04/image7.png" alt="image7.png" width="800">

*Gambar 4.7 Kode Flask dan daftar dependensi.*

<img src="../assets/bab-04/image8.png" alt="image8.png" width="800">

*Gambar 4.8 Dockerfile aplikasi dengan pengguna non-root.*

### 4.2.6 Validasi Compose

Model Compose divalidasi sebelum container dijalankan. `docker compose config --quiet` tidak menghasilkan galat dan daftar service menunjukkan `apache-web`, `flask-app`, serta `proxy`, sesuai dengan struktur yang dirancang.

```bash
docker compose config --quiet
docker compose config --services
```

<img src="../assets/bab-04/image9.png" alt="image9.png" width="800">

*Gambar 4.9 Validasi konfigurasi Compose dan daftar service.*

### 4.2.7 Build dan Menjalankan Stack

Image Flask dibangun, kemudian seluruh service dijalankan. Status akhir menunjukkan `bab-04-flask-app-1` berstatus `healthy`, `bab-04-apache-web-1` berjalan, dan `bab-04-proxy-1` berjalan dengan dua published port. Apache dan Flask tidak memiliki port yang dipublikasikan ke host.

```bash
docker compose build
docker compose up -d
docker compose ps
```

<img src="../assets/bab-04/image10.png" alt="image10.png" width="800">

*Gambar 4.10 Build image aplikasi dan penyalaan stack.*

<img src="../assets/bab-04/image11.png" alt="image11.png" width="800">

*Gambar 4.11 Status service, healthcheck, dan port yang dipublikasikan.*

### 4.2.8 Redirect HTTP ke HTTPS

Permintaan ke `http://localhost:8080/` dijawab dengan HTTP 301 dan header `Location: https://localhost:8443/`. Redirect ini memastikan jalur HTTP tidak melayani konten aplikasi dan seluruh trafik diarahkan ke jalur TLS.

```bash
curl -sI http://localhost:8080/ | head -n 8
```

<img src="../assets/bab-04/image12.png" alt="image12.png" width="800">

*Gambar 4.12 Respons HTTP 301 menuju HTTPS.*

### 4.2.9 Pengujian HTTPS dan Halaman Apache

Permintaan HTTPS ke `https://localhost:8443/` menghasilkan HTTP 200 dan halaman Apache. Opsi `-k` digunakan karena sertifikat bersifat self-signed dan belum dipercaya oleh trust store sistem. Header respons juga memuat `X-Content-Type-Options: nosniff` sebagai bagian dari header keamanan yang ditambahkan Nginx.

```bash
curl -k -sI https://localhost:8443/ | head -n 10
curl -k -s https://localhost:8443/ | grep -E '<h1>|<p>'
```

<img src="../assets/bab-04/image13.png" alt="image13.png" width="800">

*Gambar 4.13 Halaman Apache melalui HTTPS dan reverse proxy.*

Halaman yang sama diakses melalui browser. Browser menampilkan indikator `Not secure` karena sertifikat self-signed; untuk keperluan laboratorium, pengujian dilakukan dengan flag `--ignore-certificate-errors`. Pada lingkungan produksi, sertifikat harus berasal dari CA tepercaya sehingga peringatan ini tidak muncul.

```bash
# Akses https://localhost:8443/ melalui browser
```

<img src="../assets/bab-04/image14.png" alt="image14.png" width="800">

*Gambar 4.14 Halaman Apache pada browser melalui HTTPS.*

### 4.2.10 Pengujian API Flask melalui Proxy

Endpoint `/api/` diteruskan ke Flask. Respons JSON menunjukkan `service: flask-app` dan `forwarded_proto: https`, yang membuktikan bahwa header `X-Forwarded-Proto` dari Nginx sampai ke aplikasi. Nilai ini penting agar aplikasi dapat membentuk URL absolut dan mengambil keputusan keamanan berdasarkan skema asli.

```bash
curl -k -s https://localhost:8443/api/ | python3 -m json.tool
curl -k -s -i https://localhost:8443/api/health | head -n 6
```

<img src="../assets/bab-04/image15.png" alt="image15.png" width="800">

*Gambar 4.15 Respons API Flask melalui reverse proxy.*

<img src="../assets/bab-04/image16.png" alt="image16.png" width="800">

*Gambar 4.16 Halaman API Flask pada browser.*

<img src="../assets/bab-04/image17.png" alt="image17.png" width="800">

*Gambar 4.17 Health endpoint Flask melalui proxy (HTTP 200).*

### 4.2.11 Verifikasi Handshake TLS

Handshake diperiksa dengan `openssl s_client`. Hasilnya menunjukkan koneksi berhasil, protokol `TLSv1.3`, cipher `TLS_AES_256_GCM_SHA384`, dan sertifikat peer `CN=localhost, O=DevSecOps Docker Lab`. Muncul peringatan `self-signed certificate` yang sesuai dengan sifat sertifikat laboratorium.

```bash
openssl s_client -connect localhost:8443 -servername localhost -brief </dev/null
```

<img src="../assets/bab-04/image18.png" alt="image18.png" width="800">

*Gambar 4.18 Negosiasi TLS 1.3 dan identitas sertifikat.*

### 4.2.12 Pemeriksaan Isolasi Backend

Isolasi diuji dari dalam container proxy. Proxy dapat mengakses `http://apache-web/` dan `http://flask-app:5000/health` menggunakan nama service, sedangkan akses langsung ke Flask menghasilkan `forwarded_proto: null`. Nilai tersebut menunjukkan header hanya ditambahkan oleh proxy, sehingga backend yang dapat diakses langsung berpotensi menerima header palsu apabila topologi network tidak dijaga.

```bash
docker compose exec -T proxy wget -qO- http://apache-web/
docker compose exec -T proxy wget -qO- http://flask-app:5000/health
docker compose exec -T proxy wget -qO- http://flask-app:5000/
```

<img src="../assets/bab-04/image19.png" alt="image19.png" width="800">

*Gambar 4.19 Resolusi nama service dan perilaku header saat diakses langsung.*

Pemeriksaan network menunjukkan ketiga container berada pada `bab-04_web-net` dengan alamat `172.20.0.2` sampai `172.20.0.4`. Hanya proxy yang memiliki published port, sedangkan Apache dan Flask hanya dapat dijangkau melalui network internal.

```bash
docker network inspect bab-04_web-net
```

<img src="../assets/bab-04/image20.png" alt="image20.png" width="800">

*Gambar 4.20 Alamat container pada network web-net.*

### 4.2.13 Access Log dan Error Log

Log Nginx dipasang ke direktori host. Access log mencatat method, path, status, ukuran respons, dan user agent untuk setiap request, termasuk redirect 301, halaman Apache, API, dan health check. Error log mencatat proses worker Nginx dimulai. Penyimpanan log di host memudahkan pemeriksaan tanpa masuk ke container, tetapi direktori tersebut harus dilindungi karena memuat alamat klien dan pola akses.

```bash
tail -n 8 logs/nginx/access.log
tail -n 5 logs/nginx/error.log
```

<img src="../assets/bab-04/image21.png" alt="image21.png" width="800">

*Gambar 4.21 Access log dan error log Nginx pada bind mount host.*

### 4.2.14 Cleanup

Stack dihentikan dan dihapus beserta network-nya. Sertifikat, log, dan berkas konfigurasi tetap berada di host sebagai artefak praktikum. Image hasil build dapat dihapus terpisah apabila tidak diperlukan lagi.

```bash
docker compose down
```

<img src="../assets/bab-04/image22.png" alt="image22.png" width="800">

*Gambar 4.22 Penghentian stack dan penghapusan network.*

---

## 4.3 Matriks Verifikasi

| Kriteria | Hasil | Bukti |
| --- | --- | --- |
| `docker compose config` tidak menghasilkan galat | PASS | Gambar 4.9 |
| `flask-app` berstatus `healthy` | PASS | Gambar 4.11 |
| HTTP port 8080 menghasilkan redirect 301 | PASS | Gambar 4.12 |
| HTTPS port 8443 menampilkan halaman Apache | PASS | Gambar 4.13, 4.14 |
| `/api/` menghasilkan JSON Flask | PASS | Gambar 4.15, 4.16 |
| TLS 1.2 atau TLS 1.3 berhasil dinegosiasikan | PASS | Gambar 4.18 |
| Apache dan Flask tidak memiliki published port | PASS | Gambar 4.11, 4.20 |
| Request tercatat pada access log Nginx | PASS | Gambar 4.21 |

---

## 4.4 Analisis Masalah, Risiko, dan Rekomendasi

### 4.4.1 Masalah yang Muncul dan Cara Diagnosisnya

**1. Browser menolak sertifikat self-signed.**
Saat halaman diakses melalui `https://localhost:8443`, browser tidak mempercayai sertifikat dan menampilkan peringatan keamanan. Diagnosis dilakukan dengan `openssl s_client`, yang menunjukkan `verify error: self-signed certificate` dan sertifikat peer `CN=localhost`. Kondisi ini memang diharapkan pada sertifikat laboratorium. Untuk pengambilan evidence, browser dijalankan dengan flag `--ignore-certificate-errors` khusus lab; flag tersebut tidak boleh digunakan pada lingkungan produksi. Solusi yang benar adalah menerbitkan sertifikat dari CA tepercaya atau menambahkan CA lab ke trust store klien.

**2. Redirect HTTPS mengunci port 8443.**
Konfigurasi `return 301 https://$host:8443$request_uri` bekerja pada lab karena port host memang 8443. Namun, nilai port ditulis langsung di konfigurasi. Apabila stack dipindahkan ke produksi dengan port 443 standar, redirect akan mengarah ke port yang salah. Diagnosis dilakukan dengan membaca header `Location` pada respons 301. Perbaikan yang disarankan adalah menggunakan `$host` tanpa port pada produksi, atau memindahkan nilai port ke variabel konfigurasi per environment.

**3. Header forwarded hanya sah bila backend tidak dapat diakses langsung.**
Pengujian dari dalam proxy menunjukkan `forwarded_proto: https`, sedangkan akses langsung ke Flask menghasilkan `null`. Ini membuktikan header ditambahkan oleh proxy. Risikonya, jika Flask dipublikasikan ke host atau jaringan lain, klien dapat mengirim `X-Forwarded-Proto` palsu. Diagnosis dilakukan dengan membandingkan respons melalui proxy dan langsung. Mitigasi: jangan publikasikan backend dan konfigurasikan aplikasi untuk hanya mempercayai header dari proxy yang dikenal.

### 4.4.2 Risiko Keamanan dan Operasional

1. **Private key TLS berada pada bind mount host.** Permission `600` sudah diterapkan, tetapi key tetap berada di filesystem yang dapat diakses proses host dengan hak yang sesuai. Pada produksi, gunakan secret manager atau mount read-only dengan kontrol akses ketat.
2. **Sertifikat self-signed.** Tidak ada verifikasi identitas yang dapat dipercaya klien. Hanya cocok untuk lab.
3. **TLS berhenti di proxy.** Koneksi proxy ke Apache dan Flask berjalan plaintext pada network internal. Jika network host tidak terisolasi, trafik internal dapat disadap. Untuk data sensitif, pertimbangkan TLS end-to-end atau network policy.
4. **Hardcoded port pada redirect.** Menyulitkan perpindahan environment dan berpotensi menghasilkan redirect yang salah.
5. **Container proxy dan Apache berjalan sebagai root.** Flask sudah non-root, tetapi dua service lain belum. Root di container memperbesar dampak eksploitasi.
6. **Bind mount log writable.** Container dapat menulis ke direktori host; jika container dikompromikan, penyerang dapat memenuhi disk atau mengubah berkas log.
7. **Belum ada HSTS.** Header keamanan dasar sudah ada, tetapi `Strict-Transport-Security` belum ditambahkan. HSTS hanya boleh diaktifkan setelah HTTPS dipastikan stabil.
8. **Tidak ada pembatasan request.** Ukuran body, rate limit, dan timeout hanya sebagian yang dikonfigurasi. Ini dapat dimanfaatkan untuk exhaustion.

### 4.4.3 Rekomendasi Production-Like

1. Gunakan sertifikat dari CA tepercaya dengan otomatisasi renewal (ACME) dan simpan private key di secret manager.
2. Hapus hardcoded port pada redirect; gunakan konfigurasi environment atau standar port 443.
3. Jangan publikasikan Apache dan Flask; pertahankan hanya proxy sebagai ingress, dan tambahkan network policy bila tersedia.
4. Jalankan seluruh container sebagai non-root, aktifkan `read_only`, `cap_drop: ALL`, `no-new-privileges`, serta batas resource.
5. Tambahkan HSTS setelah HTTPS stabil, bersama CSP dan header keamanan lain yang sesuai aplikasi.
6. Terapkan rate limiting, pembatasan ukuran body, dan timeout yang terukur pada Nginx.
7. Lindungi direktori log dan terapkan rotasi serta pengiriman ke sistem log terpusat.
8. Tambahkan healthcheck pada proxy dan Apache, serta uji failure mode (backend mati, timeout, sertifikat kedaluwarsa).
9. Perlakukan konfigurasi Nginx sebagai kode: uji sintaks (`nginx -t`), review perubahan, dan simpan versi.

---

## 4.5 Evaluasi dan Latihan Mandiri

**1. Mengapa reverse proxy tidak seharusnya menjalankan semua logic aplikasi?**

Reverse proxy berfungsi pada lapisan HTTP: routing, terminasi TLS, header, kompresi, dan pembatasan request. Logika bisnis, autentikasi pengguna, otorisasi objek, dan validasi domain tetap harus berada di aplikasi yang memiliki konteks data. Menempatkan logika bisnis di proxy membuat konfigurasi sulit diuji, meningkatkan duplikasi, dan memperluas dampak kesalahan konfigurasi ke seluruh layanan. Proxy adalah guardrail, bukan pengganti aplikasi.

**2. Apa perbedaan TLS termination dan end-to-end TLS?**

TLS termination berarti koneksi terenkripsi berakhir di reverse proxy, lalu proxy meneruskan request ke backend dalam bentuk plaintext pada jaringan internal. End-to-end TLS berarti koneksi tetap terenkripsi hingga backend, sehingga proxy hanya meneruskan koneksi TLS atau membuka koneksi TLS baru ke backend. Termination lebih sederhana dan memusatkan sertifikat, tetapi trafik internal tidak terlindungi; end-to-end memberi perlindungan lebih besar dengan biaya pengelolaan sertifikat dan konfigurasi yang lebih kompleks.

**3. Bagaimana cara mengisolasi backend agar tidak langsung diakses dari host?**

Letakkan backend pada network internal tanpa published port, publikasikan hanya proxy, dan gunakan nama service untuk komunikasi internal. Verifikasi dengan `docker compose ps` bahwa backend tidak memiliki port, serta uji akses langsung dari host yang seharusnya gagal. Untuk lingkungan yang lebih ketat, gunakan network terpisah, firewall, atau network policy pada orchestrator.

**4. Apa konsekuensi menyimpan private key TLS di bind mount?**

Private key dapat dibaca oleh proses host yang memiliki izin, ikut tersalin dalam backup, atau tidak sengaja masuk ke repositori. Jika key bocor, penyerang dapat menyamar sebagai server dan melakukan interception. Bind mount juga membuat key bergantung pada permission host. Praktik yang lebih baik adalah secret manager, mount read-only dengan akses minimum, rotasi key, dan audit akses.

**5. Bandingkan log Nginx dan log Apache dari sisi format dan kegunaan debugging.**

Log Nginx memiliki format `combined` yang ringkas dan mudah diparsing, memuat alamat klien, waktu, request, status, ukuran, referer, dan user agent. Cocok untuk analisis lalu lintas di ingress. Log Apache (access dan error) memberikan detail per request dan pesan modul, misalnya kesalahan konfigurasi, autentikasi, atau file yang tidak ditemukan. Nginx lebih berguna untuk melihat pola trafik dan status proxy, sedangkan log Apache membantu mendiagnosis perilaku origin server. Keduanya perlu dikorelasikan menggunakan waktu dan request ID.

---

## 4.6 Kesimpulan

Praktikum Bab 4 berhasil membangun stack web service dengan Nginx sebagai reverse proxy dan terminasi TLS, Apache sebagai origin server, serta Flask sebagai backend API. Redirect HTTP ke HTTPS bekerja dengan status 301, halaman Apache dapat diakses melalui HTTPS, API Flask mengembalikan `forwarded_proto: https`, dan handshake TLS 1.3 berhasil dinegosiasikan. Apache dan Flask tidak dipublikasikan ke host, sehingga hanya proxy yang menjadi ingress.

Praktikum juga mengidentifikasi risiko yang perlu dikelola: sertifikat self-signed, private key pada bind mount, redirect yang mengunci port 8443, container proxy/Apache yang berjalan sebagai root, serta ketergantungan pada header forwarded yang hanya sah apabila backend tidak dapat diakses langsung. Rekomendasi hardening dan operasi telah disusun agar konfigurasi ini dapat dibawa ke lingkungan production-like dengan lebih aman.

---

## 4.7 Referensi

1. Ferry Astika Saputra, “Bab 4 — Web Service Container: Apache, Nginx, Reverse Proxy, dan TLS,” repository DevSecOps PENS, `bab-04.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-04.md
2. Nginx, *Reverse Proxy Administration Guide* dan *SSL/TLS Configuration*.
3. Apache HTTP Server Project, *httpd Documentation*.
4. OpenSSL, *req* dan *s_client* Documentation.
5. Docker Inc., *Compose Specification* dan *Networking Overview*.
