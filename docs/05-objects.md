# 5. Objects

[Index](../README.md) · Previous: [Filters](04-filters.md) · Next: [Sections, blocks and settings](06-sections-blocks-settings.md)

Objects are the data your templates can read. They are plain, read-only values for one store and one visitor.

Money values are whole numbers in the smallest currency unit: print them with `money`.

## Available on every page

| Object | What it is |
|---|---|
| `store` | `name`, `currency`, `currency_symbol`, `payment_methods`, `payment_method_codes` |
| `theme` | `name` and `settings` |
| `settings` | Theme settings from `theme.json`, with the merchant's values |
| `tokens` | The same settings after safety checks, without rich text ones. Use these inside `<head>` and `<style>` |
| `presets` | The presets of `theme.json` |
| `request` | `kind`, `locale`, `editing`, `path`, `query`, `host`, `method` |
| `template` | The page kind, for example `home` or `product` |
| `page_title` | A title for the current page |
| `locale` | The visitor's language, for example `en` |
| `direction` | `ltr` or `rtl` |
| `rtl` | True for right-to-left languages |
| `localization` | `locale`, `direction`, `rtl`, `available` |
| `editing` | True inside the builder |
| `base_url` | Start of the store's addresses. Put it before paths you write yourself |
| `assets_url` | Address of the theme's `assets` folder |
| `forms` | The platform forms (see below) |
| `products` | Products of the store, newest first, up to 250 |
| `collections` | The store's collections |
| `collections_by_handle` | Collections by handle: `collections_by_handle["sale"]` |
| `menus` | Navigation menus by handle (up to 8) |
| `menu` | The menu with handle `main-menu`, or else the first menu |

Inside a section you also have `section`; inside a block, `block`, `section` and `parent`. See [Sections, blocks and settings](06-sections-blocks-settings.md).

`store.payment_method_codes` lets you write `{! if store.payment_method_codes contains "cod" !}`. Each entry of `store.payment_methods` has `code`, `label`, `online`, `pays_on_delivery` and `icon`.

There are always collections called `all`, `new-arrivals` and `sale`, alongside the merchant's own visible collections. On general pages a collection carries only its first products, so use the collection page for the full list.

## Objects by page

| Page | Objects |
|---|---|
| Any page | `cart`, `customer` (nothing when signed out), `wishlist` |
| `product` | `product`, `reviews` |
| `collection` | `collection`, `pagination` |
| `page` | `page` |
| `search` | `search`, `pagination` |
| `blog` | `blog`, `blogs`, `articles`, `pagination`, `seo` |
| `article` | `article`, `articles` (related), `blog`, `seo` |
| `account`, `addresses` | `customer` with addresses |
| `orders` | `orders`, `pagination` |
| `order` | `order` |
| `wishlist` | `wishlist` |
| `checkout` | `checkout` |
| `thankyou` | `confirmation` |
| `track` | `tracking` |

**Declare what you read.** List the data objects a section or block uses in its schema, under `needs`:

```json
{ "name": "Cart summary", "needs": ["cart"], "settings": [] }
```

The names you can put in `needs` are: `product`, `products`, `collection`, `collections`, `cart`, `customer`, `order`, `orders`, `article`, `articles`, `blog`, `blogs`, `menu`, `menus`, `search`, `page`, `wishlist`, `pagination`, `checkout`, `confirmation`, `tracking`, `seo`, `reviews`.

A section that is placed on a page without its data (a product section on the home page, say) has nothing to read. Guard it with `{! if product !}`.

## product

| Property | Notes |
|---|---|
| `id`, `handle`, `title`, `vendor`, `type`, `sku` | |
| `description` | Formatted HTML. Print with `richtext` |
| `tags` | List of text |
| `price`, `compare_at_price` | `compare_at_price` can be nothing |
| `price_min`, `price_max` | Across variants |
| `available`, `purchasable`, `inventory` | |
| `image`, `images` | Addresses |
| `media` | Objects with `url`, `alt`, `title`, `width`, `height`, `mime`, `focal`, `variants` |
| `variants` | Each with `id`, `title`, `sku`, `barcode`, `price`, `compare_at_price`, `available`, `inventory`, `position`, `option_values`, `image`, `is_default` |
| `options` | Each with `id`, `name`, `values` |
| `rating`, `rating_count` | |
| `seo_title`, `seo_description` | |
| `metafields` | The merchant's custom fields shown on the storefront: `product.metafields.<namespace>.<key>` |

## collection

| Property | Notes |
|---|---|
| `handle`, `title`, `description` | Print `description` with `richtext` |
| `products` | One page of products (24 on the collection page) |
| `products_count` | Number of products |
| `image` | Nothing, or `url`, `alt`, `width`, `height`, `focal`, `object_position` |
| `sort_order` | The current sort |
| `filters` | On the collection page: `in_count`, `out_count`, `in`, `out`, `min`, `max`, `price_max`, `brands`, `active` |
| `seo_title`, `seo_description`, `metafields` | |

The automatic collections (`all`, `new-arrivals`, `sale`) carry fewer properties, so check before you use `image` or the SEO fields.

Visitors sort with `?sort=` (`manual`, `best_selling`, `price_asc`, `price_desc`, `title_asc`, `title_desc`, `newest`, `oldest`) and filter with `?avail=in` or `out`, `?min=`, `?max=` and `?brand=`. A plain `GET` form is enough: see `sections/collection-products.html` in the starter.

## cart

| Property | Notes |
|---|---|
| `empty`, `item_count`, `currency` | |
| `lines` | Each with `id`, `variant_id`, `product_id`, `title`, `variant_title`, `quantity`, `unit_price`, `subtotal`, `discount`, `line_price`, `available`, `message`, `handle`, `url`, `image`, `product` |
| `subtotal`, `discount_total`, `shipping`, `tax_total`, `total` | |
| `codes` | Discount codes: `code`, `applied` |
| `discounts` | `title`, `code`, `amount` |
| `warnings`, `incentives` | |

## customer, orders and wishlist

| Object | Properties |
|---|---|
| `customer` | `id`, `email`, `first_name`, `last_name`, `name`, `phone`, `email_verified`, `accepts_marketing`, `orders_count`, `addresses`, `default_address` |
| `orders` | A list. Each: `number`, `url`, `placed_at`, `status`, `payment_status`, `fulfillment_status`, `total`, `currency`, `items_count` |
| `order` | The above plus `subtotal`, `discount`, `shipping`, `tax`, `payment_method`, `shipping_method`, `dispatched_at`, `delivered_at`, `cancelled_at`, `lines`, `ship_to` |
| `wishlist` | `count`, `items` (each `product_id`, `handle`, `title`, `price`, `available`, `added_at`, `url`, `product`) |

Account details beyond the basics (addresses and order count) are filled in on the account pages.

## content: page, blog, article, search, menu

| Object | Properties |
|---|---|
| `page` | `title`, `handle`, `body`, `excerpt`, `template`, `published_at`, `updated_at` |
| `blog` | `title`, `handle`, `description`, `url`, `article_count`, `articles`, `tags`, `categories`, `tag`, `category` |
| `article` | `title`, `handle`, `excerpt`, `body`, `author`, `tags`, `categories`, `published_at`, `updated_at`, `reading_minutes`, `cover`, `image`, `url` |
| `search` | `terms`, `count`, `items`, `products`, `has_more`, `too_short` |
| `menu` | `handle`, `title`, `items` (each `title`, `href`, `external`, `new_tab`, `rel`, `kind`, `children`) |

Search `items` have `kind`, `title`, `url`, `excerpt`, `image`, `price`, `compare_at_price` and `in_stock`.

## reviews and pagination

| Object | Properties |
|---|---|
| `reviews` | `count`, `average`, `items` (`author`, `rating`, `title`, `body`, `verified`, `created_at`, `reply`), `next_url` |
| `pagination` | `has_previous`, `has_next`, `previous_url`, `next_url`, `first_url`, `last_url`, `current_page`, `total_pages`, `total_items`, `parts` |

Collections, blogs and order history only move forwards: use `has_next` and `next_url`.

## checkout, confirmation, tracking

These are larger. The starter's `sections/checkout.html`, `sections/thank-you.html` and `sections/order-track.html` are the working reference, and the safest way to restyle checkout is to start from them.

| Object | Main properties |
|---|---|
| `checkout` | `empty`, `ready`, `values`, `errors`, `error_list`, `lines`, `subtotal`, `discount_total`, `shipping`, `fee`, `tax_total`, `total`, `shipping_options`, `payment_methods`, `countries`, `action`, `cart_url` |
| `confirmation` | `number`, `placed_at`, `status`, `items`, `total`, `payment_label`, `payment_instructions`, `can_pay`, `pay_url`, `status_url` |
| `tracking` | `found`, `searched`, `number`, `status_label`, `steps`, `carrier_name`, `tracking_text`, `items`, `destination` |

## Sample data in previews

In the builder and in member previews, pages that have no real data yet (an empty cart, no signed-in customer, no articles) show made-up sample objects so you can style them. Visitors never see samples.

## Forms

Forms post to platform addresses. Never write the address yourself: use `forms.<name>.action`, and always include `csrf_field`, which holds the security token.

```html
{! schema !}
{ "name": "Signup box", "settings": [] }
{! endschema !}
<section>
  {! if forms.newsletter.success !}
    <p role="status">{! forms.newsletter.message ?? "Thank you." !}</p>
  {! else !}
    {! for message in forms.newsletter.errors !}<p role="alert">{! message !}</p>{! end !}
    <form action="{! forms.newsletter.action !}" method="post">
      {! forms.newsletter.csrf_field !}
      <label>Email <input type="email" name="email" value="{! forms.newsletter.values.email !}" required></label>
      <button type="submit">Subscribe</button>
    </form>
  {! end !}
</section>
```

Each form has `action`, `method`, `csrf_field`, `errors`, `has_errors`, `success`, `message` and `values`.

| Form | Fields it reads |
|---|---|
| `add_to_cart` | `variant_id`, `quantity`, `stay` (`1` returns to the same page) |
| `update_cart` | `updates[<line id>]`, `remove`, `code`, `remove_code` |
| `newsletter` | `email` |
| `contact` | `name`, `email`, `phone`, `subject`, `message` |
| `login` | `email`, `password` |
| `register` | `email`, `password`, `first_name`, `last_name`, `phone`, `accepts_marketing` |
| `password` | `email` (forgot), or `current_password` and `new_password` (change), or `password` (reset) |
| `logout` | none |
| `address` | `action` (`delete`, `default`, otherwise save), `id`, `first_name`, `last_name`, `company`, `phone`, `line1`, `line2`, `city`, `region`, `postal_code`, `country`, `label`, `is_default` |
| `wishlist` | `action` (`add`, otherwise remove), `product_id` |
| `review` | `product_handle`, `rating`, `title`, `body` (the customer must be signed in) |
| `search` | `q` (a `get` form) |
| `track` | `number`, `contact` |
| `gate` | `password` (store password screen) |
| `checkout` | See the starter's checkout section |

`csrf_field` can also add hidden fields of its own, including a spam trap called `website`, so do not use that name for your own field.

Next: [Sections, blocks and settings](06-sections-blocks-settings.md)
