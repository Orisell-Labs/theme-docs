# 1. Getting started

[Index](../README.md) · Next: [Folder structure](02-folder-structure.md)

## What you need

- An Orisell account. Orisell is open by invitation for now: write to [hello@orisell.com](mailto:hello@orisell.com) for an access code.
- A text editor and a way to make a ZIP file. Or nothing at all: there is a code editor in the browser.
- Basic HTML and CSS. A little JavaScript if you want behaviour.

There is no command line tool and no local preview server today. You preview a theme on an Orisell store: a **sandbox store** (a free test store for developers) or a store of your own.

## Set up a test store

1. Sign in at [admin.orisell.com](https://admin.orisell.com).
2. Open [admin.orisell.com/developers](https://admin.orisell.com/developers). The first time, fill in your developer name, accept the developer terms and click **Continue as developer**.
3. Go to **Sandboxes**, type a **Store name**, choose what to **Start with** and click **Create store**.

| Start with | What you get |
|---|---|
| Starter shop | Three products, three customers and two orders |
| Apparel | Five clothing products and three customers |
| Empty store | No products |
| Busy week | Eight products and a week of trading, including pages, blog posts and reviews |
| Cash on delivery heavy | Eight products and two weeks of mostly cash on delivery orders |

You can keep up to three sandbox stores. Each storefront is password protected: **the password is shown once, when the store is created**, so save it. Payments are pretend and emails are captured instead of being sent.

## Your first change

Pick the path that suits you.

### Path A: in the browser

1. In the developer portal, open **Themes**.
2. Under **Add a theme**, choose your sandbox store, type a name and click **Start from the starter**. The code editor opens.
3. Open `sections/page-message.html`, or any file you like, and change some text.
4. Press Ctrl+S (**Save draft**), then **Apply to sandbox**.
5. Click **Preview**.

### Path B: on your computer

1. Get [starter-theme](https://github.com/Orisell-Labs/starter-theme).
2. Edit the files in its `theme` folder.
3. Zip the `theme` folder ([how](11-package-and-upload.md)).
4. In the developer portal under **Themes**, click **Import a package**. In a store's admin, use **Themes**, then **Add theme**, then **Import a theme**.
5. Preview it. Nothing is live until you [make it live](12-preview-publish-versions.md).

## Things worth knowing on day one

- Tags look like `{! this !}`, not `{{ this }}` or `{% this %}`.
- Everything you print is HTML-escaped automatically.
- A section with a mistake is hidden from visitors and shows a red error box in the builder, so look at your theme in the builder while you work.
- Theme code cannot run on the server beyond the template language: no database queries, no network requests, no custom filters.

Next: [Folder structure](02-folder-structure.md)
