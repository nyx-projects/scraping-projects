# AniList GraphQL API — Peta Endpoint

Sumber: dokumentasi resmi AniList (docs.anilist.co). Semua data media publik
bisa dibaca tanpa auth; token hanya perlu untuk mutasi dan data privat user.

## Endpoint

| Method | URL | Keterangan |
|---|---|---|
| POST | `https://graphql.anilist.co` | Satu-satunya endpoint GraphQL; body JSON `{query, variables}` |

Header: `Content-Type: application/json`, `Accept: application/json`,
User-Agent deskriptif, dan `Referer` yang menamai proyek ini
(`https://github.com/nyx-projects/scraping-projects`). Tanpa `Referer`,
AniList menjawab `403` dengan pesan API "temporarily disabled" meski API
sebenarnya jalan untuk browser.

## Query yang dipakai scraper

```graphql
query ($page: Int, $perPage: Int, $type: MediaType) {
  Page(page: $page, perPage: $perPage) {
    pageInfo { currentPage hasNextPage }
    media(type: $type, sort: ID) {
      id idMal title { romaji english native }
      type format status description(asHtml: false)
      startDate { year month day } endDate { year month day }
      season seasonYear episodes duration chapters volumes
      countryOfOrigin source genres
      tags { id name rank isMediaSpoiler }
      averageScore meanScore popularity favourites isAdult siteUrl
      coverImage { extraLarge large medium color } bannerImage
      studios { edges { isMain node { id name isAnimationStudio } } }
      relations {
        edges {
          relationType
          node { id type format title { romaji english native } }
        }
      }
      updatedAt
    }
  }
}
```

Variabel: `page` mulai 1, `perPage` maks 50, `type` = `ANIME` atau `MANGA`.

Catatan pagination:

- Satu query `Page` hanya boleh meminta satu field data (`media` saja di
  sini); `pageInfo` boleh menyertainya.
- `pageInfo.total`/`lastPage` tidak selalu akurat; yang diandalkan hanya
  `hasNextPage`.
- Urutan `sort: ID` membuat pagination stabil untuk resume.

## Rate limit

- Normal 90 request/menit; saat API *degraded* 30 request/menit.
- Header respons: `X-RateLimit-Limit`, `X-RateLimit-Remaining`.
- `429` menyertakan `Retry-After` (detik) dan `X-RateLimit-Reset`
  (unix timestamp); body GraphQL berisi `errors` dengan status 429.
- Scraper memakai jeda bawaan 2,1 detik antar-request dan menunggu sesuai
  header di atas bila kena 429.

## Galat

Respons GraphQL bisa berisi array `errors` meski HTTP 200; scraper
memeriksanya dan berhenti dengan pesan galat apa adanya.
