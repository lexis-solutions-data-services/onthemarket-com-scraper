![banner](https://lexis-solutions-apify.fra1.cdn.digitaloceanspaces.com/banners/onthemarket.png)

## What does OnTheMarket Scraper do

## 📊 Actor Stats

| Stat | Value |
|------|-------|
| **Version** | `0.0.3` |
| **Last Update** | Dec 1, 2025 |

---



## 💻 Integration Examples

This repository includes example code showing how to integrate the `onthemarket-com-scraper` actor into your projects.

You can find example implementations in the [`examples/`](./examples) folder:
- **TypeScript/JavaScript**: See [`examples/typescript/`](./examples/typescript) for a complete TypeScript example
- **Python**: See [`examples/python/`](./examples/python) for a complete Python example

Each example includes:
- Ready-to-use code templates
- Setup instructions
- Documentation links

---



OnTheMarket Scraper will help you search and extract data from **onthemarket.com**, one of the UK's leading property listing platforms.

<p align="center">
  <img src="https://apify-image-uploads-prod.s3.us-east-1.amazonaws.com/DevbkY3adMTBuoECt-actor-ohK7ixMO4RHT1De2R-wJOkhjteCb-download.png" alt="Onthemarket.com Scraper" style="height: 60px; margin-right: 15px;" /><a href="https://apify.com/lexis-solutions/onthemarket-com-scraper" target="_blank">
    <img src="https://img.shields.io/badge/Try%20it%20on-Apify-0066FF?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDA4IiBoZWlnaHQ9IjQwOCIgdmlld0JveD0iMCAwIDQwOCA0MDgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+CjxnIGNsaXAtcGF0aD0idXJsKCNjbGlwMF8zNDFfNDE1NykiPgo8cGF0aCBkPSJNMjE4LjY5NSAxMDRIMzAwLjk3QzMwMi42NDMgMTA0IDMwNCAxMDUuMzU3IDMwNCAxMDcuMDNWMjMyLjc2NkMzMDQgMjM1Ljc3OCAzMDAuMDgzIDIzNi45NDUgMjk4LjQzNCAyMzQuNDI1TDIxNi4xNTkgMTA4LjY5QzIxNC44NDEgMTA2LjY3NCAyMTYuMjg3IDEwNCAyMTguNjk1IDEwNFoiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik0xODkuMzA1IDEwNEgxMDcuMDNDMTA1LjM1NyAxMDQgMTA0IDEwNS4zNTcgMTA0IDEwNy4wM1YyMzIuNzY2QzEwNCAyMzUuNzc4IDEwNy45MTcgMjM2Ljk0NSAxMDkuNTY2IDIzNC40MjVMMTkxLjg0IDEwOC42OUMxOTMuMTU5IDEwNi42NzQgMTkxLjcxMyAxMDQgMTg5LjMwNSAxMDRaIiBmaWxsPSJ3aGl0ZSIvPgo8cGF0aCBkPSJNMjAyLjU5MSAyMDQuNjY4TDEwOS4xMjcgMjk4LjgzNUMxMDcuMjI5IDMwMC43NDcgMTA4LjU4MyAzMDQgMTExLjI3OCAzMDRIMjk2LjhDMjk5LjQ4MyAzMDQgMzAwLjg0MiAzMDAuNzcgMjk4Ljk2NyAyOTguODUyTDIwNi45MDggMjA0LjY4NUMyMDUuNzI2IDIwMy40NzUgMjAzLjc4MiAyMDMuNDY4IDIwMi41OTEgMjA0LjY2OFoiIGZpbGw9IndoaXRlIi8+CjwvZz4KPGRlZnM+CjxjbGlwUGF0aCBpZD0iY2xpcDBfMzQxXzQxNTciPgo8cmVjdCB3aWR0aD0iMjAwIiBoZWlnaHQ9IjIwMCIgZmlsbD0id2hpdGUiIHRyYW5zZm9ybT0idHJhbnNsYXRlKDEwNCAxMDQpIi8+CjwvY2xpcFBhdGg+CjwvZGVmcz4KPC9zdmc+Cg==&logoColor=white" alt="Try it on Apify" style="border-radius: 12px; height: 60px;" />
  </a>
</p>


You can extract property details such as addresses, prices, room counts, descriptions, and other information from the website. OnTheMarket Scraper supports REST API which gives you access to the extracted dataset, enables you to download it in various formats and use it in other applications.

## What data can I extract from OnTheMarket with a web scraper

With this web scraping tool, you can extract the following data from OnTheMarket:

<table>
<tr>
<td>🔗 Property URL</td>
<td>📝 Property Title</td>
</tr>
<tr>
<td>📍 Property Address</td>
<td>💰 Property Price</td>
</tr>
<tr>
<td>🛏️ Number of Bedrooms</td>
<td>🖼️ Primary Image URL</td>
</tr>
<tr>
<td>🏢 Estate Agency Name</td>
<td>📍 Agency Location</td>
</tr>
<tr>
<td>🎯 Agency Logo</td>
<td>📞 Agency Phone Number</td>
</tr>
</table>

## Why scrape OnTheMarket.com

OnTheMarket.com is one of the UK's largest property websites, making it a valuable source of data for anyone interested in the UK property market.

Whether you're a real estate agent, property developer, or looking to invest in UK real estate, scraping OnTheMarket.com can help you:

- Monitor property prices in specific areas
- Analyze market trends
- Track new listings in real-time
- Research competitor pricing
- Identify investment opportunities

## How to use OnTheMarket Scraper

OnTheMarket Scraper is designed for easy and fast start even if you've never extracted data from websites before. Here's how you can extract data:

1. Create a free Apify account using your email
2. Open OnTheMarket Scraper on the Apify platform
3. Click on the **Try for free** button
4. Enter the search parameters or start URLs
5. Click on the **Start** button and wait for the data to be extracted
6. Download your data in JSON, XML, CSV, Excel, or HTML

## Input

The actor accepts the following input parameters:

- `location` (string) - The location to search for properties (e.g., London, Manchester, SW1)
- `propertyStatus` (string) - The type of property to search for (e.g., houses, flats, bungalows)
- `startUrls` (string) - The type of listing (for_sale, to_rent)
- `maxItems` (integer) - The maximum number of property listings to scrape
- `proxyConfiguration` (object) - Proxy configuration settings

Example:

```json
{
  "location": "London",
  "propertyStatus": "sale",
  "maxItems": 100,
  "proxyConfiguration": {
    "useApifyProxy": true,
    "apifyProxyGroups": []
  }
}
```

Note: The `location`, `propertyType`, and `maxItems` fields are required.

## Output

The scraped data will be saved as a dataset. Each item will represent a property listing. You can choose in what format to download your data: JSON, JSONL, HTML table, CSV, Excel spreadsheet, or NDJSON.

Example output format:

```json
{
  "propertyUrl": "https://www.onthemarket.com/details/12345678",
  "title": "View the details for Example Street, London - 2 bedroom flat for sale",
  "propertyAddress": "Example Street, London SW1",
  "propertyPrice": "£450,000",
  "numberOfBedrooms": "2",
  "primaryImage": "https://media.onthemarket.com/properties/12345678/image-0-480x320.jpg",
  "companyName": "Example Estate Agents",
  "companyAgent": "London",
  "companyLogo": "https://media.onthemarket.com/agents/companies/logo-100x65.png",
  "companyPhone": "020 1234 5678"
}
```

## Notes and Limitations

- The actor relies on the structure of the OnTheMarket website. If the website structure changes, the actor may need to be updated
- Ensure you comply with the terms of service of onthemarket.com when using this actor
- For large-scale scraping, use Apify's proxy services to avoid IP blocking

## Need to scrape other real estate websites

Check out our other real estate scrapers:

- Denmark Properties Scraper - [Boligsiden.dk](https://apify.com/lexis-solutions/boligsiden-dk-scraper)
- Sweden Properties Scraper - [Hemnet.se](https://apify.com/lexis-solutions/hemnet-se-scraper)

## Want something custom-built

This OnTheMarket Properties Scraper doesn't exactly do what you need? You can always build your own! Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!
