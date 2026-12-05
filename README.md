# Substack Posts Scraper — Export Any Publication's Posts

Every **post from any Substack publication** you paste in, exported **live, at run time**, straight from the publication's public RSS feed:

- **No login, no credentials, no scraping.** The feed is the same public XML any RSS reader fetches. You never hand over an account, and there is nothing to get banned for using.
- **Paste the URL you already have.** A publication URL (`https://<subdomain>.substack.com`) or a custom-domain publication URL — the Actor resolves the feed itself (`/feed`, then `/rss/` as fallback).
- **Full text included.** Every record carries the post's title, URL, publication date, author, categories, excerpt, full text (plain text) and word count — ready to archive, analyse or feed into your own pipeline.
- **Live at runtime.** Every record is fetched seconds before it lands in your dataset. No pre-built index, no stale snapshot.
- **Honest empty results.** A missing publication returns a named `publication_not_found` status item; an unparseable reference returns `invalid_input`; a feed with no posts returns `no_results`; rate limiting stops the run openly with `rate_limited`. Status items are always free — you pay only for records actually delivered.

Built for newsletter operators, researchers and sponsors who need a publication's archive — what it published, when, and what it said — without running their own infrastructure.

## Pricing (pay per event)

| Event | Price | When it is charged |
|---|---|---|
| Actor start | $0.00005 per GB of memory | Once, when the run starts |
| **Record Delivered** | **$0.001 / record** | For every post record in the dataset |

No subscriptions, no monthly minimums. **$1.00 per 1,000 records.** The run summary is stored in the key-value store, never in the dataset — you are never charged for a status item or a non-record.

## Quickstart

Run it with the default input and you get the latest posts from Stratechery by Ben Thompson. To export another publication, paste its URL — a Substack subdomain or a custom domain both work:

```json
{
  "publications": ["https://stratechery.com"],
  "maxPosts": 20,
  "includeFullText": true
}
```

Want a publication's archive for research? Set `"maxPosts": 20` and paste the publication URL — every record carries the post's full text and word count. Want an excerpt-only export for a lighter dataset? Set `"includeFullText": false`.

**Run it on a schedule:** schedule a daily run over the publications you track and diff each day's dataset against yesterday's to surface new posts — that diff is the product for a newsletter-monitoring feed or a publication-tracking report.

## Inputs

| Input | Type | Default | Notes |
|---|---|---|---|
| `publications` | array of strings | `["https://stratechery.com"]` | Publication URLs (`https://<subdomain>.substack.com` or a custom domain) or bare subdomains. |
| `maxPosts` | integer | 20 | Cap on posts delivered per publication (max 100; the feed itself usually holds the 10–20 most recent posts). |
| `includeFullText` | boolean | `true` | Include the post's full text (plain text). Turn off for an excerpt-only export. |

## Output — one record per post

| Field | Description |
|---|---|
| `publicationTitle` / `publicationUrl` / `publicationFeedUrl` | The publication (title, home URL, and the feed URL actually read). |
| `postTitle` / `postUrl` / `postGuid` | The post (title, public URL, feed ID). |
| `postPublishedAt` | When the post was published. |
| `postAuthor` | Author of the post, as named in the feed. |
| `postCategories` | Categories/tags from the feed for this post. |
| `postExcerpt` | The post's excerpt/subtitle from the feed (plain text). |
| `postFullText` | The post's full text, plain text stripped from the feed's HTML body (`null` when `includeFullText` is off, or when the public feed carries only an excerpt — e.g. paywalled posts). |
| `postWordCount` | Word count of the text actually delivered. |
| `postImageUrl` | Lead image URL where the feed carries one. |
| `fetchedAt` | When this record was pulled live from the feed. |

A per-publication run summary (outcomes, request and retry counts) is saved to the key-value store under `OUTPUT`.

### Sample records (real output)

From live runs of this Actor (pulled 2026-12-04):

Full-text post — Heather Cox Richardson's "December 3, 2026" (1,862 words in the dataset; `postFullText` shortened here for display):

```json
{
  "publicationTitle": "Letters from an American",
  "publicationUrl": "https://heathercoxrichardson.substack.com",
  "publicationFeedUrl": "https://heathercoxrichardson.substack.com/feed",
  "postTitle": "December 3, 2026",
  "postUrl": "https://heathercoxrichardson.substack.com/p/december-3-2026",
  "postGuid": "https://heathercoxrichardson.substack.com/p/december-3-2026",
  "postPublishedAt": "2026-12-04T05:13:54.000Z",
  "postAuthor": "Heather Cox Richardson",
  "postCategories": [],
  "postExcerpt": "“You guys want a public hearing?”",
  "postFullText": "“You guys want a public hearing? I have nothing to hide. See you on the 17th! LFG!!!”\n Commerce Secretary Howard Lutnick’s post from 5:27 yesterday evening was an unusual communication from a Cabinet official to the American people— “LFG” is shorthand for “Let’s F*cking Go”—but its evident panic was a good indication of what was to come today.\n […]",
  "postWordCount": 1862,
  "postImageUrl": null,
  "fetchedAt": "2026-12-04T14:35:24.940Z"
}
```

Excerpt-only post — Ben Thompson's "Sharp Tech on Video" (the public feed carries one line; the rest sits behind the paywall — see Limitations):

```json
{
  "publicationTitle": "Stratechery by Ben Thompson",
  "publicationUrl": "https://stratechery.com",
  "publicationFeedUrl": "https://stratechery.com/feed",
  "postTitle": "Sharp Tech on Video: The Future of Shopping, The Amazon Obstacle, Cryptography Concerns",
  "postUrl": "https://stratechery.com/2026/sharp-tech-on-video-the-future-of-shopping-the-amazon-obstacle-cryptography-concerns/",
  "postGuid": "https://stratechery.com/?p=21537",
  "postPublishedAt": "2026-12-04T11:34:51.000Z",
  "postAuthor": "Ben Thompson",
  "postCategories": [
    "Daily Update",
    "Sharp Tech Video"
  ],
  "postExcerpt": "Sharp Tech is available on video. You have three ways to consume it: YouTube, Spotify, and here on Stratechery",
  "postFullText": "Sharp Tech is available on video. You have three ways to consume it: YouTube, Spotify, and here on Stratechery",
  "postWordCount": 19,
  "postImageUrl": null,
  "fetchedAt": "2026-12-04T14:35:24.940Z"
}
```

## Use cases

- **Publication archiving** — a publication's posts, with full text, in one structured dataset: the archive for researchers, writers and newsletter operators tracking what a publication said and when.
- **Competitive tracking** — schedule daily runs over rival publications and diff for new posts; a new post is a signal about what a competitor is covering.
- **Sponsor scouting** — export a publication's recent posts to judge its topics, cadence and voice before reaching out — the record carries everything needed to qualify it.
- **Content research** — full-text exports feed directly into topic analysis, summarisation or search over a publication's back catalogue.

## Limitations (stated plainly)

- **The feed exposes no like/comment counts.** Substack's public RSS carries title, date, author, excerpt and full text only. Do not expect engagement numbers in these records.
- **The feed holds the most recent posts only.** Most publications expose their 10–20 latest posts in the feed. Older posts are out of scope for this Actor.
- **Paywalled posts appear with whatever the public feed carries.** Usually the excerpt only, with the body behind the paywall. `postWordCount` reflects the text actually delivered, and `postFullText` is null when the feed carries no body.
- **Very long posts are capped at 50,000 characters of plain text.** A 9,500-word interview still arrives complete in most cases, but the longest posts are truncated at the cap — `postWordCount` counts the text actually delivered.
- **The public archive API refuses naive calls.** Substack's `api/v1/publication/posts` returned 403 "Not authorized" on a direct probe (2026-12-04), so this Actor reads the RSS feed only — which is why the feed's item cap applies.
- **Some publications run on other platforms behind a custom domain.** Their RSS feeds parse the same way and are supported — the Actor reads the feed, not the platform.

## Support

Questions, a mode you want added, or a field that came back empty? Contact: **support@apitory.com** — issues are answered publicly in the Actor's Issues tab whenever possible.

---

*If this Actor helped you export Substack posts, please leave a short review — it helps other newsletter researchers discover it.*

## Related Actors

- **Bluesky Scraper — Profiles, Posts, Followers & Search** — profiles, author posts, followers, following and actor search from Bluesky's official public API. Pairs with this Actor when you track a community across Bluesky and Substack.
- **Bluesky Lists Export — Members & Starter Packs** — export the members of any list or starter pack from Bluesky's official public API.
- **Bluesky Engagement Export — Likes & Reposts** — export who liked and reposted any Bluesky post from the official public API.
- **Telegram Channel Scraper** — scrape any public Telegram channel's posts, live. Pairs with this Actor when you track a community across Telegram and Substack.
- **Telegram News Monitor** — monitor up to 10 Telegram news channels for new posts on a schedule. Same monitoring shape as this Actor's scheduled mode, for Telegram.
- **LinkedIn Jobs — Live API** — live job postings from LinkedIn's public guest route, with the same honest status items (no silent empty results).

---

## More from Apitory

Same family, different cut:

- [Bluesky Scraper — Profiles, Posts, Followers & Search](https://github.com/Apitory/bluesky-data-api) — run it on Apify: https://apify.com/apitory/bluesky-data-api
- [Bluesky Lists Export — Members & Starter Packs](https://github.com/Apitory/bluesky-lists-export) — run it on Apify: https://apify.com/apitory/bluesky-lists-export
- [Bluesky Engagement Export — Likes & Reposts](https://github.com/Apitory/bluesky-engagement-export) — run it on Apify: https://apify.com/apitory/bluesky-engagement-export
- [Telegram Channel Scraper](https://github.com/Apitory/telegram-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-channel-scraper
- [Telegram News Monitor](https://github.com/Apitory/telegram-news-monitor) — run it on Apify: https://apify.com/apitory/telegram-news-monitor
- [Telegram Crypto Channel Scraper](https://github.com/Apitory/telegram-crypto-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-crypto-channel-scraper

- [Substack Leaderboard Export — Top Publications by Category](https://github.com/Apitory/substack-leaderboard-export) — run it on Apify: https://apify.com/apitory/substack-leaderboard-export

- [Telegram Tech Channel Scraper — Tech & AI News](https://github.com/Apitory/telegram-tech-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-tech-channel-scraper

- [Telegram Finance Channel Scraper — Markets & Investing News](https://github.com/Apitory/telegram-finance-channel-scraper) — run it on Apify: https://apify.com/apitory/telegram-finance-channel-scraper

Full catalogue: https://apitory.com · All Actors: https://apify.com/apitory · All projects: https://github.com/Apitory
