# DataAutoResponder: Servis HP

Data untuk auto-reply BalasAI pada layanan servis HP. Isi file yang dicentang di `rules/`, `skills/`, dan `knowledge/` dikirim ke penyedia AI. README ini tidak dibaca aplikasi.

**Repo ini publik. Jangan simpan password, token, API key, database, atau data pelanggan.**

## rules/ (selalu aktif, maks. 8.000 karakter total)

| File | Isi |
|---|---|
| `01-aturan-umum.md` | Gaya bahasa dan batasan umum |
| `02-eskalasi.md` | Kapan diserahkan ke admin |
| `03-sapaan.md` | Panggil "Kak" |
| `04-topik-dan-tipe.md` | Jaga topik, tipe HP harus persis |
| `05-garansi-lcd.md` | LCD pecah atau retak |
| `06-amoled.md` | Pilihan AMOLED dan LCD Incell |

## skills/ (maks. 2 dipilih per pesan)

| File | Kasus |
|---|---|
| `terima-servis.md` | Keluhan dan permintaan servis |
| `tanya-biaya.md` | Harga, stok, nego, DP |
| `cek-status.md` | Status unit |
| `klaim-garansi.md` | Garansi dan retur |
| `lupa-kunci-frp.md` | Lupa kunci atau FRP |
| `antar-jemput.md` | Antar-jemput dan COD |
| `tangani-komplain.md` | Komplain dan refund |

## knowledge/ (dipilih sesuai kata pada pesan)

| File | Isi |
|---|---|
| `faq.md` | Pertanyaan umum |
| `layanan-dan-estimasi.md` | Jenis layanan dan lama pengerjaan |
| `pricelist.md` | Kisaran biaya jasa |
| `pricelist-ganti-lcd.md` | Harga LCD non-AMOLED per tipe |
| `hp-amoled.md` | Tipe AMOLED, inden 2-3 hari |

## Memperbarui data

- Harga LCD hanya diubah di `pricelist-ganti-lcd.md`, satu tipe per baris.
- Jangan menulis harga berbeda untuk tipe yang sama di dua file.
- Jangan unggah harga contoh atau isian kosong.
- Setelah mengubah file, sinkronkan di aplikasi dan pastikan file baru dicentang.

## Format skill

    ---
    name: nama-skill
    description: Penjelasan singkat
    keywords: kata, frasa pemicu
    ---
    Langkah yang harus diikuti AI.
