# DemonX Mihon Extensions

Custom Mihon/Tachimanga extension repository for Thai manga.

---

## Add to Your App

### Mihon (Android)
**More → Settings → Browse → Extension repos** → Add:
```
https://raw.githubusercontent.com/DemonX/mihon-extensions/main/index.min.json
```

### Tachimanga / Aniyomi (iOS)
**More → Settings → Browse → Extension repos** → Add:
```
https://raw.githubusercontent.com/DemonX/mihon-extensions/main/index.min.json
```

Then go to **Browse → Extensions** and install the extension(s) you want.

---

## Extensions

| Name | Language | Version | NSFW | Site |
|------|----------|---------|------|------|
| KumoManga | 🇹🇭 Thai | 1.4.10 | ✅ | [kumomanga.com](https://kumomanga.com) |
| NanoManga | 🇹🇭 Thai | 1.4.3 | ❌ | [nano-manga.com](https://nano-manga.com) |
| MangaJapan | 🇹🇭 Thai | 1.4.1 | ✅ | [มังงะญี่ปุ่น.com](https://xn--72cas2cj6a4hf4b5a8oc.com) |
| NiceOppaiTH | 🇹🇭 Thai | 1.4.8 | ✅ | [niceoppai.net](https://www.niceoppai.net) |
| MangaNeko | 🇹🇭 Thai | 1.4.2 | ❌ | [manga-neko.com](https://manga-neko.com) |
| OreManga | 🇹🇭 Thai | 1.4.4 | ✅ | [oremanga.net](https://www.oremanga.net) |
| DukeToon | 🇹🇭 Thai | 1.4.3 | ✅ | [sktoon.com](https://sktoon.com) (formerly duketoon.com) |
| Up-Manga | 🇹🇭 Thai | 1.4.33 | ✅ | [up-manga.com](https://www.up-manga.com) |

---

## KumoManga — kumomanga.com

Reads manga from [kumomanga.com](https://kumomanga.com/) (Thai manga site, rebuilt as Next.js SSR).

### Features
- 📚 Browse popular manga
- 🕒 Latest updates feed
- 🔍 Search by title
- 📖 Chapter reader with page images

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.10 | Full rewrite — kumomanga.com relaunched as Next.js site (HTML scraping, new URL structure) |
| 1.4.8 | Fix manga list page timeout; remove slow per-category thumbnail pre-fetch |
| 1.4.7 | Per-category thumbnail requests (reverted — caused timeout) |
| 1.4.6 | Embed covers in browse/search listings |
| 1.4.5 | Fix Observable.zip iOS incompatibility in manga details |
| 1.4.4 | Fix "No pages found" — regex on raw HTML + noscript bypass |
| 1.4.3 | Fix CDN blocking via bbb.webtoon168.com proxy for chapter pages |
| 1.4.2 | Fix missing manga title default causing silent serialization error |
| 1.4.1 | Initial release |

---

## NanoManga — nano-manga.com

Reads manga from [nano-manga.com](https://nano-manga.com/) (Thai Madara-theme WordPress site).

### Features
- 📚 Browse popular manga
- 🕒 Latest updates feed
- 🔍 Search by title
- 📖 Chapter reader with page images

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.3 | Fix chapter list URL (missing slash before ajax/chapters/) |
| 1.4.2 | Fix search results using wrong HTML selector |
| 1.4.1 | Initial release |

---

## MangaJapan — มังงะญี่ปุ่น.com

Reads manga from [มังงะญี่ปุ่น.com](https://xn--72cas2cj6a4hf4b5a8oc.com/) (Thai WordPress "mangastream" theme site, 18+).

### Features
- 📚 Browse popular manga
- 🕒 Latest updates feed
- 🔍 Search by title
- 📖 Chapter reader with page images

### Notes
- Chapter images are loaded from `ts_reader.run(...)` JavaScript — handled automatically.
- Contains adult/hentai/doujin content (NSFW).

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.1 | Initial release |

---

## NiceOppaiTH — niceoppai.net

Reads manga from [niceoppai.net](https://www.niceoppai.net/) (Thai custom WordPress manga site, NSFW).

### Features
- 📚 Browse popular manga
- 🕒 Latest updates feed
- 🔍 Search by title
- 📖 Chapter reader with page images
- ⚠️ Contains adult content (NSFW)

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.8 | Fix malformed image URLs: Kotlin `"\/"` == `"/"` so backslash-strip was a no-op; use `replace("\\", "")` to actually remove backslashes from JSON-escaped `\/` slashes |
| 1.4.7 | Fix chapter images not loading: wrong `}(` vs `)(` separator in packer decoder + URL regex broken by escaped slashes (`\/`) |
| 1.4.6 | Fix chapter page loading: site changed to scrambled puzzle image format (NPSGTHI renderer); rewrote packer decoder with robust args extraction and URL unescaping |
| 1.4.5 | Fix broken browse/details/chapters: site redesigned HTML (fcard layout, series__facts, chlist__rows) |
| 1.4.4 | Fix chapter image loading for chapters using obfuscated JS (p,a,c,k,e,d packer) rendering |
| 1.4.3 | Fix search: use autocomplete GET API (/wpm-ajx/mng-sch-lst/?q=) — no Cloudflare blocking |
| 1.4.2 | Rename to NiceOppaiTH to avoid conflicts with other repos |
| 1.4.1 | Initial release |

---

## MangaNeko — manga-neko.com

Reads manga from [manga-neko.com](https://manga-neko.com/) (Thai manga site using the MangaReader theme).

### Features
- 📚 Browse popular manga
- 🕒 Latest updates feed
- 🔍 Search by title
- 📖 Chapter reader with page images

### Notes
- Images are loaded from `ts_reader.run()` JSON data embedded in the chapter page
- Chapter dates use Thai month names (auto-translated to English for parsing)

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.1 | Initial release |

---

## OreManga — oremanga.net

Reads manga from [oremanga.net](https://www.oremanga.net/) (Thai manga site with a large catalog, NSFW).

### Features
- Browse popular manga
- Latest updates feed
- Search by title
- Browse with filters (order, status, type, genre)
- Chapter reader with page images

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.4 | Fix list/search/details/chapters/pages not loading: site was rebuilt as a Next.js app; rewritten on its JSON API (`/api/v1/series`, `/api/v1/search`, `/api/v1/series/{slug}/chapters/{n}`). Author/Year filters removed (unsupported). Old chapter links are replaced after a library refresh |
| 1.4.3 | Fix reader: select images from `div.reader-area-main`; collect both plain `<img>` and `<canvas data-url>` elements in DOM order |
| 1.4.2 | Fix manga listing: correct URL pattern, item selector (`div.flexbox2-item`), field names (`order`/`title`), chapter/detail selectors |
| 1.4.1 | Initial release |

---

## DukeToon — sktoon.com

Reads Thai-translated manga/manhwa/manhua from [sktoon.com](https://sktoon.com/) (the site formerly known as duketoon.com).

### Features
- Browse popular manga
- Latest updates feed
- Search by title
- Chapter list with dates
- ⚠️ Reading pages is **not supported**: the site now loads images through an encrypted, Turnstile-protected API. Open chapters via WebView instead.

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.3 | Fix browse/search/details/chapters not loading: site moved to sktoon.com and changed its markup; now parses server-rendered HTML. Reader pages are blocked by the site's Turnstile/encryption and show an explanatory error |
| 1.4.2 | Fix pagination: use `/browse/page/N?sort=...` URL pattern |
| 1.4.1 | Initial release |

---

## Up-Manga — up-manga.com

Reads Thai-translated manga/manhwa/manhua from [up-manga.com](https://www.up-manga.com/) (WordPress, MangaThemesia-based).

### Features
- Browse popular manga
- Latest updates feed
- Search by title (Thai or English)
- Filters: order, status, type, genre
- Chapter reader with page images
- Author / artist, genres, status and Thai chapter dates

### Changelog

| Version | Changes |
|---------|---------|
| 1.4.33 | Initial release (MangaThemesia theme; Thai date format, author/artist labels, chapter numbers from `data-num`) |
