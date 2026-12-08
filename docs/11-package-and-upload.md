# 11. Package and upload

[Index](../README.md) · Previous: [Theme check](10-theme-check.md) · Next: [Preview, publish and roll back](12-preview-publish-versions.md)

A theme package is a ZIP of the theme folder.

## Make the ZIP

`theme.json` must be at the top of the ZIP, or inside **one** folder at the top. Nothing else may sit beside it.

```text
Good                          Good                          Refused
my-theme.zip                  my-theme.zip                  my-theme.zip
  theme.json                    theme/                        README.md
  layouts/                        theme.json                  theme/
  sections/                       layouts/                      theme.json
```

Using the starter's layout, where the theme is in a folder called `theme`:

**Windows (PowerShell or Command Prompt)**

```powershell
tar -a -c -f my-theme.zip theme
```

Or in File Explorer: right-click the `theme` folder and compress it to a ZIP.

**macOS and Linux**

```bash
cd theme && zip -r ../my-theme.zip . -x '.*' '*/.*'
```

> **Do not use `Compress-Archive` in Windows PowerShell 5.1.** It writes Windows-style backslashes inside the ZIP, and the upload is refused with "the ZIP contains an unsafe file name".
>
> If you use Git Bash on Windows, note that its `tar` is a different program and does not make ZIP files.

> **Do not upload GitHub's "Download ZIP" of a whole repository.** It contains a README and other files next to the theme, so it is refused.

## What is allowed

**At the top of the theme:** `theme.json`, `layouts`, `sections`, `blocks`, `snippets`, `templates`, `groups`, `assets`, `locales`, and, in packages exported by Orisell, `customization` and `manifest.json`. Anything else is refused, not ignored. Apart from `theme.json` and `manifest.json`, every file must be inside a folder.

**File types:** `.ori` `.html` `.json` `.css` `.js` `.svg` `.png` `.jpg` `.jpeg` `.webp` `.gif` `.ico` `.woff` `.woff2` `.txt` `.md`

Templates are `.ori` files. Packages with `.html` templates are accepted too. Videos, archives and programs are not allowed. Hidden files such as `.gitignore` are refused too. The clutter that macOS and Windows add (`__MACOSX`, `.DS_Store`, `Thumbs.db`) is dropped quietly.

**File names:** no `..`, no leading `/`, no backslashes or `:`, no part ending in a dot or space, no reserved Windows device names (such as `con` or `nul`), and no two names that differ only in capital letters. Links and special files are refused.

## Limits

| | Limit |
|---|---|
| The ZIP file | 16 MB |
| Unpacked theme | 32 MB |
| Files | 1000 |
| One template (`.ori`) | 512 KB |
| One JSON file | 1 MB |
| Compression | A ZIP that unpacks to more than 100 times its size is refused |

## Upload

- **Store admin:** **Themes**, **Add theme**, **Import a theme**, choose the file, **Import theme**.
- **Developer portal:** **Themes**, choose the sandbox store, **Import a package**.

The package is checked file by file. If something is wrong, the problems are listed with the file names and **nothing is installed**. If it is fine, it joins the store's theme library. **It is not live.**

The number of themes a store can keep depends on its plan.

## Releasing a new version of your theme

Each import creates a **new theme**. It does not replace the old one, and the builder changes made on the old theme do not move over by themselves.

To bring a store's builder changes along:

1. **Export** the store's theme (**Themes**, the theme's menu, **Export theme**). The ZIP holds the theme files, `customization/` and `manifest.json`.
2. Unzip it. Replace the theme files with your new ones. Leave `customization/` as it is.
3. **Delete `manifest.json`.** It is a list of the files as they were exported; keeping it makes the import report differences, and refuses the package if a listed file is gone.
4. Zip and import. The new theme starts with the same builder changes, ready to preview.

If your new version removed or renamed a section or block that the customisation uses, the import tells you which, and refuses the package until it exists or is taken out.

## What an export contains

```text
theme files...
customization/
  settings.json
  templates/<name>.json
  groups/<name>.json
manifest.json
```

Exporting needs the permission to edit theme code, because the package contains the source.

Next: [Preview, publish and roll back](12-preview-publish-versions.md)
