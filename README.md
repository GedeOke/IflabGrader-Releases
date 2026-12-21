<p align="center">
  <img src="assets/logo.png" alt="MIRA Logo" width="110" />
</p>

# MIRA â€” Moodle IFLab Review Assistant

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-0078D6?style=flat-square)](https://github.com/GedeOke/IflabGrader-Releases/releases)
[![Release](https://img.shields.io/badge/Release-v2.3.0-5B142A?style=flat-square)](https://github.com/GedeOke/IflabGrader-Releases/releases/tag/v2.3.0)

**MIRA** (*Moodle IFLab Review Assistant*, `Mira.exe`) adalah CLI untuk automasi penilaian praktikum Gunadarma IFLab (`praktikum-iflab.gunadarma.ac.id`) dan sinkronisasi nilai Google Sheets / Drive `.xlsx`, ditenagai Pure CLI AI lokal (**Antigravity CLI `agy`** atau **OpenAI Codex CLI `codex`**).

> **Pengguna baru?** Ikuti panduan setup lengkap Bahasa Indonesia di [SETUP.md](SETUP.md).
> **Lisensi:** Aplikasi ini dilindungi aktivasi License Key (`IFLAB....`). Hubungi **Gede Oke** untuk mendapatkan kunci akses sebelum menjalankan `Mira.exe`.

---

## Ringkasan Fitur

- **Pipeline 1-Klik (`auto`)**: Scan Moodle + Spreadsheet -> Fetch PDF submission & capture PJ -> Nilai otomatis paralel via `agy` / `codex` CLI -> Review & validasi -> Executive Summary -> Koreksi cepat manual -> Push Dry-Run & Apply.
- **Multi-AI Pure CLI (`Antigravity` & `Codex`)**: Pindah AI provider kapan saja lewat menu **Workspace > Ganti AI Provider** atau di `appsettings.json`.
- **Standar Rubrik Resmi IFLab**: Membedakan `Activity` (`*_K`) vs `Laporan Akhir` (`*_LA`, 4 bagian Panduan LA + deteksi plagiat lintas hari + anti false-positive).
- **Dual Spreadsheet Adapter**: Mendukung native Google Sheets dan `.xlsx` di Google Drive, otomatis menambahkan Note/Comment untuk nilai `0` dan `1`, serta auto re-login Google OAuth jika token expire.
- **Mode Backup Asisten (`backup`)**: Bantu menilai kelas asisten lain pada pertemuan tertentu tanpa mengubah `appsettings.json`.
- **Notifikasi Update Otomatis**: Cek rilis terbaru saat startup dan tampilkan banner update di bawah logo.

---

## Quick Start

1. Download `Mira-v2.3.0-win-x64.zip` dari [Releases](https://github.com/GedeOke/IflabGrader-Releases/releases/latest).
2. Ekstrak ke folder khusus (misalnya `D:\IFLAB\IflabGrader\`), salin `appsettings.example.json` menjadi `appsettings.json`, lalu lengkapi kredensial Moodle, Google OAuth JSON (`secrets\google-oauth-client.json`), `Assistant.Name`, dan link `Spreadsheets`.
3. Jalankan `Mira.exe` dan paste **License Key** (`IFLAB....`) saat diminta pada aktivasi pertama (otomatis tersimpan ke `appsettings.json`).

Lihat langkah detail dan troubleshooting di [SETUP.md](SETUP.md).

