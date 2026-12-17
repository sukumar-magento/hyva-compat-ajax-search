# Mage2Expert Ajax Search Autocomplete – Hyvä Compatibility

Makes [Mage2Expert Ajax Search Autocomplete](https://magentoexpert.co.in/extensions/ajax-search.html) work on
stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, search results and admin settings. This module only
replaces its Luma (RequireJS / jQuery `form-mini` mixin) storefront code with a Hyvä version built on
Alpine.js and Tailwind CSS, so no RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Ajax Search Autocomplete](https://magentoexpert.co.in/extensions/ajax-search.html) (`mage2expert/module-ajax-search`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-ajax-search
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Ajax Search**:

- Enable/disable per store view (when disabled, Hyvä's standard search form is used)
- Minimum characters, search delay and "Searching..." text
- Maximum products, product image, price, SKU, "Add to Cart" button
- "View All Results" link and its text, "no results" message
- Result layouts: List, Grid, Compact and Card
- Search term suggestions
- Keyboard navigation (arrow keys between input and results, Enter, Escape) and screen-reader
  announcements of the number of suggestions
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

On Hyvä themes the module swaps the header search form template for an Alpine.js version that calls the
same Magento search suggest endpoint the base module extends. Luma themes keep using the base module
unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
