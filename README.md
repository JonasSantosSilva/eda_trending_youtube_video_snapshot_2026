# YouTube Trending Videos — EDA (Feb 2026 Snapshot)

Deep dive into a Feb 2026 YouTube trending snapshot covering 11 markets and 178k videos. Surfaces cross-country engagement differences, top-performing categories, and content age on the trending page.

## Dataset

- **Source:** YouTube Trending Videos Stats 2026
- **Coverage:** 11 countries — BR, CA, DE, FR, GB, IN, JP, KR, MX, RU, US
- **Records:** 178,399 (single snapshot: 2026-02-26)
- **Columns:** video_id, trending_date, title, channel_title, views, likes, dislikes, publish_time, category_id, tags, comments, channel_id, description

## Notebook Structure

| Section | Content |
|---|---|
| 1 | Load & Clean — parsing, derived columns, engagement rates |
| 2 | Cross-Country Comparison — median engagement, top channels per country |
| 3 | Content Category Analysis — global distribution, country×category heatmap |
| 4 | Engagement Metrics — distributions, correlation, like rate by category |
| 5 | Temporal Analysis — publish year breakdown, days-to-trending by category |
| 6 | Summary Insights |

## Key Findings

- MX, RU, and CA show the highest median views per trending snapshot
- Gaming (~43%), Music (~25%), and Entertainment (~16%) dominate globally
- Views and likes are highly correlated (~0.77); Education and Howto & Style have the highest engagement rates
- Median time from publish to trending is 190 days; News & Politics trends in ~2 days vs Music at ~277 days
- Dislikes column is all zeros — YouTube removed public dislike counts

## Requirements

```
pandas
numpy
matplotlib
seaborn
```

## Authors

**Jonas dos Santos Silva**
Electronics Engineer / Data Scientist
eng.jonas.s@gmail.com

**Co-author:** Claude (Anthropic) — claude.ai/code
