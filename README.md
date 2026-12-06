# Cloudflare OpenAI Buyers Without Sentry 2026

Structured zero PII sample of Cloudflare hosted B2B software companies using OpenAI without Sentry disclosed, ideal for observability and error monitoring teams, with Domain Authority and source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **219 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (219 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/global-b2b-tech-buyer-lists/cloudflare-hosted-using-openai-without-sentry
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/global-b2b-tech-buyer-lists/cloudflare-hosted-using-openai-without-sentry.md
* **Browse all slices in this family:** https://specstream.ai/data/global-b2b-tech-buyer-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `company_name` | Verified field from SpecStream |
| `domain` | Verified field from SpecStream |
| `country` | Verified field from SpecStream |
| `hosting_platform` | Verified field from SpecStream |
| `domain_authority` | Verified field from SpecStream |
| `open_jobs` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
