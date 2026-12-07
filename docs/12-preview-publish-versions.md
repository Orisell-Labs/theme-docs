# 12. Preview, publish and roll back

[Index](../README.md) · Previous: [Package and upload](11-package-and-upload.md) · Next: [Security rules](13-security.md)

A store keeps a library of themes. Exactly one is **live**.

```mermaid
stateDiagram-v2
  direction LR
  state "In the library" as L
  state "Draft changes" as D
  state "Published version, live" as P
  [*] --> L: add or import
  L --> D: edit in builder
  D --> P: publish
  L --> P: make live
  P --> D: edit again
  P --> P: go back to an older version
```

## Preview

- **Preview** a theme from the **Themes** page. Only people with access to the store can use that link.
- **Share preview link** makes a link anyone can open without signing in. They can look, not change. In the admin you choose how long it works (1 hour to 30 days) and you can stop a link at any time. A theme can have up to 25 working links.
- If the store itself is locked (password or maintenance mode), as every sandbox store is, the person opening the link may be asked for the store password first, so be ready to send it along.
- Preview links show the draft when there is one, otherwise the published version.

Do not post preview links in public.

## Publish

- **Make live** on a theme publishes its draft changes and makes it the store's live theme. The old live theme stays in the library.
- **Publish changes now** (on the live theme) publishes its draft.
- In the builder, **Publish & history** does the same and lets you add a note.
- **Schedule publish** does it later: at least one minute from now and within a year.

Publishing is refused if the checkout, cart, product details or header section has been removed or hidden on a device. See [the builder](07-visual-builder.md#sections-a-store-needs-to-sell).

## Versions and rolling back

Every publish creates a numbered version (`v0001`, `v0002`, ...). The newest 50 are kept, and the live one is never removed.

To go back: **Themes**, the theme's menu, **Version history and revert**, then **Go back to this** on a version. No version is deleted, so you can come forward again. Unpublished draft changes are discarded when you go back.

### What a version contains, and what it does not

| In a version | Not in a version |
|---|---|
| Which sections and blocks are on each page | Templates (`.html`) |
| Section, block and theme settings | CSS, JavaScript, images |
| Styles set in the builder | Translations and schemas |

**Rolling back does not undo code changes.** To change code safely on a live store:

1. **Duplicate** the theme. The copy has its own files and keeps the current content as a draft.
2. Edit the copy's code.
3. Preview the copy.
4. Make the copy live. If something is wrong, make the original live again.

Keep your theme in version control on your computer too.

## Listing a theme for other stores

The developer portal has **Publishing**, then **Themes**, where a theme from your sandbox store can be prepared as a listing: description, screenshots and version, with a checklist and a review before it is accepted. The theme needs its own editable files, and theme check must report no errors.

The public Orisell marketplace has not been announced as open yet. Before you plan a release around it, write to [hello@orisell.com](mailto:hello@orisell.com).

Next: [Security rules](13-security.md)
