# `shopify/Location`

Sidekick intent type for opening an app's own view of one of the merchant's existing **Shopify locations**, such as the store's entry on a store locator.

- **Status:** ✅ Supported
- **Actions:** `edit`
- **Input schema:** [`shopify/location.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/location.json)
- **GID schema:** [`shopify/location/gid.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/location/gid.json)

## When to register an intent for this type

Register a `shopify/Location` intent when your app keeps its own settings or content for one of the merchant's Shopify locations, and merchants change them in your app.

Typical examples:

- A store locator app opening the Berlin Mitte store to change how its pin and description show on the map.
- A store locator app opening the Denver store to hide it from the map until it reopens.
- A store locator app opening the Austin store to change its phone number, which the app then saves on the Shopify location after the merchant confirms.

The resource is the Shopify location, identified by `gid://shopify/Location/{id}`. Your app doesn't keep a second copy of it. The location's name, address, and phone number belong to the location: read them from the location, and change them only with the GraphQL Admin API after the merchant saves.

The intent opens your app's UI. It doesn't change the location by itself. For a shop that sells the merchant's products but that the merchant doesn't run, such as a dealer or a stockist, register [`application/retailer`](./application-retailer.md) instead.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Edit store locator entry"
description = "Open one of the merchant's stores in the store locator"
handle = "edit-location"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/locations/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "shopify/Location"
  action = "edit"
  schema = "./location-edit-schema.json"
```

Use `edit` to open the existing location. This type has no `create` action: a Shopify location holds inventory and fulfills orders, and merchants add locations in the Shopify admin.

## Example: the intent schema

`./location-edit-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify-intent.json",
  "value": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/location/gid.json",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/location.json",
    "type": "object",
    "properties": {
      "showOnMap": {
        "type": "boolean",
        "description": "Whether the store locator shows this store. The merchant confirms any change."
      }
    }
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "id": {
        "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/location/gid.json"
      }
    }
  }
}
```

The shared input baseline is an object with `additionalProperties: true` and no standardized properties. The `showOnMap` field is app-declared. The location's identity belongs in top-level `value`.

## Fields the schema describes

| Field | Type | Notes |
|---|---|---|
| `value` | Shopify Location GID | The existing location the merchant wants to open. |
| `inputSchema` | object | References the location baseline. Don't declare `required` fields. |
| `outputSchema.properties.id` | Shopify Location GID | The location whose edit the merchant completed, returned through `shopify.intents.response.ok`. |

With `mapTo: "param"` and `fieldName: "id"`, a value of `gid://shopify/Location/123` fills `{id}` with `123`. The app route receives the bare ID, not the full GID.

## Common pitfalls

- **Keeping a copy of the location.** Read the name, address, and phone number from the location. A second copy in your app drifts apart from the location.
- **Treating the intent as authorization.** Changes to the location still need the `write_locations` access scope. See [`locationEdit`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/locationEdit). Intent registration grants no access.
- **Adding a `create` action.** This type supports only `edit`. Don't create a Shopify location for a dealer or a stockist: use [`application/retailer`](./application-retailer.md).
- **Using a company location GID.** `value` is a `gid://shopify/Location/{id}` GID, not a B2B company location or an app-owned ID.
- **Changing the location during navigation.** Opening your app must not change the location. Stage changes and save only after the merchant confirms.

## Related types

- **[`application/retailer`](./application-retailer.md)** is an app-owned record of a shop that the merchant doesn't run. This type is for the merchant's own stores.
- **[`shopify/InventoryTransfer`](./shopify-inventorytransfer.md)** moves stock between locations. This type opens one location.

## Discussion history

- Original proposal: [#76 — `application/store-location`](https://github.com/Shopify/app-intent-types/discussions/76).
