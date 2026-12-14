# CHANGELOG SAS Travel (Riwayat Perubahan)

Catatan perubahan pada script, skill, SOUL, dan SOP. Format: tanggal | file | perubahan | alasan.

## 2026-12-15

- **sastravel_leads.py** (baru, oleh Mas Aji): sumber terpusat untuk cek pendaftar (`leads`) dan bukti bayar (`payments`). Menggantikan `list-leads` dan `list-payments` di `sastravel_supa.py`.
- **sastravel_supa.py**: backup `sastravel_supa.py.bak` (versi awal) dan `sastravel_supa.py.bak2` (sebelum perubahan default kolom).
  - Hapus `list-leads` dan `list-payments` (duplikat, dipusatkan ke `sastravel_leads.py`).
  - `upsert-partner`: hapus default diam-diam. Validasi wajib: name, category, package_type, duration_days, active_until, departure_city, service_focus, primary_cta_url, image_url (https, tolak `/images/...`), packages (minimal 1). Alasan: mencegah listing tayang dengan data placeholder.
  - Slug otomatis dari name jika kosong.
  - Default kolom NOT NULL tanpa default di tabel `partners` (is_simulation=false, verification_label="", dan kolom array/teks kosong). Alasan: cek skema Supabase menunjukkan kolom ini wajib sehingga upsert bisa gagal.
  - Fungsi `list-partners`, `list-campaigns`, `add-approval`, `upload-image`, `gen-image` tidak diubah.
- **skill travel-web-upsert**: daftar field wajib dan opsional disamakan dengan validasi script. Ditambah daftar default kolom internal dan kolom yang diisi database sendiri.
- **SOUL.md**: sudah memakai `sastravel_leads.py` dan istilah "CS 24 Jam" (perubahan dari pihak Mas Aji).
- **SAS-Travel-Workflow.md**: sudah memakai alur 6 langkah `/daftar-partner` dan `sastravel_leads.py` (perubahan dari pihak Mas Aji).

## Status

- Tes alur lengkap `/daftar-partner`: BELUM SELESAI.
- Insert/upsert sungguhan ke tabel `partners`: BELUM DIUJI.
- Ditunda sampai tes alur selesai: partner_schema.json, sastravel_check.py, tes regresi, cron pengecekan.

## Aturan selama masa tes

- Jangan ubah SOUL.md, skill, atau sastravel_supa.py tanpa izin Mas Aji.
