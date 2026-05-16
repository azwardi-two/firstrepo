Berikut framework **Project Requirement Document (PRD)** yang bisa kamu pakai untuk membangun **Sistem Informasi Laboratorium berbasis Web** dengan:

* **Frontend:** HTML, CSS, JavaScript
* **Backend:** FastAPI (API)
* **Database:** MySQL

Saya buatkan **struktur lengkap + contoh isi**, supaya bisa langsung kamu jadikan template kerja 👇

---

# 📘 1. Executive Summary

**Tujuan:**
Aplikasi untuk mengelola pemeriksaan laboratorium pasien yang  datang


---

# 🎯 2. Objective (Tujuan Sistem)

* Mengurangi pencatatan manual
* Mempercepat proses input & hasil lab
* Menyediakan laporan real-time
* Integrasi data pasien & kunjungan

---

# 👥 3. Stakeholder & User

**Siapa saja yang pakai:**

* Admin
* Petugas Lab
* Dokter
* Kasir

**Hak akses (role-based):**

| Role   | Akses       |
| ------ | ----------- |
| Admin  | Full akses  |
| Lab    | Input hasil |
| Dokter | Lihat hasil |
| Kasir  | Transaksi   |

---

# 🧩 4. Scope Sistem

## In Scope

* Master data (Pasien, Dokter, Jenis Pemeriksaan)
* Transaksi pemeriksaan
* Paket pemeriksaan
* Input hasil lab
* Laporan

## Out Scope (opsional)

* Integrasi BPJS
* Mobile app

---

# ⚙️ 5. Functional Requirements (Fitur Utama)

## 5.1 Master Data

* Pasien
* Dokter
* Parameter Lab
* Paket Pemeriksaan

## 5.2 Transaksi

* Registrasi Kunjungan
* Pilih pemeriksaan (satuan / paket)
* Generate nomor lab

## 5.3 Pemeriksaan Lab

* Input hasil per parameter
* Validasi nilai normal

## 5.4 Pembayaran

* Hitung total biaya
* Support paket vs satuan

## 5.5 Laporan

* Hasil lab
* Rekap harian
* Riwayat pasien

---

# 🧱 6. Non-Functional Requirements

## Performance

* Response API < 2 detik

## Security

* JWT Authentication
* Role-based access

## Usability

* UI sederhana (mirip sistem kasir / admin)

## Scalability

* Siap pindah ke PostgreSQL / SQL Server

---

# 🗂️ 7. System Architecture

## Arsitektur:

```
Frontend (HTML/CSS/JS)
        ↓
REST API (FastAPI)
        ↓
MySQL Database
```

## Flow:

1. User input di UI
2. Request ke API
3. API proses + simpan DB
4. Response ke UI

---

# 🧬 8. Database Design (High Level)

## Tabel utama:

* pasien
* dokter
* kunjungan
* pemeriksaan
* paket
* paket_detail
* hasil_lab
* hasil_detail

---

## Contoh struktur:

### pasien

* id_pasien
* nama
* tgl_lahir
* jenis_kelamin

### kunjungan

* id_kunjungan
* id_pasien
* tanggal

### pemeriksaan

* id_periksa
* nama
* harga

### paket

* id_paket
* nama
* harga

### paket_detail

* id_paket
* id_periksa

---

# 🔌 9. API Design (FastAPI)

## Endpoint contoh:

### Pasien

* GET /pasien
* POST /pasien
* PUT /pasien/{id}

### Kunjungan

* POST /kunjungan
* GET /kunjungan/{id}

### Pemeriksaan

* GET /pemeriksaan

### Hasil Lab

* POST /hasil
* GET /hasil/{id_kunjungan}

---

# 🧾 10. Business Logic Penting

## 1. Paket vs Satuan

* Jika pilih paket → expand ke detail pemeriksaan
* Harga paket ≠ jumlah satuan

## 2. Hasil Lab

* Input per parameter
* Bandingkan dengan nilai normal

## 3. Status

* Draft
* Proses
* Selesai

---

# 🎨 11. UI/UX Structure

## Halaman utama:

* Dashboard
* Master Data
* Transaksi
* Pemeriksaan Lab
* Laporan

## Contoh halaman:

### Form Input Kunjungan

* Pilih pasien
* Pilih pemeriksaan
* Pilih paket

---

# 🔐 12. Security Design

* Login (JWT Token)
* Role-based menu
* Validasi input

---

# 🚀 13. Development Plan

## Phase 1 (MVP)

* Pasien
* Kunjungan
* Pemeriksaan
* Input hasil

## Phase 2

* Paket
* Pembayaran
* Laporan

## Phase 3

* Integrasi API eksternal

---

# 🧪 14. Testing Plan

* Unit test (API)
* Integration test
* User Acceptance Test (UAT)

---

# 📦 15. Deployment

* Backend: VPS / Docker
* DB: MySQL Server
* Frontend: Nginx / Hosting

---

# 🧩 BONUS (PENTING untuk kasus kamu)

Karena kamu sebelumnya sudah bahas:

✔ paket pemeriksaan
✔ modular design
✔ API + Access integration

👉 Saya sarankan tambahkan:

## Modul Khusus:

* Order Pemeriksaan (header)
* Order Detail (satuan + paket)
* Expand paket saat simpan (bukan saat query)

---

# 🔥 Next Step (Kalau mau lanjut)

Saya bisa bantu kamu lanjut ke:

1. **ERD lengkap (detail relasi tabel)**
2. **Struktur folder FastAPI (best practice)**
3. **Contoh coding API (production-ready)**
4. **UI template (HTML + JS)**
5. **Integrasi ke MS Access (sesuai pengalaman kamu)**

---

Kalau mau, bilang saja:
👉 *“lanjut ke ERD”* atau *“buatkan struktur project FastAPI”*

Saya bisa bantu sampai jadi sistem yang benar-benar bisa dipakai 👍
