# Checklist Scope dan Out-of-Scope

## Filter jelas dibayar

- [ ] Platform/halaman program resmi
- [ ] Reward tunai tertulis
- [ ] Bukan VDP/hall-of-fame saja
- [ ] Bukan invite-only
- [ ] Tidak ada biaya submit tunai
- [ ] Program masih aktif saat dicek

## Scope

- [ ] Domain/aset in-scope dicatat persis
- [ ] Wildcard dipahami batasnya
- [ ] Environment yang boleh diuji jelas: production, sandbox, atau test env
- [ ] Jenis bug yang diterima dicatat
- [ ] Jenis bug yang ditolak dicatat
- [ ] Safe harbor dibaca

## Out-of-scope

- [ ] Domain/subdomain terlarang dicatat
- [ ] Layanan pihak ketiga tidak disentuh
- [ ] Data pengguna nyata tidak diakses
- [ ] Social engineering tidak dilakukan kecuali program eksplisit mengizinkan
- [ ] DoS/brute force/mass scanning tidak dilakukan

## Aturan uji

- [ ] Header identifikasi peneliti diketahui
- [ ] Batas rate program diketahui
- [ ] Batas internal: maks 5 request/hipotesis, jeda minimal 2 detik
- [ ] Akun uji milik sendiri siap
- [ ] Akun uji kedua siap bila membuktikan batas antar-akun
- [ ] Data dummy/penanda siap
- [ ] Kondisi berhenti ditulis sebelum mulai

## Sebelum submit

- [ ] Bukti bisa diulang
- [ ] Dampak nyata dan tidak dilebih-lebihkan
- [ ] Bukti sudah disensor dari rahasia/data pribadi
- [ ] Cek duplikat seperlunya
- [ ] Report dikirim lewat jalur resmi
