# 13. Security rules

[Index](../README.md) · Previous: [Preview, publish and roll back](12-preview-publish-versions.md) · Next: [Tutorial](14-tutorial.md)

Themes run on stores that take real orders, so theme code is treated as untrusted.

## What templates cannot do

- Run server code, query a database, read files or make network requests.
- Define their own filters or functions.
- Read anything about another store, or about another customer.
- Print unescaped data. `safe` only works on text written directly in the template:

```html
{! section.settings.heading | safe !}
```

- Run forever. Loops, nesting, output and time are all [limited](03-template-language.md#limits).

## What the browser is allowed to load

Storefront pages are sent with a Content Security Policy:

| Content | Allowed from |
|---|---|
| Scripts | The store itself only. No inline scripts, no `onclick=` handlers |
| Styles | The store itself, plus inline styles |
| Images | The store, `data:` and any `https` address |
| Fonts | The store and `data:` |
| Video and audio, frames, `fetch` calls | The store itself only |
| Form submissions | The store itself |
| Plugins (`object`, `embed`) | Not allowed |

So: no third-party script tags, no embedded video players from other sites, no calls from your script to outside services. Ship scripts, styles and fonts in `assets/`; videos cannot be packed in a theme, so they are uploaded to the store. When a merchant connects supported tracking tags in their store settings, the platform allows those itself.

## Handle merchant and visitor input correctly

| You are printing | Do this |
|---|---|
| Text | Just print it. It is escaped |
| Formatted text | `\| richtext` |
| A link or image address | `\| safe_url`, or the URL filters |
| A colour inside `style` or `<style>` | `\| css_color` |
| A length inside `style` or `<style>` | `\| css_length` |

Escaping protects HTML. It does not make a value safe inside a `<style>` or `<script>` block, so use the CSS filters there and keep data out of scripts: pass it in `data-` attributes.

Do not build an HTML element name or attribute name from a setting. Choose from a fixed list instead:

```html
{! set tag = "h2" !}
{! if section.settings.level == "h3" !}{! set tag = "h3" !}{! end !}
<{! tag !}>{! section.settings.heading !}</{! tag !}>
```

## Forms

Always post to `forms.<name>.action` and include `forms.<name>.csrf_field`. The platform checks the token, limits how often a form can be sent and protects contact and newsletter forms against spam. Do not try to handle tokens yourself.

## Packages

Every uploaded ZIP is inspected before it is unpacked: paths, file types, links, size, file count and compression. See [Package and upload](11-package-and-upload.md).

## Your responsibilities

Your JavaScript runs in the visitor's browser on the store's pages. Keep it small and honest:

- Do not collect more than the page needs, and never copy what a visitor types into passwords or checkout fields.
- Do not hide platform content or fake reviews, stock or urgency.
- Never put keys or passwords in theme files. Anything in `assets/` is public.

## Reporting a security problem

Write to [hello@orisell.com](mailto:hello@orisell.com). Please do not post it publicly.

Next: [Tutorial](14-tutorial.md)
