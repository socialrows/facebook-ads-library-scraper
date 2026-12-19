# Facebook Ads Library Scraper

Get Facebook and Instagram ads from the Meta Ad Library as a CSV file for Excel or as JSON: by word, by company, with the words spoken in video ads.

A small Python program for the Meta Ad Library. Search ads by word, list everything a company is running, and save texts, links, dates and platforms into a file. It covers ads for any product, and you need no Meta developer account.

## Start

1. Download [facebook_ads_library_scraper.py](https://raw.githubusercontent.com/socialrows/facebook-ads-library-scraper/main/facebook_ads_library_scraper.py). It needs Python 3.9 or newer and no other packages.
2. Create a free key at [socialrows.com](https://socialrows.com/dashboard/api-keys). 100 requests are free, no card needed.
3. Open the file and put your key where it says `YOUR_API_KEY`. Or set it as `SOCIALROWS_API_KEY`, that is safer if you share your code.

Then try it:

**What is a competitor advertising in Germany?**

```
python facebook_ads_library_scraper.py search hoka --country DE --most 100 --out ads.csv
```

**Find the page_id of a company**

```
python facebook_ads_library_scraper.py companies hoka
```

**Which ads did they stop?**

```
python facebook_ads_library_scraper.py search "hoka" --status inactive --out old-ads.csv
```

## What you get

Real rows from `search hoka running shoes`, shortened. The file has more columns, such as the link of every row.

| started_at | page_name | body | call_to_action |
|---|---|---|---|
| 2026-09-25 | HOKA | You were so close to your new favorite pair of shoes. | Shop now |
| 2026-08-01 | Senior Health Insider | Here are four shoes that are destroying your feet. I see folks wearing | Learn more |
| 2026-07-22 | Senior Health Insider | Here are four shoes that are destroying your feet. I see folks wearing | Learn more |

## Commands

| Command | You give it | You get | Credits per page |
|---|---|---|---|
| `search` | words | Ads that match words or a brand | 1 |
| `companies` | name | Pages that run ads under a name, with their page_id | 1 |
| `company` | page_id | Every ad of one company | 1 |
| `ad` | ad_id | One ad with who paid, dates and targeting | 2 |
| `transcript` | ad_id | The spoken words of a video ad | 2 |

You can give several at once, with spaces between them.

- `--most 200`: how many rows you want per target, 50 if you leave it out
- `--out file.csv`: `.csv` opens in Excel, `.json` has everything. Without it the result is printed
- `--country DE`: two letters, the United States if you leave it out
- `--status active`, `inactive` or `all`

## In your own code

```python
from facebook_ads_library_scraper import save, scrape

rows = scrape("search", "hoka running shoes", most=100)
save(rows, "results.csv")
```

Every row is a dictionary with the same names on every platform, such as `like_count`, `published_at` and `content_url`.

## In Claude, Codex or Cursor

You can also just ask your assistant. One command connects it:

```
npx -y socialrows-facebook-ads-library-scraper-mcp install claude
```

Use `codex` or `cursor` instead of `claude` if you like. Then ask: "Which ads is Hoka running in the US right now?" [More about it](https://socialrows.com/facebook-ad-library-mcp)

## Good to know

- **What does it cost?** 100 requests are free. After that you buy credits once, from $49 for 25,000, and they never expire. Failed and empty requests are free. [Prices](https://socialrows.com/pricing)
- **What does it read?** Only what everybody can see. Private accounts and deleted content don't work.
- **May I use the data?** Public posts can still contain personal data and other people's work. Please respect the law and the rules that apply to you.
- **Something doesn't work?** [Open an issue](https://github.com/socialrows/facebook-ads-library-scraper/issues) or write to hello@socialrows.com.

More: [all endpoints](https://socialrows.com/facebook-api), [documentation](https://socialrows.com/docs)

The program is free to use under the MIT license. The data comes from the [SocialRows](https://socialrows.com) API. Not affiliated with the platforms named here.
