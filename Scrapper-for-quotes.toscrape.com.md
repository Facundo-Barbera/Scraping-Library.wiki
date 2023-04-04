# QuotesToScrapeScrapper

This is the first implemented class to scrape quotes from [quotes.toscrape.com](https://quotes.toscrape.com/).

## Usage
### Scrape

To scrape quotes from [quotes.toscrape.com](https://quotes.toscrape.com/), you can use the `QuotesToScrape` class.
```python
from scraping_library import QuotesToScrapeScrapper

# Scrape quotes.toscrape.com
scrapper = QuotesToScrape()
quotes = scrapper.scrape()
```

Each quote is a dictionary which is built like this:
```python
quote = {
    "text": "The text of the quote",
    "author": "The author of the quote",
    "tags": ["a", "list", "of", "tags"]
}
```

### Scrape Preloaded

An additional function allows for scrapping with known urls, which make the scrapping process much quicker by downloading all html files at the same time. The functionality is similar to the scrape function.

```python
from scraping_library import QuotesToScrapeScrapper

# Scrape quotes.toscrape.com
scrapper = QuotesToScrape()
quotes = scrapper.scrape_preloaded()
```

