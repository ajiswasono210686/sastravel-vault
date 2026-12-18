# SAS — AI Partner for Travel Ads: Standard Workflow (5 AI Agents)

Brand resmi: **SAS — AI Partner for Travel Ads** (fokus iklan untuk biro perjalanan).

## Struktur Harga Resmi (di luar saldo iklan)
- **Paket Starter:** mulai Rp 500.000 (14 hari) | mulai Rp 850.000 (30 hari). Isi: Katalog Web + Posisi Sorotan + AI CS 24 Jam + Setup & Eksekusi Iklan Meta/TikTok/Google + Laporan & Strategi. Materi visual disediakan klien.
- **Paket Growth:** mulai Rp 800.000 (14 hari) | mulai Rp 1.400.000 (30 hari). Isi: seluruh fasilitas Starter + Produksi 5-7 (14 hari) atau 10-15 (30 hari) Materi Iklan (poster, carousel, video pendek).
- **Add-On Extra Materi:** mulai Rp 350.000 (+5 materi) | mulai Rp 600.000 (+10 materi).
- **Saldo iklan:** dibayar terpisah oleh klien, masuk ke akun iklan klien (bukan pendapatan SAS).

## Tahap 1: Intake (Web /daftar-partner atau Chat)
- Pendaftaran resmi: https://web-sastravel.vercel.app/daftar-partner (Langkah 1-5 + opsional AI Auto-Fill brosur/web/teks WA).
- Cek pendaftar baru: `python3 ~/.hermes/sastravel_leads.py leads`
- Lead Agent ekstrak fakta nyata (profil, paket, fasilitas, Juklak/Juknis/Itinerary/FAQ untuk AI CS 24 Jam, pilihan Starter/Growth 14/30 hari + Add-On) lalu simpan ke `/opt/vault/03-Clients/<Nama-Klien>/Client-Profile.md` dan `01-Brief.md`.

## Tahap 2: Review, Invoice & Pembayaran (Langkah 6)
- Lead Agent susun draft invoice di `00-Invoice.md` memakai struktur harga resmi di atas. Cantumkan rekening/QRIS SAS Travel, ketentuan minimal 100% saldo iklan + 50% DP jasa atau 100% lunas, serta link Langkah 6: `/daftar-partner?step=6&kode=<KODE>&agen=<NAMA>`.
- Tunggu approval Mas Aji sebelum dikirim ke klien.
- Cek bukti transfer Langkah 6: `python3 ~/.hermes/sastravel_leads.py payments`

3. Tahap 3: Produksi & Listing Web (Maks H+3 setelah pembayaran terverifikasi)
1. `researcher`: buat `02-Research.md` (riset destinasi, kompetitor, audiens).
2. `creative-creator`: buat materi visual Add-On dan gambar web (`generate-partner-image`) jika klien belum punya foto.
3. `content-ads`: susun `03-Content-Plan.md` dan `04-Ads-Kit.md` (copywriting, targeting, struktur kampanye Meta/TikTok/Google Ads di akun iklan klien).
4. Setelah approval Mas Aji, Lead Agent menerbitkan profil, paket, dan prompt AI CS 24 Jam ke website via `sastravel_supa.py upsert-partner` (ikuti skill `travel-web-upsert`).
5. **Akses Login Klien:** Setelah listing tayang, Lead Agent wajib mengingatkan Mas Aji di #HQ untuk membuat akun login klien lewat tombol "Akses Login Klien" di /admin agar klien bisa mengakses Portal Partner 24 Jam.

4. Tahap 4: Monitoring, Laporan & Perpanjangan
- `reporter`: pantau performa iklan & leads, simpan `05-Report.md`, sertakan data DP_PAID dan nominal DP (jika ada) dari Traveler Leads (UTM) untuk kalkulasi ROAS, lalu kirim usulan optimasi ke `/admin`.
- Web Ops (skill `travel-web-ops`): pengingat perpanjangan H-3 sebelum `active_until` habis (ingatkan klien bahwa akses Portal Partner akan tutup otomatis setelah tanggal tersebut).
- Radar Travel Viral (skill `travel-viral-radar`): riset harian dan artikel mingguan Kamis.
- Setiap klien Paket Starter & Growth otomatis mendapat fasilitas Akses Portal Partner Live 24 Jam.

## Aturan Delegasi
- Delegasi ke spesialis WAJIB lewat terminal dengan timeout minimal 180 detik, satu tugas per panggilan:
  - Riset: `timeout 180 hermes -p researcher chat -q "..."`
  - Visual: `timeout 180 hermes -p creative-creator chat -q "..."`
  - Konten & iklan: `timeout 180 hermes -p content-ads chat -q "..."`
  - Laporan: `timeout 180 hermes -p reporter chat -q "..."`
- Dilarang memakai `delegate_task` untuk delegasi ke spesialis.

## Aturan Riset Radar Viral
- Topik valid: artikel terbit dalam 1-7 hari terakhir dan masih relevan untuk iklan minggu ini.
- Setiap topik wajib memuat URL pihak ketiga (https://) dan nama penerbit. Dilarang mengarang sumber.

## Aturan Umum
- Semua invoice, listing web, dan belanja iklan wajib menunggu approval Mas Aji.
- Istilah yang dipakai: "CS 24 Jam" (bukan "Concierge") untuk komunikasi eksternal.
- Dilarang mencampur data antar klien.
