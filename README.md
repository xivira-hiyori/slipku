# 💼 SlipKu — Kalkulator Take Home Pay (THP) Indonesia

**SlipKu** adalah aplikasi web progresif (*Progressive Web App / PWA*) ringan yang dirancang untuk membantu karyawan menghitung estimasi **Take Home Pay (Gaji Bersih)** bulanan secara mandiri, akurat, dan **100% menjaga privasi**. 

Seluruh perhitungan diproses secara lokal di perangkat pengguna (*client-side*) tanpa server, tanpa database, dan dapat digunakan secara **offline** setelah pertama kali dibuka.

🔗 **Akses Aplikasi:** `https://xivira-hiyori.github.io/slipku/`

---

## ✨ Fitur Utama

* **🔒 100% Privasi & Offline-First:** Data nominal gaji tidak pernah dikirim ke server mana pun. Mendukung penyimpanan lokal (*LocalStorage*) dengan tombol **Clear All** sekali ketuk untuk menghapus seluruh data.
* **📱 Siap Di-install di Android (PWA):** Dapat ditambahkan ke layar utama (*Add to Home Screen*) melalui Google Chrome Android dan berjalan layar penuh (*standalone*) layaknya aplikasi *native*.
* **⏱️ Perhitungan Lembur Akurat (PP No. 35 Tahun 2021):**
  * Menggunakan pembagi baku upah sejam: $\text{Gaji Pokok} / 173$.
  * Otomatis mengonversi pengali jam lembur **Hari Kerja Biasa** ($1,5\times$ jam pertama, $2\times$ jam berikutnya) maupun **Tanggal Merah / Hari Libur** ($2\times$ untuk 8 jam pertama, $3\times$ jam ke-9, $4\times$ jam ke-10 s.d. ke-12).
* **🏥 Potongan BPJS Karyawan (4%):** Menghitung otomatis potongan BPJS Kesehatan (1%), JHT (2%), dan JP (1%) dari Gaji Pokok.
* **🧾 PPh 21 Sesuai Standar Resmi DJP (PP No. 58 Tahun 2023 & PMK No. 168 Tahun 2023):**
  * **Masa Pajak Jan–Nov (Skema TER):** Mendukung lengkap seluruh 44 lapisan tarif untuk **TER Kategori A, B, dan C** (TK/0 hingga K/3), termasuk memperhitungkan komponen penambah bruto pajak dari premi asuransi perusahaan (4,54%: BPJS Kes 4%, JKK 0,24%, JKM 0,30%) agar hasilnya presisi dengan kalkulator resmi DJP.
  * **Masa Pajak Desember (Rekonsiliasi Tahunan Pasal 17):** Dilengkapi mode perhitungan akhir tahun dengan tarif progresif Pasal 17 UU HPP (5%–35%), pengurang Biaya Jabatan (5% maks. Rp6 juta/tahun), iuran JHT/JP tahunan, dan PTKP.
* **📋 Salin Ringkasan Slip:** Menyalin rincian perhitungan dalam format teks rapi untuk catatan pribadi.

---

## 📲 Cara Memasang di HP Android

1. Buka tautan **SlipKu** melalui browser **Google Chrome** di HP Android.
2. Ketuk ikon menu **titik tiga (`⋮`)** di pojok kanan atas browser.
3. Pilih **"Instal aplikasi"** (*Install app*) atau **"Tambahkan ke layar utama"** (*Add to Home screen*).
4. Ikon **SlipKu** akan muncul di layar utama HP Anda dan dapat digunakan kapan saja bahkan tanpa koneksi internet.

---

## 🗂️ Struktur Repositori

```text
slipku/
├── index.html      # Antarmuka aplikasi, logika payroll, dan matriks tarif PPh 21
├── manifest.json   # Konfigurasi Progressive Web App (ikon, tema, mode standalone)
├── sw.js           # Service Worker untuk dukungan akses offline (cache)
└── README.md       # Dokumentasi proyek
```
DASAR HUKUM & FORMULA YANG DIGUNAKAN

1. Upah Lembur
Peraturan Pemerintah (PP) No. 35 Tahun 2021 tentang Perjanjian Kerja Waktu Tertentu, Alih Daya, Waktu Kerja dan Waktu Istirahat, dan Pemutusan Hubungan Kerja.

2. PPh 21 Bulanan & Tahunan
PP No. 58 Tahun 2023 dan PMK No. 168 Tahun 2023 tentang Petunjuk Pelaksanaan Pemotongan Pajak atas Penghasilan Sehubungan dengan Pekerjaan, Jasa, atau Kegiatan Orang Pribadi.


CATATAN

Aplikasi ini dibuat sebagai alat bantu simulasi mandiri bagi karyawan. Perbedaan pembulatan satuan rupiah atau kebijakan tunjangan/batas atas (cap) BPJS spesifik di masing-masing perusahaan dapat memengaruhi selisih tipis pada slip gaji aktual.
