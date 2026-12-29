# Phase 1 feature spec: news collection and storage

Status: draft

## 1. RSS sources

| Publisher | Feed URL | Coverage |
|---|---|---|
| NDTV | https://feeds.feedburner.com/ndtvnews-india-news | India |
| BBC | https://feeds.bbci.co.uk/news/world/rss.xml | World |
| The Hindu | https://www.thehindu.com/news/national/feeder/default.rss | India |

English only. Indian Express may be added later.

### What we saw on 2026-12-29
- NDTV (20 items): `content:encoded` mostly repeats `description`; one item also had an `<iframe>`. Dates use +0530.
- BBC (25 items): no `content:encoded`. Dates use GMT. Some links are videos.
- The Hindu: title, link, description and date present. `content:encoded` not checked.

### Rules
1. Before comparing or saving a link, remove everything from `#` onwards and remove known tracking parameters (`at_medium`, `at_campaign`, `utm_...`). Keep all other parameters.
2. Remove HTML from text before saving it.
3. A missing `content:encoded` is normal and must not cause an error.
4. Use `pubDate` for ordering, not the position in the feed. Store all times in UTC.
5. If one feed fails, continue with the others.
6. Keep video items. They have a title and description, so they can be searched.

### Agreed
- Phase 1 stores the feed's title and description only. Fetching opening paragraphs (spec 1.1, change 4) is added before Phase 2.

### Open questions
- Do NDTV, BBC and The Hindu terms of use allow this use?
