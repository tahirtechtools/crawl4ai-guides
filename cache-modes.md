# Crawl4AI Cache Modes: When to Reuse, Bypass, or Disable the Cache

A crawl that returns yesterday's price, an old headline, or Markdown that ignores a page edit you just made is often not an extraction bug at all. It is the cache doing exactly what it was told to do: serving a stored result instead of fetching the page again.

Crawl4AI lets you choose that behaviour per run through `CacheMode`, passed inside `CrawlerRunConfig`. Setting it explicitly — rather than relying on whatever default your installed version uses — makes every crawl predictable, and it is the first thing to check when output looks stale.

## The five modes at a glance

| Mode | Reads cache | Writes cache | Reach for it when |
| --- | --- | --- | --- |
| `CacheMode.ENABLED` | Yes, if a stored result exists | Yes | Re-running a crawl over pages that rarely change, such as documentation or a reference catalogue |
| `CacheMode.BYPASS` | No | Depends on version setup | The page changed, the stored result looks wrong, or you need proof of what the site returns right now |
| `CacheMode.DISABLED` | No | No | One-off checks, sensitive pages, or content that changes on every load |
| `CacheMode.READ_ONLY` | Yes | No | Reprocessing results you already collected without touching the stored copies |
| `CacheMode.WRITE_ONLY` | No | Yes | Refreshing stored results with fresh fetches you plan to reuse later |

Two of these cover most everyday work. `ENABLED` is the speed-and-politeness option: repeat runs over stable pages finish quickly and put less load on the target site. `BYPASS` is the truth-check option: it forces a fresh fetch, so it separates "the page really says this" from "my stored copy says this" in a single run.

`DISABLED` goes one step further than `BYPASS` by keeping the run out of the cache entirely — nothing read, nothing stored. `READ_ONLY` and `WRITE_ONLY` are for pipelines: one protects a known-good set of stored results while you experiment downstream, the other warms or refreshes that set without ever serving it.

## Set the mode explicitly, every time

Cache behaviour is a per-run setting, so different URLs in the same project can use different modes:

```python
from crawl4ai import CrawlerRunConfig, CacheMode

stable_pages = CrawlerRunConfig(cache_mode=CacheMode.ENABLED)
fresh_check = CrawlerRunConfig(cache_mode=CacheMode.BYPASS)
one_off = CrawlerRunConfig(cache_mode=CacheMode.DISABLED)
```

Writing the mode into the config — instead of leaving it unset — means your script behaves the same after a library upgrade, and anyone reading the code can see whether freshness or speed was the priority. Older Crawl4AI code used boolean flags such as `bypass_cache=True`; if you meet those in an old snippet, translate them to the matching `CacheMode` value rather than mixing both styles.

## Worked example: prove whether a result is stale

This script crawls the same page twice — once allowing the cache, once bypassing it — and compares a short fingerprint of each Markdown result. If the fingerprints differ, the stored copy and the live page disagree, and you have found your stale-content culprit without guessing.

```python
import asyncio
import hashlib
import time

from crawl4ai import AsyncWebCrawler, CrawlerRunConfig, CacheMode

URL = "https://example.com"


def fingerprint(text):
    return hashlib.sha256(str(text).encode("utf-8")).hexdigest()[:12]


async def crawl(crawler, mode):
    start = time.perf_counter()
    result = await crawler.arun(
        url=URL,
        config=CrawlerRunConfig(cache_mode=mode),
    )
    elapsed = time.perf_counter() - start
    return result, elapsed


async def main():
    async with AsyncWebCrawler() as crawler:
        cached, cached_time = await crawl(crawler, CacheMode.ENABLED)
        fresh, fresh_time = await crawl(crawler, CacheMode.BYPASS)

    for label, result, elapsed in [
        ("ENABLED", cached, cached_time),
        ("BYPASS ", fresh, fresh_time),
    ]:
        print(
            f"{label} success={result.success} "
            f"chars={len(str(result.markdown))} "
            f"fingerprint={fingerprint(result.markdown)} "
            f"seconds={elapsed:.2f}"
        )

    if fingerprint(cached.markdown) == fingerprint(fresh.markdown):
        print("Stored copy and live page agree.")
    else:
        print("They differ: the stored copy is stale. Re-run with BYPASS or WRITE_ONLY.")


if __name__ == "__main__":
    asyncio.run(main())
```

Run it twice in a row. On the second run, the `ENABLED` pass should usually finish noticeably faster, because it can reuse the stored result, while the `BYPASS` pass pays the full fetch cost every time. Swap in a real page you crawl often — a product page, a changelog, a listing — and the fingerprint comparison becomes a quick change detector: same fingerprint, nothing moved; different fingerprint, the page changed since your stored copy.

## A simple rule for choosing

- **Developing or debugging an extractor?** Use `BYPASS`, so every code change is judged against the live page, not a stored snapshot.
- **Re-running a batch over stable pages?** Use `ENABLED`, and let repeat runs finish fast.
- **Checking a price, stock level, or anything time-sensitive?** Use `BYPASS` for the check itself; a fast wrong answer helps nobody.
- **Handling a page you should not store?** Use `DISABLED`.
- **Refreshing a dataset you will reuse all week?** Use `WRITE_ONLY` for the refresh pass, then `ENABLED` or `READ_ONLY` for the work that reads it.

## Troubleshooting stale output

When Markdown looks wrong, rule the cache out before rewriting your extractor:

1. Re-run the exact same code with `CacheMode.BYPASS`. If the output fixes itself, the stored copy was the problem — no extraction change needed.
2. If bypass output is still empty or partial, the issue is elsewhere: check that the page renders without signing in, and whether the content appears only after a wait, click, or scroll.
3. If a whole batch looks one version behind, look for a run config shared across the batch that still allows cache reads, and switch the refresh pass to `WRITE_ONLY` or `BYPASS`.
4. Keep request rates reasonable either way. Caching is also a courtesy to the sites you crawl: reusing a stored result is often the polite option, not just the fast one.

## Checklist

- [ ] `cache_mode` is set explicitly in every `CrawlerRunConfig`
- [ ] Debugging runs use `BYPASS`; stable repeat crawls use `ENABLED`
- [ ] Time-sensitive values are never read from a stored copy
- [ ] A fingerprint or length check confirms stored and live results agree when it matters

---

Disclosure: crawl4ai.org is my website. For a longer walkthrough of cache behaviour and stale-content symptoms, see [Crawl4AI Cache Mode: Enabled, Bypass and Disabled Explained](https://crawl4ai.org/crawl4ai-cache-mode/).
