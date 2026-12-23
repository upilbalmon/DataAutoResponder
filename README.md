# DataAutoResponder: Servis HP

Data untuk auto-reply BalasAI pada layanan servis HP. Isi file terpilih di `rules/`, `skills/`, dan `knowledge/` dikirim ke penyedia AI. README ini tidak dibaca aplikasi.

**Jangan simpan password, token, API key, atau data pelanggan di repo ini.**

## Struktur

- `rules/`: aturan yang selalu aktif (maks. 8.000 karakter total).
- `skills/`: alur per kasus, maks. 2 dipilih per pesan (total 4.000 karakter).
- `knowledge/`: fakta toko, dipilih per bagian judul sesuai kata pada pesan (maks. 8.000 karakter).

## Daftar skill

| File | Kasus |
|---|---|
| `terima-servis.md` | Keluhan dan permintaan servis |
| `tanya-biaya.md` | Harga, stok, nego, DP |
| `cek-status.md` | Status unit |
| `klaim-garansi.md` | Garansi dan retur |
| `lupa-kunci-frp.md` | Lupa kunci atau FRP |
| `antar-jemput.md` | Antar-jemput dan COD |
| `tangani-komplain.md` | Komplain dan refund |

## Format skill

    ---
    name: nama-skill
    description: Penjelasan singkat
    keywords: kata, frasa pemicu
    ---
    Langkah yang harus diikuti AI.

Tanpa `keywords`, skill jarang atau tidak pernah terpilih.

## Cara pakai

1. Masukkan URL repo di bagian sumber GitHub BalasAI.
2. Sinkronkan, lalu centang file baru jika belum aktif.
3. Sinkronkan lagi setiap kali file diubah.

Isi hanya dengan fakta yang benar. Jangan tulis harga atau stok contoh.
