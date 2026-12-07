# 8. Assets and translations

[Index](../README.md) · Previous: [The visual builder](07-visual-builder.md) · Next: [Code editor and developer portal](09-editor-and-portal.md)

## Assets

Files in `assets/` are served to visitors. The types that are served: `.css`, `.js`, `.svg`, `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`, `.ico`, `.woff`, `.woff2`. Sub-folders are allowed.

Link to them with the filter, never with a hand-written path:

```html
<link rel="stylesheet" href="{! "theme.css" | asset_url !}">
<script src="{! "theme.js" | asset_url !}" defer></script>
<img src="{! "icons/mark.svg" | asset_url !}" alt="">
```

A browser may keep an asset for up to five minutes, so a change can take a moment to show.

### Load files only where they are used

List a section's or block's own CSS and JS in its schema:

```json
{ "name": "Slider", "settings": [], "assets": ["section-slider.css", "section-slider.js"] }
```

The layout's `{! section_assets !}` tag then writes one `<link>` or `<script defer>` for each file needed by what is on the page, without duplicates. Only `.css` and `.js` can be listed, and the file must exist.

### Size budgets

[Theme check](10-theme-check.md) warns above these and reports an error at twice the amount:

| | Budget |
|---|---|
| All CSS together | 200 KB |
| All JavaScript together | 150 KB |
| Any single asset | error above 2 MB |

### Scripts

The storefront only runs scripts from the store itself. Inline `<script>` code and scripts from other sites are blocked by the browser. Put your code in `assets/`, and pass values through `data-` attributes:

```html
<div class="countdown" data-end="{! section.settings.ends_at !}"></div>
```

```js
document.querySelectorAll('.countdown').forEach(function (el) {
  var end = el.getAttribute('data-end');
  // ...
});
```

More in [Security rules](13-security.md).

## Translations

Put one file per language in `locales/`, named with a lower-case language tag: `en.json`, `ur.json`, `ar.json`, `pt-br.json`.

```json
{
  "highlights": {
    "title": "Why shop with us",
    "greeting": "Hello {name}",
    "items": { "zero": "No items", "one": "{count} item", "other": "{count} items" }
  }
}
```

Use keys with the `t` filter:

```html
<h2>{! "highlights.title" | t !}</h2>
<p>{! "highlights.greeting" | t("name", customer.first_name) !}</p>
<p>{! "highlights.items" | t("count", cart.item_count) !}</p>
```

- Plural entries use `zero` (optional), `one` and `other`, chosen by the `count` you pass.
- The visitor's browser language picks the locale, from the files your theme has. `ur-PK` falls back to `ur`.
- A key missing in that language is taken from `en`. A key missing everywhere is printed as it is, so you can spot it.
- Setting labels and defaults in schemas are plain text and are not translated by these files.

## Right-to-left languages

For `ur`, `ar`, `he`, `fa`, `ps`, `sd`, `ug` and `yi`, `direction` is `rtl`. Put it on the page:

```html
<html lang="{! locale !}" dir="{! direction !}">
```

Then write CSS with logical properties (`margin-inline-start`, `padding-inline-end`, `text-align: start`) and one stylesheet serves both directions.

Next: [Code editor and developer portal](09-editor-and-portal.md)
