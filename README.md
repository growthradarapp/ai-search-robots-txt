# robots.txt for AI search and AI training

Blocking "AI bots" in one go usually does more than people meant. The bots that train models and the bots that find pages for an AI answer have different names, so you can turn one group away and keep the other.

## Pick a file

| File | What it does |
| --- | --- |
| [`search-yes-training-no.txt`](search-yes-training-no.txt) | Keeps AI search able to find you, asks training crawlers to stay out |
| [`block-all-ai.txt`](block-all-ai.txt) | Asks every bot listed below to stay out |

Copy the lines into the `robots.txt` at the root of your site (`https://example.com/robots.txt`), next to the rules you already have. Search engines such as Googlebot are not named in either file, so their rules stay as they are.

## The bots

Read on each vendor's own page on 3 December 2026.

| Token | Vendor | Used for | What the vendor says about robots.txt |
| --- | --- | --- | --- |
| `GPTBot` | [OpenAI](https://developers.openai.com/api/docs/bots) | Training | Disallowing it says the content should not be used in training |
| `OAI-SearchBot` | [OpenAI](https://developers.openai.com/api/docs/bots) | ChatGPT search | Sites that opt out are not shown in ChatGPT search answers |
| `ChatGPT-User` | [OpenAI](https://developers.openai.com/api/docs/bots) | A person asked ChatGPT to look | Rules may not apply |
| `ClaudeBot` | [Anthropic](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Training | Follows robots.txt |
| `Claude-SearchBot` | [Anthropic](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | Search results | Follows robots.txt |
| `Claude-User` | [Anthropic](https://privacy.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler) | A person asked Claude to look | Follows robots.txt |
| `PerplexityBot` | [Perplexity](https://docs.perplexity.ai/guides/bots) | Perplexity search results | Managed through robots.txt |
| `Perplexity-User` | [Perplexity](https://docs.perplexity.ai/guides/bots) | A person asked Perplexity | Generally ignores it |
| `Google-Extended` | [Google](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) | Gemini training and grounding | A robots.txt switch only; no effect on Google Search |
| `Applebot-Extended` | [Apple](https://support.apple.com/en-us/119829) | Training Apple's models | A robots.txt switch only; it does not crawl |
| `CCBot` | [Common Crawl](https://commoncrawl.org/ccbot) | Open web corpus | Can be blocked in robots.txt |
| `meta-externalagent` | [Meta](https://developers.facebook.com/docs/sharing/webmasters/crawler/) | Training and indexing | Can be blocked in robots.txt |

Two catches. `Google-Extended` also covers grounding in Gemini, so blocking it can affect what Gemini quotes. And Meta uses `meta-externalagent` for indexing as well as training.

## Check what your site does today

robots.txt is a request, and a firewall or CDN can refuse a bot that your file allows. The free [AI crawler checker](https://growthradar.app/tools/ai-crawler-checker?utm_source=github&utm_medium=referral&utm_campaign=robots-recipes) reads your live file and also asks your homepage as each crawler. If you have server logs, the [log checker](https://growthradar.app/tools/ai-crawler-log-checker?utm_source=github&utm_medium=referral&utm_campaign=robots-recipes) shows who actually came.

Maintained by [Growth Radar](https://growthradar.app/?utm_source=github&utm_medium=referral&utm_campaign=robots-recipes). If a vendor changes its page, open an issue with the link.

Public domain (CC0).
