---
name: search-ads-comparison
description: Compare paid search on Google Ads, Microsoft Ads and Apple Search Ads. Use for questions about several search ad platforms, or to move keywords and budget between them.
---

# Search Ads: comparison

1. Agree on the period and the conversion that counts. One query per platform.
2. Separate branded from generic searches on both sides before comparing CPA.
3. Compare the same keywords: Microsoft has less volume, so use longer periods.
4. Before moving budget, look at the impression share lost to budget on the platform that wins.
5. For Apple Search Ads, find the field names with `list_fields` and the actions with `list_actions` before using them.

| Figure | Fields |
|---|---|
| Spend | `cost_micros` (Google, already in currency), `Spend` (Microsoft) |
| Search term | `search_term` (Google), `SearchQuery` (Microsoft) |
| Impression share | `search_impression_share` (Google), `ImpressionSharePercent` (Microsoft) |

Every `query_data` call names its `connector`. The same account can be listed once per company, with the same data: any connected one works. When one source fails, show the others and say which one is missing.
