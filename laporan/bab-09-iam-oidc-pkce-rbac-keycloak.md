# BAB IX: IAM, OIDC, PKCE, DAN RBAC DENGAN KEYCLOAK

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 9.1 Tahap Praktikum

### 9.1.1 Persiapan Direktori dan Konfigurasi Dasar

#### Kotak Perintah A — Menyiapkan Direktori Bab 9

Praktikum dimulai dengan menyiapkan direktori kerja terpisah agar seluruh berkas konfigurasi, kode aplikasi, skrip, dan bukti pengujian Bab 9 tidak bercampur dengan bab lain. Struktur yang dibuat terdiri atas `app/` untuk kode Flask dan Dockerfile, `realm/` untuk konfigurasi realm Keycloak, `scripts/` untuk skrip validasi dan pengujian, serta `reports/` untuk menampung artefak bukti. Pada praktikum ini direktori kerja berada di `/home/danis/Documents/tugas/devsecops/docker-lab/bab-09`, dan seluruh perintah dijalankan dari direktori tersebut.

```bash
mkdir -p app realm scripts reports
pwd
find . -maxdepth 1 -type d | sort
```

<img src="../assets/bab-09/image1.png" alt="image1.png" width="800">

*Gambar 9.1 Pembuatan dan verifikasi struktur direktori kerja Bab 9.*

#### Kotak Script 1 — File `.env.example`

Dibuat berkas contoh `.env.example` yang mendokumentasikan seluruh variabel lingkungan yang dibutuhkan tanpa memuat kredensial operasional. Variabel tersebut mencakup konfigurasi PostgreSQL (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`), akun administrator awal Keycloak (`KC_BOOTSTRAP_ADMIN_USERNAME` dan `KC_BOOTSTRAP_ADMIN_PASSWORD`), identitas client Flask (`FLASK_CLIENT_ID`, `FLASK_CLIENT_SECRET`, `FLASK_SESSION_SECRET`), serta kata sandi dua pengguna uji (`MAHASISWA_PASSWORD` dan `ADMINLAB_PASSWORD`). Seluruh nilai rahasia diisi placeholder `GANTI_DENGAN_NILAI_ACAK` sehingga berkas ini aman untuk di-commit.

```bash
sed -n '1,12p' .env.example
```

<img src="../assets/bab-09/image2.png" alt="image2.png" width="800">

*Gambar 9.2 Template variabel lingkungan `.env.example` tanpa kredensial nyata.*

#### Kotak Script 2 — File `.gitignore` dan `.dockerignore`

Dibuat `.gitignore` untuk mencegah `.env`, isi direktori `reports/`, cache Python, dan berkas kompilasi ikut masuk ke repositori. Berkas `.gitkeep` di dalam `reports/` dipertahankan agar struktur direktori tetap terlacak. Selanjutnya dibuat `.dockerignore` yang mengecualikan `.env`, `.git`, `reports`, `realm`, `scripts`, serta berkas cache Python dari build context, sehingga image aplikasi tidak memuat konfigurasi sensitif dan ukuran context tetap kecil.

```bash
cat .gitignore
cat .dockerignore
```

<img src="../assets/bab-09/image3.png" alt="image3.png" width="800">

*Gambar 9.3 Aturan pengabaian Git dan pembatasan build context Docker.*

### 9.1.2 Konfigurasi Realm Keycloak, Aplikasi Flask, Dockerfile, dan Compose

#### Kotak Script 4 — File `realm/devsecops-lab-realm.json`

Realm didefinisikan sebagai kode agar konfigurasi identitas dapat direproduksi. Realm `devsecops-lab` mengaktifkan `bruteForceProtected`, menonaktifkan pendaftaran mandiri dan reset password mandiri, membatasi masa berlaku access token menjadi 300 detik, serta menetapkan sesi SSO idle 900 detik dan maksimum 28800 detik. Realm ini memiliki dua role, yaitu `viewer` dan `admin`, dengan akun `mahasiswa1` hanya memperoleh `viewer` dan `adminlab` memperoleh `viewer` serta `admin`.

Client `flask-app` dikonfigurasi sebagai confidential client dengan protokol `openid-connect`. Hanya Authorization Code Flow yang diaktifkan; implicit flow, direct access grant, dan service account dinonaktifkan. Client mewajibkan PKCE S256, memakai redirect URI eksak `http://localhost:5000/callback` tanpa wildcard, serta membatasi web origin ke `http://localhost:5000`. Nilai client secret dan password pengguna diambil dari placeholder `${...}` yang diselesaikan Keycloak dari environment container saat import.

Pada praktikum ini ditambahkan satu protocol mapper `realm-roles-oidc` dengan tipe `oidc-usermodel-realm-role-mapper`, claim `realm_access.roles`, dan opsi `id.token.claim`, `userinfo.token.claim`, serta `access.token.claim` diaktifkan. Mapper ini diperlukan karena Keycloak tidak menyertakan realm role pada ID token/userinfo secara default; tanpa mapper tersebut aplikasi menerima daftar role kosong sehingga seluruh keputusan RBAC menjadi salah. Penambahan mapper ini merupakan hasil diagnosis yang dijelaskan pada Bagian 9.2.

```bash
python3 -m json.tool realm/devsecops-lab-realm.json | sed -n '1,32p'
python3 -m json.tool realm/devsecops-lab-realm.json | sed -n '33,62p'
python3 -m json.tool realm/devsecops-lab-realm.json | grep -A14 protocolMappers
```

<img src="../assets/bab-09/image4.png" alt="image4.png" width="800">

*Gambar 9.4 Konfigurasi realm, kebijakan sesi, dan definisi role pada berkas realm.*

<img src="../assets/bab-09/image5.png" alt="image5.png" width="800">

*Gambar 9.5 Konfigurasi confidential client, PKCE S256, dan redirect URI eksak.*

<img src="../assets/bab-09/image6.png" alt="image6.png" width="800">

*Gambar 9.6 Protocol mapper `realm-roles-oidc` untuk menyertakan realm role pada token.*

#### Kotak Script 5 — File `app/requirements.txt`

Dependensi Python dipin agar hasil build deterministik. Digunakan `Flask==3.1.3` sebagai kerangka aplikasi, `Authlib==1.7.2` sebagai klien OIDC/OAuth yang menangani Authorization Code Flow dan PKCE, serta `gunicorn==26.1.0` sebagai WSGI server. Ditambahkan pula `requests==2.32.5` karena integrasi Flask pada Authlib mengimpor modul `requests` secara langsung; tanpa dependensi ini container aplikasi gagal start dengan `ModuleNotFoundError: No module named 'requests'`.

```bash
cat app/requirements.txt
```

<img src="../assets/bab-09/image7.png" alt="image7.png" width="800">

*Gambar 9.7 Daftar dependensi Python yang dipin beserta penambahan `requests`.*

#### Kotak Script 6 — File `app/app.py`

Aplikasi Flask berperan sebagai relying party. Konfigurasi sesi menetapkan `SESSION_COOKIE_HTTPONLY=True`, `SESSION_COOKIE_SAMESITE="Lax"`, dan masa berlaku sesi 900 detik. Klien OAuth didaftarkan menggunakan metadata OIDC Keycloak dengan scope `openid profile email roles` dan `code_challenge_method` bernilai `S256`, sehingga aplikasi memaksa PKCE pada setiap login.

Decorator `require_role` memeriksa sesi dan role pada setiap request. Pengguna yang belum login diarahkan ke `/login` dengan HTTP 302, sedangkan pengguna yang sudah terautentikasi tetapi tidak memiliki role yang disyaratkan memperoleh HTTP 403. Callback hanya menyimpan klaim minimum (`sub`, `preferred_username`, `email`, dan `roles`) ke dalam sesi; access token, refresh token, dan ID token tidak disimpan di cookie maupun ditulis ke log. Endpoint `/viewer` dan `/admin` masing-masing mensyaratkan role `viewer` dan `admin`, sedangkan `/healthz` menyediakan pemeriksaan kesehatan untuk healthcheck container.

```bash
wc -l app/app.py
python3 -m py_compile app/app.py
```

<img src="../assets/bab-09/image8.png" alt="image8.png" width="800">

*Gambar 9.8 Pemeriksaan jumlah baris (170 baris) dan kompilasi statis `app.py`.*

<img src="../assets/bab-09/image9.png" alt="image9.png" width="800">

*Gambar 9.9 Konfigurasi sesi, registrasi klien OIDC, dan dekorator `require_role`.*

<img src="../assets/bab-09/image10.png" alt="image10.png" width="800">

*Gambar 9.10 Implementasi endpoint `/viewer`, `/admin`, dan logout.*

#### Kotak Script 7 — File `app/Dockerfile`

Dockerfile menggunakan multi-stage build berbasis `python:3.11.16-slim`. Tahap builder memasang seluruh dependensi ke virtual environment `/opt/venv`, sedangkan tahap runtime hanya menyalin virtual environment dan `app.py`. Dibuat pengguna non-root `appuser` dengan UID/GID 10001 tanpa home directory dan shell `nologin`, lalu container dijalankan sebagai `USER 10001:10001`. Healthcheck memanggil `/healthz` dari dalam container, dan proses utama dijalankan oleh gunicorn dengan dua worker serta dua thread.

```bash
sed -n '1,34p' app/Dockerfile
```

<img src="../assets/bab-09/image11.png" alt="image11.png" width="800">

*Gambar 9.11 Multi-stage build dan runtime non-root UID 10001.*

#### Kotak Script 8 — File `compose.yaml`

Compose mendefinisikan tiga layanan: `db` (PostgreSQL 17.11), `keycloak` (26.7.2), dan `app` (Flask). Database tidak memublikasikan port ke host dan hanya terhubung ke jaringan `iam-net` yang bersifat internal. Keycloak dijalankan dengan `start-dev --import-realm`, menunggu database sehat, menggunakan hostname `http://keycloak.localhost:8080`, serta mengaktifkan health dan metrics pada port 9000.

Aplikasi dijalankan dengan hardening penuh: `read_only: true`, tmpfs pada `/tmp`, `no-new-privileges`, `cap_drop: ALL`, `pids_limit: 100`, dan `mem_limit: 256m`. Keycloak dan aplikasi dipublikasikan hanya ke `127.0.0.1` pada port 8080/9000 dan 5000.

Terdapat satu penyesuaian dari cheatsheet: Keycloak dan aplikasi dihubungkan ke dua jaringan, yaitu `iam-net` (internal, untuk komunikasi ke database) dan `access-net` (non-internal, untuk publikasi port ke loopback). Pada Docker yang digunakan, port yang dipublikasikan dari container yang hanya berada pada jaringan `internal` tidak dapat dijangkau dari host sehingga `curl` ke `localhost:5000` dan `localhost:9000` gagal. Pemisahan ini mempertahankan isolasi database sekaligus memulihkan akses antarmuka.

```bash
sed -n '1,32p' compose.yaml
sed -n '33,64p' compose.yaml
```

<img src="../assets/bab-09/image12.png" alt="image12.png" width="800">

*Gambar 9.12 Definisi layanan database dan kebijakan hardening container.*

<img src="../assets/bab-09/image13.png" alt="image13.png" width="800">

*Gambar 9.13 Definisi Keycloak, aplikasi Flask, jaringan, dan volume persisten.*

### 9.1.3 Script Generator Environment, Validasi, Pengujian Negatif, dan Bukti

#### Kotak Script 9 — File `scripts/generate-env.sh`

Skrip ini membangkitkan `.env` dengan `umask 077`, menolak menimpa berkas yang sudah ada, dan menghasilkan nilai acak kriptografis 48 karakter heksadesimal melalui `openssl rand -hex 24` untuk seluruh password dan secret. Berkas hasilnya dikunci dengan `chmod 600`. Pada praktikum ini `.env` sudah tersedia dari sesi sebelumnya, sehingga skrip tidak dijalankan ulang; mekanisme penolakan penimpaan justru melindungi kredensial yang sudah dipakai realm.

```bash
sed -n '1,30p' scripts/generate-env.sh
```

<img src="../assets/bab-09/image14.png" alt="image14.png" width="800">

*Gambar 9.14 Logika pembangkitan kredensial acak dan perlindungan berkas `.env`.*

#### Kotak Script 10 — File `scripts/validate-lab.sh`

Validasi statis dijalankan sebelum image dibangun. Skrip memeriksa JSON realm menggunakan assert: nama realm, `bruteForceProtected`, sifat confidential client, hanya Standard Flow yang aktif, direct access grant dan service account nonaktif, `fullScopeAllowed` nonaktif, redirect URI eksak tanpa wildcard, PKCE S256, serta pemetaan role kedua pengguna. Skrip juga mengompilasi `app.py` dan memastikan Dockerfile memakai `USER 10001:10001` serta Compose memuat `read_only` dan `cap_drop`.

```bash
sed -n '1,30p' scripts/validate-lab.sh
```

<img src="../assets/bab-09/image15.png" alt="image15.png" width="800">

*Gambar 9.15 Pemeriksaan statis kebijakan OIDC, RBAC, dan hardening.*

#### Kotak Script 11 — File `scripts/negative-tests.sh`

Skrip ini membuktikan bahwa kontrol keamanan menolak permintaan yang tidak sah. Lima skenario diuji: akses `/viewer` dan `/admin` tanpa sesi, redirect URI yang tidak terdaftar, permintaan Authorization Code tanpa PKCE, dan Resource Owner Password Grant. Pengujian PKCE menerima dua bentuk penolakan yang sah, yaitu HTTP 400 atau HTTP 302 dengan parameter `error=invalid_request` pada redirect URI yang terdaftar; Keycloak versi ini memilih bentuk kedua. Skrip mengembalikan jumlah kegagalan sebagai exit code sehingga dapat dipakai pada pipeline.

```bash
sed -n '1,32p' scripts/negative-tests.sh
```

<img src="../assets/bab-09/image16.png" alt="image16.png" width="800">

*Gambar 9.16 Implementasi lima skenario pengujian negatif.*

#### Kotak Script 12 — File `scripts/collect-evidence.sh`

Skrip pengumpul bukti menyimpan status container, daftar image, konfigurasi Compose tanpa interpolasi rahasia, potongan log, readiness Keycloak, metadata discovery OIDC, status kesehatan aplikasi, serta hash SHA-256 berkas sumber. Di akhir eksekusi, skrip memindai direktori `reports/` untuk memastikan client secret tidak ikut tersimpan.

```bash
sed -n '1,30p' scripts/collect-evidence.sh
```

<img src="../assets/bab-09/image17.png" alt="image17.png" width="800">

*Gambar 9.17 Pengumpulan artefak bukti dan pemeriksaan kebocoran secret.*

### 9.1.4 Eksekusi Environment, Validasi Statis, dan Penyalaan Laboratorium

#### Kotak Perintah B — Izin Eksekusi dan Berkas `.env`

Seluruh skrip diberi izin eksekusi. Berkas `.env` yang sudah ada berukuran 527 byte dengan permission `-rw-------` (600), sehingga hanya pemilik yang dapat membacanya. Untuk keperluan laporan, nama variabel ditampilkan dengan nilai disensor menjadi `<REDACTED>`; password, client secret, dan session secret tidak pernah dicetak.

```bash
chmod +x scripts/*.sh
ls -l .env
grep -v '^$' .env | cut -d= -f1 | sed 's/$/=<REDACTED>/'
```

<img src="../assets/bab-09/image18.png" alt="image18.png" width="800">

*Gambar 9.18 Permission berkas `.env` dan daftar variabel dengan nilai tersensor.*

#### Kotak Perintah C — Validasi Statis

Validasi statis menghasilkan `PASS: JSON realm dan kebijakan OIDC/RBAC valid` serta `PASS: validasi statis selesai`. Perintah `docker compose config --services` menampilkan tiga layanan (`db`, `keycloak`, `app`), sedangkan `docker compose config --images` mengonfirmasi image `quay.io/keycloak/keycloak:26.7.2`, `devsecops-bab09-flask:1.0`, dan `postgres:17.11-alpine3.24`.

```bash
./scripts/validate-lab.sh
docker compose config --services
docker compose config --images
```

<img src="../assets/bab-09/image19.png" alt="image19.png" width="800">

*Gambar 9.19 Hasil validasi statis dan verifikasi layanan serta image Compose.*

#### Kotak Perintah D — Build dan Menjalankan Laboratorium

Image PostgreSQL dan Keycloak diunduh dari registry, lalu image aplikasi dibangun dari Dockerfile lokal. Setelah build selesai, seluruh layanan dijalankan di latar belakang dan diperiksa statusnya. Ketiga container berstatus `Up`, dengan database dan aplikasi `healthy`; port aplikasi, Keycloak, dan management interface dipetakan ke `127.0.0.1` sehingga tidak terbuka ke jaringan luar.

```bash
docker compose pull db keycloak
docker compose build --pull app
docker compose up -d
docker compose ps
```

<img src="../assets/bab-09/image20.png" alt="image20.png" width="800">

*Gambar 9.20 Pengunduhan image dependensi dan build image aplikasi.*

<img src="../assets/bab-09/image21.png" alt="image21.png" width="800">

*Gambar 9.21 Penyalaan seluruh layanan laboratorium.*

<img src="../assets/bab-09/image22.png" alt="image22.png" width="800">

*Gambar 9.22 Status ketiga container beserta pemetaan port ke loopback.*

Pemeriksaan kesehatan dilakukan pada tiga titik: endpoint aplikasi, readiness Keycloak, dan metadata discovery OIDC. Aplikasi mengembalikan `{"status":"UP"}`, sedangkan readiness Keycloak menunjukkan seluruh check berstatus `UP`, termasuk koneksi database. Metadata discovery mengonfirmasi issuer `http://keycloak.localhost:8080/realms/devsecops-lab` beserta endpoint authorization, token, userinfo, logout, dan JWKS yang digunakan aplikasi.

```bash
curl --fail http://localhost:5000/healthz
curl --fail http://localhost:9000/health/ready
curl --fail http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration
```

<img src="../assets/bab-09/image23.png" alt="image23.png" width="800">

*Gambar 9.23 Health endpoint aplikasi dan readiness Keycloak.*

<img src="../assets/bab-09/image24.png" alt="image24.png" width="800">

*Gambar 9.24 Metadata discovery OpenID Connect realm `devsecops-lab`.*

### 9.1.5 Pengujian Login OIDC, RBAC, Negative Test, Hardening, dan Bukti

#### Kotak Perintah E — Login dan Pengujian RBAC

Pengujian dimulai dari halaman aplikasi sebelum autentikasi. Halaman menampilkan menu Login, Viewer, Admin, Logout lokal, dan Logout SSO, serta keterangan bahwa belum ada sesi lokal. Ketika tautan Login dipilih, browser diarahkan ke halaman autentikasi Keycloak realm `devsecops-lab` yang menampilkan judul LABORATORIUM DEVSECOPS.

Login pertama dilakukan sebagai `mahasiswa1`. Setelah callback selesai, halaman utama menampilkan identitas tervalidasi dengan `preferred_username` bernilai `mahasiswa1` dan daftar role hanya berisi `viewer`. Akses ke `/viewer` berhasil dengan respons `{"message":"Role viewer diterima.","result":"PASS","user":"mahasiswa1"}` (HTTP 200), sedangkan akses ke `/admin` ditolak dengan `{"error":"forbidden","required_role":"admin"}` (HTTP 403). Hasil ini menunjukkan bahwa autentikasi berhasil tetapi otorisasi tetap ditolak karena role tidak mencukupi.

Logout SSO memunculkan halaman konfirmasi Keycloak sebelum sesi identity provider diakhiri. Setelah itu dilakukan login sebagai `adminlab`, yang pada halaman utama menampilkan role `admin` dan `viewer`. Akses ke `/viewer` maupun `/admin` sama-sama berhasil dengan status PASS untuk pengguna `adminlab`.

```bash
# Akses antarmuka pada http://localhost:5000
# Login mahasiswa1, uji /viewer dan /admin
# Logout SSO, login adminlab, ulangi pengujian
```

<img src="../assets/bab-09/image25.png" alt="image25.png" width="800">

*Gambar 9.25 Halaman aplikasi sebelum autentikasi.*

<img src="../assets/bab-09/image26.png" alt="image26.png" width="800">

*Gambar 9.26 Formulir login Keycloak untuk pengguna `mahasiswa1`.*

<img src="../assets/bab-09/image27.png" alt="image27.png" width="800">

*Gambar 9.27 Identitas tervalidasi `mahasiswa1` dengan role `viewer`.*

<img src="../assets/bab-09/image28.png" alt="image28.png" width="800">

*Gambar 9.28 Akses `/viewer` berhasil (HTTP 200) untuk `mahasiswa1`.*

<img src="../assets/bab-09/image29.png" alt="image29.png" width="800">

*Gambar 9.29 Akses `/admin` ditolak (HTTP 403) untuk `mahasiswa1`.*

<img src="../assets/bab-09/image30.png" alt="image30.png" width="800">

*Gambar 9.30 Halaman konfirmasi RP-initiated logout pada Keycloak.*

<img src="../assets/bab-09/image31.png" alt="image31.png" width="800">

*Gambar 9.31 Formulir login Keycloak untuk pengguna `adminlab`.*

<img src="../assets/bab-09/image32.png" alt="image32.png" width="800">

*Gambar 9.32 Identitas tervalidasi `adminlab` dengan role `admin` dan `viewer`.*

<img src="../assets/bab-09/image33.png" alt="image33.png" width="800">

*Gambar 9.33 Akses `/viewer` berhasil (HTTP 200) untuk `adminlab`.*

<img src="../assets/bab-09/image34.png" alt="image34.png" width="800">

*Gambar 9.34 Akses `/admin` berhasil (HTTP 200) untuk `adminlab`.*

#### Kotak Perintah F — Negative Test Otomatis

Pengujian negatif dijalankan melalui terminal tanpa sesi aplikasi. Seluruh skenario lulus: akses `/viewer` dan `/admin` tanpa sesi menghasilkan HTTP 302, redirect URI tidak terdaftar ditolak HTTP 400, permintaan tanpa PKCE ditolak melalui error redirect (HTTP 302), dan Direct Access Grant ditolak karena dinonaktifkan. Total kegagalan bernilai 0.

```bash
./scripts/negative-tests.sh | tee reports/negative-tests.txt
```

<img src="../assets/bab-09/image35.png" alt="image35.png" width="800">

*Gambar 9.35 Hasil lima skenario negative test dengan nol kegagalan.*

#### Kotak Perintah G — Hardening dan Persistensi

Pemeriksaan identitas proses menunjukkan aplikasi berjalan sebagai `uid=10001(appuser)` dengan GID 10001, bukan root. Pemeriksaan `HostConfig` mengonfirmasi `ReadOnly=true`, `CapDrop=["ALL"]`, `Pids=100`, dan `Memory=268435456` (256 MB). Penulisan ke root filesystem melalui `touch /should-fail` gagal dengan pesan `Read-only file system`, sedangkan penulisan ke tmpfs `/tmp/allowed` berhasil.

Persistensi diuji dengan menghitung jumlah realm pada database. Query `SELECT COUNT(*) FROM realm` menghasilkan 2, yaitu realm `master` dan `devsecops-lab`. Setelah container Keycloak di-restart, endpoint discovery kembali dapat diakses dalam waktu sekitar 10 detik, membuktikan bahwa konfigurasi realm tersimpan pada volume PostgreSQL dan tidak hilang bersama container.

```bash
docker compose exec app id
docker inspect devsecops-bab09-app-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
docker compose exec app sh -c 'touch /should-fail'
docker compose exec app sh -c 'touch /tmp/allowed'
docker compose exec db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
docker compose restart keycloak
```

<img src="../assets/bab-09/image36.png" alt="image36.png" width="800">

*Gambar 9.36 Identitas non-root dan batas runtime container aplikasi.*

<img src="../assets/bab-09/image37.png" alt="image37.png" width="800">

*Gambar 9.37 Penolakan write pada root filesystem dan keberhasilan write pada `/tmp`.*

<img src="../assets/bab-09/image38.png" alt="image38.png" width="800">

*Gambar 9.38 Persistensi realm setelah restart Keycloak.*

#### Kotak Perintah H — Pengumpulan Evidence

Pengumpulan bukti menghasilkan 14 berkas di direktori `reports/`, meliputi status Compose, daftar image, konfigurasi tanpa interpolasi, log layanan, readiness, discovery OIDC, health aplikasi, hasil negative test, serta hash berkas sumber. Pemeriksaan kebocoran secret lulus, dan manifest SHA-256 dibuat untuk menjaga integritas artefak. Seluruh berkas tetap harus ditinjau sebelum dibagikan.

```bash
./scripts/collect-evidence.sh
find reports -maxdepth 1 -type f -printf '%f\n' | sort
sha256sum reports/* > reports-manifest-sha256.txt
```

<img src="../assets/bab-09/image39.png" alt="image39.png" width="800">

*Gambar 9.39 Inventarisasi artefak bukti dan pembuatan manifest SHA-256.*

#### Kotak Perintah I — Cleanup

Setelah seluruh pengujian dan pengumpulan bukti selesai, laboratorium dihentikan dengan `docker compose down --remove-orphans`. Ketiga container dan kedua jaringan dihapus, sedangkan volume database dipertahankan agar data realm tidak hilang dan praktikum dapat dilanjutkan kembali.

```bash
docker compose down --remove-orphans
```

<img src="../assets/bab-09/image40.png" alt="image40.png" width="800">

*Gambar 9.40 Penghentian container dan jaringan dengan volume tetap dipertahankan.*

---

## 9.2 Analisis Masalah, Risiko, dan Rekomendasi

### 9.2.1 Masalah yang Muncul dan Cara Diagnosisnya

**1. Container aplikasi gagal start karena modul `requests` tidak tersedia.**
Gejala yang terlihat adalah container `app` berulang kali berstatus `Restarting`. Log gunicorn menunjukkan `ModuleNotFoundError: No module named 'requests'` pada `authlib/integrations/requests_client/assertion_session.py`. Diagnosis dilakukan dengan membaca `docker compose logs app` hingga traceback terdalam, lalu memeriksa isi `requirements.txt`. Akar masalahnya adalah `requirements.txt` pada cheatsheet hanya mencantumkan Flask, Authlib, dan gunicorn, padahal integrasi Flask pada Authlib mengimpor `requests` secara langsung. Perbaikan dilakukan dengan menambahkan `requests==2.32.5` dan membangun ulang image; container kemudian berstatus sehat.

**2. Port aplikasi dan Keycloak tidak dapat diakses dari host.**
Walaupun `docker compose ps` menunjukkan port terpetakan ke `127.0.0.1`, `curl` ke `localhost:5000` dan `localhost:9000` gagal dengan `Connection refused`/`Connection reset`. Pemeriksaan `docker inspect` menunjukkan binding port sudah benar, sehingga masalahnya bukan pada konfigurasi port. Akar masalahnya adalah jaringan `iam-net` didefinisikan `internal: true`; Docker tidak membuat aturan NAT untuk port yang dipublikasikan dari container yang hanya berada pada jaringan internal. Perbaikan dilakukan dengan menambahkan jaringan `access-net` non-internal khusus untuk Keycloak dan aplikasi, sementara database tetap hanya berada pada `iam-net`. Isolasi database terjaga, dan antarmuka kembali dapat diakses dari loopback.

**3. Role pengguna tampil kosong sehingga otorisasi selalu gagal.**
Setelah login berhasil, halaman utama menampilkan `"roles": []` untuk `adminlab`, dan akses `/admin` ditolak meskipun akun tersebut memiliki role `admin` di Keycloak. Diagnosis dilakukan dengan membandingkan konfigurasi realm, isi sesi yang disanitasi, dan perilaku endpoint. Akar masalahnya adalah aplikasi membaca role dari `realm_access.roles` pada `userinfo` yang dihasilkan Authlib dari ID token, sedangkan Keycloak secara default hanya menempatkan `realm_access` pada access token. Perbaikan dilakukan dengan menambahkan protocol mapper `realm-roles-oidc` (`oidc-usermodel-realm-role-mapper`) yang memetakan realm role ke claim `realm_access.roles` pada ID token, userinfo, dan access token. Untuk realm yang sudah terimpor, mapper diterapkan melalui Admin API Keycloak; berkas `realm/devsecops-lab-realm.json` juga diperbarui agar perubahan bersifat reproducible. Setelah login ulang, `mahasiswa1` memperoleh `viewer` dan `adminlab` memperoleh `admin` serta `viewer`, sehingga matriks akses sesuai kebijakan.

**4. Negative test PKCE mengharapkan status yang berbeda dari perilaku Keycloak.**
Pengujian awal mengharapkan HTTP 400 untuk permintaan tanpa PKCE, tetapi Keycloak mengembalikan HTTP 302 dengan redirect ke `http://localhost:5000/callback?error=invalid_request&error_description=Missing+parameter%3A+code_challenge_method`. Perilaku tersebut tetap merupakan penolakan yang benar. Diagnosis dilakukan dengan memeriksa header `Location` dan log event Keycloak (`PKCE enforced Client without code challenge method`). Perbaikan dilakukan pada skrip pengujian agar menerima HTTP 400 atau HTTP 302 dengan parameter error yang sesuai; enforcement PKCE tidak dilonggarkan.

**5. Gunicorn mencatat error control server pada root filesystem read-only.**
Log aplikasi memuat `Control server error: [Errno 30] Read-only file system: '/home/appuser'`, tetapi healthcheck dan seluruh request tetap berhasil. Gejala ini muncul karena gunicorn mencoba menulis ke home directory pengguna yang tidak tersedia pada image dengan `read_only: true`. Dampaknya tidak memengaruhi penanganan request, namun menimbulkan noise operasional. Untuk lingkungan produksi disarankan menetapkan `HOME=/tmp` atau menonaktifkan control server agar log tetap bersih.

### 9.2.2 Risiko Keamanan dan Operasional

1. **Mode `start-dev` dan HTTP tidak layak produksi.** Mode ini mempermudah eksperimen, tetapi tidak menyediakan TLS, hardening default, maupun konfigurasi hostname yang tervalidasi. Cookie sesi juga belum memakai atribut `Secure`.
2. **Konsentrasi identitas.** Keycloak menjadi titik tunggal kegagalan; jika layanan atau database tidak tersedia, seluruh aplikasi yang bergantung padanya ikut gagal. Diperlukan desain kegagalan tertutup dan prosedur pemulihan.
3. **Kredensial pada berkas `.env`.** Walaupun permission 600 dan tidak di-commit, secret tetap berada di filesystem host dan dapat terbaca oleh proses dengan hak yang sesuai. Rotasi dan penyimpanan terpusat belum diterapkan.
4. **Admin console hanya dibatasi loopback.** Pembatasan ini cukup untuk lab satu pengguna, tetapi belum dilengkapi TLS, MFA, atau pembatasan jaringan tambahan.
5. **Masa berlaku token dan sesi.** Access token berlaku 300 detik dan sesi SSO hingga 8 jam. Logout lokal tidak mencabut access token yang sudah diterbitkan, sehingga token tetap valid sampai kedaluwarsa bila tidak ada revocation atau introspection.
6. **Role pada token bersifat luas.** Mapper menambahkan seluruh realm role ke token. Untuk produksi, sebaiknya hanya role yang relevan yang dipetakan agar token tidak membawa informasi berlebih.
7. **Ketergantungan pada satu instance.** Belum ada high availability, backup terjadwal, atau uji restore untuk database identitas.
8. **Visibilitas dan audit terbatas.** Log Keycloak dan aplikasi belum dikirim ke sistem terpusat, sehingga korelasi kejadian login dan perubahan hak masih manual.

### 9.2.3 Rekomendasi untuk Lingkungan Production-Like

1. Jalankan Keycloak dengan mode `start` (bukan `start-dev`), TLS di reverse proxy, dan hostname publik yang konsisten dengan issuer serta redirect URI.
2. Pindahkan seluruh secret ke secret manager atau Docker secret; terapkan rotasi berkala dan audit akses terhadap secret.
3. Aktifkan MFA untuk administrator, batasi admin console dengan jaringan khusus, dan terapkan kebijakan password serta proteksi brute force yang lebih ketat.
4. Gunakan database eksternal dengan backup terenkripsi, uji restore version-compatible, dan siapkan mode high availability minimal dua instance Keycloak.
5. Validasi access token pada resource server menggunakan JWKS atau introspection, bukan hanya memecah payload; batasi algoritma yang diterima dan tangani rotasi key.
6. Terapkan RP-initiated logout dan strategi pencabutan sesi/token yang eksplisit, serta perpendek masa berlaku token sesuai kebutuhan.
7. Kirim audit event login, kegagalan autentikasi, perubahan role, dan tindakan admin ke sistem log terpusat tanpa mencatat token atau secret.
8. Tambahkan monitoring readiness, alerting, dan healthcheck yang membedakan availability dari kesiapan dependency.
9. Pin image menggunakan digest, jalankan pemindaian kerentanan (misalnya Trivy), dan hasilkan SBOM sebagai bagian dari pipeline.
10. Pisahkan jaringan aplikasi, database, dan manajemen; terapkan prinsip least privilege pada setiap layanan dan review akses secara berkala.

### 9.2.4 Tabel Verifikasi

| ID | Kontrol/Skenario | Hasil |
| --- | --- | --- |
| IAM-01 | PostgreSQL tidak memiliki port host | PASS — hanya `5432/tcp` internal |
| IAM-02 | Keycloak dan app hanya pada loopback | PASS — binding `127.0.0.1` |
| IAM-03 | Realm tersedia dan dapat diimpor ulang | PASS — `devsecops-lab` aktif |
| IAM-04 | Redirect URI eksak | PASS — URI penyerang ditolak HTTP 400 |
| IAM-05 | PKCE S256 diwajibkan | PASS — permintaan tanpa challenge ditolak |
| IAM-06 | Direct Access Grant dinonaktifkan | PASS — HTTP 400/401 |
| IAM-07 | State/nonce diverifikasi | PASS — ditangani Authlib |
| IAM-08 | Viewer berhak membaca | PASS — HTTP 200 |
| IAM-09 | Viewer tidak menjadi admin | PASS — HTTP 403 |
| IAM-10 | Admin aplikasi memperoleh akses | PASS — HTTP 200 pada kedua endpoint |
| IAM-11 | Token/secret tidak menjadi evidence | PASS — pemindaian `collect-evidence` lulus |
| IAM-12 | Aplikasi diperkeras | PASS — non-root, read-only, cap drop, limit aktif |
| IAM-13 | State persisten | PASS — realm tetap ada setelah restart |
| IAM-14 | Logout dipahami berlapis | PASS — logout lokal dan SSO dibedakan |

---

## 9.3 Kesimpulan

Praktikum Bab 9 berhasil membangun layanan IAM berbasis Keycloak dan PostgreSQL, menghubungkannya dengan aplikasi Flask melalui Authorization Code Flow dengan PKCE S256, serta menerapkan RBAC pada resource server. Pengujian positif dan negatif menunjukkan bahwa autentikasi dan otorisasi bekerja sesuai kebijakan: `mahasiswa1` hanya dapat mengakses `/viewer`, sedangkan `adminlab` dapat mengakses `/viewer` dan `/admin`.

Keberhasilan tersebut tidak lepas dari beberapa perbaikan yang ditemukan melalui diagnosis sistematis, yaitu penambahan dependensi `requests`, pemisahan jaringan untuk publikasi port, dan yang paling penting penambahan protocol mapper agar realm role tersedia pada token yang dibaca aplikasi. Temuan-temuan ini menegaskan bahwa konfigurasi identity provider tidak cukup dibuktikan dengan tampilnya halaman login; yang menentukan adalah konsistensi claim, validasi token, dan enforcement policy pada setiap endpoint.
