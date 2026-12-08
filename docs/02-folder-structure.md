# 2. Folder structure and file kinds

[Index](../README.md) · Previous: [Getting started](01-getting-started.md) · Next: [Orilet](03-template-language.md)

```text
my-theme/
  theme.json          required: name, version and theme-wide settings
  layouts/
    base.ori          required: the HTML shell of every page
  templates/          one JSON file per page: which sections, in which order
    home.json
    product.json
  groups/             section lists shared by pages, such as header and footer
    header.json
    footer.json
  sections/           building blocks of a page (template + schema)
  blocks/             small elements that go inside sections (template + schema)
  snippets/           reusable pieces of template
  assets/             CSS, JavaScript, images, fonts
  locales/            translations
    en.json
```

Only `theme.json` and `layouts/base.ori` are required.

**Names.** Files in `layouts`, `sections`, `blocks` and `snippets` may use `a-z`, `0-9`, `-` and `_` only, and must start with a letter or digit. At most 64 characters. The file name without `.ori` is the name you use elsewhere.

## Template files

Layouts, sections, blocks and snippets are Orilet files and end in `.ori`.

Themes with `.html` templates, the earlier name of the same files, keep working: there is nothing you have to change. If one template exists under both names, such as `sections/hero.ori` and `sections/hero.html`, the `.ori` file is used, the `.html` file is ignored and [theme check](10-theme-check.md) warns (TC016). Renaming a template is changing its extension only, because other files refer to it by name (`{! render "price" !}`, `"type": "hero"`), not by file name.

Template files are never sent to visitors as files.

**JSON is strict** in `theme.json`, in schemas and in page files: a field the platform does not know is an error. JSON has no comments.

## theme.json

```json
{
  "name": "My theme",
  "version": "1.0.0",
  "author": "Your studio",
  "settings": [
    { "id": "primary_color", "type": "color", "label": "Brand colour", "default": "#0b6edb", "css_var": "--c-primary", "group": "Colors" },
    { "id": "primary_text_color", "type": "color", "label": "Text on brand colour", "default": "#ffffff", "group": "Colors" },
    { "id": "container_width", "type": "range", "label": "Content width (px)", "default": 1200, "min": 960, "max": 1600, "group": "Layout" },
    { "id": "icon_library", "type": "select", "label": "Icon library", "default": "lucide", "options": ["lucide", "fontawesome", "remix", "tailgrids"], "group": "Icons" }
  ],
  "presets": [
    { "name": "Forest", "settings": { "primary_color": "#1f7a4d", "primary_text_color": "#ffffff" } }
  ]
}
```

| Field | Meaning |
|---|---|
| `name` | Theme name |
| `version` | Your version number, such as `1.2.0` |
| `author` | Optional |
| `settings` | Theme-wide settings, shown in the builder. Same format as [section settings](06-sections-blocks-settings.md#setting-types) |
| `presets` | Optional named colour or font schemes: `name` plus `settings` values |

Some setting ids have a special meaning: `icon_library` chooses which icon set the `icon` filter draws, and `site_title` and `title_separator` are used by the platform to write the page `<title>`.

## layouts/base.ori

The shell every page renders inside. This is a complete, working minimal layout:

```html
<!doctype html>
<html lang="{! locale !}" dir="{! direction !}">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{! page_title !} · {! store.name !}</title>
  <link rel="stylesheet" href="{! "theme.css" | asset_url !}">
  {! section_assets !}
</head>
<body>
  {! group "header" !}
  <main>{! slot !}</main>
  {! group "footer" !}
</body>
</html>
```

| Tag | What goes there |
|---|---|
| `{! slot !}` | The sections of the current page |
| `{! group "header" !}` | The sections listed in `groups/header.json` |
| `{! section_assets !}` | The CSS and JS of the sections and blocks that are actually on the page |

The platform also adds some things to `<head>` itself: a stylesheet for rich text blocks, and the search engine tags (title, description, canonical and so on) from the store's own SEO settings.

## templates/*.json: pages

A template file is a list of sections. It is not HTML.

```json
{
  "sections": [
    { "id": "welcome", "type": "rich-text", "settings": {} },
    {
      "id": "free-form",
      "type": "custom",
      "settings": { "padding": "large" },
      "blocks": [
        { "id": "free-title", "type": "heading", "settings": { "text": "Hello", "level": "h2" } }
      ]
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `id` | Unique on the page. Letters, digits, `-` and `_`, up to 64 characters |
| `type` | A file name in `sections/` (for blocks: a block type) |
| `settings` | Values that differ from the schema defaults |
| `blocks` | The blocks inside, each with `id`, `type`, `settings` and, for containers, `blocks` |

### Page kinds

The file name decides which page it is. Addresses are relative to the store's own address.

| Template file | Page | Address |
|---|---|---|
| `home.json` | Home | `/` |
| `product.json` | Product | `/products/{handle}` |
| `collection.json` | Collection | `/collections/{handle}` |
| `collections.json` | All collections | `/collections` |
| `page.json` | Content page | `/pages/{handle}` |
| `blog.json` | Blog | `/blogs/{blog}` |
| `article.json` | Article | `/blogs/{blog}/{article}` |
| `search.json` | Search | `/search` |
| `cart.json` | Cart | `/cart` |
| `checkout.json` | Checkout | `/checkout` |
| `thankyou.json` | Order confirmation | `/checkout/thank-you/{token}` |
| `track.json` | Guest order status | `/orders/status` |
| `login.json` | Sign in | `/account/login` |
| `register.json` | Create account | `/account/register` |
| `account.json` | Customer account | `/account` |
| `orders.json` | Order history | `/account/orders` |
| `order.json` | One order | `/account/orders/{number}` |
| `addresses.json` | Address book | `/account/addresses` |
| `wishlist.json` | Wishlist | `/account/wishlist` |
| `404.json` | Not found | any unknown address |
| `password.json` | Store password screen | shown when the store is locked |
| `maintenance.json` | Maintenance screen | shown in maintenance mode |

If a theme has no template for a kind, a very plain fallback page is shown inside your layout. For a real store, ship them all: the starter does.

## groups/*.json

Same format as a template. `groups/header.json` is drawn by `{! group "header" !}`. You can add your own groups.

## sections, blocks, snippets

- `sections/<name>.ori`: a piece of a page. It has a `{! schema !}` block that describes its settings. See [Sections, blocks and settings](06-sections-blocks-settings.md).
- `blocks/<name>.ori`: a reusable element (heading, button, image) that can be placed in sections that accept it. A schema with a `name` is required.
- `snippets/<name>.ori`: a fragment you include with `{! render "name" !}`.

## assets and locales

See [Assets and translations](08-assets-and-translations.md).

Next: [Orilet](03-template-language.md)
