# QuotesToScrapeScrapper

This is the first implemented class to scrape quotes from [quotes.toscrape.com](https://quotes.toscrape.com/).

## Usage

To scrape quotes from [quotes.toscrape.com](https://quotes.toscrape.com/), you can use the `QuotesToScrapeScrapper` class.

```python
from scraping_library import QuotesToScrapeScrapper

# Scrap quotes.toscrape.com
scrapper = QuotesToScrapeScrapper()
quotes = scrapper.scrape()
```
*Note: On previous versions, quotes where saved inside the instance of the class after scrapping. This is not the case anymore, since the scrape() function now scrapes using async.*

Each quote is a dictionary which is built like this:

```python
quote = {
    "text": "The text of the quote",
    "author": "The author of the quote",
    "tags": ["a", "list", "of", "tags"]
}
```