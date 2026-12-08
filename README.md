# Orisell theme development

**Orilet: Orisell Language for Expressive Templates**

Everything you need to build a storefront theme for [Orisell](https://orisell.com), from your first change to a theme that is live on a store.

An Orisell theme is a folder of ordinary files: templates, JSON that says which sections appear on which page, plus CSS, JavaScript, images and translations. The templates are written in Orilet, the Orisell template language: HTML with `{! ... !}` tags, in files that end in `.ori`. Merchants then arrange and style it in the visual builder, directly on their storefront.

## How the pieces fit

```mermaid
flowchart LR
  A["Your theme folder<br/>templates, JSON, assets"] -->|ZIP and import| B["Theme library<br/>of a store"]
  A -->|orisell theme dev| E2["Development theme<br/>on a sandbox store, only you"]
  A2["Code editor<br/>in the browser"] -->|Apply| B
  B --> C["Visual builder<br/>sections, blocks, style"]
  C -->|saved as| D["Draft"]
  D -->|Publish| E["Published version<br/>what visitors see"]
```

Two things are kept apart, and knowing which is which will save you trouble:

| | Theme files | Customisation |
|---|---|---|
| What it is | Templates, schemas, CSS, JS, images, translations | What was changed in the builder: page layouts, settings, styles |
| Who changes it | You, the developer | The merchant (or you, in the builder) |
| Drafts and versions | A code draft only. No version history | Draft, published versions, rollback |

## Read in this order

| | Page | You will learn |
|---|---|---|
| 1 | [Getting started](docs/01-getting-started.md) | Account, sandbox store, first change |
| 2 | [Folder structure and file kinds](docs/02-folder-structure.md) | `theme.json` and every folder |
| 3 | [Orilet](docs/03-template-language.md) | Tags, expressions, limits |
| 4 | [Filters](docs/04-filters.md) | Every filter, with examples |
| 5 | [Objects](docs/05-objects.md) | The data each page gives you |
| 6 | [Sections, blocks and settings](docs/06-sections-blocks-settings.md) | Schemas, presets, setting types |
| 7 | [The visual builder](docs/07-visual-builder.md) | How the builder reads your theme |
| 8 | [Assets and translations](docs/08-assets-and-translations.md) | CSS, JS, images, languages, right-to-left |
| 9 | [Code editor and developer portal](docs/09-editor-and-portal.md) | Working in the browser |
| 10 | [Theme check](docs/10-theme-check.md) | The built-in linter and all its rules |
| 11 | [Package and upload](docs/11-package-and-upload.md) | ZIP rules and limits |
| 12 | [Preview, publish and roll back](docs/12-preview-publish-versions.md) | Getting it live, safely |
| 13 | [Security rules](docs/13-security.md) | What theme code can and cannot do |
| 14 | [Tutorial: build a section](docs/14-tutorial.md) | A complete worked example |
| 15 | [Troubleshooting](docs/15-troubleshooting.md) | Error messages and what to do |

## Editor setup

Set your editor to treat `.ori` files as HTML: see [Editor setup](docs/01-getting-started.md#editor-setup). The VS Code extension for Orilet (`orisell.orilet`) is on the Visual Studio Marketplace.

## Command line tool

[`@orisell/cli`](https://github.com/Orisell-Labs/cli) shows your saves on a sandbox store without ZIP files: see [Path C](docs/01-getting-started.md#path-c-with-the-command-line).

## Start from the starter

[**starter-theme**](https://github.com/Orisell-Labs/starter-theme) is the theme Orisell itself gives new stores. Copy it, change it, zip it, import it.

## Help

- Website: [orisell.com](https://orisell.com)
- Sign in: [admin.orisell.com](https://admin.orisell.com)
- Email: [hello@orisell.com](mailto:hello@orisell.com)

## About these pages

They describe how the platform behaves today, written against its source code. Every template example here has been compiled with the platform's own parser. If something behaves differently for you, please tell us at [hello@orisell.com](mailto:hello@orisell.com).

---

© Orisell. All rights reserved. Licence to be announced.
