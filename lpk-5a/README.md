# LKP 5A - Aplikasi JavaFX "Halo, JavaFX!"

| | |
|---|---|
| **Nama** | Najwa Azizah |
| **NIM** | 240511114 |
| **Kelas** | TI24D |
| **Mata Kuliah** | Pemrograman Berbasis Platform |
| **Program Studi** | S1 Teknik Informatika, Universitas Muhammadiyah Cirebon |
| **Pertemuan** | 9 - Konsep Event-Driven Programming & JavaFX |

## Deskripsi

Aplikasi desktop GUI JavaFX sederhana (**"Halo, JavaFX!"**) menggunakan Maven dan Java 21 yang menerapkan konsep *Event-Driven Programming* (EDP), struktur *Stage–Scene–Node*, *layout* `VBox`, *event handler* berbasis *lambda*, serta validasi input form sapaan.

## Teknologi

- Java Development Kit (JDK) 21
- Apache Maven 3.9.9
- OpenJFX / JavaFX Controls 21
- `javafx-maven-plugin` 0.0.8

## Struktur Project

```text
lpk-5a/
├── .gitignore
├── pom.xml
├── README.md
├── Laporan_Pertemuan_9_Najwa_Azizah_240511114.pdf
├── screenshots/
│   ├── skenario-1-validasi-kosong.jpg
│   └── skenario-2-input-valid.jpg
└── src/
    └── main/
        └── java/
            └── com/
                └── umc/
                    └── MainApp.java
```

## Cara Menjalankan

```bash
mvn clean javafx:run
```

## Hasil Pengujian

1. **Skenario 1 (Validasi Input Kosong):** Input dikosongkan lalu klik `Sapa!` -> tampil pesan merah `Nama tidak boleh kosong!`.
2. **Skenario 2 (Input Valid):** Input diisi `Najwa` lalu klik `Sapa!` -> tampil pesan biru `Halo, Najwa! Selamat datang di JavaFX.`.
