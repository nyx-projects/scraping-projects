# OmnifyAnime

REST API metadata/streaming anime, donghua, dan komik dari OmnifyLabs di
`https://anime.omnifylabs.sbs/` (versi 1.5.0, status online, terverifikasi
live 2026-12-09).

## Hasil audit

- Root publik `GET /` memuat 41 entri endpoint contoh (26 anime,
  15 komik) beserta cara autentikasi. Peta lengkapnya di `ENDPOINTS.md`.
- `GET /health` publik dan sehat; `/docs` dan `/openapi.json` menjawab 404.
- Endpoint data terkunci API key: 8 endpoint representatif anime+komik yang
  diuji tanpa key semuanya menjawab HTTP 401 `UNAUTHORIZED`.
- Sampel root, health, 404, dan galat autentikasi ada di `data/samples/`.
- Belum ada panen dan belum ada sampel data: API key milik Akwila belum
  diberikan. Registrasi key menurut root lewat bot Telegram
  @omnifylabs1_bot; proyek ini tidak mendaftar dan tidak melewati
  autentikasi.

## Skrip

- `omnifyanime_scraper.py` — memanen metadata katalog `GET /anime/list`
  berpaginasi (resumable lewat `data/state.json`, dedupe id/slug, penanda
  `data/anime.done`, jeda bawaan 1,3 detik, berhenti bersih pada
  401/403/429). Tidak mengambil stream.
- `test_omnifyanime_scraper.py` — tes terhadap server palsu lokal.

## Menjalankan ulang

```bash
export OMNIFYANIME_API_KEY=<key milik sendiri>
python3 omnifyanime_scraper.py
```

Tanpa `OMNIFYANIME_API_KEY` scraper berhenti dengan pesan jelas. Key hanya
dibaca dari environment dan dikirim sebagai header `X-API-Key`; jangan
tulis key ke repo. Batas laju resmi tidak dinyatakan di root, jadi jeda
bawaan dijaga di atas 1,2 detik.
