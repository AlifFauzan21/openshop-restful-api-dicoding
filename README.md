# 🛒 OpenShop RESTful API

> Proyek akhir kelas **"Belajar Back-End Pemula dengan Python"** di [Dicoding Indonesia](https://www.dicoding.com/)  
> Lulus dengan nilai sempurna ⭐⭐⭐⭐⭐ **(Bintang 5 / Advanced)**

---

## 📖 Deskripsi

**OpenShop** adalah layanan RESTful API untuk mengelola data produk pada platform e-commerce, dibangun menggunakan **Django** dan **Django REST Framework (DRF)**.

> **Catatan:** Source code utuh beserta environment-nya dibungkus dalam arsip `Submission_OpenShop_Alif_V4.zip` yang tersedia di repositori ini.

---

## ✨ Fitur

| Operasi | Deskripsi | Status |
|---------|-----------|--------|
| Create  | Tambah produk baru | ✅ |
| Read    | Tampilkan semua produk | ✅ |
| Update  | Perbarui data produk | ✅ |
| Delete  | Hapus produk | ✅ |
| Search  | Cari produk spesifik | ✅ |

---

## 🛠️ Tech Stack

| Komponen | Detail |
|----------|--------|
| **Language** | Python 3.10 |
| **Framework** | Django 4.2 |
| **REST Framework** | Django REST Framework 3.17.1 |
| **Environment** | Pipenv (`Pipfile` & `Pipfile.lock`) |

---

## 🚀 Cara Menjalankan

### Prasyarat
- Python 3.10+
- `pipenv` terinstal

### Langkah-langkah

**1. Unduh & ekstrak `Submission_OpenShop_Alif_V4.zip`**

**2. Masuk ke direktori proyek**
```bash
cd openshop
```

**3. Install dependencies & aktifkan virtual environment**
```bash
pipenv install
pipenv shell
```

**4. Jalankan migrasi database**
```bash
python manage.py migrate
```

**5. Jalankan development server**
```bash
python manage.py runserver
```

**6. API siap diakses di:**
```
http://localhost:8000/
```

---

<div align="center">
  <sub>Dikembangkan oleh <strong>Alif Fauzan</strong> · 2026</sub>
</div>
