[Immobilier Ch Scraper](https://apify.com/lexis-solutions/immobilier-ch-scraper?fpr=data)

![banner](https://images.apifyusercontent.com/WivS1J3leKV5Gm6p31WoA5sSR0pDQMH2xUnhauPdJYE/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby80Z3M5OGRtZi9TY3JlZW5zaG90LTIwMjYtMDItMDItYXQtMTEtMTMtMjgtUE0ucG5n.webp)

This actor is built to scrape property listings from **immobilier.ch**. It can extract listings for rent and for sale with the ability to filter by location, price, number of rooms, and other criteria.

## Features

- **Search and Detail pages scraping**: supports both search results pages and individual property pages.
- **Detailed Property Data**: Extracts prices, descriptions, addresses, images, agency details, and more.
- **Proxy Support**: Configurable proxy settings to prevent blocking.

## Use Cases

- Real estate market research
- Competitor analysis
- Lead generation
- Price monitoring
- Property trend analysis

## Input Configuration

The scraper accepts the following input options :

```
{
    "startUrls": [
        {
            "url": "https://www.immobilier.ch/fr/carte/acheter/appartement-maison/geneve/genthod/page-1?t=sale&..."
        }
    ],
    "maxItems": 10,
    "proxyConfiguration": {
        "useApifyProxy": true
    }
}
```

---

### Parameters

- **startUrls**: Array of objects with `url` and `label`. Use the **Map View** URL from the immobilier.ch website for best results (e.g., URLs containing `/carte/`).
- **maxItems**: (Optional) Maximum number of listings to scrape per start URL.(defualt: 10)
- **proxyConfiguration**: (Optional) Proxy settings. Using Apify Proxy is recommended for uninterrupted large scale scraping.

## Output

The scraper stores results in the default dataset. Each item represents a property and includes:

- `id`: Unique property ID
- `url`: Direct URL to the property listing
- `title`: Property title/type
- `price`: Price (numeric)
- `priceFormatted`: Formatted price string
- `rooms`: Number of rooms
- `surface`: Living surface area in m²
- `description`: Full property description
- `address`: structured address (street, city, zipcode, lat/lon)
- `images`: Array of high-resolution image URLs
- `agency`: Agency contact details
- `extraProperties`: Additional features (year built, availability, etc.)

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

Image Credits: [https://immobilier.ch](https://immobilier.ch)