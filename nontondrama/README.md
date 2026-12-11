# NontonDrama

Audit permukaan publik 2026-12-11. Domain dari user: **https://tv1.nontondrama.vip/**
(katalog drama/TV series sub Indo, label Lk21). Akses live dari server audit
terblokir Cloudflare ("Your request was blocked." di beranda dan katalog),
jadi struktur diverifikasi dari indeks pencarian (crawl 2026-12-09 untuk
beranda, 2026-12-07 untuk katalog 2025, 2026-12-05 untuk detail) dan
robots.txt yang berhasil dibuka live. Peta lengkap di `ENDPOINTS.md`.

## Hasil audit
- Beranda berisi bagian Terbaru, Series West, Series Asian, Terpopuler,
  Rekomendasi, dan filter tahun.
- Katalog per tahun di `/year/<yyyy>`, ±24 kartu/halaman; tahun 2025
  **34 halaman** (±800 judul). Kartu memuat rating, tahun, `EPS <n>` atau
  durasi film `HD hh:mm`, season `S.<n>`, genre, judul.
- Detail di `/<slug>-<yyyy>`, mis. `/the-judge-from-hell-2024`:
  tanggal rilis, kategori (Asian), status (Ongoing), rating, jumlah
  pengguna, episode terbaru (Season 1 Episode 14), genre, sinopsis,
  pemeran dari deskripsi, trailer YouTube, series terkait.
- robots.txt live: blok Cloudflare Managed (`Allow: /` untuk umum,
  `Disallow: /` untuk banyak crawler AI), penutup `Disallow:` kosong +
  `Sitemap: https://tv1.nontondrama.vip/sitemap.xml`.
- Belum terverifikasi karena terblokir live: pola pagination katalog,
  URL menu kategori/genre/negara, form pencarian, dan ada/tidaknya
  API JSON. Scraper menemukan pola pagination secara adaptif
  (`?page=N` → `/page/N` → `?halaman=N`, divalidasi dari judul baru).
- Sampel metadata dari indeks: 2 berkas JSON di `data/samples/`.

## Batas
Hanya metadata katalog publik (judul, rating, tahun, episode/season,
genre, sinopsis, episode terbaru, poster, trailer). Tautan
stream/download episode tidak diambil dan tidak disimpan. Tanpa melewati
autentikasi/CAPTCHA, tanpa data member. Scraper berhenti bersih pada
403/429 — dari jaringan yang terblokir seperti server audit, scraper
akan berhenti di request pertama dan itu perilaku yang benar.

## Skrip
- `nontondrama_scraper.py` — Python stdlib saja. Mode `catalog`
  (per tahun, dedupe per URL, penanda `data/catalog.done`, output
  `data/catalog.csv` + `data/catalog.jsonl`), mode `detail`
  (resumable lewat `data/detail.jsonl`, judul yang sudah ada dilewati),
  mode `all`. Jeda bawaan 2 detik, cek robots.txt, berhenti pada 403/429.
- `test_nontondrama_scraper.py` — 2 tes parser offline, lulus 2026-12-11.

```bash
python3 test_nontondrama_scraper.py
python3 nontondrama_scraper.py --self-test
python3 nontondrama_scraper.py --mode catalog --years 2025 --limit-pages 2
python3 nontondrama_scraper.py --mode detail --limit-detail 5
python3 nontondrama_scraper.py --mode catalog --years 2024 2025 2026
python3 nontondrama_scraper.py --mode detail --limit-detail 500   # bertahap, resume
```

## Estimasi panen metadata
Katalog satu tahun ±34 halaman ≈ **±1–2 menit** pada jeda 2 detik.
Detail 1 request/judul; katalog 2025 saja ±800 judul ≈ **±30 menit**,
karena itu detail dijalankan bertahap dengan `--limit-detail`.
Data besar (`*.jsonl`) tidak masuk git sesuai konvensi repo; bila panen
penuh dijalankan, arsipnya diterbitkan sebagai Release `nontondrama-data`.
Status: dokumentasi + scraper + sampel selesai 2026-12-11; tanpa panen
penuh, dan verifikasi live pagination/menu menunggu jaringan yang tidak
terblokir.
