# Tutorial Bug Bounty untuk Pemula

## Langkah 1 — Pahami dasar web

Pelajari request, response, cookie, session, header, status code, dan JSON.
Latihan legal: https://portswigger.net/web-security

## Langkah 2 — Belajar access control dulu

Mulai dari lab access control karena konsepnya jelas: pengguna biasa tidak boleh
membuka fungsi/data milik admin atau pengguna lain.
Lab awal: https://portswigger.net/web-security/access-control

## Langkah 3 — Pilih satu program kecil

Pilih program resmi dengan scope sempit, reward tunai jelas, dan akun uji mudah.
Baca aturan lengkapnya sebelum membuat hipotesis.

## Langkah 4 — Buat dua akun uji

Akun A pemilik data penanda. Akun B pengguna biasa yang tidak berhak.
Bukti antar-akun jauh lebih kuat daripada menguji akun sendiri saja.

## Langkah 5 — Tulis hipotesis sebelum klik

Contoh pola pikir: "Akun B mungkin bisa melihat metadata proyek dummy milik A
karena server hanya memeriksa login, bukan kepemilikan." Tulis batas request dan
kondisi berhenti sebelum pengujian.

## Langkah 6 — Uji paling sedikit

Lakukan request manual yang sudah direncanakan. Catat hasilnya, termasuk gagal.
Jangan memperluas ke scanning massal hanya karena hipotesis pertama mati.

## Langkah 7 — Nilai seperti triager

Tanya: in-scope? bisa diulang? dampak nyata? bukan fitur yang disengaja?
Kalau belum, jangan submit.

## Langkah 8 — Tulis report

Gunakan `templates/report.md`. Langkah harus cukup jelas sampai triager bisa
mengulang dengan akun ujinya sendiri.

## Yang harus dihindari pemula

- Mengirim output scanner mentah.
- Mengklaim critical tanpa dampak terbukti.
- Menyentuh data pengguna nyata.
- Menguji domain yang tidak tertulis di scope.
- Membayar fee/hosting hanya untuk mengejar target.
- Mengarang akun, identitas, atau bukti.
