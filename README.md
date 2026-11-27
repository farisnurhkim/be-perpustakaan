# 📚 Sistem Perpustakaan Peminjaman Buku (Next.js + Express.js)

Aplikasi web untuk mengelola sistem perpustakaan, mencakup fitur peminjaman dan pengembalian buku, manajemen data anggota, dan pengelolaan katalog buku.

---

## 🧭 Deskripsi Proyek

Proyek ini terdiri dari dua bagian utama:
- **Frontend:** Dibangun menggunakan [Next.js](https://nextjs.org/) untuk tampilan antarmuka pengguna — lihat repository [fe-perpustakaan](https://github.com/farisnurhkim/fe-perpustakaan).
- **Backend:** Menggunakan [Express.js](https://expressjs.com/) sebagai REST API untuk mengelola data buku, anggota, dan transaksi — repository saat ini ([be-perpustakaan](https://github.com/farisnurhkim/be-perpustakaan)).

Tujuannya adalah untuk mempermudah pengelolaan sistem perpustakaan secara digital, baik untuk pustakawan maupun pengguna.

---

## 🔗 Repository Terkait

- **Frontend (Next.js):** https://github.com/farisnurhkim/fe-perpustakaan
- **Backend (Express.js):** https://github.com/farisnurhkim/be-perpustakaan (repository ini)

---

## 🧩 Fitur Utama

- 🔑 Login & Register pengguna
- 📚 Manajemen buku (tambah, ubah, hapus)
- 👥 Manajemen data anggota
- 🔄 Fitur peminjaman & pengembalian buku
- 🕒 Riwayat transaksi
- 📊 Dashboard admin untuk pemantauan aktivitas
---

## 🛠️ Cara Instalasi

Pastikan kamu sudah menginstal [Node.js](https://nodejs.org/) versi terbaru.

Lalu jalankan perintah berikut di terminal:

```bash
# 1. Clone repository
git clone https://github.com/farisnurhkim/be-perpustakaan.git

# 2. Masuk ke folder proyek
cd be-perpustakaan

# 3. Install dependencies
npm install

# 4. Running program
npm run dev
```