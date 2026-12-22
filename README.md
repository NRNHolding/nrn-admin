# NRN Admin

Halaman controlling & reminder untuk yang mengurus backend NRN Marketing Hub.

Live: https://nrnholding.github.io/nrn-admin/

## Isinya

- **Butuh perhatian** — enam angka yang bisa diklik untuk menyaring daftar di bawahnya:
  lewat tenggat, jatuh tempo ≤7 hari, macet ≥14 hari, kartu tanpa PIC,
  kartu belum dirinci, brand diam ≥14 hari.
- **Daftar tindakan** — satu baris per pekerjaan yang perlu ditanyakan.
- **Rekap per brand** — brand mana yang jalan, brand mana yang diam.
- **Kesehatan data** — bukan keterlambatan, tapi hal yang membuat laporannya
  tidak bisa dipercaya (tanpa PIC, tanpa tenggat, aktual melebihi anggaran).

## Cara masuk

Tidak ada kotak password di halaman ini. Masuk lewat https://nrnholding.github.io/nrn-hub/ ;
sesi yang terbit di situ dibaca dari `localStorage.nrnSesi` (satu origin untuk semua app NRN).
Hanya peran **BOD** yang diterima — server juga menolak yang lain.

## Catatan teknis

- **Nol rute backend baru.** Semua angka diturunkan di sisi halaman dari satu panggilan
  `getAgendaHub` (tanpa parameter brand), yang sudah membawa subtask tiap kartu di `k.subs`.
- Ambang hari dikumpulkan di konstanta `AMBANG` — ubah di satu tempat.
- Angka di judul tab (`(7) NRN — Admin`) hanya menghitung yang **sudah** salah
  (telat + macet), supaya bisa benar-benar nol.
