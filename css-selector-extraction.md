# Extract Structured Data with CSS Selectors (No LLM Needed)

When a page already has a consistent layout — product cards, job listings,
article indexes, price rows — you do not need a language model to pull the
data out. Crawl4AI's `JsonCssExtractionStrategy` lets you describe where each
field lives with ordinary CSS selectors, and it returns clean JSON. The result
is fast, repeatable, and free to run: the same HTML always produces the same
output.

This guide builds a complete example, tests it against sample HTML so you can
run it without touching any live site, and then shows the one-line change that
points it at a real page.

## When to use this approach

| Situation | Good fit? |
| --- | --- |
| Repeated items with the same HTML structure (cards, rows, listings) | Yes — this is the ideal case |
| You need exact fields: title, price, link, rating | Yes |
| Every page has a different, messy layout | No — consider LLM extraction instead |
| You want the full article text as Markdown | No — use the default Markdown output |

## How the schema works

A schema is a plain Python dictionary with three parts:

- **`name`** — a label for the extraction, useful in logs.
- **`baseSelector`** — a CSS selector matching each repeating container.
  Every match becomes one object in the output list.
- **`fields`** — the values to pull from inside each container. Field
  selectors are resolved *relative to the container*, not the whole page,
  so `h3` means "the heading inside this card", never a heading elsewhere.

Each field needs a `name`, a `selector`, and a `type`:

- `"text"` — the element's visible text.
- `"attribute"` — an attribute value; add `"attribute": "href"` (or `src`,
  `data-id`, and so on) to say which one.
- `"default"` (optional) — a fallback value when an element is missing, so
  one incomplete card does not break the whole run.

## Worked example

Save this as `extract_books.py`. It extracts book cards from sample HTML
passed through Crawl4AI's `raw://` scheme, so it runs anywhere with no
network request:

```python
import asyncio
import json

from crawl4ai import (
    AsyncWebCrawler,
    CacheMode,
    CrawlerRunConfig,
    JsonCssExtractionStrategy,
)

SAMPLE_HTML = """
<html><body>
  <article class="book">
    <h3><a href="/books/the-quiet-garden">The Quiet Garden</a></h3>
    <p class="author">A. Rahman</p>
    <span class="price">$14.50</span>
    <span class="rating">4.6</span>
  </article>
  <article class="book">
    <h3><a href="/books/signals-in-the-dark">Signals in the Dark</a></h3>
    <p class="author">M. Okafor</p>
    <span class="price">$19.00</span>
  </article>
</body></html>
"""

SCHEMA = {
    "name": "Book cards",
    "baseSelector": "article.book",
    "fields": [
        {"name": "title", "selector": "h3 a", "type": "text"},
        {
            "name": "url",
            "selector": "h3 a",
            "type": "attribute",
            "attribute": "href",
        },
        {"name": "author", "selector": "p.author", "type": "text"},
        {"name": "price", "selector": "span.price", "type": "text"},
        {
            "name": "rating",
            "selector": "span.rating",
            "type": "text",
            "default": "not rated",
        },
    ],
}


async def main() -> None:
    config = CrawlerRunConfig(
        cache_mode=CacheMode.BYPASS,
        extraction_strategy=JsonCssExtractionStrategy(SCHEMA),
    )
    async with AsyncWebCrawler() as crawler:
        result = await crawler.arun(url=f"raw://{SAMPLE_HTML}", config=config)

    if not result.success:
        print("Crawl failed:", result.error_message)
        return

    books = json.loads(result.extracted_content)
    print(json.dumps(books, indent=2))


if __name__ == "__main__":
    asyncio.run(main())
```

Run it with `python extract_books.py`. The output is a JSON list with one
object per card:

```json
[
  {
    "title": "The Quiet Garden",
    "url": "/books/the-quiet-garden",
    "author": "A. Rahman",
    "price": "$14.50",
    "rating": "4.6"
  },
  {
    "title": "Signals in the Dark",
    "url": "/books/signals-in-the-dark",
    "author": "M. Okafor",
    "price": "$19.00",
    "rating": "not rated"
  }
]
```

Notice the second book has no rating element, so the `default` value fills
the gap instead of failing the extraction.

## Pointing it at a real page

Replace the `raw://` URL with the page you want to crawl and adjust the
selectors to match that page's HTML (right-click an element in your browser
and choose **Inspect** to see its classes):

```python
result = await crawler.arun(url="https://example.com/books", config=config)
```

Two settings are worth knowing for live pages:

- `cache_mode=CacheMode.BYPASS` forces a fresh fetch on every run, which is
  what you want while you are still tuning selectors — otherwise a cached
  copy can hide your changes. Switch to `CacheMode.ENABLED` once the schema
  works, so repeat runs reuse the local cache instead of re-fetching.
- If the listing loads with JavaScript and the first crawl returns an empty
  list, add a wait so extraction starts after the cards appear:
  `wait_for="css:article.book"` in the same `CrawlerRunConfig`.

## Troubleshooting

- **Empty list `[]`** — the `baseSelector` matched nothing. Check the class
  name in the page source, and confirm the content is present without
  signing in. On JavaScript pages, add the `wait_for` option above.
- **A field is empty but others work** — that field's selector is wrong
  relative to the card. Remember selectors start from inside the container,
  so write `span.price`, not `article.book span.price`.
- **Prices or ratings come back as strings** — that is expected; extraction
  returns text. Convert in your own code (`float(price.strip("$"))`) where
  you need numbers, and handle values like "not rated" at the same time.
- **Relative URLs** — `href` values are returned as they appear in the HTML.
  Resolve them against the page URL with `urllib.parse.urljoin` before
  storing or following them.

## Good practice

Only crawl pages you have a right to use, check the site's terms and robots
guidance, and keep request rates reasonable. Selector-based extraction makes
it easy to collect a lot of data quickly, which is exactly why pacing and
permission matter.

---

Disclosure: crawl4ai.org is my website. For a longer walkthrough of
selector-based extraction with more examples, see
[Crawl4AI CSS Selectors](https://crawl4ai.org/crawl4ai-css-selectors/).
