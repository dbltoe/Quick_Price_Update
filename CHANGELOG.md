# Changelog

## v3.0.3 — 2026-12-20

- Tested on Zen Cart 2.0.2, 2.1.1 and 2.2.3, which are now in the manifest's list of supported versions.
- No other changes.

Upgrading: put the v3.0.3 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager.

## v3.0.2 — 2026-12-02

- **readme.html is replaced by README.md.** The ReadMe button in Plugin Manager opens it inside the admin, for superusers only, in its own window (`index.php?cmd=quick_price_update_readme`); it is no longer a public file under `zc_plugins/`. The same README.md is at the root of the download.
- The Plugin Manager buttons now read ReadMe, Forum Thread, GitHub.
- Nothing changes on the Quick Price Update page itself.
- The guide has a Donations section.
- The author is listed as myZenCartZone.com (dbltoe).

Upgrading: put the v3.0.2 folder beside the old one and click **Upgrade** in Admin > Modules > Plugin Manager.

## v3.0.1 — 2026-10-24

- Five new notifiers so an add-on can extend the page: extra data for the rows shown, panels between the search form and the table, extra table columns (before ID and after Quantity) with their cells, and its own results in the save messages. See docs/CUSTOMIZING.md.
- Saving now posts only the rows you changed, so a page of 200 rows stays well under PHP's max_input_vars however many columns it has. Without JavaScript every row still posts, and only changed values are written, as before.
- The "not saved" message now covers any column's value, not only prices and quantities.

## v3.0.0 — 2026-10-24

First release of this rewrite, numbered 3.0.0 to follow on from ianhg's Quick Price Update V2. An encapsulated rewrite of the idea behind ianhg's Quick Price Update (Library 2338) and Quick Price & Quantity Update (2358) and Scott Wilson's Quick Quantity Update (1847), for Zen Cart 1.5.8a through 3.0.0 on PHP 7.4 through 8.5. No code from those plugins is reused and no core file is changed.

- Catalog > Quick Price Update: find products by exact ID or ID ranges, by category with or without its subcategories, by name or model, and by status; sort and page the results.
- Change prices and quantities in the table and save every changed row with one button. Values are checked first; a row changed elsewhere after the page loaded is skipped and reported.
- Saving a price refreshes the storefront price-sort value.
- Specials, priced-by-attributes, Call for Price and Always Free products are flagged.
- A currency icon on Catalog > Categories/Products (product and category rows) that follows the store's default currency.
