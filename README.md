# Node.js Web Scraping

A small example that collects laptop titles and prices from Jumia Egypt and exports them to a file.

## Built with

Node.js · Express · Axios · Cheerio · json2csv

## Run locally

```bash
npm install
mkdir exported
npm run dev      # http://localhost:4800
```

Then open `http://localhost:4800/scraping`. The result is written to `exported/laptops.xls` (CSV content).

> A learning example: the site's markup may have changed since it was written.
