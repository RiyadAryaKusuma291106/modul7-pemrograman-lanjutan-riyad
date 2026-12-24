# Modul 7: Pewarisan dan Overriding pada Python

Folder ini berisi contoh, latihan, studi kasus, dan tugas tentang konsep **pewarisan (inheritance)** dan **method overriding** dalam pemrograman berorientasi objek menggunakan Python.

## Isi Project

| File | Materi |
|---|---|
| `KonsepInheritance.py` | Contoh dasar pewarisan kelas |
| `SingleInheritance.py` | Pewarisan dari satu kelas induk |
| `PewarisanBertingkat.py` | Pewarisan bertingkat (multilevel inheritance) |
| `SubclassdariSuperclass.py` | Hubungan subclass dan superclass |
| `KonsepOverriding.py` | Pengenalan method overriding |
| `OverridingMetode.py` | Contoh mengganti perilaku metode dari kelas induk |
| `MetodeSuper().py` | Menggunakan `super()` untuk memanggil metode kelas induk |
| `LatihanInheritance.py` | Latihan pewarisan dengan kelas Person, Student, dan Teacher |
| `LatihanOverriding.py` | Latihan overriding pada kelas hewan |
| `OverloadingTidakDidukungPython.py` | Perbedaan overloading dan overriding serta penggunaan parameter default |
| `TokoOnlineInheritance.py` | Studi kasus pewarisan pada produk toko online |
| `StudiKasusOverriding.py` | Studi kasus overriding pada jenis rekening bank |
| `TugasInheritance.py` | Tugas pewarisan pada produk, buku, dan laptop |
| `TugasBankAccountOverriding.py` | Tugas overriding untuk menghitung bunga rekening |

## Persiapan

1. Pastikan Python 3 sudah terpasang di komputer.
2. Buka terminal atau PowerShell.
3. Pindah ke folder project ini.

Tidak ada paket tambahan yang perlu dipasang untuk menjalankan contoh-contoh ini.

## Cara Menjalankan

Jalankan satu file dengan perintah `python`, diikuti nama file. Contohnya:

```powershell
python .\KonsepInheritance.py
```

Untuk mencoba contoh lain, ganti nama file pada perintah tersebut, misalnya:

```powershell
python .\TokoOnlineInheritance.py
```

Jika perintah `python` tidak dikenali di Windows, coba gunakan `py`:

```powershell
py .\KonsepInheritance.py
```

Setiap file dapat dijalankan secara terpisah. Baca kode sumbernya, ubah nilai atau kelas yang digunakan, lalu jalankan lagi untuk melihat perbedaannya.

## Istilah Singkat

- **Superclass (kelas induk):** kelas yang menyediakan atribut atau metode untuk diwariskan.
- **Subclass (kelas turunan):** kelas yang mewarisi atribut atau metode dari superclass.
- **Inheritance (pewarisan):** cara membuat kelas baru berdasarkan kelas yang sudah ada.
- **Overriding:** cara subclass menyediakan implementasi baru untuk metode yang diwarisi.
- **`super()`:** fungsi untuk mengakses metode atau konstruktor dari superclass.

## Catatan untuk Pemula

Python tidak mendukung method overloading berdasarkan jumlah atau tipe parameter seperti beberapa bahasa pemrograman lain. Jika sebuah metode didefinisikan lagi dengan nama yang sama di kelas yang sama, definisi terakhir akan menggantikan definisi sebelumnya. Salah satu cara sederhana untuk menerima jumlah argumen yang berbeda adalah menggunakan nilai parameter default, seperti pada `OverloadingTidakDidukungPython.py`.
