# SAS Travel End-to-End Agency Workflow (SOP Resmi)

## Tahap 1: Intake (Dari Form Web atau Foto Brosur Chat)
- Agen: `default` (Lead Agent)
- Ekstrak fakta NYATA dari form/brosur: nama agen, PIC, WA, kategori (`umroh`/`domestik`/`internasional`), destinasi, harga, jadwal, include/exclude, pilihan paket (`starter`/`growth`, `14`/`30` hari), Add-On Materi.
- Simpan lengkap ke `/opt/vault/03-Clients/<Nama-Klien>/Client-Profile.md` dan `01-Brief.md`. Dilarang mengarang kategori atau harga.

## Tahap 2: Penawaran & Draft Invoice
- Agen: `default`
- Buat draft penawaran & invoice di `00-Invoice.md` + teks WA (Starter mulai Rp 950rb/14h atau Rp 1,5jt/30h; Growth mulai Rp 2,25jt/14h atau Rp 3,5jt/30h di luar saldo iklan; Add-On Materi mulai Rp 600rb/5-7 materi atau Rp 1jt/10-15 materi).
- Berhenti dan minta approval Mas Aji sebelum dikirim.

## Tahap 3: Onboarding & Produksi (Setelah Mas Aji Konfirmasi DP/Lunas, Maks H+3)
- `default` delegasi via `terminal` (`timeout >= 180` detik):
  1. `hermes -p researcher chat -q "..."` -> buat `02-Research.md` (tren, kompetitor, keyword Google Ads).
  2. `hermes -p content-ads chat -q "..."` -> buat `03-Content-Plan.md` (jika Add-On) & `04-Ads-Kit.md` (Meta/TikTok/Google Ads di akun agen + UTM `https://web-sastravel.vercel.app/?utm_source=...&utm_campaign=...`).
- Minta approval Mas Aji, lalu terbitkan agen ke website lewat `python3 ~/.hermes/sastravel_supa.py upsert-partner '<json>'` dengan `packages` lengkap.

## Tahap 4: Monitoring, Approvals & Laporan
- Agen: `reporter`
- Pantau performa iklan & closing CS, catat ke `05-Report.md` + kirim usulan optimasi (pause/scale/ganti angle) ke `/admin` via `sastravel_supa.py add-approval`.
- Cek `sastravel_supa.py list-partners` untuk pengingat perpanjangan H-3 sebelum `active_until` habis.
