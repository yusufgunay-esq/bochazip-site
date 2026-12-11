<div align="center">

<img src="img/simge.svg" width="88" alt="BochaZip: a petrol-green archive mark on paper">

# BOCHAZIP

**Opens even when space is short.**

A Windows 11 archive tool that shrinks the archive as it extracts.

[**Open the site**](https://yusufgunay-esq.github.io/bochazip-site/) · [Türkçe](https://yusufgunay-esq.github.io/bochazip-site/tr/) · [Microsoft Store](https://apps.microsoft.com/detail/9nf94330sr72)

<img src="img/en/ekran-01.webp" alt="BochaZip extracting in place: the archive shrinks as the files land" width="760">

</div>

---

Most archive tools ask for room twice. A disk with 100 GB free, a 70 GB zip to open, and the tool wants another 70 GB for the extracted copy before it deletes the archive. The job stops halfway.

**BochaZip spends the archive itself.** Each verified file is cut out of the archive as it lands. The archive and the extracted files never sit on disk at full size at the same time, so there is no need for a second copy. A 70 GB zip opens on a 100 GB disk and leaves room to spare.

## What it does

- **Extract in place.** ZIP/ZIP64, split ZIP, TAR, TAR.GZ, TAR.XZ, TAR.ZST, multi-block 7z and non-solid RAR. The archive shrinks while the files arrive.
- **See the space first.** The space map shows free space, the room the extraction needs and what in-place extraction saves, before the job starts.
- **Crash-safe by design.** A journal is written first. Every file is verified after it is written. Nothing is cut from the archive before the size and Windows Security checks pass. An interrupted job resumes where it stopped or returns the archive to its intact state.
- **Look inside without extracting.** Browse an archive like a folder, search it, and press Space to preview text, JSON, SVG and images.
- **Edit without unpacking.** Add, delete and rename files inside ZIP, 7z and tar archives. Ctrl+K reaches every command.
- **Opens widely.** ZIP, ZIPX, 7z, RAR 4/5, TAR, GZ, XZ, BZ2, ZST, CAB, ISO/UDF, WIM, DMG, DEB, RPM, APK and JAR. Creates ZIP, 7z and TAR.GZ.
- **Private and offline.** No telemetry, no account, no ads, no trackers. Files never leave the computer. Zip slip and symbolic links are rejected, and suspicious expansions stop with a warning.

## Inside

<img src="img/en/ekran-02.webp" width="49%" alt="Browse an archive like a folder and preview a file with Space"> <img src="img/en/ekran-03.webp" width="49%" alt="Edit inside a ZIP, 7z or tar archive without unpacking it">

<img src="img/en/ekran-04.webp" width="49%" alt="Create a password-protected archive with AES-256"> <img src="img/en/ekran-06.webp" width="49%" alt="Recover what can be saved from a damaged zip archive">

## Get it

BochaZip is on the [Microsoft Store](https://apps.microsoft.com/detail/9nf94330sr72) with a 7-day full trial and a one-time purchase. No subscription. After the trial you can still open archives and look inside; extracting, creating and editing need the purchase.

Windows 10 and Windows 11, x64. The interface is in English and Turkish, light and dark.

## Türkçe

**BochaZip**, Windows 11 için bir arşiv aracıdır. Arşivi açarken küçültür: çıkan dosya arşivden düşer, ikinci bir kopya için yer istemez. 100 GB boş diskte 70 GB'lık bir zip'i açar. ZIP, 7z, RAR, CAB, ISO, TAR, GZ, XZ, BZ2 ve ZST okur; ZIP, 7z ve TAR.GZ oluşturur. Çevrimdışı çalışır; telemetri, hesap, reklam ve izleyici içermez. Microsoft Store'da 7 gün tam deneme ve tek seferlik satın alma ile sunulur.

[Türkçe ürün sayfası](https://yusufgunay-esq.github.io/bochazip-site/tr/)

## This repository

The public product page: two static pages, English at the root and Turkish under `tr/`, served from the `main` branch root by GitHub Pages. It holds **only** the site: HTML, CSS, one small vanilla script, the brand fonts and the store artwork. The application source lives in a private repository.

| Path | Role |
|---|---|
| `index.html` | English page: metadata, `hreflang` pair, `WebSite` + `SoftwareApplication` + `FAQPage` JSON-LD |
| `tr/index.html` | Turkish page, same structure and copy |
| `gizlilik/index.html` | Privacy policy in Turkish and English, one page |
| `404.html` | Branded not-found page, `noindex` |
| `stil.css` | The app's own design tokens: paper and petrol, Fraunces with Inter, light and dark, layout |
| `site.mjs` | The interactive space ledger and the entrance reveals |
| `yazi/` | Self-hosted WOFF2 subsets, `latin` + `latin-ext` so Turkish glyphs are correct |
| `img/` | Store artwork as WebP, the icon, the studio mark, the TR and EN OG cards |
| `llms.txt`, `sitemap.xml`, `robots.txt`, `site.webmanifest` | Discovery for search engines and AI assistants |

**The page is its own argument.** Set the archive size and free space, and the ledger compares an ordinary tool with BochaZip. Press Play and the archive bar shrinks into the files bar while the total stays flat. The motion runs once, and `prefers-reduced-motion` skips to the resolved state.

### Work on it

```bash
npx serve .
```

- Every claim on the page is true in the app today. Copy follows the store listing; nothing ships here before it ships there.
- Motion uses `transform` and `opacity` only, with a reduced-motion path for every state.
- Both languages change together. Edit `index.html` and `tr/index.html` in the same commit.
- Turkish is a test case, not a translation: check `ı İ ş ğ ç ö ü` on a real screen.
- `stil.css` tokens mirror the app's `:root` block. Change them in both places.

### Checks

Rendered in a real browser at 1440 desktop and a throttled 390 phone: no serious axe findings, no console errors, no failed requests, no horizontal overflow, CLS 0. LCP is about 0.6 s on desktop and 1.4 s on slow 4G. The design audit reports 0 FAIL on both pages.

The JSON-LD carries no `aggregateRating`: never add a rating that no one gave.

### Publishing

GitHub Pages publishes the `main` branch root; push and it is live. If the site moves to its own domain, update the canonical URL, the `hreflang` pairs, the Open Graph URLs, `sitemap.xml` and `llms.txt` in the same commit, then re-ping the IndexNow key file at the root.

## License

Site text and artwork © 2026 GÜNAY. All rights reserved. See [LICENSE](LICENSE). The site may be viewed; its code, images and text may not be reused without written permission.

BochaZip is a product of Günay Studio, founded by Yusuf GÜNAY.
