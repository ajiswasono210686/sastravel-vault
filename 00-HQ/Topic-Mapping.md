---
type: topic-mapping
updated_at: 2026-12-05
---

# Pemetaan Telegram Group Topics <-> Folder Klien

Setiap klien agen travel WAJIB memiliki 1 Topic sendiri di Grup Telegram Agency agar konteks percakapan, harga paket, dan aset iklan tidak pernah tertukar.

| Telegram Topic | Folder Klien di Vault | Status Klien | Catatan |
| :--- | :--- | :--- | :--- |
| `#HQ` | `00-HQ/` | Internal | Komando umum, cek semua deadline, rekap lintas klien |
| `#Travel-Nusantara` | `03-Clients/Travel-Nusantara/` | Simulasi / Aktif | Contoh klien pertama untuk tes alur kerja |
| `#Al-Rahmah-Tour` | `03-Clients/Al-Rahmah-Tour/` | Aktif | Klien agen Umroh keberangkatan Juanda Surabaya |

## Cara Menambah Klien Baru
1. Buat Topic baru di Grup Telegram Agency (mis. `#Bali-Holiday`).
2. Kirim pesan pertama di Topic tersebut: *"Onboard klien baru: Bali Holiday..."* beserta info singkat/brief klien.
3. Lead Agent akan otomatis membuat folder di `03-Clients/` dan menambahkan baris baru di tabel ini.
