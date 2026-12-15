# `application/purchase-order`

Sidekick intent type for creating or opening an app-owned **purchase order** — the order that an inventory, purchasing, replenishment, or ERP app keeps to buy stock from an outside supplier, with its own number, supplier, line items, and lifecycle.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/purchase-order.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/purchase-order.json)

## When to register an intent for this type

Register an `application/purchase-order` intent when your app owns the purchase order record and its lifecycle: it numbers purchase orders, tracks their status, sends them to suppliers, and records the stock that arrives.

Typical examples:

- "Create a purchase order for everything below its reorder point" opens your new-purchase-order workflow with your app's reorder suggestions.
- "Reorder the low-stock items from Nordic Goods" opens a new purchase order for that supplier.
- "Make a PO for 24 units of SKU TEE-BLK-M" opens a new purchase order with that line.
- "Open PO-1042" opens that existing purchase order.
- "Receive PO-1042" opens that purchase order where the merchant records the delivery.

`create` opens a staged workflow for a new purchase order. `edit` opens an existing purchase order to review it, add lines to a draft, or record a delivery.

This type is for purchase orders that your app keeps. Purchase orders that merchants create in the Shopify admin are Shopify's own records, not app-owned ones. Stock that moves between the merchant's own locations is a transfer: use [`shopify/InventoryTransfer`](./shopify-inventorytransfer.md).

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Open purchase order"
description = "Open an app-owned purchase order"
handle = "open-purchase-order"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/purchase-orders/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/purchase-order"
  action = "edit"
  schema = "./purchase-order-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; point `create` at your new-purchase-order workflow.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./purchase-order-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned purchase order to open, for example gid://application/purchase-order/1042",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/purchase-order.json",
    "type": "object",
    "properties": {
      "supplier_name": {
        "type": "string",
        "description": "The supplier to buy stock from, for example Nordic Goods"
      },
      "location_id": {
        "type": "string",
        "description": "The Shopify Location GID that receives the stock, for example gid://shopify/Location/1"
      }
    }
  }
}
```

`value` carries the existing purchase order's identity for `edit`. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/purchase-order/1042` opens `/purchase-orders/1042`. It's an app-owned identifier, not a Shopify resource GID. Don't add a second purchase order ID to `inputSchema`. For `create`, omit `value` — no purchase order exists yet.

`supplier_name` and `location_id` are examples of app-declared prefill fields. They describe the new order, never the purchase order to open.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The purchase order ID. Used for `edit` actions, passed in top-level `value`. |

`additionalProperties: true` — declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI. This type doesn't standardize suppliers, line items, quantities, unit costs, currencies, expected dates, reorder suggestions, or receiving inputs: apps model them differently, so they stay app-defined.

## Common pitfalls

- **Adding lifecycle actions.** `create` and `edit` are the handoffs. Sending the order to the supplier, receiving stock, closing, and canceling belong in your app's controls after the workflow opens, each with explicit merchant confirmation before anything changes.
- **Expecting bulk.** `application/*` types have no `+bulk` variant. Route a request about many purchase orders, such as "add these items to every open PO for Nordic Goods", to your app's own screen for several orders, which one intent can open with an app-defined field such as `supplier_name`.
- **Confusing Shopify's purchase orders with yours.** A purchase order that the merchant keeps in the Shopify admin isn't an `application/purchase-order`. Put your app's own identifier in `value`, never a Shopify resource GID.
- **Trusting prefill as stock authority.** Authorize access to every referenced product variant and location, reload current stock and costs, check for a duplicate open purchase order for the same supplier, and show the order before confirmation.
- **Mutating on navigation.** Opening a workflow doesn't create, send, receive, or cancel a purchase order, and it doesn't change inventory. Re-read the resulting state before reporting success, and don't report success when only navigation happened.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/purchase-order"` and a stable `uri` for that purchase order, or "open it" has nothing to invoke.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time, including for nested properties. Your app UI collects or verifies missing information.

## Related types

- **[`shopify/InventoryTransfer`](./shopify-inventorytransfer.md)** — stock that moves between the merchant's own locations. A purchase order buys stock from an outside supplier.
- **[`application/shipment`](./application-shipment.md)** — shipment tracking. A purchase order can expect a delivery, but it isn't the shipment.
- **[`application/invoice`](./application-invoice.md)** — an invoice that bills a buyer for a sale. A purchase order is on the buying side.
- **[`application/quote`](./application-quote.md)** — a sales quote negotiated with a buyer. A purchase order goes to a supplier.

## Discussion history

- Original proposal: [#52 — application/purchase-order](https://github.com/Shopify/app-intent-types/discussions/52)
