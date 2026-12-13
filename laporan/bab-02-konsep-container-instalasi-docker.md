# BAB II: KONSEP CONTAINER DAN INSTALASI DOCKER

**Mata Kuliah:** Workshop DevOps
**Dosen Pengampu:** Dr. Ferry Astika Saputra, ST, M.Sc
**Disusun Oleh:**
- Eka Danis Saputri (NRP. 3123600036)
**Program Studi:** D4 Lanjut Jenjang Teknik Informatika
**Institusi:** Politeknik Elektronika Negeri Surabaya (2026)

---

## 2.1 Lingkungan Kerja

Praktikum Bab 2 dijalankan pada host Linux Debian 13 yang telah memiliki Docker Engine. Docker tidak diinstal ulang pada praktikum ini karena sudah tersedia dan berfungsi; langkah yang dilakukan adalah verifikasi versi, akses daemon, dan pengujian lifecycle container. Seluruh perintah dijalankan dari direktori `/home/danis/Documents/tugas/devsecops` dan tidak menggunakan `sudo` untuk perintah Docker.

| Komponen | Hasil identifikasi |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Hostname | minipc-danis |
| Pengguna eksekusi | `danis` (non-root, anggota grup `docker`) |
| Docker Engine | 29.10.1 (client dan server), API 1.57 |
| containerd | 2.4.2 |
| runc | 1.5.3 |
| docker-init | 0.19.0 |
| Docker Compose | v5.8.1 |

Pengguna `danis` berada pada grup `docker`. Kondisi ini memungkinkan perintah Docker dijalankan tanpa `sudo`, tetapi juga berarti pengguna tersebut memperoleh kewenangan setara root melalui Docker socket. Status keanggotaan grup dicatat sebagai bagian dari baseline keamanan, bukan sebagai bukti penerapan least privilege.

```bash
whoami && id -nG && hostname
```

<img src="../assets/bab-02/image1.png" alt="image1.png" width="800">

*Gambar 2.1 Identitas pengguna dan keanggotaan grup pada host praktikum.*

---

## 2.2 Langkah Kerja dan Hasil Implementasi

### 2.2.1 Verifikasi Instalasi Docker Engine

Verifikasi dilakukan untuk memastikan client dan daemon saling terhubung, serta mencatat versi runtime yang digunakan. Perintah `docker version` menampilkan Client dan Server Docker Engine Community 29.10.1 dengan API 1.57. Pada sisi server terlihat containerd 2.4.2, runc 1.5.3, dan docker-init 0.19.0. Docker Compose tersedia sebagai plugin dengan versi v5.8.1.

```bash
docker version
docker compose version
```

<img src="../assets/bab-02/image2.png" alt="image2.png" width="800">

*Gambar 2.2 Verifikasi Client, Server, containerd, runc, dan Docker Compose.*

### 2.2.2 Inisialisasi Direktori Kerja

Direktori kerja Bab 2 dibuat terpisah dari bab lain. Di dalamnya disiapkan subdirektori `custom-web` untuk konteks build image kustom. Pemisahan ini mencegah file build context bercampur dengan artefak bab sebelumnya.

```bash
mkdir -p docker-lab/bab-02/custom-web
cd docker-lab/bab-02/custom-web && pwd
ls -la
```

<img src="../assets/bab-02/image3.png" alt="image3.png" width="800">

*Gambar 2.3 Pembuatan dan verifikasi direktori kerja Bab 2.*

### 2.2.3 Menarik Image Nginx

Image `nginx:1.26` ditarik dari registry. Tag versi spesifik dipilih agar base image tidak berubah tanpa kendali. Perintah pull menampilkan status unduhan dan menegaskan bahwa image tersedia secara lokal.

```bash
docker pull nginx:1.26
```

<img src="../assets/bab-02/image4.png" alt="image4.png" width="800">

*Gambar 2.4 Pengunduhan image nginx:1.26.*

### 2.2.4 Menjalankan Container Nginx

Container dijalankan dalam mode detached dengan nama `web-public`, memetakan port host 8080 ke port 80 container. Hasil `docker ps` menunjukkan container berstatus `Up` dengan pemetaan `0.0.0.0:8080->80/tcp`, yang berarti port tersebut terbuka pada seluruh antarmuka host, bukan hanya loopback.

```bash
docker run -d --name web-public -p 8080:80 nginx:1.26
docker ps --filter name=web-public --format '{{.Names}} | {{.Image}} | {{.Status}} | {{.Ports}}'
```

<img src="../assets/bab-02/image5.png" alt="image5.png" width="800">

*Gambar 2.5 Container web-public berjalan dengan port 8080 dipublikasikan.*

### 2.2.5 Verifikasi Log dan Respons HTTP

Log container diperiksa untuk memastikan proses utama berjalan. Nginx mencatat konfigurasi dan memulai worker process. Pengujian berikutnya menggunakan `curl` ke `http://localhost:8080`; respons yang diterima adalah halaman HTML bawaan Nginx yang menandakan server web berfungsi.

```bash
docker logs --tail 12 web-public
curl -s http://localhost:8080 | head -n 12
```

<img src="../assets/bab-02/image6.png" alt="image6.png" width="800">

*Gambar 2.6 Log startup Nginx di dalam container.*

<img src="../assets/bab-02/image7.png" alt="image7.png" width="800">

*Gambar 2.7 Respons HTTP halaman bawaan Nginx melalui curl.*

### 2.2.6 Verifikasi melalui Browser

Halaman Nginx juga diakses melalui browser pada `http://localhost:8080`. Hasilnya adalah halaman "Welcome to nginx!" sehingga jalur host-port-container terbukti bekerja, bukan hanya dari sisi daemon.

```bash
# Akses http://localhost:8080 melalui browser
```

<img src="../assets/bab-02/image8.png" alt="image8.png" width="800">

*Gambar 2.8 Halaman Nginx diakses melalui browser pada port 8080.*

### 2.2.7 Eksplorasi Container Ubuntu

Untuk menunjukkan bahwa container dapat menjalankan distribusi berbeda dari host, dijalankan container `ubuntu:22.04` dan diperiksa isi `/etc/os-release`. Container menggunakan `--rm` sehingga otomatis dihapus setelah perintah selesai. Hasilnya menunjukkan Ubuntu 22.04.5 LTS pada arsitektur x86_64, meskipun host menjalankan Debian 13. Perbedaan ini mungkin karena container berbagi kernel host, bukan menjalankan kernel Ubuntu sendiri.

```bash
docker run --rm --name ubuntu-test ubuntu:22.04 bash -c 'cat /etc/os-release | head -n 3; uname -m'
```

<img src="../assets/bab-02/image9.png" alt="image9.png" width="800">

*Gambar 2.9 Container Ubuntu 22.04 dijalankan di atas kernel host.*

### 2.2.8 Membuat Custom Image

Custom image dibuat dari `nginx:1.26-alpine`. Dibuat `index.html` sederhana dan `Dockerfile` yang menyalin halaman tersebut ke document root Nginx. Instruksi `EXPOSE 80` hanya mendokumentasikan port aplikasi; instruksi tersebut tidak memublikasikan port ke host.

```bash
printf '<h1>Docker Lab PENS</h1>\n<p>Container berhasil berjalan.</p>\n' > index.html
cat > Dockerfile <<'EOF'
FROM nginx:1.26-alpine
LABEL maintainer="admin@pens.ac.id"
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
EOF
cat index.html
cat Dockerfile
```

<img src="../assets/bab-02/image10.png" alt="image10.png" width="800">

*Gambar 2.10 Isi index.html dan Dockerfile untuk custom image.*

Proses build dijalankan dengan konteks direktori `custom-web`. BuildKit memuat definisi Dockerfile, menggunakan base image `nginx:1.26-alpine` dari cache, lalu menambahkan satu layer baru untuk instruksi `COPY`. Image diberi nama `pens-web:1.0`.

```bash
docker build -t pens-web:1.0 docker-lab/bab-02/custom-web
```

<img src="../assets/bab-02/image11.png" alt="image11.png" width="800">

*Gambar 2.11 Proses build image pens-web:1.0.*

### 2.2.9 Menjalankan dan Menguji Custom Image

Image `pens-web:1.0` dijalankan sebagai container `pens-app` pada port host 9090. Pengujian dengan `curl` dan browser memastikan halaman kustom benar-benar disajikan, bukan halaman bawaan Nginx.

```bash
docker run -d --name pens-app -p 9090:80 pens-web:1.0
docker ps --filter name=pens-app --format '{{.Names}} | {{.Image}} | {{.Status}} | {{.Ports}}'
curl -s http://localhost:9090
```

<img src="../assets/bab-02/image12.png" alt="image12.png" width="800">

*Gambar 2.12 Container pens-app berjalan pada port 9090.*

<img src="../assets/bab-02/image13.png" alt="image13.png" width="800">

*Gambar 2.13 Respons halaman kustom melalui curl.*

<img src="../assets/bab-02/image14.png" alt="image14.png" width="800">

*Gambar 2.14 Halaman kustom diakses melalui browser pada port 9090.*

### 2.2.10 Analisis Layer dan Perbedaan `EXPOSE` dengan `-p`

Jumlah layer diperiksa melalui `docker image inspect`. Base image `nginx:1.26-alpine` memiliki 8 layer, sedangkan `pens-web:1.0` memiliki 9 layer. Selisih satu layer berasal dari instruksi `COPY index.html`. Riwayat image menunjukkan instruksi `CMD`, `EXPOSE`, dan `COPY`; instruksi metadata tidak menambah data filesystem secara berarti.

```bash
docker pull nginx:1.26-alpine
docker image inspect nginx:1.26-alpine --format 'base layers = {{len .RootFS.Layers}}'
docker image inspect pens-web:1.0 --format 'custom layers = {{len .RootFS.Layers}}'
docker history --no-trunc --format '{{.CreatedBy}}' pens-web:1.0 | head -n 3
```

<img src="../assets/bab-02/image15.png" alt="image15.png" width="800">

*Gambar 2.15 Perbandingan jumlah layer base image dan custom image.*

Perbedaan `EXPOSE` dan `-p` dapat dijelaskan sebagai berikut. `EXPOSE 80` pada Dockerfile adalah metadata yang menyatakan bahwa aplikasi mendengarkan pada port 80 di dalam container; instruksi ini tidak membuat port dapat diakses dari host dan tidak mengubah firewall. Sebaliknya, `-p 8080:80` pada `docker run` melakukan port publishing: daemon menambahkan aturan NAT/iptables sehingga koneksi ke port 8080 host diteruskan ke port 80 container. Tanpa `-p`, container tetap dapat diakses dari container lain pada network yang sama, tetapi tidak dari host melalui port tersebut.

### 2.2.11 Cleanup

Setelah pengujian selesai, container `web-public` dan `pens-app` dihapus. Image tetap dipertahankan agar dapat digunakan kembali pada praktikum berikutnya. Penghapusan container juga menghapus writable layer, sehingga perubahan yang hanya disimpan di dalam container akan hilang.

```bash
docker rm -f web-public pens-app
docker ps -a --filter name=web-public --filter name=pens-app
```

<img src="../assets/bab-02/image16.png" alt="image16.png" width="800">

*Gambar 2.16 Penghapusan container uji dan verifikasi bahwa tidak ada container tersisa.*

---

## 2.3 Matriks Verifikasi

| Kriteria | Hasil | Bukti |
| --- | --- | --- |
| Docker Engine aktif dan `docker version` menampilkan Client serta Server | PASS | Gambar 2.2 |
| User non-root dapat menjalankan `docker ps` tanpa `sudo` | PASS | Gambar 2.1, 2.5 |
| Container Nginx dapat diakses melalui port host | PASS | Gambar 2.5, 2.7, 2.8 |
| Image `pens-web:1.0` berhasil dibangun dan dijalankan | PASS | Gambar 2.11, 2.12, 2.13, 2.14 |
| Perbedaan `EXPOSE` dan `-p` dapat dijelaskan | PASS | Bagian 2.2.10 |

---

## 2.4 Analisis Hasil

Docker Engine pada host ini sudah terpasang sehingga langkah instalasi dari repositori APT tidak diulang. Kondisi lingkungan berbeda dari modul yang menggunakan Ubuntu 22.04: host praktikum menjalankan Debian 13. Perbedaan distribusi tidak menghalangi praktikum karena Docker Engine bersifat lintas distribusi selama paket dan kernel yang digunakan kompatibel. Yang perlu dicatat adalah versi Docker 29.10.1 dan Compose 5.8.1, karena perilaku CLI dan BuildKit dapat berbeda antarversi. Apabila langkah instalasi harus direproduksi pada host baru, perintah pada modul perlu disesuaikan dengan distribusi dan repositori yang benar.

Container Nginx berhasil dijalankan dan diakses dari host. Namun, pemetaan `-p 8080:80` mengikat port ke `0.0.0.0`, sehingga layanan dapat dijangkau dari jaringan lain, bukan hanya dari mesin praktikum. Untuk prinsip least exposure, pemetaan sebaiknya dibatasi ke loopback, misalnya `-p 127.0.0.1:8080:80`, atau diakses melalui reverse proxy yang memang dirancang untuk publikasi. Pada lingkungan produksi, port publik harus melalui firewall dan TLS, bukan langsung dari container.

Pengguna `danis` berada pada grup `docker`. Ini memudahkan praktikum, tetapi secara keamanan setara dengan memberikan akses root: pengguna dapat menjalankan container privileged atau memasang direktori host ke container. Mitigasi yang lebih baik adalah rootless Docker, user namespace remapping, atau pembatasan ketat terhadap anggota grup. Untuk laboratorium satu pengguna, risiko ini dapat diterima dengan catatan host tidak dipakai bersama.

Custom image menunjukkan mekanisme layer yang efisien. Image `pens-web:1.0` tidak menyalin ulang seluruh base image; ia hanya menambahkan satu layer di atas 8 layer `nginx:1.26-alpine`. Namun, container Nginx tetap berjalan sebagai root di dalam container dan menggunakan filesystem writable. Untuk hardening, image dapat diubah agar berjalan sebagai pengguna non-root (misalnya varian unprivileged), filesystem read-only, capability dihapus, serta `no-new-privileges` diaktifkan. Tag `1.26` sudah lebih baik daripada `latest`, tetapi belum sekuat pinning digest.

Terakhir, data yang ditulis di dalam container bersifat sementara. Log Nginx dan perubahan pada writable layer hilang ketika container dihapus. Untuk layanan yang membutuhkan data persisten, volume atau bind mount harus digunakan, dan persistensi tersebut tetap bukan pengganti backup.

---

## 2.5 Evaluasi dan Latihan Mandiri

**1. Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?**

Tag `latest` adalah pointer yang dapat dipindahkan. Image yang ditarik hari ini dapat berbeda dari image yang ditarik minggu depan meskipun perintahnya sama. Akibatnya, build dan deployment tidak reproducible, dependensi dapat berubah, dan perilaku aplikasi antarlingkungan tidak konsisten. Untuk deployment, gunakan tag versi spesifik atau, lebih kuat lagi, digest image (`image@sha256:...`) yang bersifat immutable. Pinning harus tetap disertai proses pembaruan berkala agar patch keamanan tidak tertinggal.

**2. Jelaskan peran `containerd` dan `runc` dalam arsitektur Docker.**

`containerd` adalah high-level runtime daemon yang mengelola lifecycle container: menarik dan menyimpan image, menyiapkan snapshot filesystem, mengelola network dasar, serta memantau proses. `runc` adalah low-level runtime yang mengimplementasikan OCI Runtime Specification. `runc` berinteraksi langsung dengan kernel untuk membuat namespace, menerapkan cgroup, dan menjalankan proses container; setelah proses terbentuk, `runc` keluar. Docker daemon mendelegasikan pekerjaan ke containerd, dan containerd memanggil runc untuk setiap container.

**3. Apa konsekuensi keamanan dari memasukkan user ke group `docker`?**

Anggota grup `docker` dapat mengakses Docker socket, yang pada praktiknya setara dengan akses root tanpa password. Pengguna tersebut dapat menjalankan container privileged, memasang direktori host seperti `/` ke dalam container, atau mengubah konfigurasi daemon. Jika akun atau proses pengguna tersebut dikompromikan, penyerang dapat memperoleh kendali atas host. Karena itu, keanggotaan grup harus dibatasi, diaudit, dan bila memungkinkan diganti dengan rootless Docker atau mekanisme akses yang lebih terbatas.

**4. Bandingkan layer image `nginx:1.26-alpine` dan image custom yang dibuat.**

`nginx:1.26-alpine` memiliki 8 layer yang membentuk sistem dasar Alpine dan binary Nginx. Image `pens-web:1.0` memiliki 9 layer: 8 layer base yang sama (digunakan bersama melalui mekanisme copy-on-write) ditambah satu layer baru dari `COPY index.html`. Base layer tidak diduplikasi, sehingga penambahan halaman kustom hanya menambah sedikit data. Instruksi `EXPOSE` dan `CMD` tercatat pada metadata/riwayat image dan tidak menambah layer filesystem yang besar.

**5. Kapan sebaiknya memilih VM daripada container?**

VM lebih tepat ketika dibutuhkan isolasi keamanan yang lebih kuat, misalnya pada lingkungan multi-tenant yang tidak boleh berbagi kernel. VM juga diperlukan jika aplikasi membutuhkan sistem operasi atau kernel berbeda dari host, driver perangkat khusus, atau konfigurasi hardware tertentu. Untuk aplikasi legacy yang tidak dapat dipindahkan ke container, VM tetap menjadi pilihan. Sebaliknya, container lebih sesuai untuk layanan stateless, pengujian cepat, CI/CD, dan deployment dengan kepadatan tinggi.

---

## 2.6 Kesimpulan

Praktikum Bab 2 berhasil memverifikasi Docker Engine 29.10.1, containerd 2.4.2, runc 1.5.3, dan Docker Compose 5.8.1 pada host Debian 13. Container Nginx berhasil dijalankan, diakses melalui curl dan browser, serta diperiksa log-nya. Container Ubuntu 22.04 juga berhasil dijalankan sebagai demonstrasi isolasi userspace di atas kernel host.

Custom image `pens-web:1.0` berhasil dibangun dari `nginx:1.26-alpine` dan dijalankan pada port 9090. Analisis layer menunjukkan penambahan satu layer untuk halaman kustom, sedangkan `EXPOSE` hanya berfungsi sebagai metadata dan `-p` yang melakukan port publishing. Praktikum juga mengidentifikasi risiko operasional berupa publikasi port ke seluruh antarmuka, akses Docker socket melalui grup `docker`, dan container yang masih berjalan sebagai root. Risiko tersebut perlu dikelola sebelum laboratorium dibawa ke lingkungan production-like.

---

## 2.7 Referensi

1. Ferry Astika Saputra, “Bab 2 — Konsep Container dan Instalasi Docker,” repository DevSecOps PENS, `bab-02.md`: https://github.com/ferryas-pens/devsecops/blob/main/bab-02.md
2. Docker Inc., *Docker Engine Overview* dan *Docker CLI Reference*.
3. Open Container Initiative, *OCI Image Specification* dan *OCI Runtime Specification*.
4. Linux Foundation, *Linux Namespaces* dan *cgroup v2 Documentation*.
