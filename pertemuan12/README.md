# Laporan Praktikum PBO — Pertemuan 12

| Identitas | Keterangan |
|---|---|
| Nama | Nabil |
| NPM | 4525210052 |
| Kelas | A |
| Mata kuliah | Pemrograman Berbasis Objek |
| Topik | Prinsip SOLID dan Design Pattern Dasar |

## Tujuan praktikum

Pada pertemuan ini saya mempelajari pemisahan tanggung jawab program melalui prinsip SOLID dan dua pola desain, yaitu *Strategy Pattern* dan *Repository Pattern*.

## 1. Strategy Pattern untuk aturan denda

`AturanDenda` menjadi kontrak yang mendefinisikan cara menghitung denda. Setiap jenis anggota mempunyai implementasi tersendiri: mahasiswa, dosen, bebas, dan alumni. Dengan cara ini, aturan tarif tidak perlu ditumpuk dalam satu percabangan panjang.

`AturanDendaFactory` bertugas memilih implementasi berdasarkan jenis anggota. Pemanggil cukup meminta aturan melalui factory tanpa harus membuat objek implementasi secara langsung.

![Kode factory Java](output/nabil-editor-factory-java.png)

## 2. Repository Pattern

`BookRepository` mendefinisikan operasi penyimpanan yang dibutuhkan aplikasi. `InMemoryBookRepository` menyediakan implementasi yang menyimpan objek buku di dalam struktur data memori. Pemisahan interface dan implementasi membuat layanan tidak terikat pada satu cara penyimpanan.

## 3. Implementasi PHP

Versi PHP memiliki kelas aturan denda dan factory dengan tujuan yang sama. Namespace digunakan untuk mengelompokkan komponen, sedangkan setiap kelas berada pada file terpisah.

![Kode factory PHP](output/nabil-editor-factory-php.png)

## 4. Validasi

Seluruh file Java pada folder `After/java` berhasil dikompilasi dengan JDK 21 setelah menambahkan folder sumber model dari proyek Java utama sebagai `sourcepath`. Seluruh file PHP pada folder `After/php` lolos pemeriksaan sintaks `php -l`.

![Catatan validasi kompilasi dan sintaks](output/nabil-validation.png)

Pengujian unit berbasis JUnit/PHPUnit belum dijalankan pada lingkungan ini karena Maven dan Composer tidak tersedia.

## 5. Kesimpulan

Strategy Pattern memisahkan variasi algoritma perhitungan denda, sedangkan Repository Pattern memisahkan kebutuhan akses data dari implementasi penyimpanannya. Keduanya membantu kode lebih mudah dikembangkan dan diuji.


