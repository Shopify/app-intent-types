# `application/upsell`

Sidekick intent type for creating or editing an app-owned **upsell**: an offer that a shopper sees at one point of the buying journey and chooses to accept or decline, such as a matching product on the product page, an add-on in the cart drawer or in checkout, or a one-click offer after checkout.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/upsell.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/upsell.json)

## When to register an intent for this type

Register an `application/upsell` intent when your app stores and edits offers that it shows to shoppers: the offer has its own identity in your app, its own editor, and its own products, discount, and conditions. Upsell, cross-sell, downsell, order bump, and post-purchase offer apps are typical providers. Apps often chain several offers into a funnel; each offer, or the funnel your app edits as one thing, is the resource this type identifies.

Typical examples:

- "Offer a matching case for 15% off to anyone who buys a phone" opens your offer editor with the products and the discount staged for review.
- "Add gift wrap as a checkout add-on for orders over $50" opens a new offer with the product and the condition pre-filled.
- "Show a 10% offer on the Thank you page" opens a new post-purchase offer.
- "Pause the Black Friday upsell" opens that existing offer through `edit` with the status change staged for confirmation.

The merchant reviews and saves in your UI. Sidekick hands off the request; it doesn't create the offer or change what shoppers see.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Edit upsell offer"
description = "Open or edit an upsell offer"
handle = "edit-upsell"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/offers/{id}/edit"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/upsell"
  action = "edit"
  schema = "./upsell-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; point `create` at a static new-offer page, such as `/offers/new`.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

An app version can register each `application/upsell` action only once, so one `edit` intent covers every placement your app supports. If the merchant names a placement ("on the Thank you page"), carry it in one of your own fields and let your editor open the right view.

## Example: the input schema

`./upsell-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned offer to open, for example gid://application/upsell/4417",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/upsell.json",
    "type": "object",
    "properties": {
      "name": {
        "type": "string",
        "description": "Merchant-facing offer name, such as Phone case cross-sell"
      }
    }
  }
}
```

`value` carries the existing offer's identity for `edit`. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/upsell/4417` opens `/offers/4417/edit`. It's your app's identifier, and it doesn't belong in `inputSchema` a second time. For `create`, omit `value` — there is no offer to open yet.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The app-owned upsell offer ID. Used for `edit` actions, passed in top-level `value`. |

`additionalProperties: true` — declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

**Fields commonly proposed for inclusion** (open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to push for any of these):

- `name` — merchant-facing offer name
- `status` — active, paused, or scheduled
- `placements` — where the offer shows, such as the product page, the cart, checkout, or after checkout
- `trigger` — what makes a shopper see the offer: products, collections, or a cart subtotal
- `offers` — the offered products, with an optional discount, in the order a funnel shows them
- `brief` — the merchant's request in their own words

Offered products referenced in your own fields can use their `gid://shopify/Product/{id}` or `gid://shopify/ProductVariant/{id}`. Those GIDs identify the products, not the offer.

## Common pitfalls

- **Using this type for a reward that applies by itself.** If the cart qualifies and the benefit lands automatically, such as a free gift above a spend threshold, register [`application/cart-promotion`](./application-cart-promotion.md) instead. An upsell is shown to the shopper, who can decline it.
- **Using this type for a Shopify discount.** If the merchant's primary editable thing is a discount, including one your app backs with a Shopify Function, register [`shopify/Discount`](https://shopify.dev/docs/apps/build/sidekick/build-app-actions#create-and-edit-discounts-with-shopify-discount-intents). A discount that is part of an offer stays a setting of the offer.
- **Choosing the type by where the offer appears.** An offer stays an upsell when it shows in a popup or in a checkout block. Select the type by what the merchant is editing.
- **Registering one intent per placement.** `shopify app deploy` rejects an app version that registers `application/upsell` twice with the same action. Register one `edit` intent and route to the right view in your app.
- **Expecting `publish`, `pause`, or `duplicate` actions.** Every `application/*` type supports exactly `create` and `edit`. `edit` opens the offer; any change is staged in your UI or performed by your app's tools with merchant review.
- **Trusting prefill as authority.** Resolve the offer within the current shop and authorize it yourself. Recheck product availability, prices, and discounts, and confirm with the merchant before an offer goes live.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/upsell"` with a stable `uri` for the offer.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time, including for nested properties. Your UI fills in missing details with the merchant.

## Related types

- **[`application/cart-promotion`](./application-cart-promotion.md)** — a reward that applies by itself when a cart qualifies. An upsell asks the shopper to accept an offer.
- **[`shopify/ProductBundle`](./shopify-productbundle.md)** — a set of products sold as one unit. An upsell offers a product alongside what the shopper already buys.
- **[`application/storefront-popup`](./application-storefront-popup.md)** — a signup form or announcement popup. A product offer in a modal is still an upsell.
- **[`application/campaign`](./application-campaign.md)** — a coordinated marketing send. A campaign reaches an audience; an upsell shows during the purchase.

Shopify's own complementary product recommendations, which a theme shows as "Pairs well with", aren't an app-owned offer. This type covers offers that your app stores and edits.

## Discussion history

- [PR #32](https://github.com/Shopify/app-intent-types/pull/32) proposed `application/upsell` with `create` and `edit`. This entry keeps the name and actions, keeps the `id` baseline, and drops the advice to register one intent per placement, because an app version can register each `application/upsell` action only once.
