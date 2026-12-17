# Handover Praktikum Cloud Computing - Paket B
**Enterprise Document & Collaboration Hub**

## Sesi 1 - Infrastruktur Jaringan & Tailscale SDN
- **Hostname Server:** doc-hub-server
- **IP Statis LAN (enp0s8):** 192.168.56.101/24
- **IP Tailscale Server:** 100.117.96.64
- **IP Tailscale Klien WFH (laptop-0bvadg2u):** 100.111.5.117
- **Link Authorize / Admin Tailscale:** https://login.tailscale.com/admin/machines

## Sesi 2 & 3 - Layanan Nextcloud & Portal Dokumen Kantor
- **Link Website Portal (Tailscale WFH):** http://100.117.96.64:8081
- **Link Website Portal (LAN Kantor):** http://192.168.56.101:8081
- **Link Website Nextcloud (Tailscale WFH):** http://100.117.96.64:8080
- **Link Website Nextcloud (LAN Kantor):** http://192.168.56.101:8080
- **Docker Image & Port Aplikasi:**
  - `nextcloud:latest` (Container: `nextcloud`, Port: `8080:80`)
  - `portal-kantor:v1` (Container: `portal-kantor`, Port: `8081:80`)
- **Daftar Akun & Grup Divisi Nextcloud (Kuota 1 GB):**
  - **Admin:** `admin` / `Admin@2026!`
  - **Grup divisi_it:** `staff1` / `Staff@2026!`
  - **Grup HR:** `hr` / `StafHr@2026!`
  - **Grup Keuangan:** `keuangan` / `Keuangan@2026!`
- **Hasil Audit Kolaborasi & Persistensi:**
  - Folder `Dokumen_Divisi_IT` dibagikan ke grup `divisi_it` (izin edit aktif).
  - Berkas `224413.png` dari akun `hr` dibagikan ke `keuangan` dengan izin *read-only* (Hanya lihat) terverifikasi.
  - Uji `docker restart nextcloud portal-kantor` berhasil dengan seluruh data dan hak akses tetap persisten.

## Sesi 2 - Cloud Storage (Nextcloud) & Portal Aplikasi
- **Link Website Nextcloud (Tailscale WFH):** http://100.117.96.64:8080
- **Link Website Nextcloud (LAN Kantor):** http://192.168.56.101:8080
- **Akun Admin & Staf Divisi Nextcloud (Kuota 1 GB):**
  - **Admin:** `admin` / `Admin@2026!`
  - **Divisi IT (`divisi_it`):** `staff1` / `Staff@2026!`
  - **Divisi HR (`HR`):** `hr` / `StafHr@2026!`
  - **Divisi Keuangan (`Keuangan`):** `keuangan` / `Keuangan@2026!`
- **Nama Docker Image Portal:** `portal-kantor:v1`
- **Port Aplikasi:**
  - Nextcloud: `8080` (`8080:80`)
  - Portal Kantor: `8081` (`8081:80`)
