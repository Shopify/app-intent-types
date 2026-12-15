# `application/linked-product-group`

Sidekick intent type for creating or editing an app-owned **linked product group** — a group that joins separate Shopify products, such as each color of one shoe, so that the storefront shows them as the options of one model.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/linked-product-group.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/linked-product-group.json)

## When to register an intent for this type

Register an `application/linked-product-group` intent when your app keeps a group that joins separate products as the options of one model, and shows them together on the storefront, for example as color swatches on the product page. Swatch and linked-product apps are typical providers. Each product in the group stays its own Shopify product, with its own URL, images, and inventory.

Typical examples:

- "Group the Oxford shoes in black, brown, and wine as one model" opens a new group with those products selected and the color names filled in.
- "Add the new grey Derby to the Derby group" opens that existing group with the product added, unsaved.

The artifact is the app-owned group, not the products in it. Shopify [Product GIDs](https://shopify.dev/docs/api/admin-graphql/latest/objects/Product) identify the members of the group, not the group itself.

`create` opens a new-group workflow. `edit` opens an existing group for review or changes. Neither action publishes the group or changes a product by itself; the merchant reviews and saves in your app.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Edit a linked product group"
description = "Open or edit a group that shows separate products as the colors of one model"
handle = "edit-linked-product-group"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/linked-product-groups/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/linked-product-group"
  action = "edit"
  schema = "./linked-product-group-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; point `create` at a new-group page, such as `/linked-product-groups/new`, because a new group has no ID yet.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./linked-product-group-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned linked product group to open, for example gid://application/linked-product-group/12",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/linked-product-group.json",
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "The model name the merchant sees, for example Derby Classic"
      },
      "products": {
        "type": "array",
        "items": { "type": "string" },
        "description": "The Shopify Product GIDs in the group, in the order the swatches show, for example gid://shopify/Product/456"
      },
      "optionName": {
        "type": "string",
        "description": "What sets the products apart, for example Color or Material"
      }
    }
  }
}
```

`value` carries the existing group's identity for `edit`. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/linked-product-group/12` opens `/linked-product-groups/12`. It's an app-owned identifier, not a Shopify resource GID. Don't add a second group ID to `inputSchema`. For `create`, omit `value` — the new group has no identity yet.

`title`, `products`, and `optionName` are examples of app-declared prefill fields. `products` names the members of the group and stays separate from the group's identity.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The app-owned linked product group ID. Used for `edit` actions, passed in top-level `value`. |

`additionalProperties: true` — declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

**Fields commonly proposed for inclusion** (open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to push for any of these):

- `title` — the model name the merchant sees
- `products` — the Shopify Product GIDs in the group, in swatch order, each with an optional label and swatch color or image
- `optionName` — what sets the products apart, such as Color or Material
- `status` — `draft` or `active`: whether the group shows on the storefront

## Common pitfalls

- **Confusing the group with a combined listing.** Shopify's Combined Listings feature joins products under a parent product, and the parent is a Shopify product. If your app writes combined listings through the Admin API, don't register this type for them.
- **Grouping products that a combined listing already holds.** Two features then decide how the same products show on the storefront. Check for a combined listing before you add a product to a group.
- **Confusing the group with a collection or a bundle.** A collection is a set of products that customers browse, and a bundle sells products together. A linked product group shows separate products as the options of one model.
- **Duplicating identity.** Use top-level `value` for an existing group, not a parallel `groupId` or `data.id`.
- **Using an edit URL for create.** A new group has no existing ID. Use a new-group route and omit `value`.
- **Treating navigation as publication.** Don't publish a group, change a product, or show the group on the storefront just because Sidekick opened your app. Making a group active changes the storefront, so the merchant confirms it.
- **Treating prefill as authority.** Check shop and staff access, check that each Product GID belongs to the shop and still exists, and reload the current group before the merchant saves.
- **Acting on many groups at once.** `edit` opens one group. Approving many proposed groups at once belongs in your app's own page or tools, or in an [`application/optimization-plan`](./application-optimization-plan.md).
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/linked-product-group"` and a stable `uri` for the group.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time, including for nested properties. Collect missing information in your app.

## Related types

- **[`shopify/ProductBundle`](./shopify-productbundle.md)** — product-backed bundles that sell several products together. A linked product group never changes what is sold.
- **[`application/collection-configuration`](./application-collection-configuration.md)** — arranges products inside one collection. A linked product group shows products as one model on the product page, in every collection.
- **[`application/optimization-plan`](./application-optimization-plan.md)** — a plan of proposed improvements the merchant reviews. A plan can propose groups; the group is the saved result.

## Discussion history

- [RFC #85](https://github.com/Shopify/app-intent-types/discussions/85) originally proposed `application/product-group`. This entry uses `application/linked-product-group`, because in Shopify a "product group" can also mean a collection, a bundle, or a combined listing.
