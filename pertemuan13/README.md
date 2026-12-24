# Laporan Praktikum PBO — Pertemuan 13

| Identitas | Keterangan |
|---|---|
| Nama | Nabil |
| NPM | 4525210052 |
| Kelas | A |
| Mata kuliah | Pemrograman Berbasis Objek |
| Topik | Menelusuri dan Memodifikasi Aplikasi Laravel |

## 1. Tujuan

Praktikum ini mengajak saya menelusuri penerapan konsep OOP pada aplikasi Laravel, memahami hubungan route, controller, service, repository, model, dan response, serta melihat bagaimana Service Container menyediakan dependency untuk sebuah class.

## 2. Struktur dan alur aplikasi

Aplikasi latihan berada di folder `example-app`. Secara umum, request masuk melalui definisi route, diteruskan ke controller, kemudian controller menggunakan service atau repository untuk menjalankan kebutuhan aplikasi. Hasilnya disusun menjadi response, termasuk response JSON untuk endpoint API.

## 3. Dependency Injection dan Service Container

Pada `AppServiceProvider`, interface repository dihubungkan dengan implementasi yang akan digunakan aplikasi. Controller menerima dependency melalui constructor, sehingga controller tidak perlu membuat implementasi repository secara langsung. Pengaturan ini membuat pergantian sumber data dapat dilakukan di konfigurasi binding, tanpa mengubah kode pemanggil.

![Kode AppServiceProvider](output/nabil-editor-provider.png)

## 4. Fitur dan konsep yang ditelusuri

- **Model dan Eloquent:** model merepresentasikan data dan menyediakan operasi query serta relasi.
- **Form Request:** validasi input dipisahkan dari controller.
- **Resource:** format data untuk response API diatur pada satu tempat.
- **Repository Pattern:** akses data diwakili oleh interface dan implementasi.
- **Service:** aturan proses peminjaman diletakkan di lapisan layanan.
- **Custom exception:** kegagalan domain dapat diterjemahkan menjadi response yang sesuai.
- **Service Container:** dependency dibuat dan disuntikkan oleh Laravel berdasarkan binding dan type hint.

## 5. Pemeriksaan yang dilakukan

Seluruh file PHP dalam proyek diperiksa menggunakan `php -l`. Hasil pemeriksaan ditampilkan pada gambar berikut.

![Hasil pemeriksaan sintaks PHP](output/nabil-php-lint.png)

**Batasan pengujian:** aplikasi belum dijalankan melalui `php artisan serve` dan test suite belum dijalankan. Arsip tidak menyertakan folder `vendor/`, sementara Composer tidak tersedia pada lingkungan eksekusi. Karena itu, gambar di atas adalah bukti pemeriksaan sintaks, bukan bukti aplikasi Laravel telah berjalan di browser.

## 6. Kesimpulan

Laravel menyediakan struktur yang membantu penerapan prinsip OOP secara konsisten. Pemisahan controller, service, repository, dan model membuat setiap bagian memiliki tanggung jawab yang lebih jelas. Service Container juga mengurangi ketergantungan langsung antarkelas melalui Dependency Injection.