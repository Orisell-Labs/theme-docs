# 9. Code editor and developer portal

[Index](../README.md) · Previous: [Assets and translations](08-assets-and-translations.md) · Next: [Theme check](10-theme-check.md)

There are two places to edit theme code in the browser. They work the same way underneath.

| | Developer portal | Store admin |
|---|---|---|
| Address | [admin.orisell.com/developers](https://admin.orisell.com/developers), **Themes** | [admin.orisell.com](https://admin.orisell.com), **Themes**, menu of a theme, **Edit code** |
| Works on | Themes of your sandbox stores | Themes of that store |
| Needs | A developer profile | The permission to edit theme code (the owner has it) |

## The three stages of a code change

```mermaid
flowchart LR
  E["Edit"] -->|Save draft| D["Code draft<br/>theme unchanged"]
  D -->|Apply| C{"Theme check<br/>and loader"}
  C -->|errors| D
  C -->|ok| T["Theme files changed"]
  D -->|Discard| X["Draft thrown away"]
```

> **Important: Apply changes the theme's files straight away.** Code is not part of a theme's published versions, and rolling back a version does not bring old code back. If the theme you apply to is the live theme, visitors get the new code at once.
>
> On a real store, **duplicate the theme first**, work on the copy, preview it, then make the copy live.

## In the developer portal

**Add a theme** (choose the sandbox store and a name first):

- **Start from the starter** creates your own copy of the starter and opens the editor.
- **Import a package** uploads a ZIP.

**On a theme card:**

| Button | What it does |
|---|---|
| **Open builder** | The visual builder on the sandbox storefront |
| **Edit code** | The code editor. A theme using shared files offers **Make editable copy** first |
| **Preview** | Opens the theme on the sandbox storefront |
| **Share link** | A 24-hour preview link, no account needed. A sandbox store has a password, which the visitor may be asked for |
| **Files only** | Downloads the theme files as a ZIP |
| **Export** / **Export draft** | Downloads files plus builder changes |

**In the editor:** **Save draft** (Ctrl+S), **Apply to sandbox**, **Discard**, **Open builder**, **Package** (download), **Share link** and **Preview**. Problems are marked in the code as you type. There is also a simple editor if the full one does not suit your device.

## In the store admin

The editor has **Save draft**, **Apply**, **Discard**, **Package** and **Open builder**, a file list, search across files (Ctrl+Shift+F), quick open (Ctrl+K), a **Problems** list and a side preview.

A theme that uses the shared library files is **read-only**. Click **Make an editable copy** and edit the copy.

## What the editor can and cannot change

| | |
|---|---|
| File types you can edit | `.ori`, `.html`, `.json`, `.css`, `.js`, `.svg`, `.txt`, `.md` |
| Folders | `layouts`, `sections`, `blocks`, `snippets`, `templates`, `groups`, `assets`, `locales`, plus `theme.json` |
| Largest file | 512 KB |
| Changed files in one draft | 200 |
| Cannot be deleted | `theme.json`, and the base layout (`layouts/base.ori`, or `layouts/base.html`) when the theme has only one |
| Images and fonts | Not editable here: add them by importing a package |

Next: [Theme check](10-theme-check.md)
