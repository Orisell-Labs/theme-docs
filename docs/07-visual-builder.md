# 7. The visual builder

[Index](../README.md) · Previous: [Sections, blocks and settings](06-sections-blocks-settings.md) · Next: [Assets and translations](08-assets-and-translations.md)

Merchants edit a theme directly on their storefront. The builder knows nothing about your theme beyond what your files tell it, so good schemas are what make a theme pleasant to use.

## What the builder reads

| In your theme | In the builder |
|---|---|
| `sections/*.html` schema `name`, `category` | The "add section" list |
| `presets` | Ready-made choices when adding a section or block |
| `blocks/*.html` schema `name`, `icon`, `category` | The block picker |
| `accepts`, `max_blocks`, `limits` | What can be placed where, and how often |
| `settings` with `label` and `info` | The settings panel of the selected element |
| `theme.json` `settings` and `group` | The theme settings panel |
| `theme.json` colour, select, range, number and checkbox settings | The design panel |
| `theme.json` `presets` | One-click schemes |
| `css_var` on a theme setting | The CSS custom property that setting feeds |

Theme settings are grouped by their `group`. The groups `General`, `Brand`, `Colors`, `Typography`, `Layout`, `Icons` and `SEO` come first, in that order; your own group names follow. Settings without a group go under General.

A theme setting with a `css_var` should really control that variable. Print it in your layout, for example:

```html
<style>:root { --c-primary: {! tokens.primary_color | css_color | default("#0b6edb") !}; }</style>
```

## Make a theme that edits well

**Give every setting a clear `label`** and add `info` where the effect is not obvious.

**Give sections and blocks useful defaults and presets**, so a newly added element looks finished.

**Print text settings as element content** to get click-and-type editing. The builder can do this for `text`, `textarea` and `richtext` values that appear between tags:

```html
<h2>{! section.settings.heading !}</h2>
```

A value that only appears inside an attribute is still editable in the settings panel, just not by clicking the page. Images and links are recognised when the setting's value is used as an image or link address.

**Show a placeholder only while editing**, so an empty element can still be clicked:

```html
{! if block.settings.text !}
  <p>{! block.settings.text !}</p>
{! elif editing !}
  <p class="placeholder">Add some text.</p>
{! end !}
```

**Use `tokens`, not `settings`, inside `<head>`, `<style>` and `<title>`.** In the builder, `settings` text values carry invisible editing marks; `tokens` do not.

**Loop with `{! for block in section.blocks !}` or draw with `{! blocks !}`.** Both let the builder tell blocks apart so they can be selected and moved.

**Do not assume the page stays as it first loaded.** The builder can redraw a single section while the merchant edits, so a script that listens on `document` copes better than one that binds to individual elements.

## Sections a store needs to sell

The builder protects a few section types, so a merchant cannot break their own store by accident:

| Where | Section type |
|---|---|
| Checkout page | `checkout` |
| Cart page | `cart` |
| Product page | `product-detail` |
| Header group | `header` or `site-header` |

When your theme's default page uses one of these, the last one cannot be removed, and publishing is refused while it is missing or hidden on a device. **Keep these file names** if you want your theme to be protected the same way.

## Drafts

Everything done in the builder goes into a draft. Visitors keep seeing the published version until someone publishes. See [Preview, publish and roll back](12-preview-publish-versions.md).

Next: [Assets and translations](08-assets-and-translations.md)
