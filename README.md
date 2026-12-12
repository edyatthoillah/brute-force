# Password Search Lab — Brute Force vs Wordlist

Aplikasi pembelajaran interaktif menggunakan HTML, CSS, dan Vanilla JavaScript.

## Fitur
- Animasi brute force dan wordlist secara live.
- Target demo dapat diubah (1–5 karakter, huruf kecil dan angka).
- Kontrol mulai, jeda, lanjut, reset, dan kecepatan.
- Perbandingan jumlah percobaan, progres, waktu simulasi, serta kompleksitas.
- Responsive untuk desktop, tablet, dan ponsel.
- Tanpa framework, backend, atau instalasi.

## Menjalankan
Buka `index.html` di browser.

### GitHub Pages
1. Buka **Settings → Pages**.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main` dan folder `/(root)`.
4. Klik **Save**.

## Konsep algoritma
- Brute force menguji semua kombinasi dari alfabet berukuran A untuk panjang L. Ruang pencariannya A^L, sehingga kompleksitas kandidat O(A^L).
- Wordlist menguji D entri kandidat; pencarian linear memerlukan paling banyak D pemeriksaan, atau O(D).
- Wordlist dapat lebih cepat jika target berada di awal daftar, tetapi gagal jika target tidak tercantum.
- Brute force tidak memerlukan daftar kata, tetapi ruang pencariannya dapat tumbuh sangat cepat.

## Batasan dan keamanan
Ini hanya simulasi pencocokan string lokal untuk target buatan, bukan alat login, cracking hash, atau pengujian sistem. Jangan masukkan password sungguhan. Wordlist dalam kode adalah daftar contoh kecil. Waktu yang ditampilkan dipengaruhi interval animasi dan performa perangkat, bukan benchmark keamanan/kriptografi.
