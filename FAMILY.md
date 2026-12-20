# Madara family recipe template

This repository is the MangaVerse family registry for **WordPress Madara** sources.
The first provider, `apollcomics` (apollcomics.es, Spanish), is the family-template
proof: every site-specific value lives in a small set of knobs in
`recipes/apollcomics.recipe.json`, so the next Madara site (S2/S3) is a copy and
edit of the JSON plus the table below. The background and verification bar are in
[`mangaverse/.git/workit/plans/s1-proof-recipes-brief.md`] (internal plan; the
public contract is the SDK v2 recipe schema).

- Registry identity: `family.json` — `madara-family` / `madara-family-publisher` /
  `madara-family-key-1`, Pages base `https://brainervirus.github.io/mv-recipes-madara/`.
- Provider: `apollcomics`, version `1.0.0`, schema `v2`, GET-only, language `es`.
- Live ops: `search`, `browseLatest`, `browsePopular`, `detail`, `chapters`, `pages`
  (sections: `latest` → `browseLatest`, `popular` → `browsePopular`).

## Template knobs (change these per site)

| Knob | apollcomics value | How it was verified live |
| --- | --- | --- |
| `source` / origin | `https://apollcomics.es` | 200 on every operation; `apollcomics.xyz` answers 301 → `.es`, so it is **not** declared (the transport follows redirects; minimal domain list) |
| `domains` | `apollcomics.es`, `*.apollcomics.es`, `*.apollcomics.com`, `*.apollshort.xyz`, `*.vermanhwa.com` | Search cards and covers on `apollcomics.es`; chapter images on `cdn1.apollcomics.es`, `cdn1/cdn2.apollcomics.com`, `cdn2/cdn3.vermanhwa.com`, `www.apollshort.xyz`. Wildcards match subdomains only; the apex `.es` is declared separately |
| `languages` / operation `language` | `["es"]`; every operation `{"mode": "none"}` | Single-language site, no language query parameter; `capabilities` equals the operation names |
| `contentFlags` | `nsfw: true`, `suggestive: true`, `violence: true` | Catalogue carries `Smut`, `Maduro`, `Sin censura` and adult titles; also action/violence titles (`Acción`, e.g. El escuadrón V). Conservative when in doubt |
| `search` request | `GET /page/{page}/?s={query}&post_type=wp-manga`, `page` ≥ 1, `query` default `""` | `solo` page 1 vs page 2 → 10 + 10 distinct cards. No `limit` param; Madara serves 10 cards/page |
| `browseLatest` request | `GET /page/{page}/?s=&post_type=wp-manga&m_orderby=latest` | 10 cards/page; page 1 starts `las-manos-sanadoras-del-doctor`, page 2 starts `hipnotizame` |
| `browsePopular` request | `GET /page/{page}/?s=&post_type=wp-manga&m_orderby=views` | 10 cards/page; page 1 starts `dos-por-una1` (also verified `m_orderby=rating` → `crimen-y-castigo`, not mapped) |
| Search/browse cards | `items: ".c-tabs-item__content"`; title `h3 > a` (`mangaId` = href `path-segment` 1, `title` = `strip-html`), cover `img[data-src]` (`absolute-url`) | 10 cards per page; cover lives on `data-src`, not `src` |
| Series path | `GET /manga/{mangaId}/` — **not** `/serie/` or `/series/` | `apollcomics.es/manga/{slug}/` is canonical (`link rel=canonical`, `og:url`); `mangaId` is the slug |
| Detail selectors | `items: "body"`; `mangaId` `.summary_image > a[href]` (`path-segment` 1), `title` `.post-title > h1`, `description` `.description-summary`, `coverUrl` `.summary_image > a > img[data-src]`, `tags` `.genres-content > a` | `.wp-manga` matches twice on a series page (header + content), so the stable single item is `body` |
| Chapter list | `items: ".version-chap > li.wp-manga-chapter"`; `chapterId` `a[href]` `path-segment` 2, `title` `a` (`trim`), `index` `a` `split(" ", 1)`, `publishedAt` `.chapter-release-date` (`date-iso`) | Chapters are embedded on the series page (no separate endpoint). `chapterId` is the 3rd path segment of `/manga/{mangaId}/{chapterId}/`. `"Capitulo 113"`, `"Capítulo 8"`, `"Capitulo 13 - FIN"` → numeric index; date text e.g. `septiembre 3, 2025` → ISO |
| Pages | `GET /manga/{mangaId}/{chapterId}/`; `items: ".reading-content img.wp-manga-chapter-img"`, `imageUrl` = `data-src` (`absolute-url`) | `data-src` carries a leading space; `absolute-url` trims it. No `ts_reader` in ~80 sampled chapters; every sampled page has `data-src`. 79 pages (las-manos-sanadoras-del-doctor c1) and 9 pages (no-solo-como-amigos c1) ordered 0..N-1; first 3 HEAD 200 image/jpeg |

## Porting checklist for the next Madara site

1. Probe the live site with GET only (`curl`/Node `fetch` with a browser UA, polite
   sequential requests): confirm the host that serves today (no redirect-only host
   in `domains`), the series path (`/manga/{slug}/` here — check `/serie/`,
   `/series/`, `/webtoon/`), the search URL, the orderby values, the card markup
   and the chapter/reader markup (a cloned Madara theme keeps the same class
   names; YiiMadara/hand-rolled clones may differ).
2. Copy `recipes/apollcomics.recipe.json` → `recipes/<id>.recipe.json`, change
   `id`, `name`, `source`, `domains`, `languages`, `contentFlags` and the
   template knobs above. Keep the `language.mode: "none"` shape when the source
   has no language filter.
3. Keep each site's knobs isolated in the recipe JSON plus a row/section here;
   never fork the shared scripts, `index.html` or the CI workflow for a site.
4. Bump the family-wide `revision` in `family.json` on every release that changes
   a recipe, digest or key; commit the recipe and docs together.

## Grammar and runtime limits hit on this site

- **Detail map fields**: `RECIPE_MAP_FIELDS` has no author, artist, status or year
  field, and Madara puts them outside the maps. Genres map to `tags` (labels are
  deduplicated case-sensitively by the engine). `contentRating` is left unmapped:
  the series page has no rating markup and the closed transform set cannot map
  free-text genres (`Maduro`, `Sin censura`) onto the `safe|suggestive|mature|explicit`
  enum.
- **HTML selector combinators**: the SDK snapshot's selector matcher walks
  ancestors for descendant (` `) combinators up to the parser's document wrapper,
  whose `tagName` is `null`, and throws `Cannot read properties of null (reading
  'toLowerCase')`. The recipe therefore uses only child (`>`) combinators and
  single compounds (`h3 > a`, `.summary_image > a`, `.genres-content > a`,
  `.version-chap > li.wp-manga-chapter`). A descendant-chain selector such as
  `.post-title h3 a` crashes the live proof; keep copy-transforms on `>`/single
  compounds until the SDK fixes the root guard.
- **Selector `includeRoot` duplication**: map selection from an item element walks
  the item's children twice; scalar fields take the first match and `tags` dedupe
  labels, so results are clean, but multi-value fields can be doubled internally.
- **No page-size knob**: Madara hard-codes 10 series cards per archive page; the
  recipe paginates with `/page/{page}/`. Search/browse results are one page per
  call (`hasMore` is true when a page returned cards).
- **Chapter index fallback**: titles such as `"Capitulo 22.5"` parse to `22.5`;
  anomalous titles without a numeric first token (`"Capitulo -"`, `"Capitulo -
  Avance"`, `"capitulo-N"`, `"capitulo N"` — about 9 of 2,711 sampled) fail numeric
  coercion and the engine falls back to `index + 1` in document order (newest-first),
  then sorts chapters ascending by index. Duplicate release identities fall back
  to `chapterId`.
- **Chapter feed**: all chapters are embedded on the series page, so the v2
  `chapters` operation is single-request (`mode: "none"`) and reports
  `complete: true`; the engine caps a feed at its item limits for very long
  series.
- **CDN allowlist**: chapter images are served from several numbered CDN domains.
  Any new host observed later must be added to `domains` and `revision` bumped;
  the engine rejects undeclared hosts before fetching.
- **HTML-only, GET-only**: every operation is a direct GET of a server-rendered
  page (web parity). Madara's `admin-ajax` POST endpoints are intentionally unused.
