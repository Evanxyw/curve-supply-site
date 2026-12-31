# CURVE SUPPLY — Static storefront

A single-page automotive parts storefront. The site entry point is `index.html`; no build step or package install is required.

## Live site

https://evanxyw.github.io/curve-supply-site/

## Local preview

Open `index.html` in a browser. Product filters, search, sorting, favorites, the shopping bag and fitment-request copy all run in the browser. The bag is stored in local browser storage.

## GitHub Pages

This repository publishes from the `main` branch at the repository root. Push changes to `main` to update the public site.

## Before taking real orders

- Product names, USD prices, fitment notes, ratings and availability are demo content. Replace them with verified catalog data.
- “Copy fitment request” creates text in the customer's browser. There is no order server, store notification or payment processor connected.
- Add a real support address, phone number, shipping terms, return policy and privacy notice before launch.
- The typeface loads from Google Fonts and falls back to system fonts when offline.
