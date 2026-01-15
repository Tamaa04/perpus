# 📚 Sistem Informasi Perpustakaan  
**Tugas Praktikum Pemrograman Web – Kelompok Ganjil**

---

## 👥 Identitas Kelompok
**Kelompok Ganjil**

| No | Nama                  | NIM        |
|----|-----------------------|------------|
| 1  | Syafril Fatur Rahman  | 2402310183 |
| 2  | Nur Aluya Jamil       | 2402310137 |
| 3  | Putra Pratama         | 2402310139 |

---

## 📝 Latar Belakang
Perpustakaan membutuhkan sistem yang mampu mengelola data buku dan proses peminjaman secara terstruktur dan efisien.  
Oleh karena itu, dibuatlah **Sistem Informasi Perpustakaan berbasis Laravel** untuk membantu proses pengelolaan data buku serta aktivitas peminjaman oleh pengguna.

Aplikasi ini dirancang dengan dua peran utama, yaitu **Admin** dan **User**, yang masing-masing memiliki hak akses berbeda sesuai fungsinya.

---

## 🎯 Tujuan Aplikasi
- Mengelola data buku perpustakaan secara terpusat
- Mempermudah proses peminjaman buku
- Membedakan hak akses antara Admin dan User
- Menyediakan dashboard informasi yang informatif dan mudah dipahami

---

## 👤 Hak Akses & Fitur

### 🔑 Admin
- Login & Logout
- Mengelola data buku (Create, Read, Update, Delete)
- Melihat dashboard admin
- Melihat seluruh data peminjaman buku
- Melihat status peminjaman (BORROWED / RETURNED)

### 👤 User
- Login & Logout
- Melihat daftar buku
- Melakukan peminjaman buku
- Melihat dashboard user
- Melihat riwayat peminjaman pribadi

---

## 🧩 Fitur Utama Sistem
- CRUD Data Buku
- Sistem Peminjaman Buku
- Validasi Form Input
- Relasi Database Antar Tabel
- Dashboard Admin dan User
- Tampilan data dalam bentuk tabel yang rapi

---

## 🗄️ Struktur Database
Aplikasi ini menggunakan beberapa tabel utama, yaitu:
- `users`
- `bukus`
- `peminjamans`

### Relasi Antar Tabel:
- **User** memiliki banyak **Peminjaman**
- **Buku** memiliki banyak **Peminjaman**
- **Peminjaman** berelasi dengan **User** dan **Buku**

---

## ⚙️ Cara Menjalankan Aplikasi

1. Masuk ke direktori project
2. Install dependency Laravel:
   ```bash
   composer install