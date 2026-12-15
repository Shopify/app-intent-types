# `application/gift-option`

Sidekick intent type for creating or editing an app-owned **gift option**: something a customer can add to an order as a gift, such as gift wrap (one wrap or a choice of several, free or paid), a gift message, or a greeting card.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/gift-option.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/gift-option.json)

## When to register an intent for this type

Register an `application/gift-option` intent when your app stores and edits gift options apart from Shopify products and discounts: each option has its own identity in your app, its own editor, and its own wording and price. Gift wrap, gift message, and greeting card apps are typical providers.

Typical examples:

- "Add gift wrap for $5 to the cart" opens your option editor with a new gift wrap and its price staged.
- "Offer a gift message on every product page" opens a new gift message option.
- "Change the gift wrap heading to Make it a gift" opens that option through `edit` with the new wording staged.
- "Make gift wrap free on the Valentine's collection" opens the option with the price and the collection staged.

`create` opens your editor pre-filled from the merchant's sentence. `edit` opens an existing option, optionally with proposed changes staged. In both cases the merchant reviews the option and saves it in your app. Sidekick hands off the request; it doesn't change the storefront, a cart, or checkout itself.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Edit gift option"
description = "Open or edit a gift option that customers add to an order: gift wrap, a gift message, or a greeting card"
handle = "edit-gift-option"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/gift-options/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/gift-option"
  action = "edit"
  schema = "./gift-option-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; point `create` at your new-option page, such as `/gift-options/new`.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./gift-option-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned gift option to open, for example gid://application/gift-option/42",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/gift-option.json",
    "type": "object",
    "properties": {
      "kind": {
        "type": "string",
        "enum": ["wrap", "message", "card"],
        "description": "What the customer adds"
      },
      "title": {
        "type": "string",
        "description": "The heading that customers read, such as Add gift wrap"
      },
      "amount": {
        "type": "number",
        "minimum": 0,
        "description": "The price of the option; 0 for free"
      },
      "currencyCode": {
        "type": "string",
        "description": "The ISO 4217 currency of amount, such as USD"
      }
    }
  }
}
```

`value` carries the gift option being acted on. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/gift-option/42` opens as `/gift-options/42`. It's an app-owned identifier, not a Shopify product GID, and it doesn't belong in `inputSchema` a second time. For `create`, omit `value` — there is no option to open yet.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The app-owned gift option ID. Used for `edit` actions, passed in top-level `value`. |

`additionalProperties: true` — declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

**Fields commonly proposed for inclusion** (open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to push for any of these):

- `kind` — what the customer adds: gift wrap, a gift message, or a greeting card
- `title` — the heading that customers read
- `amount` with `currencyCode` — the price of the option and its currency; a store that sells in several currencies shows prices in more than one currency, so an amount alone is ambiguous
- `status` — active or draft

Products or collections that an option is limited to can use their Shopify GIDs in your own fields. Those GIDs identify where the option applies, not the option.

Where the option shows isn't part of this type. Your app decides where it renders on the online store, and in checkout the merchant places your app's block with the checkout editor.

## Common pitfalls

- **Treating the hidden product as the option.** Apps often charge for gift wrap through a hidden product. The thing the merchant edits is the option, not that product, so `value` carries the option's ID.
- **Using this type for free gift wrap above a cart value.** A reward for a qualifying cart is an [`application/cart-promotion`](./application-cart-promotion.md). A gift option is offered whatever the cart holds.
- **Expecting Sidekick to place the option in checkout.** The merchant places app blocks in checkout with the checkout editor. Don't read a placement from the intent, and don't move a block on navigation.
- **Changing prices or the storefront on navigation.** Opening `create` or `edit` doesn't activate an option or change its price. Keep activation and price changes behind the merchant's save in your app.
- **Waiting for `toggle` or `publish` actions.** Every `application/*` type supports exactly `create` and `edit`. Turning an option on or off is a status change inside your workflow or an app tool, not a separate action.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/gift-option"` and a stable `uri`, or "open it" has nothing to invoke.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time. Your app UI collects missing settings.

## Related types

- **[`application/fee-configuration`](./application-fee-configuration.md)** — fees and surcharges, including a paid option the buyer chooses. A paid add-on that isn't for a gift, such as a handling fee, is a fee configuration. Gift wrap, a gift message, or a greeting card that a customer adds for a gift is a gift option.
- **[`application/cart-promotion`](./application-cart-promotion.md)** — a benefit applied when a cart qualifies. Free gift wrap above a cart value is a cart promotion.
- **[`application/packing-slip`](./application-packing-slip.md)** — the printed slip, which can show a gift message. The slip template is a packing slip; the message field that customers fill in belongs to the gift option.
- **[`application/storefront-popup`](./application-storefront-popup.md)** — marketing popups and signup forms. A gift option can open in a popup, but the popup isn't the option.

## Discussion history

- [RFC #87](https://github.com/Shopify/app-intent-types/discussions/87) proposed `application/gift-option` with `kind`, `title`, `surface`, `price`, and `status`. This entry keeps the name and the actions. It leaves `surface` out of the shared shape, because the merchant places app blocks in checkout with the checkout editor, and it lists the price as `amount` with `currencyCode`.
