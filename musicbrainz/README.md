# MusicBrainz

Metadata musik terbuka (artist, release-group, release, recording, label,
work, area, place, event, instrument, series, genre) dari MusicBrainz
Web Service v2. Pelengkap folder `spotify/` dan `ytmusic/`: MBID adalah
kunci kanonis untuk menyambungkan entitas musik antar-database.

## Sumber data

- API: `https://musicbrainz.org/ws/2/` (JSON via `fmt=json`), baca publik
  tanpa API key; wajib User-Agent bermakna dengan kontak.
- Peta endpoint lengkap: [ENDPOINTS.md](ENDPOINTS.md) — 13 entitas inti,
  lookup/browse/search, `inc=`, Cover Art Archive, dump MetaBrainz.
- Rate limit resmi 1 request/detik per IP (HTTP 503 bila terlampaui);
  scraper memakai jeda bawaan 1,1 detik.

## Script

| File | Fungsi |
|---|---|
| `musicbrainz_scraper.py` | Panen metadata per entitas via search WS/2, resumable |
| `test_musicbrainz_scraper.py` | Uji lokal melawan server WS/2 tiruan |

```bash
python3 musicbrainz_scraper.py                     # semua entitas bawaan
python3 musicbrainz_scraper.py --entity artist     # satu entitas
python3 musicbrainz_scraper.py --entity artist --query 'country:ID'
python3 musicbrainz_scraper.py --max-pages 2       # uji coba 2 halaman
python3 -m unittest test_musicbrainz_scraper -v    # tes lokal
```

Opsi lain: `--limit` (maks 100), `--delay`, `--start-offset`,
`--data-dir`, `--api-url`.

## Cara kerja

- Enumerasi memakai search WS/2 dengan query Lucene (bawaan `*` = semua
  entri), pagination `limit`/`offset`; genre memakai `/genre/all`.
- `--query` untuk subset terarah, mis. `country:ID`, `type:group`,
  `artist:"..."`. Mengganti query memulai enumerasi dari offset 0 lagi.
- Resumable: progres di `data/state.json`; menjalankan ulang melanjutkan
  dari offset terakhir, dan entri yang sudah ada tidak ditulis ulang
  (dedupe berdasarkan MBID).
- Selesai ditandai `data/<entity>.done`. Untuk panen ulang, hapus file
  `.done` (dan entri tipe itu di `state.json`), atau pakai
  `--start-offset 0`.
- Kredensial tidak pernah ditulis ke repo; baca publik tidak butuh key.

## Output

| File | Isi |
|---|---|
| `data/<entity>.jsonl` | Satu entitas per baris (JSON apa adanya dari WS/2) |
| `data/state.json` | Progres: query, offset berikutnya, total, total tersimpan per entitas |
| `data/<entity>.done` | Penanda entitas selesai dipanen |

Data `.jsonl` besar tidak di-commit (`.gitignore` root); arsip lengkap
sebagai GitHub Release mengikuti konvensi repo.

## Skala & status

- Terverifikasi live 9 Des 2026: genre total 2.230, artist total
  3.064.443. Pada limit 100 + jeda 1,1 detik, artist saja ≈ 9,4 jam;
  recording jauh lebih besar. Panen API cocok untuk subset terarah
  (`--query`), bukan salinan penuh.
- Salinan penuh yang otoritatif adalah dump JSON/PostgreSQL MetaBrainz
  yang terbit dua kali seminggu (lihat ENDPOINTS.md).
- Status: scraper siap 2026-12-09, lulus uji lokal dan probe live
  1 halaman; belum ada panen penuh.
