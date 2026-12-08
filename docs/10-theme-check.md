# 10. Theme check

[Index](../README.md) · Previous: [Code editor and developer portal](09-editor-and-portal.md) · Next: [Package and upload](11-package-and-upload.md)

Theme check is the platform's linter. It reads your files and reports **errors**, **warnings** and **information**.

## When it runs

| Moment | What happens |
|---|---|
| In the code editor | Problems are listed while you work |
| On **Apply** | Errors stop the apply. Warnings do not |
| While `orisell theme dev` runs | Findings are shown in the terminal. A theme that cannot load keeps the last preview that worked |
| When you create a version of a marketplace listing in the developer portal | The result is part of the submission checklist |

**Importing a ZIP does not run theme check.** The import makes sure the theme loads: templates compile, schemas and defaults are valid, and pages only use sections and blocks that exist. To see theme check results for an imported theme, open it in the code editor.

There is no separate check command and theme check cannot be run offline. With the [command line tool](https://github.com/Orisell-Labs/cli), `orisell theme dev` shows what the server finds while you work.

## Rules

| Rule | Level | What it catches |
|---|---|---|
| TC001 | error | A template does not compile |
| TC002 | error | An unknown tag |
| TC003 | error | A filter that does not exist |
| TC004 | warning | A section without a schema |
| TC005 | error | A malformed section schema or theme setting |
| TC006 | warning | A section reads data it does not list in `needs` |
| TC007 | error | An unknown name in `needs` |
| TC008 | info | A declared need that is never used |
| TC009 | warning | A loop over a store-sized list without `limit` |
| TC010 | warning | Such loops nested inside each other |
| TC011 | error | `render` of a snippet that does not exist |
| TC012 | error | A page file in `templates/` or `groups/` is not valid |
| TC013 | error | `layouts/base.ori` is missing |
| TC014 | error | `theme.json` is missing or invalid |
| TC015 | info | A snippet that is never used |
| TC016 | warning | A template exists as both `.ori` and `.html`; only the `.ori` file is used |
| TC020 | error | An `<img>` without `alt` |
| TC021 | warning | Heading levels that skip, such as h2 to h4 |
| TC022 | error | Poor colour contrast in theme defaults (error below 3:1, warning below 4.5:1) |
| TC023 | warning | `<html>` without `lang` |
| TC030 | error | Assets over budget (a warning first, an error at twice the budget) |
| TC031 | error | A schema lists an asset that does not exist |
| TC032 | error | A forbidden file type in `assets/` |
| TC040 | error | A script loaded from another site |
| TC041 | warning | A stylesheet loaded from another site |
| TC042 | error | An inline event handler such as `onclick=` |
| TC043 | error | A `javascript:` address |
| TC050 | warning | A translation key missing from `en.json` |
| TC051 | warning | A language file with missing keys |
| TC052 | error | A language file that is not valid |
| TC053 | info | A translation key that is never used |
| TC060 | error | A page uses a section type that does not exist |
| TC061 | warning | A page sets a setting the schema does not have |
| TC062 | error | A block that is not allowed there |
| TC063 | error | More blocks than `max_blocks` |
| TC064 | error | Two sections or blocks with the same id |
| TC065 | error | A section placed more often than `max_per_page` |
| TC066 | error | A preset that names unknown settings or blocks |
| TC070 | error | A library block without a schema or name |
| TC071 | error | A malformed block schema (a warning for an unknown picker icon) |
| TC072 | error | `accepts` names a block that does not exist |
| TC073 | error | Blocks nested too deep, or children given to a block that takes none |
| TC074 | info | A section block type with the same name as a library block |
| TC075 | error | Too many blocks in a section or on a page |
| TC076 | error | An invalid `_style` value |
| TC077 | error | An invalid `_label` |
| TC090 | error | An icon name that does not exist |
| TC091 | error | An unknown icon library |
| TC092 | warning | A wrong size given to the `icon` filter |

The contrast rule (TC022) checks these pairs of theme settings, when both exist: `text_color` on `background_color`, `button_text_color` on `button_color`, and `primary_text_color` on `primary_color`.

The starter theme passes with no errors and no warnings. Keep it that way as you change it.

Next: [Package and upload](11-package-and-upload.md)
