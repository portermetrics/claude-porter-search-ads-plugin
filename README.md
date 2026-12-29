# Search Ads by Porter Metrics

Paid search without the waste. Claude reviews search terms, keywords and bids on Google and Microsoft, reads Apple Search Ads, and prepares the changes for approval.

## What you can ask

- "Which search terms waste money on Google and Bing?"
- "Is Microsoft Ads cheaper than Google Ads for us?"
- "Which keywords lost Quality Score?"
- "Prepare negative keywords for both accounts."
- "How much impression share do we lose to budget?"
- "Connect my accounts."
- "Send this data to my Google Sheet every Monday."

## What is included

- **Commands:** `connect`, `performance`, `audit`, `report`, `export`, `search-terms` and `compare-engines`.
- **Skills:** google ads reporting, google ads audit, google ads search terms, google ads campaign management, microsoft ads reporting, microsoft ads audit, microsoft ads campaign management and search ads comparison, and Porter setup with blends, exports and reports.
- **From Porter's skill gallery:** `search-terms-audit`, `google-ads-ad-relevance-audit`, `google-ads-results-scraper`, `ad-landing-page-outline-builder`, `landing-page-hero-section-writer`.
- **Agents:** an analyst and a change reviewer. Neither of them changes anything.

## What it can do in your account

The plugin connects to Porter's server, which uses the official Google Ads API and the official Microsoft Advertising API with the access you grant when you sign in. Apple Search Ads works through the same server. Through it, Claude can:

- **Read** in Google Ads, campaigns, ad groups, ads, keywords, search terms, audiences and performance; in Microsoft Ads, campaigns, ad groups, ads, keywords, search queries and performance.
- **Create** in Google Ads, campaigns, ad groups, ads, keywords, negative keywords, assets, audiences and budgets; in Microsoft Ads, campaigns, ad groups, ads and keywords.
- **Change** in Google Ads, budgets, bids, targeting, content and status, including turning campaigns on, which **spends money**; in Microsoft Ads, budgets, bids, content and status, including turning campaigns on, which **spends money**.
- **Delete** in Google Ads, campaigns, ad groups, ads, keywords, assets and budgets; in Microsoft Ads, campaigns, ad groups, ads and keywords. Deleting cannot be undone.
- **Read and change** the other platforms of this server with the actions Porter has for them, such as creating, editing and deleting campaigns.
- **Create, change and delete** saved blends, scheduled exports and hosted reports in your Porter account.
- **Write** to the Google Sheet or BigQuery table you choose for an export.
- **Share** a report by link or by email with the people you name.
- **Send** to Porter a problem report, when you agree to it.

Claude asks before publishing, spending or deleting. You can keep approval on for every change in your connector settings.

## Data

Your questions go to Porter's server, and Porter queries the platform to answer them. The plugin installs no programs on your computer and has no hooks. To upload a file, Claude runs one short upload step that sends it to Porter or its file storage, and only for a file you choose. See the [privacy policy](https://portermetrics.com/en/privacy-policy/) and the [terms](https://portermetrics.com/en/tos/).

## Get started

```text
/plugin install porter-search-ads --marketplace portermetrics/claude-porter-search-ads-plugin
```

Sign in to Porter, or create your account there, and ask "connect my account". You need access to the accounts you want to use.

Support: support@portermetrics.com
