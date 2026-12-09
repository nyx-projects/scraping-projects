# Coomer

Audit permukaan publik coomer.st, 9 Desember 2026, mengikuti standar
proyek scraping Akwila: hanya permukaan publik tanpa akun/login, tanpa
melewati autentikasi, tanpa data member, dan **metadata saja** — tidak ada
media/konten kreator yang diunduh, disimpan, atau ditampilkan, dan tidak
ada tautan file/media yang disimpan.

## Identitas target

- Situs arsip kreator dari layanan `onlyfans`, `fansly`, dan `candfans`
  (pasangan Kemono untuk layanan lain). Frontend SPA; API JSON di
  `/api/v1` (admin `/api/v2`), spesifikasi OpenAPI "Kemono API" 1.3.0
  tertanam di halaman `/documentation/api`.
- Katalog kreator terverifikasi live 9 Desember 2026:
  **220.004 kreator** (onlyfans 210.758, fansly 9.190, candfans 56)
  lewat satu request `GET /api/v1/creators` (±26,8 MB, ±3,4 detik).
  Jalur kedua dari spesifikasi (`creators.txt`) menjawab 404, jadi total
  hanya terverifikasi satu jalur.
- Total post menurut `GET /api/v1/posts`: `true_count` 106.720.558.
- Frontend resmi mengirim `Accept: text/css`; tanpa header itu API
  menjawab 403. Scraper memakai header yang sama seperti frontend resmi.
- Peta endpoint lengkap di [ENDPOINTS.md](ENDPOINTS.md): 60 operasi
  terpetakan, 19 endpoint publik terverifikasi live 200 (termasuk
  detail post, komentar, shares, dan fancards per kreator — sampel
  metadata diperluas hingga 25 item per daftar), `account` 401 tanpa login, `creators.txt` dan
  daftar revisi post uji 404. Yang tetap belum teruji: satu revisi,
  satu share, Discord, dan log importer (tidak ada id nyata), serta
  DM/search_hash/info file (sengaja tidak diuji, batas metadata).

## Batas

- Permukaan akun, favorit, moderator/admin, dan importer hanya dicatat,
  tidak diuji dan tidak dipakai. Importer tidak dijalankan.
- Sampel di `data/samples/` diperluas 9 Desember 2026: hingga 25
  item per daftar beserta total aslinya, semua field metadata
  non-konten apa adanya. URL media/path/nama file, judul/teks
  konten post, isi komentar/pengumuman, dan URL akun tertaut
  tetap disamarkan; `file`/`attachments`/`previews`/`videos`
  hanya jumlah + ekstensi/tipe + ukuran bila tersedia.
- Belum ada panen. Cakupan panen metadata diputuskan Akwila setelah audit.

## Skrip

- `coomer_scraper.py` — panen metadata katalog kreator dari
  `/api/v1/creators` ke `data/creators.jsonl`, dedupe per
  `(service, id)`, resumable, penanda `data/creators.done`,
  state di `data/state.json`. Opsi `--service`, `--limit`
  (panen sebagian), `--delay` (minimum 1,2 detik).
- `test_coomer_scraper.py` — 2 tes unit terhadap server palsu lokal,
  lulus 9 Desember 2026.

## Menjalankan ulang

```bash
cd coomer
python3 -m unittest test_coomer_scraper
python3 coomer_scraper.py            # katalog penuh, 1 request
python3 coomer_scraper.py --service fansly --limit 100
```

Estimasi dari laju terukur: katalog penuh adalah 1 request besar
(±3,4 detik + tulis 220.004 baris), jadi di bawah 1 menit. Profil per
kreator tidak termasuk scraper; 220.004 request profil pada jeda
1,3 detik berarti ±80 jam, tidak disarankan.
