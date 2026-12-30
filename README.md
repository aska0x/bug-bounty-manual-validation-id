# Bug Bounty: Validasi Manual (Bahasa Indonesia)

Panduan sederhana untuk belajar dan bekerja bug bounty keamanan secara aman.
Repo ini karya original berbahasa Indonesia. Isinya diringkas dengan kata sendiri
dari pengalaman kerja dan referensi publik di `SOURCES.md`; bukan salinan repo orang.

## Prinsip utama

1. Hanya program resmi yang **jelas dibayar tunai**.
2. Baca scope dan out-of-scope sebelum menyentuh target.
3. Pakai akun dan data uji milik sendiri.
4. Satu hipotesis spesifik dulu, baru request aktif.
5. Maksimal **5 request per hipotesis**, jeda minimal **2 detik**.
6. Tidak mass scanning, brute force, DoS, credential stuffing, atau akses data orang lain.
7. Berhenti pada bukti minimal yang aman.
8. Laporan harus bisa diulang orang lain: langkah, bukti, dampak.
9. Payout tidak dijamin. Duplikat dan out-of-scope tidak dibayar.

## Isi repo

- `docs/workflow-validasi-manual.md` — alur kerja dari pilih program sampai report.
- `docs/checklist-scope-oos.md` — checklist scope, out-of-scope, dan filter jelas dibayar.
- `docs/tutorial-pemula.md` — tutorial pelan-pelan untuk pemula.
- `templates/hipotesis.md` — template hipotesis sebelum pengujian aktif.
- `templates/report.md` — template laporan bug bounty.
- `SOURCES.md` — atribusi dan tautan sumber referensi.

## Cara pakai cepat

1. Pilih program dari platform resmi.
2. Isi checklist scope/OOS.
3. Tulis satu hipotesis.
4. Uji manual paling sedikit yang cukup membuktikan dampak.
5. Ulangi bukti dengan akun uji kedua bila perlu membuktikan batas antar-akun.
6. Cek duplikat dan aturan program sekali lagi.
7. Tulis report dari template, tanpa melebih-lebihkan severity.

## Batas aman

Repo ini tidak berisi payload siap pakai, script scanning, atau instruksi menyerang
sistem tanpa izin. Teknik hanya boleh dipakai pada lab legal atau aset yang secara
tertulis masuk scope program dan sesuai aturan program tersebut.
