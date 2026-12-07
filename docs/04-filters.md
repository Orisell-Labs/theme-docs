# 4. Filters

[Index](../README.md) · Previous: [Template language](03-template-language.md) · Next: [Objects](05-objects.md)

A filter changes a value: `{! value | name !}` or `{! value | name(argument) !}`. Filters can be chained from left to right. Themes cannot add their own filters.

In the tables below, `\|` is how a table writes `|`.

## Text

| Template | Result |
|---|---|
| `{! "linen shirt" \| upcase !}` | `LINEN SHIRT` |
| `{! "SALE" \| downcase !}` | `sale` |
| `{! "linen shirt" \| capitalize !}` | `Linen shirt` |
| `{! "  hi  " \| strip !}` | `hi` |
| `{! "Linen summer shirt" \| truncate(5) !}` | `Linen…` |
| `{! "Linen summer shirt" \| truncatewords(2) !}` | `Linen summer…` |
| `{! "a-b-c" \| replace("-", " ") !}` | `a b c` |
| `{! "price" \| append(": 10") !}` | `price: 10` |
| `{! "shirt" \| prepend("Linen ") !}` | `Linen shirt` |
| `{! "red blue" \| url_encode !}` | `red+blue` |
| `{! "a,b" \| split(",") \| join(" and ") !}` | `a and b` |

`truncate` and `truncatewords` take an optional second argument for the ending, for example `truncate(5, "...")`.

## Numbers

| Template | Result |
|---|---|
| `{! 12345.678 \| number(2) !}` | `12,345.68` |
| `{! 2.345 \| round(1) !}` | `2.3` |
| `{! 2.9 \| floor !}` | `2` |
| `{! 2.1 \| ceil !}` | `3` |
| `{! -4 \| abs !}` | `4` |
| `{! 1 \| pluralize("item", "items") !}` | `item` |
| `{! 3 \| pluralize("item", "items") !}` | `items` |

`number` accepts 0 to 6 decimals. `pluralize` returns only the word, not the number.

## Lists

| Template | Result |
|---|---|
| `{! "c,a,b" \| split(",") \| sort \| join !}` | `a, b, c` |
| `{! "a,b,c" \| split(",") \| reverse \| join("") !}` | `cba` |
| `{! "a,b,a" \| split(",") \| uniq \| join !}` | `a, b` |
| `{! "a,b,c" \| split(",") \| limit(2) \| join !}` | `a, b` |
| `{! "a,b,c" \| split(",") \| first !}` | `a` |
| `{! "a,b,c" \| split(",") \| last !}` | `c` |

For lists of objects:

| Filter | What it does |
|---|---|
| `sort("price")` | Sorts by a property |
| `where("available")` | Keeps items where the property is true |
| `where("vendor", "Acme")` | Keeps items where the property equals the value |
| `map("title")` | Gives a list of that property |

```html
{! for p in collection.products | where("available") | sort("price") | limit(4) !}
  <p>{! p.title !}</p>
{! end !}
<p>{! product.variants | map("title") | join(" / ") !}</p>
```

## Fallbacks

| Template | Result |
|---|---|
| `{! "" \| default("none") !}` | `none` |
| `{! 0 \| default(5) !}` | `5` |

`default` replaces anything that counts as false, including `0`. The `??` operator replaces only nothing and empty text.

## Money and dates

Prices are whole numbers in the smallest unit of the currency (cents, paisa). The `money` filter formats them for the store's currency. The examples use a US dollar store.

| Template | Result |
|---|---|
| `{! 249900 \| money !}` | `$2,499.00` |
| `{! 249900 \| money_without_currency !}` | `2,499.00` |
| `{! "2026-03-05" \| date !}` | `Mar 5, 2026` |
| `{! "2026-03-05" \| date("long") !}` | `March 5, 2026` |
| `{! "2026-03-05" \| date("iso") !}` | `2026-03-05` |
| `{! "2026-03-05" \| date("%d/%m/%Y") !}` | `05/03/2026` |

- `money("USD ")` uses your own symbol.
- `date` presets: `short` (the default), `long`, `iso`, `time`, `datetime`. Or a pattern using `%Y %y %m %d %e %H %I %M %S %p %b %B %a %A %j %Z %z`. Dates are shown in the store's time zone.

## Links and images

| Filter | What it gives |
|---|---|
| `product_url` | Address of a product (pass the object or its handle) |
| `collection_url` | Address of a collection |
| `page_url` | Address of a content page |
| `blog_url` | Address of a blog |
| `page_path` | `"collection"` gives `/collections/all`, `"product"` gives `/products`, anything else gives nothing |
| `asset_url` | Address of a file in `assets/` |
| `image_url(width, format)` | An image address with a width (up to 4096) and format (`webp`, `avif`, `jpg`, `png`). Both optional |
| `img_srcset(format, widths...)` | A ready `srcset` value with 1 to 8 widths. The format is optional |

```html
<a href="{! product | product_url !}">
  <img src="{! product.image | image_url(640, "webp") !}"
       srcset="{! product.image | img_srcset("webp", 320, 640, 960) !}"
       sizes="(min-width: 900px) 33vw, 100vw"
       alt="{! product.title !}" loading="lazy">
</a>
<link rel="stylesheet" href="{! "theme.css" | asset_url !}">
```

Use these filters instead of writing addresses by hand, so links keep working wherever the store lives and while it is being edited. `page_path` returns a path without the store prefix: write `{! base_url !}{! "collection" | page_path !}`.

## Translation

| Filter | What it does |
|---|---|
| `t` | Looks a key up in the theme's `locales/` files |
| `t("name", value)` | Also fills `{name}` in the text. Add more pairs as needed |

```html
<p>{! "layout.skip" | t !}</p>
<p>{! "header.cart_items" | t("count", cart.item_count) !}</p>
```

If a key is missing, the key itself is printed. See [translations](08-assets-and-translations.md#translations).

## Icons

`icon(size, class)` draws an inline SVG icon from the icon library chosen in the theme settings. The size is in pixels (24 by default). It uses the text colour and is hidden from screen readers, so give the button or link its own label.

```html
<span class="perk">{! "truck" | icon !} Fast delivery</span>
{! "shopping-bag" | icon(20, "bag-icon") !}
```

## HTML and safety

| Filter | What it does |
|---|---|
| `richtext` | Cleans HTML to a small set of safe tags, then prints it as HTML |
| `raw` | The same as `richtext` |
| `escape` | Escapes the value (printing already does this) |
| `safe` | Prints a fixed string written in your template without escaping. It is refused on variables |
| `safe_url` | Returns the address if it is safe, otherwise `#` |
| `css_color` | Returns the value if it is a plain CSS colour, otherwise nothing |
| `css_length` | Returns the value if it is a plain CSS length, otherwise nothing |
| `json` | The value as JSON text |

Text cleaned by `richtext` keeps: `p br strong b em i u s a ul ol li h1 h2 h3 h4 blockquote span hr`, and only `href` on links. Formatted text the platform prepared itself (product descriptions, page and article bodies) passes through as it is, so use `richtext` on those too.

| Template | Result |
|---|---|
| `{! "javascript:alert(1)" \| safe_url !}` | `#` |
| `{! "/collections/all" \| safe_url !}` | `/collections/all` |
| `{! "#0b6edb" \| css_color !}` | `#0b6edb` |
| `{! "red;position:fixed" \| css_color !}` | `` |
| `{! "12px" \| css_length !}` | `12px` |
| `{! "<b>bold</b><script>x()</script>" \| richtext !}` | `<b>bold</b>` |

```html
<a href="{! section.settings.link | safe_url !}">Open</a>
<div style="background: {! section.settings.background | css_color !}">
  {! section.settings.text | richtext !}
</div>
```

Next: [Objects](05-objects.md)
