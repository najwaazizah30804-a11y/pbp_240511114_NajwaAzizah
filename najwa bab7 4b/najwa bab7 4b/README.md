# LKP 4B - Integrasi API dengan MongoDB Atlas

| | |
|---|---|
| **Nama** | Najwa Azizah |
| **Mata Kuliah** | Pemrograman Berbasis Platform |
| **Program Studi** | S1 Teknik Informatika, Universitas Muhammadiyah Cirebon |
| **Pertemuan** | 7 - Integrasi Database (MongoDB) |

## Deskripsi

REST API CRUD untuk data **Item** (nama, harga, kategori) yang dibuat dengan Express.js dan terhubung ke database cloud **MongoDB Atlas** menggunakan Mongoose. Data tersimpan permanen di database, sehingga tetap ada walaupun server di-restart.

## Teknologi

- Node.js
- Express.js
- Mongoose
- MongoDB Atlas
- dotenv
- nodemon (development)
- Postman (pengujian API)

## Struktur Project

```text
lpk-4b/
├── .env                 (tidak di-commit)
├── .gitignore
├── package.json
├── server.js            Koneksi MongoDB dan menjalankan server
├── models/
│   └── Item.js          Schema dan model Item
├── routes/
│   └── items.js         Endpoint CRUD
└── screenshots/         Bukti pengujian
```

## Cara Menjalankan

1. Clone atau buka folder project, lalu install dependensi:
   ```bash
   npm install
   ```
2. Buat file `.env` di folder utama:
   ```text
   MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/pbp_db
   PORT=3000
   ```
3. Jalankan server:
   ```bash
   npm run dev
   ```
4. Jika berhasil, terminal menampilkan:
   ```text
   ✅ MongoDB terhubung
   🚀 Server: http://localhost:3000
   ```

## Schema Item

| Field | Tipe | Aturan |
|---|---|---|
| `nama` | String | Wajib diisi ("Nama wajib diisi") |
| `harga` | Number | Wajib diisi, minimal 0 ("Harga tidak boleh negatif") |
| `kategori` | String | Default `"umum"` |
| `createdAt`, `updatedAt` | Date | Otomatis (`timestamps: true`) |

## Endpoint

Base URL: `http://localhost:3000/api/items`

| Method | URL | Fungsi | Status Sukses |
|---|---|---|---|
| GET | `/api/items` | Ambil semua item | 200 |
| GET | `/api/items/:id` | Ambil satu item berdasarkan id | 200 |
| POST | `/api/items` | Tambah item baru | 201 |
| PUT | `/api/items/:id` | Ubah item | 200 |
| DELETE | `/api/items/:id` | Hapus item | 200 |

Contoh body untuk POST:

```json
{
  "nama": "Laptop",
  "harga": 8000000,
  "kategori": "elektronik"
}
```

## Error Handling

Setiap route memakai `try-catch` dengan status code yang sesuai:

| Status | Kondisi |
|---|---|
| 400 | Validasi schema gagal atau ID tidak valid |
| 404 | Data tidak ditemukan |
| 500 | Error server |

## Screenshot Pengujian

### 1. Koneksi MongoDB
![Koneksi MongoDB](screenshots/01-koneksi.png)

### 2. Schema dan Model
![Schema dan Model](screenshots/02-item-model.png)

### 3. POST - Tambah item
![POST](screenshots/03-post.png)

### 4. GET - Ambil semua item
![GET all](screenshots/04-get-all.png)

### 5. GET - Ambil item berdasarkan id
![GET by id](screenshots/05-get-by-id.png)

### 6. PUT - Ubah item
![PUT](screenshots/06-put.png)

### 7. DELETE - Hapus item
![DELETE](screenshots/07-delete.png)

### 8. Error handling - Validasi gagal (400)
![Error 400](screenshots/08-error-400.png)

### 9. Error handling - Data tidak ditemukan (404)
![Error 404](screenshots/09-error-404.png)

### 10. MongoDB Atlas - Collection `items`
![MongoDB Atlas](screenshots/10-atlas.png)

## Catatan

- File `.env` berisi kredensial database dan **tidak** di-commit (sudah masuk `.gitignore`).
- Data tersimpan permanen: setelah server di-restart, `GET /api/items` tetap menampilkan data yang sama.
