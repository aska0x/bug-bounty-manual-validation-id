# Workflow Validasi Manual

## 1. Pilih program yang jelas dibayar

Lolos hanya bila semua benar:

- Program ada di platform resmi atau halaman resmi perusahaan.
- Reward tunai tertulis jelas.
- Bukan VDP/hall-of-fame saja.
- Bukan invite-only.
- Tidak ada biaya submit tunai.
- Automation policy tidak melarang cara uji yang akan dipakai.

Direktori hanya petunjuk awal. Keputusan akhir selalu halaman resmi program.

## 2. Kunci scope sebelum request aktif

Catat:

- aset in-scope persis;
- aset out-of-scope;
- jenis bug yang diterima dan ditolak;
- header identifikasi peneliti bila diwajibkan;
- batas rate/request;
- kebutuhan akun uji, VPN, KYC, atau test environment;
- jalur submit dan aturan disclosure.

Kalau scope belum jelas, berhenti di analisis pasif.

## 3. Petakan fitur secara pasif

Dari dokumentasi resmi dan akun sendiri, catat fitur yang punya batas kepercayaan:
login, peran pengguna, workspace/tenant, upload, callback/webhook, API key,
undangan anggota, ekspor data, dan pembayaran. Jangan menebak endpoint di luar scope.

## 4. Tulis hipotesis

Satu hipotesis harus menjawab:

- batas apa yang diduga bocor;
- akun/peran apa yang dipakai;
- data penanda milik sendiri apa yang akan terlihat bila benar;
- request paling sedikit untuk membuktikannya;
- hasil apa yang berarti hipotesis mati;
- kapan harus berhenti.

Gunakan `templates/hipotesis.md`.

## 5. Validasi manual kecil

- Maksimal 5 request aktif per hipotesis.
- Jeda minimal 2 detik antar-request.
- Pakai header identifikasi bila program mewajibkan.
- Pakai dua akun uji milik sendiri untuk bug antar-akun/antar-tenant.
- Gunakan data penanda dummy, bukan data pengguna nyata.
- Berhenti begitu dampak minimal terbukti.
- Catat request, response penting, waktu, dan hasil negatif.

Validasi manual berarti manusia memeriksa konteksnya: apakah perilaku itu memang
melanggar batas, atau hanya fitur yang memang dirancang begitu.

## 6. Lawan false positive

Sebelum percaya temuan, tanya:

1. Apakah asetnya benar in-scope?
2. Apakah akun saya memang tidak berhak atas data/fungsi itu?
3. Apakah hasil yang sama muncul saat diulang secara aman?
4. Apakah akun kontrol yang tidak berhak juga bisa, dan akun berhak memang bisa?
5. Apakah dampaknya nyata, bukan hanya pesan error atau header hilang?
6. Apakah jenis bug ini diterima program?
7. Apakah mungkin duplikat atau perilaku yang disengaja?

Kalau satu jawaban belum jelas, temuan belum siap submit.

## 7. Report dan follow-up

Tulis judul spesifik, ringkasan, prasyarat akun uji, langkah reproduksi,
hasil aktual, hasil yang diharapkan, dampak, dan bukti yang sudah disensor.
Jangan sertakan password, token, cookie, atau data orang lain.
Follow-up triager dengan fakta baru saja; jangan spam.
