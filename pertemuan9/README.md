# LAPORAN PRAKTIKUM PEMROGRAMAN BERBASIS OBJEK

| Informasi Praktikan | Keterangan |
| :--- | :--- |
| **Nama** | Nabil Nugraha Syamdjaya |
| **NPM** | 4525210052 |
| **Kelas** | A |
| **Mata Kuliah** | Pemrograman Berbasis Objek (PBO) |
| **Pertemuan** | 09 - Package, Namespace, dan Build Tool |
| **Tanggal** | Kamis, 29 Oktober 2026 |

---

## 1. Implementasi Java

Pada bagian ini, program Sistem Perpustakaan dikembangkan menggunakan Java dengan struktur proyek Maven. Package yang digunakan adalah `id.ac.univpancasila.perpustakaan`, yang dibagi menjadi beberapa sub-package, yaitu `model`, `service`, dan `util`. Proyek ini juga menggunakan dependensi eksternal **ascii-table** (`com.github.freva:ascii-table:1.8.0`) untuk menampilkan data dalam bentuk tabel.

### 1.1. File: `App.java`

**Penjelasan Kode:**

> File `App.java` merupakan bagian utama yang digunakan untuk menjalankan aplikasi Sistem Perpustakaan. Di dalamnya terdapat pemanggilan kelas dari package lain, pembuatan data buku dan anggota, simulasi peminjaman serta pengembalian buku, hingga menampilkan hasil transaksi dan denda menggunakan `AsciiTable`.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![App.java](img/java/App.png)

### 1.2. File: `Buku.java`

**Penjelasan Kode:**

> Kelas `Buku.java` digunakan untuk menyimpan informasi buku, seperti identitas buku, judul, penulis, dan jumlah stok. Kelas ini juga menerapkan enkapsulasi serta komposisi dengan kelas `Bab`. Selain itu, tersedia beberapa method untuk menambahkan bab dan mengatur ketersediaan stok buku.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Buku.java](img/java/Buku.png)

### 1.3. File: `Anggota.java`

**Penjelasan Kode:**

> Kelas `Anggota.java` berfungsi untuk menyimpan informasi anggota perpustakaan, meliputi nomor anggota, nama, dan jenis keanggotaan. Data tersebut dikelola menggunakan atribut yang bersifat private serta dilengkapi validasi agar informasi anggota tidak kosong.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Anggota.java](img/java/Anggota.png)

### 1.4. File: `Peminjaman.java`

**Penjelasan Kode:**

> Kelas `Peminjaman.java` digunakan untuk mencatat aktivitas peminjaman buku. Kelas ini menghubungkan objek anggota dan buku serta menyimpan tanggal peminjaman, tanggal jatuh tempo, dan tanggal pengembalian. Perhitungan tanggal dilakukan menggunakan `LocalDate`.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Peminjaman.java](img/java/Peminjaman.png)

### 1.5. File: `PerpustakaanService.java`

**Penjelasan Kode:**

> Kelas ini berisi proses pengelolaan Sistem Perpustakaan, mulai dari pengaturan data buku dan anggota hingga transaksi peminjaman dan pengembalian. Selain itu, terdapat proses validasi ketersediaan buku dan anggota serta perhitungan denda apabila pengembalian melewati batas waktu.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![PerpustakaanService.java](img/java/PerpustakaanService.png)

### 1.6. File: `Format.java`

**Penjelasan Kode:**

> File `Format.java` merupakan kelas pendukung yang digunakan untuk mengatur tampilan data. Di dalamnya terdapat method untuk mengubah angka menjadi format mata uang Rupiah serta menampilkan tanggal menggunakan format bahasa Indonesia.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Format.java](img/java/Format.png)

### 1.7. File: `pom.xml`

**Penjelasan Kode:**

> File `pom.xml` merupakan konfigurasi utama pada proyek Maven. Isinya mencakup identitas proyek, versi Java yang digunakan, dependensi eksternal `ascii-table`, serta plugin yang membantu proses menjalankan aplikasi melalui Maven.

### Output

![Output Java](img/java/Output.png)

---

## 2. Implementasi PHP

Pada bagian PHP, proyek Sistem Perpustakaan menggunakan Composer sebagai pengelola dependensi. Struktur kode diatur menggunakan namespace `Perpustakaan\` yang dihubungkan dengan direktori `src/` melalui sistem autoload PSR-4. Pustaka **Carbon** juga digunakan untuk membantu pengelolaan tanggal dalam aplikasi.

### 2.1. File: `main.php`

**Penjelasan Kode:**

> File `main.php` berfungsi sebagai bagian utama untuk menjalankan aplikasi PHP. Pemanggilan kelas dilakukan melalui `vendor/autoload.php` sehingga tidak perlu menggunakan banyak pemanggilan file secara manual. Program menjalankan proses pembuatan data buku, pendaftaran anggota, simulasi transaksi peminjaman, pengembalian, dan perhitungan denda.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![main.php](img/php/MainPHP.png)

### 2.2. File: `Buku.php`

**Penjelasan Kode:**

> Kelas `Buku.php` digunakan untuk mengelola informasi buku dalam namespace `Perpustakaan\Model`. Kelas ini menyimpan data buku dan menyediakan fungsi untuk mengatur jumlah stok serta mengelola bab yang terdapat di dalam buku.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Buku.php](img/php/BukuPHP.png)

### 2.3. File: `Bab.php`

**Penjelasan Kode:**

> Kelas `Bab.php` berfungsi untuk menyimpan informasi setiap bab dalam sebuah buku, seperti nomor dan judul bab. Kelas ini berada dalam namespace `Perpustakaan\Model` dan menjadi bagian dari hubungan komposisi dengan kelas `Buku`.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Bab.php](img/php/BabPHP.png)

### 2.4. File: `Anggota.php`

**Penjelasan Kode:**

> Kelas `Anggota.php` digunakan untuk menyimpan data anggota perpustakaan, seperti nomor anggota, nama, dan jenis keanggotaan. Kelas ini juga dilengkapi validasi untuk memastikan data yang dimasukkan sesuai dengan ketentuan.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Anggota.php](img/php/AnggotaPHP.png)

### 2.5. File: `Peminjaman.php`

**Penjelasan Kode:**

> Kelas `Peminjaman.php` digunakan untuk menyimpan informasi transaksi peminjaman buku. Dalam pengelolaan tanggalnya, kelas ini memanfaatkan pustaka `Carbon` untuk menentukan tanggal peminjaman dan menghitung tanggal jatuh tempo secara lebih praktis.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Peminjaman.php](img/php/PeminjamanPHP.png)

### 2.6. File: `PerpustakaanService.php`

**Penjelasan Kode:**

> File ini merupakan bagian layanan yang menangani proses utama perpustakaan. Fungsinya mencakup pengelolaan data, pemeriksaan sebelum peminjaman, proses pengembalian buku, dan perhitungan denda berdasarkan keterlambatan pengembalian.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![PerpustakaanService.php](img/php/PerpustakaanServicePHP.png)

### 2.7. File: `Format.php`

**Penjelasan Kode:**

> Kelas `Format.php` menyediakan fungsi tambahan untuk mengatur tampilan data pada aplikasi PHP. Fungsi yang tersedia digunakan untuk memformat nilai Rupiah dan menampilkan tanggal dengan format lokal Indonesia menggunakan pustaka `Carbon`.

**Bukti Eksekusi (Screenshot):**

- **Source code**:

![Format.php](img/php/FormatPHP.png)

### 2.8. File: `composer.json`

**Penjelasan Kode:**

> File `composer.json` digunakan untuk mengatur konfigurasi proyek PHP, termasuk informasi dependensi dan pemetaan namespace menggunakan autoload PSR-4. File ini juga mencantumkan pustaka `nesbot/carbon` yang dibutuhkan untuk pengelolaan tanggal.

### Output

**Output Program:**

![Output PHP](img/php/OutputPHP.png)

---

## 3. Kesimpulan

Dari praktikum ini, dapat dipahami bahwa penggunaan package dan namespace membantu mengelompokkan kode agar lebih terstruktur. Maven digunakan pada proyek Java, sedangkan Composer digunakan pada proyek PHP untuk mengatur dependensi dan pemanggilan kelas secara otomatis. Dengan penerapan tersebut, pengelolaan program Sistem Perpustakaan menjadi lebih rapi dan mudah dikembangkan.