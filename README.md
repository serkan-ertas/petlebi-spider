# Petlebi Spider

Scrapes product data from [petlebi.com](https://www.petlebi.com/) with Scrapy and imports it into a MySQL table.

## Requirements

```bash
pip install scrapy mysql-connector-python
```

## Scraping

```bash
scrapy runspider petlebi_spider.py -o products.json
```

## Importing to MySQL

Create a table named `petlebi` in your database with these columns:

| Column | Type |
|---|---|
| URL | VARCHAR(255) |
| category | VARCHAR(50) |
| brand | VARCHAR(50) |
| name | VARCHAR(255) |
| price | DECIMAL(10, 2) |
| priceCurrency | VARCHAR(10) |
| images | TEXT |
| SKU | VARCHAR(50) |

Then run the script and enter your database details and the JSON file path when asked:

```bash
python import_products.py
```
