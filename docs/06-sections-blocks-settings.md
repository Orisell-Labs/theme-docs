# 6. Sections, blocks and settings

[Index](../README.md) · Previous: [Objects](05-objects.md) · Next: [The visual builder](07-visual-builder.md)

```mermaid
flowchart TD
  P["Page (templates/home.json)"] --> S1["Section"]
  P --> S2["Section"]
  S1 --> OB["Own blocks<br/>declared in the section's schema"]
  S2 --> LB["Library blocks<br/>blocks/*.html"]
  LB --> C["Container block"]
  C --> N["More library blocks, up to 8 levels"]
```

## A section

A section is a template plus a schema. The schema is JSON between `{! schema !}` and `{! endschema !}`.

```html
{! schema !}
{
  "name": "Announcement",
  "category": "marketing",
  "settings": [
    { "id": "text", "type": "text", "label": "Text", "default": "Free delivery this week" },
    { "id": "link", "type": "url", "label": "Link" },
    { "id": "tone", "type": "select", "label": "Tone", "default": "calm", "options": ["calm", "loud"] }
  ],
  "presets": [
    { "name": "Announcement" },
    { "name": "Loud announcement", "settings": { "tone": "loud" } }
  ],
  "limits": { "max_per_page": 1 }
}
{! endschema !}
<section class="announce announce-{! section.settings.tone !}">
  {! if section.settings.link !}
    <a href="{! section.settings.link | safe_url !}">{! section.settings.text !}</a>
  {! else !}
    <p>{! section.settings.text !}</p>
  {! end !}
</section>
```

Inside a section you have:

| Property | Meaning |
|---|---|
| `section.id` | Unique on the page. Use it for HTML ids |
| `section.type` | The file name |
| `section.index` | Position on the page, from 0 |
| `section.settings` | The values, with schema defaults filled in |
| `section.blocks` | The blocks placed in this section |

### Section schema fields

| Field | Meaning |
|---|---|
| `name` | Shown in the builder |
| `settings` | List of settings |
| `blocks` | The section's own block types: `type`, `name`, `settings` |
| `accepts` | Library blocks allowed inside: `["*"]` for all, or a list of types |
| `max_blocks` | 0 to 100. 0 means no extra limit |
| `presets` | Ready-made starting points: `name`, `settings`, `blocks` |
| `limits` | `{ "max_per_page": 1 }` (0 to 50) |
| `needs` | [Data objects](05-objects.md#objects-by-page) the section reads |
| `assets` | CSS and JS files in `assets/` that this section needs |
| `category` | Groups sections in the "add section" list |
| `legacy` | `true` hides it from the "add section" list. It still renders where already used |

No other field is allowed.

## Setting types

```json
{
  "name": "Every setting type",
  "settings": [
    { "id": "title", "type": "text", "label": "Title", "default": "Hello" },
    { "id": "intro", "type": "textarea", "label": "Intro" },
    { "id": "body", "type": "richtext", "label": "Body", "default": "<p>Formatted text.</p>" },
    { "id": "picture", "type": "image", "label": "Picture" },
    { "id": "link", "type": "url", "label": "Link" },
    { "id": "accent", "type": "color", "label": "Accent", "default": "#0b6edb" },
    { "id": "layout", "type": "select", "label": "Layout", "default": "grid", "options": ["grid", "list"] },
    { "id": "show", "type": "checkbox", "label": "Show it", "default": true },
    { "id": "count", "type": "number", "label": "Count", "default": 4, "min": 1, "max": 12 },
    { "id": "space", "type": "range", "label": "Space (px)", "default": 24, "min": 0, "max": 96 },
    { "id": "symbol", "type": "icon", "label": "Icon", "default": "truck" }
  ]
}
```

| Type | Value | Rules |
|---|---|---|
| `text`, `textarea` | Text | Up to 20,000 characters |
| `richtext` | HTML text | Print with `richtext` |
| `image`, `url` | Address | `http(s)`, a path starting with `/`, `#`, `mailto:` or `tel:`. Up to 2048 characters |
| `color` | CSS colour | Hex, a colour name, `rgb()` or `hsl()` |
| `select` | One of `options` | `options` is a list of text values. The default must be one of them |
| `checkbox` | `true` or `false` | |
| `number`, `range` | Number | Within `min` and `max` when given |
| `icon` | Icon name | A platform icon name such as `truck`, or empty |

Every setting has `id` (`a-z`, `0-9`, `-`, `_`), `type` and `label`. Optional: `info` (help text), `default`, `options`, `min`, `max`, and for theme settings `group` and `css_var`.

Defaults are checked when the theme is loaded. A bad default, such as a `javascript:` address, means the theme is refused.

## Own blocks and library blocks

**Own blocks** are declared inside one section's schema and drawn by that section's loop:

```html
{! schema !}
{
  "name": "Questions",
  "blocks": [
    {
      "type": "question",
      "name": "Question",
      "settings": [
        { "id": "ask", "type": "text", "label": "Question", "default": "How long is delivery?" },
        { "id": "answer", "type": "richtext", "label": "Answer", "default": "<p>Two to four days.</p>" }
      ]
    }
  ],
  "accepts": ["*"],
  "max_blocks": 20,
  "settings": [],
  "presets": [ { "name": "Questions", "blocks": [ { "type": "question" } ] } ]
}
{! endschema !}
<section class="questions">
  {! for block in section.blocks !}
    {! if block.type == "question" !}
      <details>
        <summary>{! block.settings.ask !}</summary>
        {! block.settings.answer | richtext !}
      </details>
    {! else !}
      {! render_block block !}
    {! end !}
  {! end !}
</section>
```

**Library blocks** are files in `blocks/`. Any section that `accepts` them can hold them, and they work the same everywhere.

```html
{! schema !}
{
  "name": "Callout",
  "icon": "info",
  "category": "text",
  "settings": [
    { "id": "text", "type": "text", "label": "Text", "default": "Good to know" }
  ],
  "presets": [ { "name": "Callout" } ]
}
{! endschema !}
{! if block.settings.text !}
  <p class="callout">{! block.settings.text !}</p>
{! elif editing !}
  <p class="callout">Add some text.</p>
{! end !}
```

In a block you have `block.id`, `block.type`, `block.index`, `block.settings`, `block.blocks`, plus `section` and `parent` (the surrounding block, or nothing).

If a section's own block type has the same name as a library block, the section's own type wins.

### Container blocks

A block with `accepts` can hold other blocks. Draw them with `{! blocks !}`.

```html
{! schema !}
{
  "name": "Box",
  "icon": "layout",
  "category": "layout",
  "settings": [],
  "accepts": ["*"],
  "max_blocks": 12,
  "presets": [
    { "name": "Box with a heading", "blocks": [ { "type": "heading", "settings": { "level": "h3" } } ] }
  ]
}
{! endschema !}
<div class="boxed">{! blocks !}</div>
```

### Block schema fields

`name` (required), `icon`, `category`, `settings`, `presets`, `needs`, `assets`, `accepts`, `max_blocks`.

`icon` is the picture shown in the block picker, chosen from this list:

`align-center` `align-justify` `align-left` `align-right` `arrow-right` `award` `badge-check` `bell` `bookmark` `box` `boxes` `calendar` `camera` `check` `check-circle` `chevron-down` `circle` `clock` `code` `code-2` `columns` `columns-2` `columns-3` `columns-4` `credit-card` `divide` `dollar-sign` `file-text` `film` `flag` `gallery-horizontal` `gift` `globe` `grid-2x2` `grid-3x3` `hand` `heading` `heading-1` `heading-2` `heart` `help-circle` `home` `image` `images` `info` `layers` `layout` `layout-grid` `layout-list` `link` `list` `list-checks` `list-ordered` `mail` `map-pin` `megaphone` `menu` `message-circle` `message-square` `minus` `mouse-pointer-click` `move-vertical` `music` `package` `panel-top` `percent` `phone` `pilcrow` `play` `play-circle` `quote` `rectangle-horizontal` `rows` `scan` `search` `separator-horizontal` `settings` `share-2` `shield` `shield-check` `shopping-bag` `shopping-cart` `space` `sparkles` `square` `square-stack` `star` `store` `tag` `tags` `text` `text-quote` `thumbs-up` `timer` `truck` `type` `user` `users` `video` `zap`

## Tree limits

| Limit | Value |
|---|---|
| Block levels below a section | 8 |
| Blocks in one section, all levels | 300 |
| Blocks on one page | 1500 |
| Sections on one page, in an imported package | 100 |

## Settings every section and block has

You do not declare these. The builder adds them.

| Setting | Meaning |
|---|---|
| `_hide_on` | `mobile` or `desktop` hides the element there |
| `_style` | Spacing, size, text and box styles per device |
| `_label` | The merchant's own name for the element in the Layers panel (60 characters at most) |

You may set them in presets and page files:

```json
{
  "sections": [
    {
      "id": "promo",
      "type": "custom",
      "settings": {
        "_hide_on": "desktop",
        "_style": { "base": { "padding_top": 24, "bg_color": "#f6f9f7" }, "mobile": { "align": "center" } },
        "_label": "Phone-only promo"
      }
    }
  ]
}
```

`_style` has up to three groups: `base` (all screens), `tablet` (1023 px and narrower) and `mobile` (639 px and narrower). Allowed properties:

`padding_top` `padding_right` `padding_bottom` `padding_left` `margin_top` `margin_right` `margin_bottom` `margin_left` `gap` `width` `max_width` `min_height` `height` `align` `font_size` `font_weight` `line_height` `letter_spacing` `color` `bg_color` `border_color` `border_width` `border_style` `radius` `shadow` `opacity`

Next: [The visual builder](07-visual-builder.md)
