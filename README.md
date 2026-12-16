# Fashion Mix & Match

Mini game berbasis HTML, CSS, dan JavaScript untuk **Roll, Step & Fashion**.

## Fitur
- Spin Wheel memilih salah satu dari 3 look secara acak.
- Pemain melihat gambar referensi look yang terpilih.
- Pemain menyusun 4 potongan busana dalam waktu 30 detik.
- Potongan dapat dipilih lalu ditempatkan pada slot yang sesuai; di komputer juga bisa drag-and-drop.
- Poin diberikan secara manual dengan rentang 0–4.
- Save Result menyimpan look, poin, dan status permainan di browser (localStorage).
- Play Again memulai tantangan baru dengan spin ulang.
- Total poin dan daftar hasil tersimpan ditampilkan pada perangkat/browser yang sama.

## Struktur folder

```text
fashion_mix_match/
├── index.html
├── README.md
└── assets/
    ├── look1_reference.png
    ├── look1_top.png
    ├── look1_bottom.png
    ├── look1_shoe_left.png
    ├── look1_shoe_right.png
    ├── look2_reference.png
    ├── look2_top.png
    ├── look2_bottom.png
    ├── look2_boot_left.png
    ├── look2_boot_right.png
    ├── look3_reference.png
    ├── look3_bow.png
    ├── look3_dress.png
    ├── look3_shoe_left.png
    └── look3_shoe_right.png
```

## Menjalankan di komputer
1. Ekstrak folder ZIP.
2. Pastikan `index.html` tetap satu folder dengan folder `assets`.
3. Buka `index.html` menggunakan browser (Chrome/Edge).

## Mengunggah ke Vercel
1. Unggah folder proyek ini ke repository GitHub, atau impor folder proyek melalui metode deploy yang biasa digunakan.
2. Pilih **Other** / static site jika diminta framework.
3. Biarkan Build Command dan Output Directory kosong/default karena proyek ini hanya HTML statis.
4. Deploy. Pastikan `index.html` berada di root proyek dan folder `assets` ikut terunggah.

## Memasukkan ke Genially
Gunakan alamat deployment Vercel pada iframe, misalnya:

```html
<iframe
  src="https://ALAMAT-PROYEK-VERCEL.vercel.app/"
  width="100%"
  height="850"
  style="border:0; border-radius:16px;"
  allowfullscreen>
</iframe>
```

Ganti alamat contoh dengan URL Vercel milikmu. Di Genially pilih Insert/Embed, lalu masukkan kode iframe.

## Catatan penggunaan
- Penilaian poin saat ini memang manual, maksimal 4 poin. Tombol `+` dan `−` digunakan untuk memasukkan nilai setelah hasil diperiksa.
- Penyimpanan menggunakan `localStorage`, jadi data tersimpan pada browser dan perangkat yang sama. Data tidak otomatis tersinkron ke perangkat lain atau ke akun guru.
- Tombol `Play Again` memulai tantangan baru dan memutar roda kembali. `Reset Susunan` mengosongkan papan selama tantangan masih berjalan.
- Timer mulai setelah Spin Wheel menentukan look.
