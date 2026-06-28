# NestJS Products API

## Deskripsi
Project ini merupakan tugas Praktikum Pemrograman Web menggunakan framework NestJS. API yang dibuat berfungsi untuk mengelola data produk (Products API) dengan operasi CRUD serta endpoint tambahan untuk filter kategori dan produk yang tersedia.

## Teknologi
- NestJS
- TypeScript
- Node.js

## Cara Menjalankan Project

Install dependency:

```bash
npm install
```

Menjalankan server:

```bash
npm run start:dev
```

Server akan berjalan pada:

```
http://localhost:3000
```

## Endpoint API

| Method | Endpoint | Deskripsi |
|--------|----------|-----------|
| GET | /products | Menampilkan semua produk |
| GET | /products/:id | Menampilkan produk berdasarkan ID |
| POST | /products | Menambahkan produk baru |
| PUT | /products/:id | Mengubah data produk |
| DELETE | /products/:id | Menghapus produk |
| GET | /products/available | Menampilkan produk yang tersedia |
| GET | /products/category/:category | Filter produk berdasarkan kategori |

## Author

**Nama:** Daffa Sabiq Hibban

**NIM:** 24.11.6087

**Mata Kuliah:** Pemrograman Web
