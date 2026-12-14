# BAB VIII: DOCKER SECURITY — HARDENING, SECRETS, TRIVY, DAN PRIVATE REGISTRY

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 8.1 Lingkungan Kerja

Praktikum Bab 8 menerapkan defense in depth: aplikasi dijalankan sebagai non-root dengan root filesystem read-only, capability dihapus, secret dipasang sebagai file, image dipindai Trivy sebelum dipromosikan, dan image hanya di-push ke registry privat yang memakai TLS serta autentikasi. Karena port 5000 sudah dipakai registry lain pada host, registry Bab 8 menggunakan port 5001.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Base image aplikasi | `python:3.11.18-slim` |
| Image aplikasi | `pens-web:1.0` |
| Trivy | `aquasec/trivy:0.74.0`, vulnerability DB v2 |
| Registry | `registry:3.1.1` dengan TLS dan htpasswd bcrypt |
| Port aplikasi | `127.0.0.1:8088` |
| Port registry | `127.0.0.1:5001` |
| UID/GID aplikasi | 10001:10001 |

---

## 8.2 Langkah Kerja dan Hasil Implementasi

### 8.2.1 Struktur Direktori dan Permission

Direktori `secrets/`, `registry/`, serta subdirektori sertifikat dan autentikasi dibuat dengan mode `700` agar akun lain di host tidak dapat menelusuri isinya. Struktur ini memisahkan kode, secret, aset registry, script, dan laporan.

```bash
mkdir -p app secrets registry/certs registry/auth scripts reports
chmod 700 secrets registry registry/certs registry/auth
find . -maxdepth 3 -type f | sort
```

<img src="../assets/bab-08/image1.png" alt="image1.png" width="800">

*Gambar 8.1 Struktur direktori dan permission direktori sensitif.*

### 8.2.2 Environment, Gitignore, dan Dockerignore

`.env` memuat identitas image serta kredensial registry sintetis dan dikunci dengan mode `600`. `.gitignore` mengecualikan secret aktif, private key, htpasswd, arsip image, dan laporan. `.dockerignore` mencegah direktori sensitif masuk ke build context.

```bash
ls -l .env .env.example
grep -v '^$' .env | cut -d= -f1 | sed 's/$/=<REDACTED>/'
```

<img src="../assets/bab-08/image2.png" alt="image2.png" width="800">

*Gambar 8.2 Permission `.env` dan daftar variabel tersensor.*

<img src="../assets/bab-08/image3.png" alt="image3.png" width="800">

*Gambar 8.3 Aturan pengabaian Git dan pembatasan build context.*

### 8.2.3 Aplikasi Pemeriksa Secret

Aplikasi tidak mengembalikan nilai secret. Endpoint `/` hanya melaporkan UID, GID, dan status `secret_ready`, sedangkan `/health` mengembalikan 503 bila secret tidak dapat dibaca atau kurang dari 32 byte. Pemeriksaan membaca isi file, bukan sekadar keberadaan file.

```python
SECRET_PATH = Path("/run/secrets/app_secret")
MIN_SECRET_BYTES = 32

def secret_ready() -> bool:
    try:
        return len(SECRET_PATH.read_bytes().strip()) >= MIN_SECRET_BYTES
    except OSError:
        return False
```

<img src="../assets/bab-08/image4.png" alt="image4.png" width="800">

*Gambar 8.4 Pemeriksaan secret dan endpoint aplikasi.*

### 8.2.4 Dockerfile Multi-Stage dan Non-Root

Dockerfile memisahkan tahap builder dan runtime. Dependency dipasang di virtual environment, lalu hanya artefak yang diperlukan disalin ke runtime. Pengguna `appuser` dengan UID 10001 dibuat, container dijalankan sebagai `USER 10001:10001`, dan healthcheck memanggil `/health`.

Untuk memenuhi security gate, tahap runtime juga memperbarui paket Debian dan menghapus pip, setuptools, wheel, serta ensurepip. Tooling tersebut tidak diperlukan untuk menjalankan gunicorn dan justru menambah attack surface serta metadata yang dibaca scanner.

```dockerfile
FROM python:3.11.18-slim AS runtime
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get -y upgrade \
    && rm -rf /var/lib/apt/lists/* \
    && rm -rf /usr/local/lib/python3.11/site-packages/pip* \
              /usr/local/lib/python3.11/site-packages/setuptools* \
              /usr/local/lib/python3.11/site-packages/wheel* \
              /usr/local/lib/python3.11/ensurepip
USER 10001:10001
```

<img src="../assets/bab-08/image5.png" alt="image5.png" width="800">

*Gambar 8.5 Multi-stage build, non-root, dan pembersihan tooling runtime.*

### 8.2.5 Compose Hardening Aplikasi

Service `app` dijalankan dengan `user: 10001:10001`, `init: true`, `read_only: true`, tmpfs `/tmp` yang dibatasi, `cap_drop: ALL`, `no-new-privileges`, `pids_limit: 100`, CPU 0.50, memory dan swap 256 MB, serta secret file. Port hanya dipublikasikan ke loopback `127.0.0.1:8088`.

```yaml
app:
  user: "10001:10001"
  read_only: true
  tmpfs:
    - /tmp:rw,noexec,nosuid,size=64m,mode=1777
  cap_drop: [ALL]
  security_opt:
    - no-new-privileges:true
  pids_limit: 100
  cpus: 0.50
  mem_limit: 256m
  memswap_limit: 256m
  secrets: [app_secret]
```

<img src="../assets/bab-08/image6.png" alt="image6.png" width="800">

*Gambar 8.6 Hardening runtime aplikasi dan secret mount.*

### 8.2.6 Registry Privat dengan TLS dan Autentikasi

Registry dijalankan dengan TLS dan htpasswd bcrypt. Sertifikat, private key, dan htpasswd dipasang per file sebagai read-only. Registry memakai volume `registry-data` dan network terpisah dari aplikasi. Trivy berjalan pada profile `tools` dengan filesystem read-only dan tmpfs 512 MB untuk menampung database vulnerability.

```yaml
registry:
  image: registry:3.1.1
  environment:
    REGISTRY_HTTP_TLS_CERTIFICATE: /certs/domain.crt
    REGISTRY_HTTP_TLS_KEY: /certs/domain.key
    REGISTRY_AUTH: htpasswd
    REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
  ports: ["127.0.0.1:5001:5000"]

trivy:
  image: aquasec/trivy:0.74.0
  profiles: [tools]
  read_only: true
  tmpfs: ["/tmp:rw,noexec,nosuid,size=512m"]
```

<img src="../assets/bab-08/image7.png" alt="image7.png" width="800">

*Gambar 8.7 Registry TLS, autentikasi, dan volume.*

<img src="../assets/bab-08/image8.png" alt="image8.png" width="800">

*Gambar 8.8 Service Trivy, volume, dan network.*

### 8.2.7 Pembuatan Sertifikat dan Akun Registry

Script `generate-registry-assets.sh` membuat sertifikat RSA 3072 dengan SAN `localhost` dan `127.0.0.1`, lalu membuat hash bcrypt htpasswd. Script menolak menimpa aset yang sudah ada agar rotasi dilakukan secara sadar.

```bash
openssl req -newkey rsa:3072 -nodes -sha256 -x509 -days 365 \
  -keyout registry/certs/domain.key -out registry/certs/domain.crt \
  -subj "/CN=localhost/O=DevSecOps Lab" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" \
  -addext "extendedKeyUsage=serverAuth"
```

<img src="../assets/bab-08/image9.png" alt="image9.png" width="800">

*Gambar 8.9 Pembuatan sertifikat dan htpasswd bcrypt.*

### 8.2.8 Script Scan, Push, dan Verifikasi

`scan-image.sh` menyimpan arsip image, mencatat image ID, menjalankan Trivy untuk vulnerability, secret, misconfiguration, SBOM CycloneDX, dan gate HIGH/CRITICAL dengan `--ignore-unfixed`. `push-registry.sh` hanya berjalan bila gate `PASS`, memastikan image ID tidak berubah, memverifikasi TLS dengan CA lab, serta memeriksa digest hasil pull. `verify-hardening.sh` menjalankan negative test UID, rootfs, capability, seccomp, secret, socket, limit, health, dan registry.

<img src="../assets/bab-08/image10.png" alt="image10.png" width="800">

*Gambar 8.10 Script pemindaian dan security gate.*

<img src="../assets/bab-08/image11.png" alt="image11.png" width="800">

*Gambar 8.11 Script push dengan verifikasi identitas dan TLS.*

<img src="../assets/bab-08/image12.png" alt="image12.png" width="800">

*Gambar 8.12 Script negative test hardening.*

### 8.2.9 Validasi Statis

Validasi sintaks Bash, kompilasi Python, dan konfigurasi Compose berhasil tanpa galat. Validasi ini dilakukan sebelum build agar kesalahan konfigurasi tidak menghasilkan image atau stack yang salah.

```bash
bash -n scripts/*.sh
python3 -m py_compile app/app.py
docker compose config --quiet
```

<img src="../assets/bab-08/image13.png" alt="image13.png" width="800">

*Gambar 8.13 Validasi script, aplikasi, dan Compose.*

### 8.2.10 Permission Secret dan Sertifikat

Secret aktif dibuat dengan `openssl rand -hex 32`, mode `444`, di dalam direktori `700`. Sertifikat publik `644`, sedangkan private key dan htpasswd `444` agar dapat dibaca proses registry yang berjalan tanpa capability DAC. Sertifikat memiliki SAN `localhost` dan `127.0.0.1` dengan masa berlaku 365 hari.

<img src="../assets/bab-08/image14.png" alt="image14.png" width="800">

*Gambar 8.14 Permission aset dan detail sertifikat TLS.*

### 8.2.11 Build dan Penyalaan

Image dibangun dan service aplikasi serta registry dijalankan. Aplikasi berstatus `healthy`, sedangkan registry berjalan pada port 5001.

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
```

<img src="../assets/bab-08/image15.png" alt="image15.png" width="800">

*Gambar 8.15 Build dan status aplikasi serta registry.*

### 8.2.12 Verifikasi Identitas dan Secret

Response aplikasi menunjukkan `uid` dan `gid` bernilai 10001 serta `secret_ready: true`. Nilai secret tidak pernah dikembalikan pada response.

```bash
curl -s http://127.0.0.1:8088/ | python3 -m json.tool
```

<img src="../assets/bab-08/image16.png" alt="image16.png" width="800">

*Gambar 8.16 Identitas non-root dan status secret pada response aplikasi.*

### 8.2.13 Negative Test Hardening

`verify-hardening.sh` lulus 13 kontrol: UID 10001, penulisan ke rootfs ditolak, tmpfs dapat digunakan, seluruh capability nol, `NoNewPrivs` aktif, seccomp mode filter, secret terbaca UID aplikasi, secret tidak ada di environment, Docker socket tidak tersedia, limit memory/swap/CPU/PID dan read-only aktif, health endpoint sukses, registry menolak anonim dengan HTTP 401, dan klien tanpa CA lab menolak sertifikat.

```bash
./scripts/verify-hardening.sh
```

<img src="../assets/bab-08/image17.png" alt="image17.png" width="800">

*Gambar 8.17 Hasil 13 kontrol hardening.*

### 8.2.14 Verifikasi Batas Runtime

Pemeriksaan `HostConfig` mengonfirmasi memory 268435456 byte (256 MB), swap sama dengan memory, NanoCpus 500000000 (0.5 core), PidsLimit 100, ReadonlyRootfs `true`, dan CapDrop `["ALL"]`.

```bash
docker inspect "$(docker compose ps -q app)" --format \
  'Mem={{.HostConfig.Memory}} NanoCpus={{.HostConfig.NanoCpus}} Pids={{.HostConfig.PidsLimit}}'
```

<img src="../assets/bab-08/image18.png" alt="image18.png" width="800">

*Gambar 8.18 Batas resource dan hardening runtime efektif.*

### 8.2.15 Pemindaian Trivy dan Security Gate

Pemindaian menghasilkan gate `PASS`, laporan vulnerability, laporan secret dan konfigurasi, SBOM CycloneDX, serta checksum SHA-256 yang valid. Versi Trivy dan database vulnerability dicatat untuk reproduksibilitas.

```bash
./scripts/scan-image.sh
cat reports/gate-status.txt
sha256sum --check reports/SHA256SUMS
```

<img src="../assets/bab-08/image19.png" alt="image19.png" width="800">

*Gambar 8.19 Gate PASS, versi Trivy, dan checksum artefak.*

### 8.2.16 Interpretasi Hasil Pemindaian

Laporan lengkap memuat 68 LOW, 59 MEDIUM, 47 HIGH, dan 16 UNKNOWN, tanpa CRITICAL. Gate tetap `PASS` karena hanya memblokir HIGH/CRITICAL yang sudah memiliki perbaikan (`--ignore-unfixed`). Temuan tanpa perbaikan tetap tercatat dan memerlukan triage, mitigasi, atau penerimaan risiko. SBOM memuat 98 komponen.

```bash
python3 -c 'import json,collections; ...'
```

<img src="../assets/bab-08/image20.png" alt="image20.png" width="800">

*Gambar 8.20 Distribusi severity dan jumlah komponen SBOM.*

### 8.2.17 Verifikasi TLS dan Autentikasi Registry

Permintaan anonim ke `/v2/` dengan CA lab menghasilkan HTTP 401, sehingga autentikasi bekerja. Permintaan tanpa CA lab ditolak dengan exit code 60, membuktikan validasi sertifikat berjalan. Push ke `localhost` saja tidak dijadikan bukti TLS karena Docker Engine memperlakukan loopback sebagai insecure registry.

```bash
curl --cacert registry/certs/domain.crt https://localhost:5001/v2/
curl https://localhost:5001/v2/
```

<img src="../assets/bab-08/image21.png" alt="image21.png" width="800">

*Gambar 8.21 Registry menolak anonim dan menolak sertifikat tanpa CA.*

### 8.2.18 Push, Pull, dan Verifikasi Digesti

Setelah gate `PASS` dan image ID cocok dengan yang dipindai, image di-tag, di-push, tag lokal dihapus, lalu di-pull kembali dari registry. Image hasil pull identik dengan image yang dipindai, dan digest registry tercatat. Katalog serta daftar tag juga diverifikasi melalui API registry.

```bash
./scripts/push-registry.sh
```

<img src="../assets/bab-08/image22.png" alt="image22.png" width="800">

*Gambar 8.22 Push, pull, dan verifikasi digest image.*

<img src="../assets/bab-08/image23.png" alt="image23.png" width="800">

*Gambar 8.23 Katalog, tag, dan digest pada registry privat.*

### 8.2.19 Membuktikan Secret Tidak Masuk Image

Nilai secret aktif dicari pada history image dan filesystem image. Keduanya tidak menemukan nilai tersebut. Pencarian dilakukan dengan mengirim secret melalui stdin agar tidak muncul pada argumen perintah.

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt
if grep -qF -f secrets/app_secret.txt reports/docker-history.txt; then echo FAIL; else echo PASS; fi
```

<img src="../assets/bab-08/image24.png" alt="image24.png" width="800">

*Gambar 8.24 Secret tidak ditemukan pada history maupun filesystem image.*

### 8.2.20 Cleanup

Stack dihentikan dan container dihapus. Volume registry dan cache Trivy dipertahankan; laporan tetap berada pada direktori `reports/` di host. Perintah `down --volumes` tidak dijalankan karena akan menghapus artefak registry.

```bash
docker compose --profile tools down --remove-orphans
```

<img src="../assets/bab-08/image25.png" alt="image25.png" width="800">

*Gambar 8.25 Cleanup stack tanpa menghapus volume registry.*

---

## 8.3 Matriks Verifikasi

| No. | Kontrol | Hasil | Bukti |
| ---: | --- | --- | --- |
| 1 | User non-root | PASS (UID 10001) | Gambar 8.16, 8.17 |
| 2 | Read-only rootfs | PASS | Gambar 8.17, 8.18 |
| 3 | Writable path terkontrol | PASS | Gambar 8.17 |
| 4 | Capability dihapus | PASS (`CapEff=0`) | Gambar 8.17, 8.18 |
| 5 | NoNewPrivs | PASS | Gambar 8.17 |
| 6 | Seccomp | PASS (mode 2) | Gambar 8.17 |
| 7 | Secret injection | PASS | Gambar 8.16, 8.17 |
| 8 | Docker socket tidak tersedia | PASS | Gambar 8.17 |
| 9 | Resource limit | PASS | Gambar 8.18 |
| 10 | Healthcheck | PASS | Gambar 8.15, 8.17 |
| 11 | Scan lengkap dan checksum | PASS | Gambar 8.19 |
| 12 | Security gate | PASS | Gambar 8.19 |
| 13 | TLS registry | PASS (401 dan exit 60) | Gambar 8.21 |
| 14 | Authentication | PASS | Gambar 8.21 |
| 15 | Distribusi image | PASS (ID dan digest sama) | Gambar 8.22, 8.23 |
| 16 | Secret tidak tertanam | PASS | Gambar 8.24 |

---

## 8.4 Analisis Masalah, Risiko, dan Rekomendasi

### 8.4.1 Masalah yang Muncul dan Cara Diagnosisnya

**1. Trivy gagal mengunduh database karena tmpfs terlalu kecil.**
Pemindaian pertama berhenti dengan `no space left on device` saat mengunduh database 147 MB. Diagnosis dilakukan dengan membaca pesan Trivy dan menyadari bahwa service `trivy` memakai tmpfs `/tmp` sebesar 64 MB. Perbaikan: tmpfs scanner dinaikkan menjadi 512 MB. Pemasangan database pada volume cache tetap digunakan agar unduhan berikutnya tidak berulang.

**2. Security gate `BLOCKED` karena paket base image.**
Pemindaian awal menemukan 9 temuan HIGH/CRITICAL pada Debian 13.8. Diagnosis dilakukan dengan membaca `reports/trivy-gate.txt` dan `trivy-image.json`. Perbaikan pertama: menambahkan `apt-get upgrade` pada tahap runtime. Temuan Debian hilang, tetapi tersisa temuan pada paket Python `jaraco.context` dan `wheel` yang dibundel setuptools di virtualenv. Perbaikan kedua: memperbarui `pip`, `setuptools`, dan `wheel` di builder serta runtime.

**3. False positive `setuptools 70.3.0`.**
Setelah pembaruan, gate masih `BLOCKED` oleh `CVE-2025-47273` pada setuptools 70.3.0, padahal pemeriksaan runtime menunjukkan setuptools 84.2.1. Penelusuran dengan `grep -rl '70.3.0'` menemukan nilai tersebut pada `pip/_vendor/vendor.txt` dan `bom.cdx.json`. Trivy membaca metadata vendored pip sebagai komponen terpasang. Perbaikan: pip, setuptools, wheel, dan ensurepip dihapus dari runtime karena tidak diperlukan untuk menjalankan gunicorn. Gate kemudian `PASS`. Kasus ini menunjukkan bahwa temuan scanner perlu diverifikasi terhadap filesystem efektif, bukan diterima atau ditolak secara membabi buta.

**4. Port registry 5000 sudah dipakai stack lain.**
`docker compose up` gagal dengan `Bind for 127.0.0.1:5000 failed: port is already allocated`. Pemeriksaan `ss -ltnp` menunjukkan registry lain pada host. Perbaikan: port host registry Bab 8 digeser ke 5001, `REGISTRY_HOST` pada `.env` disesuaikan, dan URL pada `verify-hardening.sh` diperbarui. Container internal tetap memakai port 5000.

### 8.4.2 Risiko Keamanan dan Operasional

1. **Sertifikat registry self-signed.** Hanya cocok untuk lab; produksi memerlukan CA tepercaya dan rotasi.
2. **Autentikasi basic tanpa otorisasi granular.** htpasswd membuktikan identitas, tetapi tidak membatasi repository per pengguna.
3. **Secret `444` di direktori `700`.** Akun lain di host tidak dapat menelusuri, tetapi root host tetap dapat membaca.
4. **Docker group setara root.** Praktikum berjalan pada akun dengan akses Docker socket.
5. **47 temuan HIGH tanpa perbaikan tetap ada.** Gate hanya memblokir temuan yang dapat diperbaiki; risiko residual harus ditriase dan diterima secara eksplisit.
6. **Base image bergantung pada pembaruan paket saat build.** `apt-get upgrade` membuat output bergantung pada waktu build; ini membantu patch tetapi mengurangi reproducibility jika tidak dicatat.
7. **Image tag `1.0` dapat ditimpa.** Digest perlu dicatat dan dipakai untuk promosi.
8. **Network aplikasi dan registry tidak internal.** Port publish bekerja, tetapi egress tidak dibatasi; kontrol egress memerlukan firewall atau platform.
9. **Trivy adalah dependency rantai pasok.** Versi harus dipin dan diverifikasi; jangan memasang Docker socket ke scanner.

### 8.4.3 Rekomendasi Production-Like

1. Gunakan CA tepercaya dan hostname registry nyata; simpan private key di secret manager.
2. Tambahkan otorisasi repository, audit push/pull, dan retensi image pada registry.
3. Gunakan secret manager dengan rotasi dan audit; jangan mengandalkan file `444` pada host.
4. Terapkan rootless Docker atau pembatasan akses daemon; hindari anggota grup `docker` yang tidak perlu.
5. Tetapkan proses triage CVE: reachability, exploitability, fix availability, compensating control, dan exception dengan owner serta masa berlaku.
6. Pin image dan base image dengan digest; catat SBOM dan provenance setiap rilis.
7. Jadwalkan re-scan dan rebuild berkala karena database vulnerability berubah.
8. Batasi egress dengan firewall atau network policy; pertahankan port publish hanya pada loopback atau reverse proxy.
9. Jalankan scanner dari image yang dipin, verifikasi digest, dan jangan memberikan akses host yang tidak diperlukan.

---

## 8.5 Evaluasi dan Latihan Mandiri

**1. Mengapa root di container tetap berbahaya meskipun bukan selalu root host?**

Root di container memiliki UID 0 di dalam namespace dan biasanya memperoleh capability default yang cukup luas. Jika terjadi escape atau kernel bug, privilege tersebut dapat dimanfaatkan terhadap host. Root juga dapat mengubah file pada bind mount, membaca secret yang dapat diakses container, dan menjalankan proses dengan hak lebih besar di dalam container. Non-root, capability drop, seccomp, dan read-only filesystem mengurangi dampak tersebut.

**2. Apa kelemahan menyimpan secret pada environment variable?**

Environment variable terlihat melalui `docker inspect`, `/proc/<pid>/environ`, log diagnostik, crash dump, dan proses turunan. Nilai juga mudah tersimpan pada shell history atau pipeline. Secret file dengan permission ketat atau secret manager lebih baik karena dapat dibatasi per proses dan tidak otomatis diwariskan. Rotasi dan audit juga lebih terkontrol.

**3. Bagaimana menentukan apakah CVE harus segera diperbaiki atau dapat ditoleransi sementara?**

Pertimbangkan apakah komponen benar-benar digunakan dan dapat dicapai penyerang, apakah exploit tersedia, tingkat keterpaparan, dampak bisnis, serta ada tidaknya kontrol kompensasi. CVE HIGH pada library yang tidak dipanggil dapat lebih rendah prioritasnya daripada kelemahan otorisasi pada endpoint terbuka. Keputusan toleransi harus tercatat dengan owner, alasan, mitigasi, dan tanggal kedaluwarsa.

**4. Apa perbedaan registry private biasa dan registry dengan policy scanning gate?**

Registry private menyediakan penyimpanan dan kontrol akses, tetapi tidak otomatis menolak image berbahaya. Registry dengan gate menjalankan kebijakan sebelum promosi: image dipindai, hasil dievaluasi, dan push ditolak bila ambang risiko terlampaui. Gate menambahkan enforcement dan evidence, tetapi tetap memerlukan triage karena severity scanner tidak identik dengan risiko aplikasi.

**5. Mengapa Docker socket setara dengan akses administratif ke Docker host?**

Docker daemon berjalan dengan hak tinggi dan socket-nya mengendalikan daemon tersebut. Pemegang socket dapat menjalankan container privileged, memasang filesystem host, mengubah network, dan membaca data host. Kemampuan tersebut pada praktiknya setara dengan root. Karena itu, socket tidak boleh dipasang ke container yang tidak tepercaya dan aksesnya harus dibatasi.

---

## 8.6 Kesimpulan

Praktikum Bab 8 berhasil menerapkan hardening berlapis: aplikasi berjalan sebagai UID 10001, root filesystem read-only, seluruh capability dihapus, `NoNewPrivs` dan seccomp aktif, secret terbaca tanpa terekspos di environment, Docker socket tidak tersedia, serta limit CPU, memory, swap, dan PID aktif. Tiga belas kontrol negative test lulus.

Security gate Trivy berhasil mencapai `PASS` setelah perbaikan bertahap terhadap paket Debian, tooling Python, dan satu false positive dari metadata vendored pip. Image yang sama kemudian di-push ke registry privat dengan TLS dan autentikasi, di-pull kembali, dan diverifikasi melalui digest. Secret juga terbukti tidak tertanam pada history maupun filesystem image. Risiko residual berupa 47 temuan HIGH tanpa perbaikan, sertifikat self-signed, autentikasi basic, dan akses Docker socket telah dicatat untuk ditindaklanjuti pada lingkungan production-like.

---

## 8.7 Referensi

1. Ferry Astika Saputra, “Bab 8 — Docker Security: Hardening, Secrets, Trivy, dan Private Registry,” repository DevSecOps PENS, `bab-08.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-08.md
2. NIST SP 800-190, *Application Container Security Guide*.
3. Docker Inc., *Building Best Practices*, *Resource Constraints*, dan *Seccomp Profiles*.
4. Docker Inc., *Manage Secrets in Compose* dan *Verify Registry Certificates*.
5. CNCF Distribution, *Deploy a Registry* dan *Registry Configuration*.
6. Trivy, *Container Image Scanning* dan *Exit Code and Scanners*.
7. OWASP, *Docker Security Cheat Sheet*.
