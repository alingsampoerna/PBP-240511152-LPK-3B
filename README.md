
# LKP 3B - To-Do List React

## Identitas Mahasiswa
- Nama: Muhammad Athaya Lingga
- NIM: 240511152
- Kelas: TI24F
- Mata Kuliah: Pemrograman Berbasis Platform

## Deskripsi
Aplikasi To-Do List yang dikembangkan menggunakan React.
Aplikasi ini digunakan untuk menambahkan, menampilkan,
menandai tugas selesai, dan menghapus tugas.

Data tugas disimpan menggunakan LocalStorage sehingga
data tetap tersedia meskipun halaman browser di-refresh.

## Teknologi
- React
- JavaScript
- HTML
- CSS
- Vite
- LocalStorage

## Fitur
1. Menambahkan tugas.
2. Menampilkan daftar tugas.
3. Menandai tugas selesai.
4. Menghapus tugas.
5. Menyimpan data menggunakan LocalStorage.

## Konsep React yang Digunakan
- Komponen: TodoForm, TodoList, TodoItem, TodoStats.
- Props: Mengirim data dan fungsi antar komponen.
- useState: Mengelola data tugas.
- useEffect: Mengambil dan menyimpan data LocalStorage.

## Cara Menjalankan
1. Pastikan Node.js sudah terinstal.
2. Buka terminal pada folder lpk-3b.
3. Jalankan perintah:

   npm install

4. Jalankan aplikasi:

   npm run dev

5. Buka alamat yang muncul di terminal.

## Struktur Folder
src/
├── components/
│   ├── TodoForm.jsx
│   ├── TodoList.jsx
│   ├── TodoItem.jsx
│   └── TodoStats.jsx
├── App.jsx
├── App.css
├── index.css
└── main.jsx

## Kesimpulan
Melalui praktikum ini, saya mempelajari dasar penggunaan
React, pembuatan komponen, penggunaan Props, useState,
useEffect, serta penyimpanan data menggunakan LocalStorage.
