# BAB V: DATABASE SERVICE DI DOCKER — POSTGRESQL

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 5.1 Lingkungan Kerja

Praktikum Bab 5 dijalankan pada host Debian 13 dengan Docker Engine 29.10.1 dan Docker Compose v5.8.1. Stack terdiri atas PostgreSQL 16 sebagai database dan pgAdmin 4 sebagai antarmuka administrasi. Data PostgreSQL disimpan pada named volume `pg-data`, sedangkan konfigurasi pgAdmin disimpan pada `pgadmin-data`. Kedua port dipublikasikan hanya ke loopback.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Image database | `postgres:16-alpine` (PostgreSQL 16.15) |
| Image administrasi | `dpage/pgadmin4:latest` (pgAdmin 4 versi 9.2) |
| Database | `labdb` |
| User database | `labuser` |
| Port publik | `127.0.0.1:5432` (PostgreSQL), `127.0.0.1:5050` (pgAdmin) |
| Volume | `bab-05_pg-data`, `bab-05_pgadmin-data` |

---

## 5.2 Langkah Kerja dan Hasil Implementasi

### 5.2.1 Struktur Direktori Praktikum

Direktori praktikum dipisahkan menjadi `init/` untuk script inisialisasi SQL, `backup/` untuk dump dan checksum, `pgadmin/` untuk registrasi server, dan `scripts/` untuk otomatisasi backup serta uji restore.

```bash
mkdir -p init backup pgadmin scripts
find . -maxdepth 3 -type f | sort
```

<img src="../assets/bab-05/image1.png" alt="image1.png" width="800">

*Gambar 5.1 Struktur berkas praktikum Bab 5.*

### 5.2.2 Konfigurasi Environment dan Pengabaian Git

Kredensial laboratorium diletakkan pada `.env` yang disalin dari `.env.example`. Berkas `.env` memiliki permission `600` dan dikecualikan dari Git bersama dump serta checksum. Nama variabel ditampilkan dengan nilai disensor pada laporan.

```bash
cp .env.example .env
chmod 600 .env
ls -l .env .env.example
grep -v '^$' .env | cut -d= -f1 | sed 's/$/=<REDACTED>/'
```

<img src="../assets/bab-05/image2.png" alt="image2.png" width="800">

*Gambar 5.2 Permission `.env` dan daftar variabel dengan nilai tersensor.*

### 5.2.3 Konfigurasi `compose.yaml`

Compose mendefinisikan dua service pada network `data-net`. `postgres-db` menggunakan volume `pg-data`, memasang `init/` sebagai read-only, dan memiliki healthcheck `pg_isready` dengan `start_period` 10 detik. `pgadmin` menyimpan konfigurasi pada volume `pgadmin-data`, memasang `servers.json` read-only, dan menunggu database sehat sebelum dijalankan.

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - pg-data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]

  pgadmin:
    image: dpage/pgadmin4:latest
    ports:
      - "127.0.0.1:5050:80"
    depends_on:
      postgres-db:
        condition: service_healthy

volumes:
  pg-data:
  pgadmin-data:

networks:
  data-net:
```

<img src="../assets/bab-05/image3.png" alt="image3.png" width="800">

*Gambar 5.3 Definisi service PostgreSQL dan healthcheck.*

<img src="../assets/bab-05/image4.png" alt="image4.png" width="800">

*Gambar 5.4 Definisi pgAdmin, volume, dan network.*

### 5.2.4 Init Script Schema

Script `init/01-schema.sql` membuat tabel `students` dengan primary key, constraint `UNIQUE` pada `nrp`, kolom `name` yang wajib diisi, dan timestamp default. Dua baris data awal dimasukkan dengan `ON CONFLICT DO NOTHING` agar idempoten, lalu dibuat indeks pada kolom `name`. Script ini hanya dijalankan ketika direktori data PostgreSQL masih kosong.

```sql
CREATE TABLE IF NOT EXISTS students (
    id BIGSERIAL PRIMARY KEY,
    nrp VARCHAR(20) UNIQUE NOT NULL,
    name TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO students (nrp, name) VALUES
    ('31230001', 'Mahasiswa Satu'),
    ('31230002', 'Mahasiswa Dua')
ON CONFLICT (nrp) DO NOTHING;
```

<img src="../assets/bab-05/image5.png" alt="image5.png" width="800">

*Gambar 5.5 Init script tabel students dan data awal.*

### 5.2.5 Registrasi Server pada pgAdmin

`pgadmin/servers.json` mendaftarkan server dengan host `postgres-db`, bukan `localhost`, karena pgAdmin berjalan pada container terpisah. Password tidak ditulis pada berkas ini; pgAdmin memintanya saat koneksi dibuat.

```json
{
  "Servers": {
    "1": {
      "Name": "PostgreSQL Bab 5",
      "Group": "Laboratorium DevSecOps",
      "Host": "postgres-db",
      "Port": 5432,
      "MaintenanceDB": "labdb",
      "Username": "labuser",
      "SSLMode": "prefer"
    }
  }
}
```

<img src="../assets/bab-05/image6.png" alt="image6.png" width="800">

*Gambar 5.6 Registrasi server PostgreSQL pada pgAdmin.*

### 5.2.6 Script Backup dan Restore Test

`backup.sh` menggunakan `docker compose exec` agar tidak bergantung pada nama container. Dump dibuat dalam format custom tanpa owner dan privilege, lalu diverifikasi tidak kosong dan diberi checksum SHA-256. `restore-test.sh` memeriksa checksum, membuat database `labdb_restore_test`, menjalankan `pg_restore`, dan menghitung jumlah baris hasil restore. Database utama tidak ditimpa.

```bash
./scripts/backup.sh
./scripts/restore-test.sh backup/<dump>
```

<img src="../assets/bab-05/image7.png" alt="image7.png" width="800">

*Gambar 5.7 Script backup dengan verifikasi ukuran dan checksum.*

<img src="../assets/bab-05/image8.png" alt="image8.png" width="800">

*Gambar 5.8 Script restore test ke database terpisah.*

### 5.2.7 Validasi Compose

Validasi menunjukkan konfigurasi tidak memiliki galat dan hanya berisi dua service: `postgres-db` dan `pgadmin`.

```bash
docker compose config --quiet
docker compose config --services
```

<img src="../assets/bab-05/image9.png" alt="image9.png" width="800">

*Gambar 5.9 Validasi konfigurasi dan daftar service Compose.*

### 5.2.8 Menjalankan Stack

Stack dijalankan dan PostgreSQL mencapai status `healthy`. pgAdmin berjalan pada port 5050. Pada percobaan pertama, pgAdmin sempat restart berulang karena email default ditolak; masalah ini dibahas pada Bagian 5.4.

```bash
docker compose up -d
docker compose ps
```

<img src="../assets/bab-05/image10.png" alt="image10.png" width="800">

*Gambar 5.10 Status service PostgreSQL dan pgAdmin.*

### 5.2.9 Verifikasi Schema dan Data Awal

Query `\dt` menunjukkan tabel `students` dimiliki `labuser`. Query `SELECT` menampilkan dua baris data awal sesuai isi init script. Ini membuktikan bahwa init script dieksekusi saat volume data pertama kali dibuat.

```bash
docker compose exec -T postgres-db psql -U labuser -d labdb -c '\dt'
docker compose exec -T postgres-db psql -U labuser -d labdb \
  -c 'SELECT id, nrp, name FROM students ORDER BY id;'
```

<img src="../assets/bab-05/image11.png" alt="image11.png" width="800">

*Gambar 5.11 Tabel students dan data awal dari init script.*

### 5.2.10 Pengujian Persistensi Volume

Satu baris baru (`31230003`) ditambahkan, kemudian stack dihentikan dengan `docker compose down` dan dinyalakan kembali. Query setelah `up` masih menampilkan ketiga baris, termasuk `31230003`. Ini membuktikan bahwa `pg-data` bertahan melewati penghapusan container.

```bash
docker compose exec -T postgres-db psql -U labuser -d labdb \
  -c "INSERT INTO students(nrp, name) VALUES ('31230003', 'Mahasiswa Tiga') ON CONFLICT DO NOTHING;"
docker compose down
docker compose up -d
docker compose exec -T postgres-db psql -U labuser -d labdb \
  -c 'SELECT nrp, name FROM students ORDER BY nrp;'
```

<img src="../assets/bab-05/image12.png" alt="image12.png" width="800">

*Gambar 5.12 Penambahan baris data sebelum uji persistensi.*

<img src="../assets/bab-05/image13.png" alt="image13.png" width="800">

*Gambar 5.13 Data tetap ada setelah container dihapus dan dibuat ulang.*

### 5.2.11 Backup Logical

Script backup menghasilkan dump `labdb-20261213T150730Z.dump` berukuran sekitar 3,4 KB dan checksum yang valid. Ukuran file tidak nol dan `sha256sum --check` menyatakan `OK`, sehingga backup tidak hanya diasumsikan berhasil.

```bash
./scripts/backup.sh
ls -lh backup/
sha256sum --check backup/*.dump.sha256
```

<img src="../assets/bab-05/image14.png" alt="image14.png" width="800">

*Gambar 5.14 Dump PostgreSQL dan checksum SHA-256.*

### 5.2.12 Restore Test

Restore dijalankan ke database `labdb_restore_test`. Checksum diverifikasi, database tujuan dibuat, dan `pg_restore` menyalin seluruh data. Hasil query menunjukkan tiga baris dengan isi yang sama seperti database sumber, termasuk `31230003`. Ini membuktikan bahwa backup dapat dipulihkan, bukan hanya terbentuk.

```bash
latest_dump="$(find backup -maxdepth 1 -name '*.dump' -type f | sort | tail -n 1)"
./scripts/restore-test.sh "$latest_dump"
docker compose exec -T postgres-db psql -U labuser -d labdb_restore_test \
  -c 'SELECT nrp, name FROM students ORDER BY nrp;'
```

<img src="../assets/bab-05/image15.png" alt="image15.png" width="800">

*Gambar 5.15 Restore test dan verifikasi tiga baris data.*

### 5.2.13 Monitoring Dasar

`pg_isready` menyatakan server menerima koneksi. Query `version()` mengembalikan PostgreSQL 16.15 pada musl/Alpine. `docker volume ls` menunjukkan volume `bab-05_pg-data` dan `bab-05_pgadmin-data` tersedia.

```bash
docker compose exec -T postgres-db pg_isready -U labuser -d labdb
docker compose exec -T postgres-db psql -U labuser -d labdb -c 'SELECT version();'
docker volume ls | grep bab-05
```

<img src="../assets/bab-05/image16.png" alt="image16.png" width="800">

*Gambar 5.16 Status kesiapan, versi PostgreSQL, dan volume proyek.*

### 5.2.14 Log PostgreSQL

Log database menunjukkan proses inisialisasi, pembuatan database, dan kesiapan menerima koneksi. Log ini berguna untuk membedakan kegagalan inisialisasi, autentikasi, dan koneksi.

```bash
docker compose logs postgres-db --tail 8
```

<img src="../assets/bab-05/image17.png" alt="image17.png" width="800">

*Gambar 5.17 Log startup PostgreSQL.*

### 5.2.15 Login dan Koneksi pgAdmin

pgAdmin diakses pada `http://localhost:5050`. Setelah login menggunakan kredensial dari `.env`, server `PostgreSQL Bab 5` terlihat pada Object Explorer. Password database dimasukkan saat koneksi dibuat. Setelah terhubung, pgAdmin menampilkan database `labdb`, `labdb_restore_test`, dan `postgres`, serta dashboard aktivitas server.

```bash
# Akses http://localhost:5050
# Login dengan PGADMIN_DEFAULT_EMAIL dan PGADMIN_DEFAULT_PASSWORD
# Hubungkan server "PostgreSQL Bab 5" menggunakan POSTGRES_PASSWORD
```

<img src="../assets/bab-05/image18.png" alt="image18.png" width="800">

*Gambar 5.18 Halaman login pgAdmin.*

<img src="../assets/bab-05/image19.png" alt="image19.png" width="800">

*Gambar 5.19 pgAdmin terhubung ke server dan menampilkan daftar database.*

### 5.2.16 Cleanup

Database hasil restore dihapus, stack dihentikan, dan network dihapus. Volume `pg-data` dan `pgadmin-data` dipertahankan agar data laboratorium tidak hilang. Perintah `down -v` tidak dijalankan karena bersifat destruktif.

```bash
docker compose exec -T postgres-db dropdb -U labuser --if-exists labdb_restore_test
docker compose down
docker volume ls | grep bab-05
```

<img src="../assets/bab-05/image20.png" alt="image20.png" width="800">

*Gambar 5.20 Cleanup stack dengan volume data dipertahankan.*

---

## 5.3 Matriks Verifikasi

| Kriteria | Hasil | Bukti |
| --- | --- | --- |
| `docker compose config` tidak menghasilkan galat | PASS | Gambar 5.9 |
| PostgreSQL berstatus `healthy` | PASS | Gambar 5.10, 5.16 |
| Tabel `students` dan data awal tersedia | PASS | Gambar 5.11 |
| pgAdmin dapat login dan terhubung ke `postgres-db` | PASS | Gambar 5.19 |
| Data tetap tersedia setelah `down` dan `up` | PASS | Gambar 5.13 |
| Backup dump berukuran lebih dari nol | PASS | Gambar 5.14 |
| Checksum backup valid | PASS | Gambar 5.14 |
| Restore berhasil pada `labdb_restore_test` | PASS | Gambar 5.15 |
| Jumlah dan isi record hasil restore sesuai sumber | PASS | Gambar 5.15 |
| Credential dan dump tidak masuk repository | PASS | `.gitignore`, `.env` mode 600 |

---

## 5.4 Analisis Masalah, Risiko, dan Rekomendasi

### 5.4.1 Masalah yang Muncul dan Cara Diagnosisnya

**1. pgAdmin berulang kali restart karena email default ditolak.**
Gejala awal adalah container `bab-05-pgadmin-1` berstatus `Restarting`. Log menunjukkan pesan `'admin@example.local' does not appear to be a valid email address`, disertai penjelasan bahwa domain setelah tanda `@` merupakan nama domain khusus (special-use). pgAdmin versi terbaru memvalidasi alamat email administrator dan menolak domain `.local`. Diagnosis dilakukan dengan membaca `docker compose logs pgadmin` hingga pesan validasi. Perbaikan: nilai `PGADMIN_DEFAULT_EMAIL` diubah menjadi `admin@pens.ac.id` pada `.env` dan `.env.example`, lalu container dibuat ulang. Setelah itu pgAdmin berjalan normal. Nilai pada cheatsheet perlu disesuaikan agar tidak memakai domain `.local`.

**2. Server tidak terlihat pada Object Explorer setelah login.**
Setelah login, panel Object Explorer hanya menampilkan grup `Laboratorium DevSecOps`; server `PostgreSQL Bab 5` tidak tampak. Diagnosis dilakukan dengan memeriksa DOM halaman dan menemukan bahwa grup berada dalam keadaan tertutup (collapsed) dan klik pada label grup tidak membuka children. Elemen yang harus diklik adalah `directory-toggle` pada baris grup. Setelah toggle diklik, server muncul dan dapat dihubungkan. Pelajaran: kegagalan “data tidak ada” pada UI perlu dibedakan dari kegagalan backend; di sini data server sudah terdaftar, hanya belum diekspansi.

**3. Unduhan image pgAdmin timeout.**
Pull pertama gagal dengan `net/http: timeout awaiting response headers` pada blob CloudFront. Layer yang sudah terunduh tetap tersimpan, sehingga pengulangan `docker compose pull pgadmin` berhasil tanpa mengulang seluruh unduhan. Diagnosis dilakukan dengan membaca pesan error dan mencoba ulang, bukan mengganti image atau menghapus cache.

**4. Init script tidak akan berjalan ulang pada volume lama.**
Setelah volume `pg-data` terisi, perubahan pada `init/01-schema.sql` tidak dieksekusi lagi. Perilaku ini sesuai dokumentasi image PostgreSQL, tetapi sering disalahartikan sebagai kegagalan script. Diagnosis: log inisialisasi hanya muncul pada startup pertama dan tabel sudah ada. Untuk perubahan berikutnya, gunakan migrasi/SQL manual, bukan mengandalkan init script.

### 5.4.2 Risiko Keamanan dan Operasional

1. **Kredensial berada pada `.env`.** Permission `600` dan `.gitignore` mengurangi risiko, tetapi nilai tetap plaintext pada filesystem host serta terlihat melalui `docker inspect`.
2. **PostgreSQL dipublikasikan ke host.** Port 5432 terikat ke `127.0.0.1`, sehingga tidak terbuka ke LAN, tetapi masih dapat diakses proses lokal mana pun. Untuk lab yang hanya memakai pgAdmin, published port database dapat dihapus.
3. **Koneksi database belum memakai TLS.** `SSLMode: prefer` pada pgAdmin dan koneksi lokal berjalan tanpa enkripsi. Ini dapat diterima pada loopback, tetapi tidak untuk jaringan yang tidak dipercaya.
4. **Akun aplikasi dan superuser belum dipisahkan.** `labuser` adalah superuser container. Prinsip least privilege menuntut role terpisah untuk migrasi, runtime, backup, dan observability.
5. **Backup berada pada host yang sama.** Dump dan checksum berada di direktori proyek. Jika host atau disk gagal, backup ikut hilang. Backup juga belum dienkripsi meskipun memuat data pribadi sintetis.
6. **Tidak ada jadwal backup dan retensi.** Backup dibuat manual. Belum ada kebijakan RPO/RTO, rotasi, atau pengujian restore berkala.
7. **`docker compose down -v` destruktif.** Perintah tersebut menghapus `pg-data` dan `pgadmin-data`. Perlu prosedur dan konfirmasi sebelum dijalankan.
8. **Image memakai tag `latest` untuk pgAdmin.** Tag tersebut dapat berubah dan membawa perilaku baru, seperti validasi email yang ditemukan pada praktikum ini.

### 5.4.3 Rekomendasi Production-Like

1. Gunakan secret manager atau Docker secret; jangan menyimpan password pada `.env` produksi.
2. Pisahkan role database: migrasi, aplikasi read-write, aplikasi read-only, backup, dan monitoring.
3. Hapus published port PostgreSQL; akses hanya melalui network internal atau tunnel administratif.
4. Aktifkan TLS untuk koneksi database dan verifikasi sertifikat pada klien.
5. Jadwalkan backup logical (pg_dump) dan/atau fisik (pg_basebackup/WAL), enkripsi hasilnya, simpan di lokasi terpisah, dan tetapkan retensi.
6. Uji restore secara berkala dan catat waktu pemulihan aktual terhadap target RTO.
7. Pin image dengan digest dan lakukan pemindaian kerentanan sebelum pembaruan.
8. Tambahkan monitoring connection count, disk, latency, lock, dan kegagalan autentikasi.
9. Terapkan `read_only` pada filesystem container bila memungkinkan, batasi resource, dan jalankan container sebagai user non-root (image PostgreSQL sudah menggunakan user `postgres`).

---

## 5.5 Evaluasi dan Latihan Mandiri

**1. Mengapa init script tidak dijalankan ulang saat volume lama masih ada?**

Image PostgreSQL menganggap direktori data yang sudah terisi sebagai database yang telah diinisialisasi. Script pada `/docker-entrypoint-initdb.d` hanya dijalankan ketika `PGDATA` kosong. Jika volume lama dipakai, script dilewati agar tidak menimpa data yang ada. Perubahan schema setelah inisialisasi harus dilakukan melalui migrasi atau SQL terkontrol.

**2. Apa risiko menaruh password database pada `docker-compose.yml`?**

Password menjadi bagian dari repository dan riwayat Git, terlihat pada `docker compose config`, serta dapat terbaca melalui `docker inspect`. Siapa pun yang memiliki akses ke repositori atau host dapat memperoleh kredensial. Jika password juga dipakai di lingkungan lain, kebocoran menyebar. Gunakan secret manager, file secret dengan permission ketat, dan rotasi berkala.

**3. Bagaimana cara membuktikan backup dapat dipulihkan?**

Backup harus diuji dengan restore ke instance atau database terpisah, bukan menimpa sumber. Verifikasi checksum, ukuran file, jumlah baris, dan isi data setelah restore. Catat waktu restore dan bandingkan dengan RTO. Pada praktikum ini, dump berukuran 3,4 KB, checksum `OK`, dan restore ke `labdb_restore_test` menghasilkan tiga baris yang sama dengan sumber.

**4. Apa bedanya logical backup `pg_dump` dan backup filesystem volume mentah?**

`pg_dump` menghasilkan representasi logis schema dan data yang konsisten pada satu titik, dapat dipulihkan ke versi PostgreSQL yang kompatibel, dan mendukung selective restore. Backup filesystem menyalin file data mentah; lebih cepat untuk database besar, tetapi harus dilakukan saat database berhenti atau dengan mekanisme snapshot yang konsisten. File mentah terikat pada versi dan arsitektur tertentu serta lebih berisiko korup jika disalin saat database aktif.

**5. Apa dampak `docker compose down -v` terhadap database?**

Perintah tersebut menghapus container, network, dan volume yang dideklarasikan proyek, termasuk `pg-data` dan `pgadmin-data`. Seluruh data PostgreSQL dan konfigurasi pgAdmin hilang. Perintah ini bersifat destruktif dan hanya boleh dijalankan setelah backup atau ketika data laboratorium memang tidak diperlukan.

---

## 5.6 Kesimpulan

Praktikum Bab 5 berhasil menjalankan PostgreSQL 16.15 dengan volume persisten, inisialisasi schema melalui `docker-entrypoint-initdb.d`, serta pgAdmin 4 yang terhubung ke database melalui hostname service. Data awal dan tambahan tetap tersedia setelah container dihapus dan dibuat ulang. Backup logical menghasilkan dump dengan checksum valid, dan restore ke database terpisah membuktikan bahwa backup benar-benar dapat dipulihkan.

Praktikum juga menemukan dua masalah operasional nyata: pgAdmin menolak alamat email berdomain `.local`, dan server tidak terlihat pada UI karena grup tree tertutup. Keduanya didiagnosis dari log dan struktur halaman, bukan ditebak. Risiko yang tersisa meliputi kredensial plaintext, publikasi port database ke loopback, akun superuser tunggal, serta backup yang belum terjadwal dan belum disimpan terpisah. Rekomendasi hardening dan tata kelola backup telah disusun agar konfigurasi ini dapat dibawa ke lingkungan production-like.

---

## 5.7 Referensi

1. Ferry Astika Saputra, “Bab 5 — Database Service di Docker: PostgreSQL,” repository DevSecOps PENS, `bab-05.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-05.md
2. PostgreSQL Global Development Group, *Backup and Restore* dan *pg_dump*.
3. Docker Inc., *Postgres Official Image* dan *Volumes*.
4. pgAdmin, *Container Deployment* dan *Server Definitions*.
5. Docker Inc., *Compose Specification*.
