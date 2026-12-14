# SAS Travel Standard Workflow (5 AI Agents)

## Tahap 1: Intake (Web /daftar-partner atau Chat)
- Pendaftaran resmi: https://web-sastravel.vercel.app/daftar-partner (Langkah 1-5 + opsional AI Auto-Fill brosur/web/teks WA).
- Cek pendaftar baru: `python3 ~/.hermes/sastravel_leads.py leads`
- Lead Agent ekstrak fakta nyata (profil, paket, fasilitas, Juklak/Juknis/Itinerary/FAQ untuk AI CS 24 Jam, pilihan Starter/Growth 14/30 hari + Add-On Creative) lalu simpan ke `/opt/vault/03-Clients/<Nama-Klien>/Client-Profile.md` dan `01-Brief.md`.

## Tahap 2: Review, Invoice & Pembayaran (Langkah 6)
- Lead Agent susun draft invoice di `00-Invoice.md` (cantumkan rekening/QRIS SAS Travel, ketentuan minimal 100% saldo iklan + 50% DP jasa atau 100% lunas, serta link Langkah 6: `/daftar-partner?step=6&kode=<KODE>&agen=<NAMA>`).
- Tunggu approval Mas Aji sebelum dikirim ke klien.
- Cek bukti transfer Langkah 6: `python3 ~/.hermes/sastravel_leads.py payments`

## Tahap 3: Produksi & Listing Web (Maks H+3 setelah pembayaran terverifikasi)
1. `researcher`: buat `02-Research.md` (riset destinasi, kompetitor, audiens).
2. `creative-creator`: buat materi visual Add-On (brosur, carousel, storyboard Reels/TikTok) dan gambar web (`generate-partner-image`) jika klien belum punya foto.
3. `content-ads`: susun `03-Content-Plan.md` dan `04-Ads-Kit.md` (copywriting, targeting, struktur kampanye Meta/TikTok/Google Ads di akun iklan klien).
4. Setelah approval Mas Aji, Lead Agent menerbitkan profil, paket, dan prompt AI CS 24 Jam ke website via `sastravel_supa.py upsert-partner`.

## Tahap 4: Monitoring, Laporan & Perpanjangan
- `reporter`: pantau performa iklan & leads, simpan `05-Report.md`, kirim usulan optimasi ke `/admin`.
- Lead Agent kirim pengingat perpanjangan H-3 sebelum `active_until` habis.
