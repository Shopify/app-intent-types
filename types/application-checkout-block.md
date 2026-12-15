# `application/checkout-block`

Sidekick intent type for creating or editing an app-owned **checkout block**: something a merchant sets up in your app that a checkout UI extension shows to customers in checkout, on the **Thank you** page, or on the **Order status** page, such as a content block, a form, a terms checkbox, or a free shipping goal.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/checkout-block.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/checkout-block.json)

## When to register an intent for this type

Register an `application/checkout-block` intent when your app stores and edits the blocks that its checkout UI extension renders: each block has its own identity in your app, its own editor, and its own content, schedule, and status. Checkout content, form, terms, and free shipping goal apps are typical providers.

Typical examples:

- "Add a terms checkbox that buyers must tick before they pay" opens your block editor with a new terms block staged for review.
- "Add a free shipping goal of $75" opens a new block with the goal amount pre-filled.
- "Change the heading of my delivery info block to 'Order before 2 pm for next-day delivery'" opens that existing block through `edit` with the new heading staged.
- "Pause the holiday banner block" or "Run it until Sunday" opens the block with the status or end date staged for confirmation.

The merchant places the block in Shopify's checkout editor, not in your app. So this type identifies the block that your app saves, not the extension or where it renders. Don't promise the merchant a placement from your editor: the checkout editor decides where the block shows.

The merchant reviews and saves in your UI. Sidekick hands off the request; it doesn't create the block or change checkout itself.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Edit checkout block"
description = "Open or edit a checkout block"
handle = "edit-checkout-block"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/blocks/{id}/edit"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/checkout-block"
  action = "edit"
  schema = "./checkout-block-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; point `create` at a static new-block page, such as `/blocks/new`.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields**. Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./checkout-block-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned checkout block to open, for example gid://application/checkout-block/42",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/checkout-block.json",
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "Merchant-facing block name, such as Holiday delivery notice"
      },
      "status": {
        "type": "string",
        "enum": ["active", "paused", "scheduled"],
        "description": "Whether the block shows to customers. The merchant confirms the change in the app."
      }
    }
  }
}
```

`value` carries the existing block's identity for `edit`. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/checkout-block/42` opens `/blocks/42/edit`. It's your app's identifier, and it doesn't belong in `inputSchema` a second time. For `create`, omit `value`: there is no block to open yet.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The app-owned checkout block ID. Used for `edit` actions, passed in top-level `value`. |

`additionalProperties: true`: declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

**Fields commonly proposed for inclusion** (open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to push for any of these):

- `title`: merchant-facing block name
- `status`: `active`, `paused`, or `scheduled`
- `startsAt` / `endsAt`: when the block shows
- `conditions`: which checkouts show the block, such as cart subtotal, item quantity, products, collections, customer tags, or market

What each kind of block holds stays in your own schema: a content block's `content`, a form's `formFields`, a free shipping goal's `shippingGoal`, and so on.

## Common pitfalls

- **Adding a placement field.** The merchant places the block in Shopify's checkout editor. A field that names a page or a position would let Sidekick promise a placement that only the checkout editor can make.
- **Using this type for a product offer.** An offer that customers accept or decline, such as an upsell, is a different artifact. Don't register this type for it.
- **Using this type for a Shopify discount.** If the merchant's primary editable thing is a discount, including one that a block shows or applies, register [`shopify/Discount`](https://shopify.dev/docs/apps/build/sidekick/build-app-actions#create-and-edit-discounts-with-shopify-discount-intents) instead. A `discount` field in your own schema is your app's own offer setting.
- **Expecting `pause`, `schedule`, or `duplicate` actions.** Every `application/*` type supports exactly `create` and `edit`. Pausing or scheduling a block is an `edit` with the new `status` or dates staged in your UI.
- **Changing checkout on navigation.** Invoking the intent doesn't publish a block. Confirm with the merchant before saving, and make saves safe to retry.
- **Trusting prefill as authority.** Resolve the block within the current shop and authorize it yourself. Don't trust an ID or an amount just because it arrived in the intent.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/checkout-block"` with a stable `uri` for the block.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time, including for nested properties. Your UI fills in missing details with the merchant.

## Related types

- **[`application/checkout-rule`](./application-checkout-rule.md)**: rules that hide, sort, rename, or validate checkout options, with no block that customers see. A terms checkbox is a checkout block, because customers see and tick it.
- **[`application/cart-promotion`](./application-cart-promotion.md)**: a reward that applies by itself when a cart qualifies. A free shipping goal block can show the progress to a reward, but the reward is the cart promotion or a Shopify discount.
- **[`application/storefront-popup`](./application-storefront-popup.md)**: popups and signup forms on the online store, not in checkout.

## Discussion history

- [RFC #58](https://github.com/Shopify/app-intent-types/discussions/58) proposed `application/checkout-block` with a `blockType` and a `placement`. This entry leaves both out of the shared shape: the kind of block lives in each app's own fields, and the checkout editor owns placement. Product offers such as upsells are not part of this type.
