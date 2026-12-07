# 14. Tutorial: build a section

[Index](../README.md) · Previous: [Security rules](13-security.md) · Next: [Troubleshooting](15-troubleshooting.md)

We will add a "Highlights" section to the starter theme: a heading and a row of cards, each with an icon, a title and a line of text. Merchants will be able to add, remove and reorder the cards.

Time needed: about 15 minutes. Start from a copy of [starter-theme](https://github.com/Orisell-Labs/starter-theme).

## Step 1: the section

Create `theme/sections/highlights.html`:

```html
{! schema !}
{
  "name": "Highlights",
  "category": "content",
  "settings": [
    { "id": "heading", "type": "text", "label": "Heading", "default": "Why shop with us" },
    { "id": "columns", "type": "select", "label": "Columns on wide screens", "default": "3", "options": ["2", "3", "4"] }
  ],
  "blocks": [
    {
      "type": "card",
      "name": "Highlight",
      "settings": [
        { "id": "symbol", "type": "icon", "label": "Icon", "default": "truck" },
        { "id": "title", "type": "text", "label": "Title", "default": "Fast delivery" },
        { "id": "text", "type": "textarea", "label": "Text", "default": "Orders leave our warehouse quickly." }
      ]
    }
  ],
  "max_blocks": 8,
  "presets": [
    {
      "name": "Three highlights",
      "blocks": [
        { "type": "card" },
        { "type": "card", "settings": { "symbol": "shield-check", "title": "Safe payment", "text": "Pay the way that suits you." } },
        { "type": "card", "settings": { "symbol": "gift", "title": "Gift ready", "text": "Wrapping is available at checkout." } }
      ]
    }
  ],
  "assets": ["section-highlights.css"]
}
{! endschema !}
<section class="section highlights">
  <div class="container">
    {! if section.settings.heading !}
      <h2>{! section.settings.heading !}</h2>
    {! end !}

    <ul class="highlights-grid highlights-cols-{! section.settings.columns !}">
      {! for block in section.blocks !}
        <li class="highlight">
          {! if block.settings.symbol !}
            <span class="highlight-icon">{! block.settings.symbol | icon(28) !}</span>
          {! end !}
          <h3>{! block.settings.title !}</h3>
          <p>{! block.settings.text !}</p>
        </li>
      {! else !}
        {! if editing !}<li class="highlight">{! "highlights.empty" | t !}</li>{! end !}
      {! end !}
    </ul>
  </div>
</section>
```

What is going on:

- The **schema** tells the builder what can be changed. Each `card` is the section's own block type.
- The **preset** means the section arrives with three filled-in cards.
- `{! for block in section.blocks !}` draws the cards, and the builder can then select and reorder them.
- `{! block.settings.symbol | icon(28) !}` draws from the store's chosen icon library.
- The `{! else !}` branch shows a hint in the builder when every card has been removed.

## Step 2: the styles

Create `theme/assets/section-highlights.css`. The `var(--...)` names come from the starter's theme settings, so the section follows the merchant's colours.

```css
.highlights-grid {
  display: grid;
  gap: var(--gap);
  grid-template-columns: 1fr;
  list-style: none;
  padding: 0;
}
@media (min-width: 800px) {
  .highlights-cols-2 { grid-template-columns: repeat(2, 1fr); }
  .highlights-cols-3 { grid-template-columns: repeat(3, 1fr); }
  .highlights-cols-4 { grid-template-columns: repeat(4, 1fr); }
}
.highlight {
  background: var(--c-surface);
  border: var(--card-border);
  border-radius: var(--card-radius);
  padding-block: 1.5rem;
  padding-inline: 1.25rem;
  text-align: start;
}
.highlight-icon { color: var(--c-primary); }
```

## Step 3: the translation

We used one translation key. In `theme/locales/en.json`, add this entry inside the top-level object (keep a comma between entries):

```json
{
  "highlights": {
    "empty": "Add a highlight to this section."
  }
}
```

Add the same key to `ur.json` with the Urdu text, or theme check will warn that the language is incomplete.

## Step 4: put it on the home page (optional)

Merchants can already add the section from the builder. To have it on the home page from the start, add an entry to the `sections` list in `theme/templates/home.json`:

```json
{
  "sections": [
    {
      "id": "highlights-home",
      "type": "highlights",
      "blocks": [
        { "id": "hl-delivery", "type": "card" },
        { "id": "hl-payment", "type": "card", "settings": { "symbol": "shield-check", "title": "Safe payment" } }
      ]
    }
  ]
}
```

(Add the one section to your existing list; do not replace the file with this.)

## Step 5: package, upload, check

1. Zip the `theme` folder: `tar -a -c -f my-theme.zip theme` on Windows, or see [Package and upload](11-package-and-upload.md).
2. Import it into your sandbox store.
3. Open it in the code editor and look at **Problems**. You should see no errors.
4. Preview it, then open the builder: add the section, change a card, try the phone view.

## Ideas to take it further

- Add `"accepts": ["*"]` so merchants can place library blocks (buttons, images) in the section, and draw them with `{! render_block block !}` in an `{! else !}` branch, as shown in [own blocks and library blocks](06-sections-blocks-settings.md#own-blocks-and-library-blocks).
- Add a `link` setting of type `url` to each card.
- Translate the default texts for your market in the preset.

Next: [Troubleshooting](15-troubleshooting.md)
