# `application/retailer`

Sidekick intent type for creating or opening an app-owned record of a **retailer**: a shop that sells or stocks the merchant's products but that the merchant doesn't run, such as a dealer, a stockist, or a reseller.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/retailer.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/retailer.json)

## When to register an intent for this type

Register this type when your app keeps the retailers that a store locator, a dealer locator, or a "where to buy" page shows to buyers, and merchants add and change them in your app.

Typical examples:

- "Add our new dealer in Lyon: Vélo Rhône, 12 Rue de la République" opens a new retailer with the name and address prefilled.
- "Change the phone number of the Austin stockist" opens that retailer with the change staged.
- "Hide the Denver dealer from the map until it reopens" opens that retailer with its visibility change staged for merchant confirmation.

The retailer is a business that the merchant doesn't run. **The merchant's own stores are Shopify locations, not retailers.** To open your app's view of one of the merchant's own stores, such as its entry on your store locator, register [`shopify/Location`](./shopify-location.md) instead. Don't keep a copy of a Shopify location as a retailer: the two records would drift apart.

The intent opens your app's UI. It doesn't save, publish, or delete a retailer by itself. The merchant reviews the form and saves it in your app.

## Example: register the intents

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Add retailer"
description = "Add a dealer or stockist to the store locator"
handle = "create-retailer"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/retailers/new"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/retailer"
  action = "create"
  schema = "./retailer-create-schema.json"

[[extensions]]
name = "Edit retailer"
description = "Open or edit a dealer or stockist on the store locator"
handle = "edit-retailer"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/retailers/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/retailer"
  action = "edit"
  schema = "./retailer-schema.json"
```

`create` uses a schema without `value`, because a new retailer doesn't have an identity yet. A declared `value` is validated on every call, so sharing the edit schema would stop create calls from matching. `edit` opens an existing retailer identified by `value`.

## Example: the input schemas

For `create`, `./retailer-create-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/retailer.json",
    "type": "object",
    "properties": {
      "name": {
        "type": "string",
        "description": "The retailer's name as buyers see it.",
        "mapTo": "query_param"
      },
      "address": {
        "type": "string",
        "description": "The street address of the retailer's shop."
      },
      "city": {
        "type": "string",
        "description": "The city of the retailer's shop."
      },
      "active": {
        "type": "boolean",
        "description": "Whether buyers see the retailer on the map. The merchant confirms any change."
      }
    }
  }
}
```

For `edit`, `./retailer-schema.json` uses the same `inputSchema` and adds a top-level `value`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned retailer reference, for example gid://application/retailer/123.",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/retailer.json",
    "type": "object",
    "properties": {
      "phone": {
        "type": "string",
        "description": "The retailer's phone number as buyers see it."
      },
      "active": {
        "type": "boolean",
        "description": "Whether buyers see the retailer on the map. The merchant confirms any change."
      }
    }
  }
}
```

With `mapTo: "param"` and `fieldName: "id"`, an app-owned reference such as `gid://application/retailer/123` supplies `123` to `/retailers/{id}`. A plain string ID also works. Don't add a second retailer ID to `inputSchema.properties`.

## Fields the schema describes

The canonical schema contains only:

| Field | Type | Notes |
|---|---|---|
| `id` | string | Optional app-owned retailer identifier. Use top-level `value` to identify the retailer for `edit`. |

`additionalProperties: true` lets your app declare optional prefill fields in its own `inputSchema.properties`. Apps that keep retailers commonly use these fields:

| Field | Type | Notes |
|---|---|---|
| `name` | string | The retailer's name as buyers see it. |
| `address`, `city`, `state`, `postalCode`, `country` | string | The address of the retailer's shop. |
| `latitude`, `longitude` | number | The position of the shop on the map. |
| `phone`, `email`, `website` | string | How buyers contact the retailer. |
| `description` | string | A short text that buyers see. |
| `tags` | array of strings | Groups for filters, such as a dealer level or the product lines that the retailer carries. |
| `active` | boolean | Whether buyers see the retailer. |

These fields aren't part of the shared baseline, and none of them is required.

## Common pitfalls

- **Using this type for the merchant's own stores.** A store that the merchant runs is a Shopify location. Register [`shopify/Location`](./shopify-location.md) for your app's view of it, and read its name, address, and phone number from the location.
- **Keeping a copy of a Shopify location.** A retailer record for a store that is also a Shopify location drifts apart from the location. Keep one record for each place.
- **Adding a `delete` action.** Only `create` and `edit` are supported. Keep deletion in your app, with explicit merchant confirmation.
- **Treating the intent as a write.** Prefill or stage the change, reload the retailer's current state, and save only after the merchant confirms.
- **Forgetting the resource-link `mimeType`.** Return `mimeType: "application/retailer"` and the app's retailer URI from your data extension, so that "open it" can resolve to `edit`.

## Related types

- **[`shopify/Location`](./shopify-location.md)** opens your app's view of one of the merchant's own stores. This type is for shops that the merchant doesn't run.

## Discussion history

- Original proposal: [#76 — `application/store-location`](https://github.com/Shopify/app-intent-types/discussions/76). The maintainers split it into this type and `shopify/Location`, so that an app never keeps a second copy of a store that Shopify already holds.
