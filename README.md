

```markdown
# 🛒 OpenShop RESTful API

Ini adalah repositori untuk proyek akhir kelas **"Belajar Back-End Pemula dengan Python"** di [Dicoding Indonesia](https://www.dicoding.com/). Proyek ini berhasil diselesaikan dan lulus dengan nilai sempurna **(Bintang 5 / Advanced)** untuk seluruh kriteria pengujian. 🌟

## 🚀 Deskripsi Proyek
OpenShop adalah layanan RESTful API untuk mengelola entitas data produk pada platform e-commerce. API ini dibangun secara tangguh menggunakan **Django** dan **Django REST Framework (DRF)**.

Karena repositori ini difokuskan sebagai *showcase* hasil *submission* akhir, *source code* utuh beserta *environment*-nya dibungkus di dalam arsip `Submission_OpenShop_Alif_V4.zip`.

## ✨ Fitur Utama (Lulus Kriteria Penilaian)
Sistem API ini telah divalidasi oleh *reviewer* Dicoding dan terbukti mampu mengeksekusi operasi berikut dengan baik:
- [x] Menerima dan menyimpan data produk baru (Create).
- [x] Menampilkan seluruh daftar produk (Read).
- [x] Memperbarui detail data produk yang sudah ada (Update).
- [x] Menghapus data produk secara permanen (Delete).
- [x] Melakukan pencarian spesifik pada data produk (Search).

## 🛠️ Teknologi & Peralatan
- **Bahasa Pemrograman:** Python 3.10
- **Framework:** Django 4.2 & Django REST Framework 3.17.1
- **Manajemen Environment:** Pipenv (`Pipfile` & `Pipfile.lock` included)

## 📦 Panduan Menjalankan Proyek
Jika Anda ingin mengekstrak dan menguji coba API ini di mesin lokal, silakan ikuti langkah-langkah berikut:

1. Unduh berkas `Submission_OpenShop_Alif_V4.zip` dari repositori ini.
2. Ekstrak arsip tersebut ke dalam direktori lokal Anda.
3. Buka terminal/CMD, lalu arahkan (*change directory*) ke folder `openshop` hasil ekstraksi.
4. Pastikan perangkat Anda sudah terinstal `pipenv`, kemudian buat *virtual environment* dan pasang dependensinya:
```bash
   pipenv install
   pipenv shell

```

5. Terapkan migrasi skema basis data:

```bash
   python manage.py migrate

```

6. Jalankan peladen (*development server*):

```bash
   python manage.py runserver

```

7. API siap diakses melalui `http://localhost:8000/`.

---

*Dikembangkan oleh **Alif Fauzan** - 2026*

```



