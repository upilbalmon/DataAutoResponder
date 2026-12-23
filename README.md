# DataAutoResponder — Servis HP

Repositori ini menyimpan dataset konfigurasi, aturan perilaku AI, skenario khusus, dan basis pengetahuan untuk auto-responder layanan **servis HP**. Seluruh isi file di bawah ini dikirim ke penyedia AI saat runtime, jadi **jangan simpan password, token, API key, atau data pribadi pelanggan** di dalam repo.

## Struktur Folder

- `rules/` — Aturan inti yang selalu aktif di setiap percakapan (persona, anti-halusinasi, keamanan data, batas eskalasi).
- `skills/` — Alur penanganan kasus spesifik yang dipilih berdasarkan keyword/intent (misalnya: cek status servis, klaim garansi, lupa kunci/FRP, negosiasi/DP).
- `knowledge/` — Data rujukan faktual untuk menjawab pertanyaan pelanggan (FAQ, jam buka, daftar layanan, kebijakan garansi, stok/katalog).

## Rekomendasi Penamaan File

```text
DataAutoResponder/
├── README.md
├── rules/
│   ├── 01-aturan-umum.md
│   └── 02-aturan-ai.yaml        # atau .json / .md sesuai loader agent
├── skills/
│   ├── cek-status.md
│   ├── klaim-garansi.md
│   └── lupa-kunci-frp.md
└── knowledge/
    ├── faq.md
    ├── layanan-dan-estimasi.md
    └── kebijakan-pembayaran-dp.md
