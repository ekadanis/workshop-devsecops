<h1 align="center">Laporan Praktikum DevSecOps</h1>

<p align="center">
  <strong>Politeknik Elektronika Negeri Surabaya (PENS)</strong><br>
  D4 Lanjut Jenjang Teknik Informatika<br>
  Disusun oleh: Eka Danis Saputri (NRP. 3123600036)
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Fluent_Bit-4053D6?style=for-the-badge&logo=fluentbit&logoColor=white" alt="Fluent Bit">
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana">
  <img src="https://img.shields.io/badge/Trivy-1B365D?style=for-the-badge&logo=trivy&logoColor=white" alt="Trivy">
  <img src="https://img.shields.io/badge/Keycloak-ECEFF1?style=for-the-badge&logo=keycloak&logoColor=000000" alt="Keycloak">
</p>

---

## Daftar Laporan

| No. | Materi | Dokumentasi |
| ---: | --- | --- |
| 1 | Fondasi Teoretis dan Kerangka Kerja DevSecOps | [Buka Laporan](laporan/bab-01-fondasi-teoretis-devsecops.md) |
| 2 | Konsep Container dan Instalasi Docker | [Buka Laporan](laporan/bab-02-konsep-container-instalasi-docker.md) |
| 3 | Docker Network, Volume, Bind Mount, tmpfs, dan Compose | [Buka Laporan](laporan/bab-03-docker-network-volume-compose.md) |
| 4 | Nginx, Apache, Flask, dan TLS dengan Docker Compose | [Buka Laporan](laporan/bab-04-nginx-apache-tls-docker-compose.md) |
| 5 | PostgreSQL, pgAdmin, Volume, Backup, dan Restore | [Buka Laporan](laporan/bab-05-postgresql-pgadmin-volume-backup-restore.md) |
| 6 | Centralized Logging dengan Fluent Bit dan PostgreSQL | [Buka Laporan](laporan/bab-06-centralized-logging-fluent-bit-postgresql.md) |
| 7 | Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana | [Buka Laporan](laporan/bab-07-monitoring-prometheus-cadvisor-node-exporter-grafana.md) |
| 8 | Hardening Container, Secrets, Trivy, dan Private Registry | [Buka Laporan](laporan/bab-08-hardening-container-secrets-trivy-private-registry.md) |
| 9 | IAM, OIDC, PKCE, dan RBAC dengan Keycloak | [Buka Laporan](laporan/bab-09-iam-oidc-pkce-rbac-keycloak.md) |

---

## Struktur Repositori

```text
.
├── README.md
├── laporan/
│   ├── bab-01-fondasi-teoretis-devsecops.md
│   ├── bab-02-konsep-container-instalasi-docker.md
│   ├── bab-03-docker-network-volume-compose.md
│   ├── bab-04-nginx-apache-tls-docker-compose.md
│   ├── bab-05-postgresql-pgadmin-volume-backup-restore.md
│   ├── bab-06-centralized-logging-fluent-bit-postgresql.md
│   ├── bab-07-monitoring-prometheus-cadvisor-node-exporter-grafana.md
│   ├── bab-08-hardening-container-secrets-trivy-private-registry.md
│   └── bab-09-iam-oidc-pkce-rbac-keycloak.md
└── assets/
    ├── bab-01/ ... bab-09/
```

Setiap laporan memuat langkah praktikum, perintah yang dijalankan, screenshot bukti eksekusi, hasil verifikasi, analisis masalah dan risiko, rekomendasi production-like, evaluasi, serta referensi. Screenshot disimpan pada `assets/bab-XX/`.

---

## Lingkungan Praktikum

| Komponen | Versi / Keterangan |
| --- | --- |
| Sistem operasi | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.12.111+deb13-amd64 |
| Arsitektur | x86_64 |
| Docker Engine | 29.10.1 |
| Docker Compose | v5.8.1 |
| Git | 2.47.3 |
| OpenSSL | 3.5.10 |
| cURL | 8.14.1 |

Beberapa praktikum menyesuaikan port host karena adanya stack lain pada mesin yang sama. Penyesuaian tersebut dicatat di laporan masing-masing, antara lain:

- Bab 7: Prometheus `127.0.0.1:9091`, Grafana `127.0.0.1:3001`
- Bab 8: registry privat `127.0.0.1:5001`

Seluruh container laboratorium dijalankan pada loopback atau network internal. Database tidak dipublikasikan ke seluruh antarmuka host kecuali dinyatakan pada laporan.

---

## Catatan Keamanan

- Kredensial, password, token, dan secret yang muncul pada konfigurasi atau screenshot bersifat **sintetis untuk laboratorium** dan tidak digunakan pada lingkungan produksi.
- File `.env`, secret aktif, private key, dan arsip image tidak di-commit ke repositori.
- Laporan disusun berdasarkan eksekusi nyata pada lingkungan praktikum. Perbedaan dari materi atau cheatsheet, termasuk masalah yang ditemukan dan cara diagnosisnya, dicatat pada bagian analisis setiap bab.
- Screenshot hanya memuat bukti yang diperlukan; nilai secret disensor dan token tidak ditampilkan.

---

## Referensi Utama

1. Ferry Astika Saputra, repository DevSecOps PENS: https://github.com/ferryas-pens/devsecops
2. Dokumentasi resmi Docker, PostgreSQL, Fluent Bit, Prometheus, Grafana, Trivy, Nginx, Apache, dan Keycloak.
3. NIST SP 800-218 (SSDF), NIST SP 800-190, OWASP DevSecOps Guideline, dan OWASP Docker Security Cheat Sheet.
