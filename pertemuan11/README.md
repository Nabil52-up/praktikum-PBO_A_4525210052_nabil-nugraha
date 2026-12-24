# Laporan Praktikum PBO — Pertemuan 11

| Identitas | Keterangan |
|---|---|
| Nama | Nabil |
| NPM | 4525210052 |
| Kelas | A |
| Mata kuliah | Pemrograman Berbasis Objek |
| Topik | Collections, Generics, dan Operasi Fungsional |

## Tujuan praktikum

Praktikum ini membahas penyimpanan kumpulan objek dengan tipe data yang terjaga. Saya mempelajari penggunaan *generics* di Java, koleksi bertipe di PHP, serta pengujian untuk memastikan operasi penyimpanan bekerja sesuai harapan.

## 1. Implementasi Java — `Repository<T>`

Kelas `Repository<T>` memakai parameter tipe sehingga dapat digunakan untuk berbagai jenis objek. Fungsi pengambil kunci (`Function<T, String>`) diberikan dari luar, sehingga repository tidak perlu mengetahui struktur detail setiap objek.

Operasi yang disediakan meliputi `simpan()`, `cariById()`, `cariSemua()`, dan `hapus()`. Nilai pencarian dibungkus dengan `Optional<T>` agar data yang tidak ditemukan dapat dinyatakan tanpa mengembalikan `null`. `List.copyOf()` dipakai untuk mencegah pemanggil mengubah koleksi internal secara langsung.

![Kode Repository Java](output/nabil-editor-repository.png)

### Hasil uji manual

File `Main.java` menjalankan sembilan pemeriksaan, termasuk penyimpanan, pencarian, pembaruan ID yang sama, penghapusan, validasi nilai kosong, dan perlindungan koleksi.

![Hasil pengujian Repository Java](output/nabil-terminal-java.png)

## 2. Implementasi PHP — `KoleksiBuku`

PHP tidak menyediakan *generics* dengan mekanisme yang sama seperti Java. Karena itu, `KoleksiBuku` dibuat sebagai pembungkus koleksi objek `Buku` dengan tipe parameter pada method. Kelas ini mengimplementasikan `IteratorAggregate` agar dapat digunakan dalam `foreach`, serta `Countable` agar jumlah elemen dapat diperoleh melalui `count()`.

Selain menyimpan dan mencari buku, kelas menyediakan operasi `filter()`, `map()`, `jumlahkan()`, dan `kelompokkan()`. File pengujian `KoleksiBukuTest.php` disediakan untuk memeriksa perilaku tersebut.

## 3. Catatan validasi

Pengujian Java berhasil dijalankan menggunakan JDK 21: **9 pemeriksaan lulus dan 0 gagal**. File PHP telah diperiksa sintaksnya dengan `php -l`. PHPUnit belum dapat dijalankan pada lingkungan ini karena Composer/PHPUnit tidak tersedia.

## 4. Kesimpulan

Generics membantu menjaga konsistensi tipe data pada saat kompilasi. Di sisi PHP, *typed collection* memberi lapisan validasi yang lebih terarah. Pengujian manual maupun otomatis penting untuk memastikan operasi dasar dan kondisi tepi tidak menghasilkan perilaku yang keliru.


## 5. Cara menjalankan ulang

**Java (dari folder `Pertemuan ke-11`):**

```powershell
New-Item -ItemType Directory -Force out | Out-Null
javac -d out .\After\java\Repository.java .\After\java\Main.java
java -cp out id.ac.univpancasila.perpustakaan.Main
```

Untuk menjalankan unit test JUnit, proyek perlu dikonfigurasi dengan dependensi JUnit 5 dan Maven.
