# 3. Orilet, the Orisell template language

[Index](../README.md) · Previous: [Folder structure](02-folder-structure.md) · Next: [Filters](04-filters.md)

**Orilet: Orisell Language for Expressive Templates**. Orilet files end in `.ori`. The language is small on purpose, and safe: templates can read the data they are given and print HTML, and nothing else.

Everything between `{!` and `!}` is an Orilet tag. Everything else is copied to the page as it is.

## Printing values

```html
<h2>{! product.title !}</h2>
<p>{! product.price | money !}</p>
```

Printed values are **HTML-escaped automatically**. To print formatted text from a merchant, use the [`richtext` filter](04-filters.md#html-and-safety).

A missing property prints nothing. An unknown variable also prints nothing, and is reported as a warning.

## Comments and whitespace

```html
{! # This is a comment. It never reaches the page. !}

<ul>
  {!- for tag in product.tags -!}
  <li>{! tag !}</li>
  {!- end -!}
</ul>
```

`{!-` removes the whitespace before the tag, `-!}` removes it after.

The text `!}` always ends a tag, even inside a quoted string, so do not use it inside one.

## Values and operators

| Kind | Examples |
|---|---|
| Text | `"hello"`, `'hello'` |
| Numbers | `4`, `2.5` |
| Yes or no | `true`, `false` |
| Nothing | `nil` (or `null`) |
| Property | `product.title`, `settings["primary_color"]`, `product.variants[0]` |
| Lists and text | `.size`; lists also have `.first` and `.last` |

| Operators | |
|---|---|
| Compare | `==` `!=` `<` `>` `<=` `>=` |
| Membership | `contains` (text inside text, or item inside list) |
| Logic | `and` `or` `not` |
| Maths | `+` `-` `*` `/` `%` (`+` also joins text) |
| Fallback | `??` gives the right side when the left is nothing or empty text |
| Grouping | `( )` |

| Template | Result |
|---|---|
| `{! 2 + 3 * 4 !}` | `14` |
| `{! "Size " + "XL" !}` | `Size XL` |
| `{! "" ?? "fallback" !}` | `fallback` |
| `{! 0 ?? "fallback" !}` | `0` |
| `{! ("abc" \| upcase) == "ABC" !}` | `true` |
| `{! "winter sale" contains "sale" !}` | `true` |
| `{! "a,b,c" \| split(",") \| size !}` | `3` |

### Things that are false

`nil`, `false`, empty text, the number `0`, and an empty list or object. Everything else is true.

### Two rules that catch people out

**A filter applies to everything on its left**, so put brackets around it when you want to compare the result:

```html
{! if (section.settings.heading | strip) == "" !}No heading{! end !}
```

**Comparing nothing with a number is an error.** Check that the value exists first (`and` stops at the first false part):

```html
{! if product.compare_at_price and product.compare_at_price > product.price !}
  <s>{! product.compare_at_price | money !}</s>
{! end !}
```

## Conditions

```html
{! if product.available !}
  <button type="submit">Add to cart</button>
{! elif product.purchasable !}
  <p>Sold out</p>
{! else !}
  <p>Not available</p>
{! end !}

{! unless customer !}
  <p>Sign in to see your orders.</p>
{! end !}

{! case section.settings.size !}
{! when "small" !}<p class="s">Small</p>
{! when "medium", "large" !}<p class="m">Bigger</p>
{! else !}<p>Default</p>
{! end !}
```

Every block closes with `{! end !}`. There is no `endif` or `endfor`. Write `elif`, not `elsif`.

## Loops

```html
<ul>
  {! for item in collection.products | limit(8) !}
    {! if not item.available !}{! continue !}{! end !}
    <li class="{! if loop.first !}is-first{! end !}">{! loop.index !}. {! item.title !}</li>
  {! else !}
    <li>No products yet.</li>
  {! end !}
</ul>
```

- `{! else !}` inside a loop runs when the list is empty.
- `{! break !}` and `{! continue !}` work inside loops.
- Inside a loop you have `loop.index` (from 1), `loop.index0` (from 0), `loop.first`, `loop.last` and `loop.length`.
- Looping over an object gives items with `.key` and `.value`, sorted by key.

## Variables

```html
{! assign total_items = cart.item_count !}
{! set label = "Cart" !}
{! capture link_text !}{! label !} ({! total_items !}){! end !}
<a href="{! base_url !}/cart">{! link_text !}</a>
```

| Tag | Where the variable lives |
|---|---|
| `{! assign x = ... !}` | The whole file |
| `{! set x = ... !}` | Inside a loop, only that loop. Otherwise the whole file |
| `{! capture x !}...{! end !}` | The whole file. Holds the rendered text of its body |

## Snippets

```html
{! render "price" amount=product.price compare=product.compare_at_price !}
```

A snippet sees **global objects and the arguments you pass**, nothing else. It does not see the caller's `section`, `block`, loop variable or assigned variables, so pass them in. Arguments may be separated by spaces or commas. Snippets can render other snippets, up to 8 deep.

## Page tags

| Tag | Use it in | What it does |
|---|---|---|
| `{! slot !}` | layouts | Draws the page's sections |
| `{! group "header" !}` | layouts | Draws a section group |
| `{! section_assets !}` | layouts | Writes the CSS and JS tags that the page needs |
| `{! blocks !}` | sections, container blocks | Draws the library blocks placed here, in order |
| `{! render_block block !}` | sections, blocks | Draws one library block |
| `{! schema !}...{! endschema !}` | sections, blocks | The settings description, as JSON |

## Limits

These protect stores from a template that runs away. A normal page uses a small fraction of them.

| Limit | Value |
|---|---|
| One template file | 512 KB |
| Tags in one template | 20,000 |
| Nested `if` / `for` / `case` / `capture` | 32 |
| Nested brackets in an expression | 64 |
| Nested `render` | 8 |
| Items one `for` loop may walk | 10,000 |
| Steps for one page | 200,000 |
| Time for one page | 2 seconds |
| Output of one template | 4 MB |
| One computed text value | 1 MB |

When a section fails, for any reason, visitors do not see it. In the builder it shows a red box with the file, line and column.

Next: [Filters](04-filters.md)
