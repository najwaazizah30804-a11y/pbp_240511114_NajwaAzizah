# LKP 4B - RESTful API Sederhana dengan Express

API CRUD sederhana menggunakan Express.js dengan data in-memory (array). Data akan kembali ke kondisi awal setiap server di-restart.

## Cara Menjalankan

1. Install dependency: `npm install`
2. Jalankan server: `npm run dev`
3. Server berjalan di http://localhost:3000

## Daftar Endpoint

| Method | Endpoint | Fungsi | Status Code |
|--------|----------|--------|-------------|
| GET | /api/items | Mengambil semua item | 200 |
| GET | /api/items/:id | Mengambil satu item berdasarkan id | 200, 404 |
| POST | /api/items | Menambah item baru | 201, 400 |
| PUT | /api/items/:id | Mengubah item berdasarkan id | 200, 404 |
| DELETE | /api/items/:id | Menghapus item berdasarkan id | 200, 404 |

## Contoh Request dan Respons

### GET /api/items

Respons (200):

```json
{
  "sukses": true,
  "data": [
    { "id": 1, "nama": "Laptop", "harga": 8000000 },
    { "id": 2, "nama": "Mouse", "harga": 150000 }
  ]
}
```

### GET /api/items/1

Respons (200):

```json
{ "sukses": true, "data": { "id": 1, "nama": "Laptop", "harga": 8000000 } }
```

Jika id tidak ditemukan (404):

```json
{ "sukses": false, "pesan": "Item tidak ditemukan" }
```

### POST /api/items

Body (JSON):

```json
{ "nama": "Keyboard", "harga": 300000 }
```

Respons (201):

```json
{ "sukses": true, "data": { "id": 3, "nama": "Keyboard", "harga": 300000 } }
```

Jika nama atau harga tidak diisi (400):

```json
{ "sukses": false, "pesan": "nama dan harga wajib diisi" }
```

### PUT /api/items/1

Body (JSON):

```json
{ "harga": 7500000 }
```

Respons (200):

```json
{ "sukses": true, "data": { "id": 1, "nama": "Laptop", "harga": 7500000 } }
```

### DELETE /api/items/2

Respons (200):

```json
{ "sukses": true, "pesan": "Item berhasil dihapus" }
```

## Pengujian

Pengujian dilakukan menggunakan Postman. Screenshot setiap request disertakan pada pengumpulan tugas.
