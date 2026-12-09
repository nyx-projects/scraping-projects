# Wibuku

Aplikasi Android **Wibuku - Nonton Anime** (`wibuku.app.wibuku`):
streaming anime subtitle Bahasa Indonesia, gratis, dengan download
offline, riwayat tontonan, dan notifikasi update.

## Ruang lingkup

Folder ini memetakan **permukaan publik** Wibuku dan memanen metadata
listing Google Play-nya. Wibuku tidak punya situs katalog atau API
publik yang ditemukan (domain `wibuku.app` hanya menayangkan halaman
kebijakan privasi); backend katalog/stream-nya privat di dalam aplikasi
Android dan **tidak dipetakan/dipanen** di proyek ini. Jadi tidak ada
panen katalog episode atau tautan stream di sini.

## Sumber data

- Listing: `https://play.google.com/store/apps/details?id=wibuku.app.wibuku`
- Peta permukaan publik: [ENDPOINTS.md](ENDPOINTS.md)

## Script

| File | Fungsi |
|---|---|
| `wibuku_scraper.py` | Ambil snapshot metadata listing Google Play |
| `test_wibuku_scraper.py` | Uji lokal melawan listing tiruan |

```bash
python3 wibuku_scraper.py                            # snapshot terbaru
python3 -m unittest test_wibuku_scraper -v           # tes lokal
```

Opsi lain: `--data-dir`, `--url`.

## Output

| File | Isi |
|---|---|
| `data/app.jsonl` | Satu snapshot listing per baris (judul, deskripsi, rating, jumlah rating, tanggal update, waktu ambil) |
| `data/app.done` | Penanda snapshot terakhir diambil |

Data `.jsonl` tidak di-commit (`.gitignore` root), mengikuti konvensi repo.

## Status

- Terverifikasi live 9 Des 2026: judul "Wibuku - Nonton Anime",
  rating ±4,33 dari ±353 ribu rating, terakhir diperbarui 10 Nov 2026.
- Scraper lulus uji lokal dan probe live listing.
- Katalog/stream: tidak dipanen (backend privat aplikasi, lihat di atas).
