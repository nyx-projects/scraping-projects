# Scraper Shinigami — s1.shinigami.mx via api.shinigami.io

Situsnya SPA di belakang Cloudflare (request langsung ke webnya dari server ini ditolak 403),
tapi data datang dari API terpisah yang **terbuka dan bisa diakses langsung**:
`https://api.shinigami.io`. Endpoint ditemukan dari source code ekstensi Mihon/Keiyoushi
(github.com/keiyoushi/extensions-source, `src/id/shinigami/Shinigami.kt`).

## Endpoint (semua terverifikasi 3 Des 2026)

| Endpoint | Isi |
|---|---|
| `GET /v1/manga/list?offset&limit&sort=popularity\|latest&q` | daftar series: judul, judul alternatif, bookmark_count, view, cover, deskripsi, dll |
| `GET /v1/manga/detail/{manga_id}` | detail series + taksonomi (Author, Artist, Genre, Format) + rating |
| `GET /v1/chapter/{manga_id}/list?cursor&limit=100` | daftar chapter per series (paginasi cursor) |
| `GET /v1/chapter/detail/{chapter_id}` | `base_url` + `chapter.path` + daftar nama file = URL semua gambar |
| `GET /v1/taxonomy/list?type=...` | 8 tipe: genre, theme, author, artist, format, types, category, subformat |

Endpoint lain yang terverifikasi ada (probe 3 Des 2026):
- `GET /` → `{"message":"welcome to an izanami api"}` (nama backend: Izanami)
- `GET /v1/announcement/list` → 200 (saat dicek datanya kosong) — tersimpan di `data/announcement.json`
- `GET /v1/manga/top` → peringkat series (cursor) — lengkap 1.629 item di `data/manga_top.json`
- `GET /v1/manga/recommendation/lists` → daftar rekomendasi — `data/manga_recommendations.json`
- `GET /v1/chapter/comment/list` → endpoint lama, BUKAN yang dipakai SPA (selalu `data: null`)

## API Komentar (ditemukan dari bundle JS SPA, diambil via proxy residential)
SPA dimuat dari `s1.shinigami.mx/assets/index-*.js`. Di dalamnya:
- Base API utama: `https://api.shinigami.io/v1` · Base komentar: `https://api.shinigami.io/comment/api/v2`
- `GET /comment/api/v2/comments?page_key&offset&limit&sort_by` — format page_key:
  chapter = `manga:{manga_id}:chapter:{chapter_id}`, series = `manga:{manga_id}`, komunitas = `post:{id}`
- `GET /comment/api/v2/stats/page_comment_info?page_keys=` — jumlah komentar per page_key
- Route SPA lain di bundle: `/manga/top`, `/manga/recommendation/lists`, `/user/me`, `/user/detail`,
  `/users/leaderboard`, `/votes/comment/batch`, `/chapter/add-view`, `/history/add|remove`, `/bookmark/add|remove|get-by-manga/{id}`
- Dump komentar: `dump_comments.py` → `data/comments/comments.jsonl`
- Keluarga member (ada, butuh header `Authorization`, 401 tanpa token): `GET /v1/bookmark/list`, `GET /v1/history/list` (riwayat baca server-side!), `GET /v1/user/{username}/profile`
- Terbukti TIDAK ada: `/docs`, `/openapi.json`, `/v1/home`, `/v1/banner/list`, `/v1/manga/search` (search = `manga/list?q=`), `/v1/manga/popular`, `/v1/config`

Header cukup `Accept: application/json` (+ `DNT: 1`, `Sec-GPC: 1` seperti ekstensi).
ID memakai UUID: web `/series/{uuid}` dan `/chapter/{uuid}` sama dengan ID di API.
Gambar di `cdn.shinigami.gg/chapter/manga_{seriesUUID}/chapter_{chapterUUID}/page-*.jpg`.

## Jalan

```bash
.venv/bin/python shinigami_scraper.py all   # taxonomy -> list -> detail -> chapters -> pages
```

Resumable via `data/*.done`. Output di `data/`: `tax_*.json`, `series.jsonl`,
`series_detail.jsonl`, `chapters.jsonl`, `chapter_pages.jsonl`.
Full run pertama dimulai 3 Des 2026 09:56 WIB (log: `full_run.log`).

## Status: SELESAI (3 Des 2026)

Semua fase tuntas terverifikasi:

| Data | Jumlah |
|---|---|
| Taksonomi (8 tipe, termasuk author 2.412) | lengkap |
| Series (`series.jsonl`) + detail (`series_detail.jsonl`) | 1.000 |
| Chapter (`chapters.jsonl`) | 95.122 |
| Daftar URL gambar per chapter (`chapter_pages.jsonl`) | 95.122 |
| Chapter berkomentar (`comments/comments.jsonl`) | 51.547 |
| `manga_top.json` | 1.629 |
| Member: bookmark 113, riwayat baca 169 (`data/member/`) | lengkap |

## Data member

Login lewat WorkOS AuthKit (`portal.shinigami.io`); sesi = JWT di localStorage
`auth-storage` (`state.token`, umur ±30 menit) + `workos:refresh-token`.
`fetch_member.py` membaca token dari stdin (tidak pernah disimpan) dan mengambil
`GET /v1/bookmark/list` + `GET /v1/history/list` — keduanya berpaginasi **cursor**
(`meta.next_cursor`); parameter `offset` diabaikan server. Berbeda dengan komiku,
riwayat baca Shinigami tersimpan di server.

## Arsip data besar

File besar (`chapters.jsonl`, `chapter_pages.jsonl`, `comments/comments.jsonl`,
total ±1 GB) tidak masuk git — tersedia sebagai aset rilis **shinigami-data**
di repository ini (`shinigami-data.zip`).
