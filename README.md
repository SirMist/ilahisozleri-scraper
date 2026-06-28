[Ilahisozleri Scraper](https://apify.com/lofomachines/ilahisozleri-scraper?fpr=data)

# İlahi Sözleri Scraper — Turkish Ilahi Lyrics API & Bulk Downloader

Extract thousands of Turkish Islamic hymn lyrics (ilahi sözleri) from [ilahisozleri.net](https://ilahisozleri.net) in seconds. Search by keyword, collect every song from a specific artist, or download the entire archive — all structured, clean, and ready to use.

---

**🇹🇷 Türkçe açıklama için aşağıya bakın.**

---

## What You Can Do With This Actor

- **Build an ilahi lyrics database** — download hundreds of ilahi sözleri in one click and store them as structured JSON
- **Power your Islamic content app** — feed lyrics into your mobile app, website, or chatbot
- **Research Turkish religious music** — analyze song themes, artist repertoires, and category distributions
- **Create ilahi karaoke or lyric display apps** — get clean, line-by-line lyrics ready for display
- **Train NLP / AI models on Turkish religious text** — structured dataset with artist, title, categories, and full lyrics

---

## Why This Actor?

| Feature | Details |
| --- | --- |
| ⚡ Lightning fast | Cheerio-based HTML parser — no slow browser, no JavaScript rendering needed |
| 🔍 Three scraping modes | Search by keyword · All songs by artist · Full archive (A–Z) |
| 🌐 Full Turkish support | UTF-8 Turkish characters (ç, ğ, ı, ö, ş, ü) handled natively |
| 📦 Structured output | Artist, song title, full lyrics, categories, thumbnail URL, source URL |
| 🔄 Automatic pagination | Follows all listing pages automatically — no manual effort |
| 🛡️ Reliable | Auto-retry on failures, polite rate limiting, no proxy needed |

---

## How It Works

### 1. Search Mode — Find lyrics by keyword

Search across song titles, artist names, and lyric content. Perfect for finding all songs that contain a specific word or phrase.

**Input:**

```
{
    "mode": "search",
    "searchQuery": "kafesinde",
    "maxResults": 50
}
```

### 2. Artist Mode — Scrape all songs by an artist

Collect the complete discography of any artist on ilahisozleri.net. Paste the full artist URL or just the slug.

**Input:**

```
{
    "mode": "artist",
    "artistUrl": "fadil-aydin",
    "maxResults": 200
}
```

### 3. Full Crawl Mode — Download the entire archive

Crawl every song on the site, sorted alphabetically. Ideal for building a complete Turkish ilahi lyrics database.

**Input:**

```
{
    "mode": "fullCrawl",
    "maxResults": 10000
}
```

---

## Output Example

Each scraped song is saved as a structured JSON record:

```
{
    "url": "https://ilahisozleri.net/fadil-aydin/fadil-aydin-ey-sevgili.html",
    "artist": "Fadıl Aydın",
    "songTitle": "Ey Sevgili",
    "lyrics": "Ey sevgili...\n\nBir...",
    "categories": ["Fadıl Aydın"],
    "thumbnail": "https://ilahisozleri.net/wp-content/.../Fadil-Aydin.jpg",
    "scrapedAt": "2026-02-27T12:00:00.000Z"
}
```

Two ready-to-use dataset views in Apify Console:

- **Songs Overview** — artist, title, category, thumbnail, and URL at a glance
- **Full Lyrics** — complete lyrics text for every song

---

## Use Cases

- **İlahi sözleri uygulaması** geliştirmek isteyenler için ideal veri kaynağı
- **Dini içerik platformları** için toplu sözlük oluşturma
- **Yapay zeka ve NLP projeleri** için Türkçe dini metin veri seti
- **Araştırmacılar** için Türk ilahi müziği arşivi
- **Web siteleri ve mobil uygulamalar** için ilahi sözleri API alternatifi

---

## Türkçe Açıklama / Turkish Description

### İlahi Sözleri Scraper Nedir?

Bu Apify Actor, Türkiye'nin en büyük ilahi sözleri sitelerinden biri olan [ilahisozleri.net](https://ilahisozleri.net) üzerindeki binlerce ilahi sözünü otomatik olarak toplar ve yapılandırılmış JSON formatında sunar.

### Ne İşe Yarar?

- İlahi sözleri arama — Herhangi bir kelimeyle sözlerin içinde arama yapın
- Sanatçıya göre toplu indirme — Bir sanatçının tüm ilahilerini tek seferde çekin
- Tam arşiv taraması — Sitedeki tüm ilahileri A'dan Z'ye indirin

### Nasıl Kullanılır?

1. **Arama modu** (`mode: "search"`): Arama kutusuna kelimeyi girin (örneğin `kafesinde`, `Fadıl Aydın`, `Rahman`)
2. **Sanatçı modu** (`mode: "artist"`): Sanatçı URL'sini veya slug'ını girin (örneğin `fadil-aydin`)
3. **Tam tarama** (`mode: "fullCrawl"`): Tüm siteyi alfabetik sırayla tarar

### Çıktı Formatı

Her ilahi için şu bilgiler alınır:

- **Sanatçı adı** (artist)
- **İlahi adı** (songTitle)
- **Tam sözler** (lyrics)
- **Kategoriler** (categories)
- **Küçük resim URL'si** (thumbnail)
- **Kaynak sayfa URL'si** (url)

---

## Input Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `mode` | string | `search` | `search` · `artist` · `fullCrawl` |
| `searchQuery` | string | — | Keyword to search (required for search mode) |
| `artistUrl` | string | — | Artist URL or slug (required for artist mode) |
| `maxResults` | integer | `100` | Maximum number of songs to collect (1–10,000) |

---

## Related Keywords

ilahi sözleri, türkçe ilahi, dini müzik sözleri, islami şarkı sözleri, ilahi lyrics scraper, turkish nasheed lyrics, ilahi indir, dini içerik api, ilahisozleri scraper, apify türkçe, turkish islamic music, ilahi database, dini şiir, türk ilahileri