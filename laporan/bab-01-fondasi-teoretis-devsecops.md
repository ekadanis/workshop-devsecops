# BAB I: FONDASI TEORETIS DAN KERANGKA KERJA DEVSECOPS

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 1.1 Lingkungan Kerja

Praktikum Bab 1 dijalankan pada host Linux yang telah memiliki Docker Engine dan plugin Docker Compose. Lingkungan ini berfungsi sebagai baseline terisolasi: versi sistem, resource, akses pengguna, dan mekanisme keamanan host dicatat sebelum eksperimen berikutnya dilakukan. Seluruh perintah dijalankan dari terminal pada direktori kerja `/home/danis/Documents/tugas/devsecops`.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Hostname | minipc-danis |
| Pengguna eksekusi | `danis` (non-root) |
| Direktori kerja | `/home/danis/Documents/tugas/devsecops` |
| Docker Engine | 29.10.1 (client dan server) |
| Docker Compose | v5.8.1 |
| Git | 2.47.3 |
| OpenSSL | 3.5.10 (1 Dec 2026) |
| cURL | 8.14.1 |
| SecurityOptions | `apparmor` (default), `seccomp` (builtin), `cgroupns` |

Pengguna `danis` bukan root, tetapi dapat mengakses Docker socket. Kondisi ini perlu dicatat karena akses ke Docker daemon secara efektif setara dengan hak istimewa tinggi pada host; keanggotaan grup `docker` harus diperlakukan sebagai kewenangan administratif, bukan hak pengguna biasa.

```bash
head -n 2 /etc/os-release
uname -sr && uname -m
whoami && hostname && pwd
```

<img src="../assets/bab-01/image1.png" alt="image1.png" width="800">

*Gambar 1.1 Identitas sistem operasi, kernel, arsitektur, pengguna, dan direktori kerja.*

---

## 1.2 Langkah Kerja dan Hasil Implementasi

### 1.2.1 Menetapkan Baseline Laboratorium

Direktori kerja tunggal `devsecops-lab/` dibuat dengan subdirektori yang dipisahkan menurut fungsi: `app/` untuk kode aplikasi, `policy/` untuk kebijakan keamanan, `reports/` untuk hasil pengujian, `sbom/` untuk inventaris komponen, dan `keys/` untuk material kriptografi. Pemisahan ini penting agar artefak sensitif tidak bercampur dengan kode yang mungkin dipublikasikan oleh web server.

```bash
mkdir -p devsecops-lab/{app,policy,reports,sbom,keys}
cd devsecops-lab && pwd
find . -maxdepth 1 -mindepth 1 -type d | sort
```

<img src="../assets/bab-01/image2.png" alt="image2.png" width="800">

*Gambar 1.2 Struktur direktori baseline laboratorium DevSecOps.*

### 1.2.2 Mencatat Versi Perangkat

Versi setiap komponen dicatat agar hasil scan, build, dan pengujian dapat direproduksi. Perbedaan versi engine, rule set, atau basis data kerentanan dapat mengubah hasil pemeriksaan, sehingga baseline tidak cukup hanya berupa daftar alat.

```bash
docker version --format 'client={{.Client.Version}} server={{.Server.Version}}'
docker compose version
git --version
openssl version
curl --version | head -n 1
```

<img src="../assets/bab-01/image3.png" alt="image3.png" width="800">

*Gambar 1.3 Versi Docker, Compose, Git, OpenSSL, dan cURL pada lingkungan praktikum.*

### 1.2.3 Pemeriksaan Mekanisme Keamanan Host

Mekanisme keamanan yang tersedia pada daemon/host diperiksa melalui `docker info`. Hasilnya menunjukkan AppArmor dengan profil `default`, seccomp dengan profil `builtin`, dan `cgroupns` aktif. Informasi ini menegaskan bahwa container tidak memiliki batas keamanan setara mesin virtual: container berbagi kernel host dan bergantung pada namespace, cgroup, capability, serta profil MAC untuk membatasi perilaku proses.

```bash
docker info --format '{{json .SecurityOptions}}'
```

<img src="../assets/bab-01/image4.png" alt="image4.png" width="800">

*Gambar 1.4 Mekanisme keamanan host yang terdeteksi oleh Docker daemon.*

### 1.2.4 Verifikasi dan Hardening Permission Direktori Sensitif

Permission direktori diperiksa menggunakan `stat`. Hasil awal menunjukkan `reports/`, `sbom/`, dan `keys/` memiliki mode `775` (`drwxrwxr-x`), artinya anggota grup dapat menulis ke direktori tersebut. Untuk direktori `keys/`, izin tersebut terlalu longgar karena material kriptografi tidak memerlukan akses tulis bersama. Direktori `keys/` kemudian diubah menjadi `700` (`drwx------`) sehingga hanya pemilik yang dapat mengaksesnya.

```bash
stat -c '%A %U:%G %n' devsecops-lab/reports devsecops-lab/sbom devsecops-lab/keys
chmod 700 devsecops-lab/keys
stat -c '%A %U:%G %n' devsecops-lab/reports devsecops-lab/sbom devsecops-lab/keys
```

<img src="../assets/bab-01/image5.png" alt="image5.png" width="800">

*Gambar 1.5 Permission awal direktori reports, sbom, dan keys (mode 775).*

<img src="../assets/bab-01/image6.png" alt="image6.png" width="800">

*Gambar 1.6 Direktori keys diperketat menjadi mode 700.*

---

## 1.3 Verifikasi dan Skenario Pengujian

### 1.3.1 Verifikasi Akses Docker Daemon dan Docker Compose

Akses ke Docker daemon dibuktikan dengan menjalankan `docker ps`, yang menampilkan container yang sedang aktif pada host. Perintah `docker compose version` mengonfirmasi bahwa plugin Docker Compose tersedia. Pada saat pengujian terdapat satu container lain yang tidak terkait laboratorium (`hermes-camofox`); container tersebut tidak diubah dan tidak menjadi bagian dari eksperimen.

```bash
docker ps --format '{{.Names}} | {{.Image}} | {{.Status}}'
docker compose version
```

<img src="../assets/bab-01/image7.png" alt="image7.png" width="800">

*Gambar 1.7 Verifikasi akses Docker daemon dan ketersediaan Docker Compose.*

### 1.3.2 Pengujian Isolasi Web Root

Skenario ini membuktikan bahwa direktori sensitif tidak ikut terpublikasi ketika hanya subdirektori `app/` yang dipasang sebagai document root. Dibuat satu halaman publik di `app/index.html` dan satu berkas rahasia sintetis di `keys/secret.txt`, lalu container nginx dijalankan dengan bind mount `app/` bersifat read-only. Berkas rahasia sengaja diletakkan di luar `app/` untuk menguji batas mount.

```bash
printf 'Ini halaman publik\n' > devsecops-lab/app/index.html
printf 'Ini kunci rahasia, tidak boleh bocor\n' > devsecops-lab/keys/secret.txt
ls -l devsecops-lab/app/index.html devsecops-lab/keys/secret.txt
docker run -d --name test-web-root -p 8081:80 \
  -v "$PWD/devsecops-lab/app:/usr/share/nginx/html:ro" nginx:alpine
```

<img src="../assets/bab-01/image8.png" alt="image8.png" width="800">

*Gambar 1.8 Berkas uji pada direktori app dan keys.*

<img src="../assets/bab-01/image9.png" alt="image9.png" width="800">

*Gambar 1.9 Container nginx uji dengan bind mount read-only pada direktori app.*

Pengujian dilakukan dengan `curl` ke kedua alamat. Halaman publik mengembalikan HTTP 200, sedangkan permintaan ke `secret.txt` mengembalikan HTTP 404 karena berkas tersebut berada di luar document root. Respons 404 dari nginx juga ditampilkan untuk memastikan tidak ada kebocoran isi berkas. Setelah pengujian, container uji dihapus.

```bash
curl -s -o /dev/null -w 'app/index.html -> HTTP %{http_code}\n' http://localhost:8081/index.html
curl -s -o /dev/null -w 'keys/secret.txt -> HTTP %{http_code}\n' http://localhost:8081/secret.txt
curl -s http://localhost:8081/secret.txt | head -n 3
docker rm -f test-web-root
```

<img src="../assets/bab-01/image10.png" alt="image10.png" width="800">

*Gambar 1.10 Hasil pengujian isolasi web root: halaman publik 200, berkas rahasia 404.*

<img src="../assets/bab-01/image11.png" alt="image11.png" width="800">

*Gambar 1.11 Penghapusan container uji setelah skenario selesai.*

---

## 1.4 Threat Statement

**Aset yang dilindungi** adalah kode aplikasi pada `app/`, kebijakan keamanan pada `policy/`, laporan hasil pengujian pada `reports/`, dokumen SBOM pada `sbom/`, material kriptografi pada `keys/`, serta akses ke Docker daemon itu sendiri. **Aktor ancaman** meliputi pengguna lokal tanpa hak administratif, proses berbahaya yang berjalan pada host, penyerang yang memperoleh akses ke repositori, dan pihak yang menyalahgunakan kredensial pipeline. **Jalur serangan** mencakup kesalahan konfigurasi document root yang mempublikasikan direktori induk, directory traversal, permission direktori yang terlalu longgar, pencurian secret dari filesystem atau image, serta penyalahgunaan akses Docker socket untuk menjalankan container dengan hak tinggi. **Dampak** yang mungkin terjadi adalah kebocoran kredensial dan kunci, artefak yang tidak tepercaya, kompromi host, kegagalan deployment, dan hilangnya integritas evidence.

Pada baseline ini, risiko yang paling nyata adalah permission awal `keys/` sebesar `775` dan akses Docker socket oleh pengguna non-root. Keduanya telah dicatat; permission `keys/` sudah diperketat menjadi `700`, sedangkan akses Docker socket belum diubah karena masih dibutuhkan untuk praktikum. Untuk lingkungan produksi, akses tersebut perlu dibatasi, misalnya melalui rootless Docker, proxy daemon dengan kebijakan, atau pemisahan host laboratorium.

---

## 1.5 Analisis Hasil

Seluruh pemeriksaan baseline berhasil dijalankan. Docker Engine 29.10.1 dan Compose v5.8.1 tersedia, sehingga eksperimen container pada bab berikutnya dapat dilakukan pada host yang sama. Versi Git, OpenSSL, dan cURL juga tercatat, sehingga hasil pengujian dapat direproduksi dan perbedaan perilaku antarversi dapat ditelusuri.

Hasil `SecurityOptions` menunjukkan AppArmor, seccomp, dan cgroup namespace aktif. Informasi ini hanya membuktikan bahwa mekanisme tersebut tersedia pada host/daemon; hasil tersebut bukan bukti bahwa setiap container telah diperkeras. Hardening tetap harus diverifikasi per container melalui pengguna non-root, capability yang dihapus, filesystem read-only, batas resource, segmentasi jaringan, dan profil keamanan yang benar-benar diterapkan.

Pengujian isolasi web root membuktikan bahwa cakupan bind mount menentukan batas paparan. Ketika hanya `app/` yang dipasang sebagai document root, berkas pada `keys/` tidak dapat diakses meskipun berada pada direktori induk yang sama. Mount read-only juga mencegah container mengubah berkas host. Namun, pengujian ini masih memiliki keterbatasan: container nginx dijalankan dengan port `8081:80` sehingga terikat ke seluruh antarmuka host, bukan hanya loopback. Untuk praktikum lanjutan, pemetaan port sebaiknya dibatasi ke `127.0.0.1:8081:80` agar tidak dapat diakses dari jaringan lain. Berkas `secret.txt` yang digunakan juga bersifat sintetis dan tidak boleh diganti dengan kredensial nyata.

Permission direktori menunjukkan bahwa nilai default `775` memberikan hak tulis kepada grup. Untuk direktori evidence seperti `reports/` dan `sbom/`, kondisi ini mungkin diperlukan saat kolaborasi, tetapi tetap harus ditinjau. Untuk `keys/`, penerapan `700` adalah pilihan yang lebih tepat karena mengurangi permukaan akses tanpa mengganggu fungsi laboratorium.

---

## 1.6 Evaluasi dan Latihan Mandiri

**1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?**

DevSecOps adalah perubahan sosio-teknis yang mencakup manusia, proses, dan teknologi. Menambahkan SAST, SCA, atau DAST ke pipeline tanpa kebijakan triage, kepemilikan temuan, dan batas waktu remediasi hanya menghasilkan sinyal yang menumpuk. Scanner mendeteksi gejala, bukan memutuskan risiko. Keputusan memerlukan konteks seperti keterpaparan, nilai aset, exploitability, dan kontrol kompensasi. Tanpa mekanisme waiver yang terdokumentasi, gate yang terlalu ketat akan mendorong tim melewati pipeline, sedangkan gate yang terlalu longgar menciptakan rasa aman yang palsu. Karena itu, scanner adalah instrumen; DevSecOps adalah cara organisasi menetapkan kebijakan, membagi tanggung jawab, dan membuktikan bahwa kontrol benar-benar berjalan.

**2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?**

Klaim kontrol bersifat deklaratif, misalnya pernyataan bahwa direktori sensitif telah diisolasi. Evidence yang terverifikasi bersifat objektif dan dapat diuji ulang: log perintah, status HTTP hasil pengujian, konfigurasi efektif, hash artefak, SBOM, laporan SARIF, serta hasil evaluasi kebijakan. Evidence yang baik dapat ditelusuri ke commit, pipeline run, image digest, waktu, versi tool, dan konfigurasi rule. Screenshot berguna untuk laporan, tetapi tidak cukup sebagai satu-satunya sumber kebenaran karena sulit diproses ulang. Pada praktikum ini, bukti isolasi web root adalah pasangan hasil `curl` 200 untuk halaman publik dan 404 untuk berkas rahasia, bukan sekadar pernyataan bahwa konfigurasi sudah aman.

**3. Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan?**

Shared responsibility membagi akuntabilitas sesuai lapisan kontrol. Pengembang memiliki risiko pada kode dan dependensi yang ditulis; platform/operasi memiliki risiko pada infrastruktur, runtime container, dan konfigurasi host; tim keamanan memiliki risiko pada kebijakan, threat model, dan standar assurance. Yang dibagi adalah hasil akhir, bukan duplikasi tugas. Setiap temuan harus memiliki pemilik, jalur remediasi, dan tenggat yang disepakati. Tim keamanan berperan sebagai enabler yang menyediakan guardrail dan verifikasi, bukan sebagai gerbang manual di ujung proses. Dengan pembagian ini, temuan tidak berpindah-pindah tanpa penyelesaian dan risiko yang diterima organisasi tercatat secara eksplisit.

---

## 1.7 Kesimpulan

Praktikum Bab 1 berhasil menetapkan baseline laboratorium pada Debian 13 dengan Docker Engine 29.10.1, Compose v5.8.1, Git 2.47.3, OpenSSL 3.5.10, dan cURL 8.14.1. Struktur direktori `app`, `policy`, `reports`, `sbom`, dan `keys` tersedia, mekanisme keamanan host teridentifikasi, dan permission direktori sensitif telah ditinjau serta diperketat.

Pengujian isolasi web root membuktikan bahwa pemisahan direktori dan cakupan bind mount yang tepat mencegah paparan berkas rahasia. Namun, baseline ini juga menunjukkan bahwa akses Docker socket dan permission direktori tetap merupakan risiko yang perlu dikelola. Dengan baseline yang terdokumentasi dan evidence yang dapat direproduksi, eksperimen pada bab berikutnya dapat dijalankan secara lebih konsisten, aman, dan dapat dipertanggungjawabkan.

---

## 1.8 Referensi

1. Ferry Astika Saputra, “Bab 1 — Fondasi Teoretis dan Kerangka Kerja DevSecOps,” repository DevSecOps PENS, `bab-01.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-01.md
2. NIST SP 800-218, *Secure Software Development Framework (SSDF) Version 1.1*.
3. OWASP, *DevSecOps Guideline*.
4. OpenSSF, *SLSA — Supply-chain Levels for Software Artifacts*.
