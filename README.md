# Crawl4AI Guides

Practical, beginner-friendly notes for getting started with [Crawl4AI](https://crawl4ai.org/), an open-source Python crawler that turns web pages into clean Markdown and structured data for AI workflows such as RAG, research assistants, and knowledge bases.

> Disclosure: crawl4ai.org is my website, linked above. This repository contains my own quickstart notes.

## Guides

- [Quickstart: install and your first crawl](#install) — setup, first Markdown crawl, and troubleshooting (below in this README).
- [Extract Structured Data with CSS Selectors (No LLM Needed)](css-selector-extraction.md) — schema-based JSON extraction from repeating page elements, with a runnable worked example.
- [Crawl4AI Cache Modes: When to Reuse, Bypass, or Disable the Cache](cache-modes.md) — choosing ENABLED, BYPASS, DISABLED, READ_ONLY and WRITE_ONLY, with a stale-result check you can run.

## What Crawl4AI is useful for

- Converting a noisy web page into Markdown that is easier to read, store, and feed to an LLM
- Crawling JavaScript-heavy pages with a real browser
- Extracting specific fields instead of keeping the whole page
- Building small research, documentation, or data-collection pipelines

## Install

Use a virtual environment so the crawler and its browser dependencies stay separate from your other Python projects:

```bash
python -m venv .venv
# Activate the environment for your shell, then:
pip install crawl4ai
crawl4ai-setup
crawl4ai-doctor
```

`crawl4ai-setup` prepares the browser side of the installation, and `crawl4ai-doctor` checks that everything is working. If the doctor reports a problem, fix that first — most first-run errors come from an incomplete browser setup rather than from your crawl code.

## Your first crawl

Save this as `first_crawl.py`:

```python
import asyncio
from crawl4ai import AsyncWebCrawler


async def main():
    async with AsyncWebCrawler() as crawler:
        result = await crawler.arun(url="https://example.com")
        print(result.markdown)


if __name__ == "__main__":
    asyncio.run(main())
```

Then run it:

```bash
python first_crawl.py
```

The pattern to remember is: create an `AsyncWebCrawler`, call `arun()` with a URL, and read the Markdown (or extracted data) from the result.

## Tips that save time

1. **Start with one page.** Get a single URL returning clean Markdown before trying deep or multi-page crawls.
2. **Check the output, not just the status.** A page can load successfully and still return navigation menus or cookie banners; inspect the Markdown before feeding it into a pipeline.
3. **Give JavaScript pages time to load.** If content is missing, the page may render after the initial load — look at the crawl configuration options for waiting and browser behavior.
4. **Extract fields when you need data, Markdown when you need text.** Structured extraction is better for prices, titles, and listings; Markdown is better for articles and documentation.
5. **Be a polite crawler.** Check a site's terms and robots guidance, keep request rates reasonable, cache results where you can, and only collect data you have a right to use.

## Troubleshooting

- **Browser errors on first run:** re-run `crawl4ai-setup`, then `crawl4ai-doctor`.
- **Empty or partial Markdown:** try the page in a normal browser first to confirm the content is publicly visible without signing in.
- **Import errors:** confirm your virtual environment is activated and that `pip show crawl4ai` finds the package.

## Further reading

For longer tutorials, installation walkthroughs, and workflow examples, see the guides at [crawl4ai.org](https://crawl4ai.org/).

---

Maintained by Tahir Ali as part of a series of practical tech tools guides.
