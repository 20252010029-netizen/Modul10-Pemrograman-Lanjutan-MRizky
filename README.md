# Modul 10 - Magic Methods Python

Repository ini berisi kumpulan contoh program Python untuk mempelajari **magic methods** (metode ajaib) pada pemrograman berorientasi objek.

Magic methods adalah metode khusus yang memiliki nama diawali dan diakhiri dengan dua garis bawah, misalnya `__init__` dan `__str__`. Metode ini dipanggil secara otomatis oleh Python ketika kita menggunakan operator atau fungsi bawaan tertentu.

## Materi yang Dipelajari

Proyek ini membahas magic methods berikut:

| Magic Method | Contoh Penggunaan | Fungsi |
|---|---|---|
| `__init__` | `Person("Adi", 35)` | Mengatur nilai awal saat objek dibuat |
| `__str__` | `print(objek)` | Mengubah objek menjadi teks yang mudah dibaca |
| `__repr__` | `repr(objek)` | Menampilkan representasi resmi objek |
| `__eq__` | `objek1 == objek2` | Membandingkan dua objek |
| `__add__` | `objek1 + objek2` | Mendefinisikan operasi penjumlahan |
| `__mul__` | `objek * 2` | Mendefinisikan operasi perkalian |
| `__len__` | `len(objek)` | Mengembalikan panjang atau jumlah dari objek |

## Struktur File

| Nama File | Materi |
|---|---|
| `MagicMethod_init.py` | Membuat objek dengan `__init__` |
| `MagicMethod_str.py` | Menampilkan objek dengan `__str__` |
| `MagicMethod_repr.py` | Menampilkan representasi objek dengan `__repr__` |
| `MagicMethod_eq.py` | Membandingkan objek dengan `__eq__` |
| `MagicMethod_add.py` | Menjumlahkan objek dengan `__add__` |
| `MagicMethod_len.py` | Menggunakan `__len__` |
| `Latihan_MagicMethod.py` | Latihan penggunaan beberapa magic methods |
| `Implementasi_MagicMethods.py` | Implementasi kelas `Vector` |
| `StudiKasus_ImplementasiMagicMethods.py` | Studi kasus implementasi kelas `Vector` |
| `Tugas_MagicMethod.py` | Tugas membuat kelas `Time` |

## Persyaratan

- Python versi 3
- Terminal atau command prompt
- Teks editor, seperti VS Code

Tidak ada library tambahan yang diperlukan karena semua contoh hanya menggunakan fitur bawaan Python.

## Cara Menjalankan

1. Pastikan Python sudah terpasang:

   ```bash
   python --version
   ```

2. Buka terminal pada folder project.

3. Jalankan salah satu file Python:

   ```bash
   python MagicMethod_init.py
   ```

   Contoh file lain:

   ```bash
   python Latihan_MagicMethod.py
   python Implementasi_MagicMethods.py
   python Tugas_MagicMethod.py
   ```

## Contoh Hasil

File `Tugas_MagicMethod.py` membuat dua objek waktu lalu menjumlahkannya:

```text
10:45:30
Time(hours=10, minutes=45, seconds=30)
False
13:16:10
```

## Contoh yang Ditampilkan

- Membuat nilai awal objek dengan `__init__`
- Mengubah objek menjadi teks dengan `__str__`
- Membandingkan dua objek dengan `__eq__`
- Menjumlahkan atau mengalikan objek melalui operator `+` dan `*`
- Mengambil panjang objek menggunakan `len()`
- Membuat kelas `Rectangle`, `Vector`, `Point`, `Book`, dan `Time`

## Konsep Dasar

Magic methods memungkinkan objek buatan sendiri berperilaku seperti tipe data bawaan Python. Contohnya, dua objek dapat dijumlahkan menggunakan tanda `+` jika kelasnya memiliki metode `__add__`.

Tanpa magic methods, penulisan operasi pada objek bisa menjadi lebih panjang. Dengan magic methods, kode menjadi lebih singkat dan mudah dibaca.

## Pengembangan

Untuk mencoba atau mengembangkan program:

1. Pilih salah satu file.
2. Tambahkan atribut atau metode baru pada class.
3. Jalankan file menggunakan Python untuk melihat hasilnya.
4. Perbaiki kode jika terjadi error.
