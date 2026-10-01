# Currency Converter Tool

A browser-based currency converter built with HTML, CSS, and vanilla JavaScript. Users choose source and destination currencies, enter an amount, and request a conversion using exchange-rate data fetched from the currency API configured in `app.js`.

## Features

- Currency selection populated from a currency-to-country mapping
- Flag images update when a currency selection changes
- USD and PKR are the initial selections
- Fetches rates when the page opens and when the form is submitted
- Displays the converted amount to two decimal places

## Run locally

No build step or package installation is required. Clone the repository and open `index.html` in a modern browser. An internet connection is needed for the exchange-rate and flag services.

```bash
git clone https://github.com/wasif-virtue/Currency-Converter-Tool.git
cd Currency-Converter-Tool
```

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Converter form and page structure |
| `style.css` | Visual styling |
| `codes.js` | Currency-code and country-code mapping |
| `app.js` | Currency choices, API request, and conversion display |

Exchange rates are provided at runtime by the external endpoint in the source code; availability and rate freshness depend on that service.
