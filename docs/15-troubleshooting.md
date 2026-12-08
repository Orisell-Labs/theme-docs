# 15. Troubleshooting

[Index](../README.md) · Previous: [Tutorial](14-tutorial.md)

Template errors come with a file, line and column, for example `sections/hero.ori:12:7: ...`.

## Template errors

**`unclosed tag, expected !}`**
A `{!` has no matching `!}`. Check for a `!}` hidden inside a quoted string too.

```html
<h2>{! section.settings.heading </h2>
```

**`unclosed {! if !} block, expected {! end !}`**
Every `if`, `unless`, `for`, `case` and `capture` needs `{! end !}`.

```html
{! if product.available !}<p>In stock</p>
```

**`unknown filter "..."`**
The filter does not exist. See the [filter list](04-filters.md). Themes cannot add filters.

```html
{! product.price | currency !}
```

**`unexpected "..."`**
Often a comparison after a filter. Put brackets around the filtered part.

```html
{! if product.title | upcase == "SHIRT" !}x{! end !}
```

**Tags from another template language**
`{{ title }}` and `{% if %}` are not tags in Orilet, the Orisell template language, and are printed as plain text. Use `{! title !}` and `{! if ... !}`. Write `elif`, `end`, and `render` (not `include`).

**`safe can only be used on literal text`**
Use `richtext` for formatted text from data.

## Errors while the page draws

**`cannot compare nil with number`** or **`operator / needs numbers, got nil and number`**
A value is missing, often because the section is on a page that does not have that data. Check it first:

```html
{! if product and product.compare_at_price and product.compare_at_price > product.price !}Sale{! end !}
```

**A section disappears from the live store**
It failed to draw. Open the page in the builder: a red box shows the reason.

**`snippet "..." does not exist`**
Check the name and that the file is in `snippets/`.

**A snippet prints nothing**
Snippets do not see `section`, `block` or your variables. Pass them: `{! render "card" item=product !}`.

**`template exceeded its execution limits`**
Too much work for one page. Add `| limit(...)` to loops and avoid loops inside loops over products.

**A translation key shows on the page**
The key is not in the locale file, or the JSON is nested differently from the key.

**I changed a `.html` template and nothing happens**
The same template also exists as a `.ori` file, and that one is used. Theme check shows TC016. Make your change in the `.ori` file and delete the `.html` one.

## Browser problems

**My script does not run**
Inline scripts and scripts from other sites are blocked. Move the code to `assets/` and load it with `asset_url`.

**An embedded video or map is blank**
Frames and media from other sites are blocked. Link to it instead, or upload the video file to the store and let the merchant pick it in a `url` setting (videos cannot be packed inside a theme).

**My CSS change does not show**
Wait up to five minutes or reload without the cache. In the code editor, check you pressed **Apply**, not only **Save draft**.

## Upload problems

| Message | Fix |
|---|---|
| `this is not a valid ZIP file` | Upload a real ZIP |
| `the ZIP contains an unsafe file name` | Often made with `Compress-Archive`. Use another [ZIP method](11-package-and-upload.md#make-the-zip) |
| `"..." is not part of a theme` | Something sits beside the theme, such as a README. Zip only the theme |
| `...: this file type is not allowed in a theme` | Remove the file |
| `theme.json is missing` | Put `theme.json` at the top, or inside one folder |
| `the ZIP is larger than 16 MB` | Make images smaller |
| `bad default for "..."` | Fix the default in that schema |
| `json: unknown field "..."` | A schema or JSON file has a field the platform does not know |
| `page "..." uses unknown section type "..."` | Add the section file, or remove it from the page |

## Known rough edges

The theme loader accepts two things that theme check currently reports as errors: `richtext_css` in `theme.json`, and a `layout` field in a template file. Because **Apply** in the code editor refuses a theme with check errors, leave both out and use `layouts/base.ori` for every page.

## Still stuck?

Write to [hello@orisell.com](mailto:hello@orisell.com) with the file name and the full message. Do not send passwords or customer data.

---

[Index](../README.md)
