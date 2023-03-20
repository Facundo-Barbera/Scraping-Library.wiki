# QuotesToScrapeScrapper

This is the first implemented class to scrape quotes from [quotes.toscrape.com](https://quotes.toscrape.com/).

## Usage

To scrape quotes from [quotes.toscrape.com](https://quotes.toscrape.com/), you can use the `QuotesToScrapeScrapper` class.

```python
from scraping_library import QuotesToScrapeScrapper

# Scrap quotes.toscrape.com
scrapper = QuotesToScrapeScrapper()
scrapper.scrape()

# Get quotes
quotes = scrapper.get_quotes()
```

Each quote is a dictionary which is built like this:

```python
quote = {
    "text": "The text of the quote",
    "author": "The author of the quote",
    "tags": ["a", "list", "of", "tags"]
}
```

The `QuotesToScrapeScrapper` can also be initialized with a quote limit and a database file.

```python
from scraping_library import QuotesToScrapeScrapper

# Scrap quotes.toscrape.com
scrapper = QuotesToScrapeScrapper(max_quotes=10, database_file="data/my_database.db")
scrapper.scrape()

# Save the scrapped data to a data file
# Default database is data/output.db
scrapper.save_to_database()
```