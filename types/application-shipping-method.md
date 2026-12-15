# `application/shipping-method`

Sidekick intent type for creating or editing an app-owned **shipping method**: a delivery option that your app prices and offers to buyers at checkout, usually through a [carrier service](https://shopify.dev/docs/api/admin-graphql/latest/objects/DeliveryCarrierService). A method has the countries it serves, a carrier and its service (home delivery, business delivery, or pickup point), the price the merchant set, the conditions for when buyers see it (order amount, weight, item count, postcodes), the name and description buyers see, and an on or off state.

The method is the object the merchant sets up and changes in your app. The rates that your carrier service returns at each checkout are results for one cart, not the object this type opens.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/shipping-method.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/shipping-method.json)

## When to register an intent for this type

Register an `application/shipping-method` intent when your app prices the shipping methods that buyers choose at checkout and the merchant changes those methods in your app. This is the shape shared by multi-carrier shipping platforms, shipping rate rule apps, and pickup point apps.

Typical examples:

- "Raise the price of GLS pickup point to Denmark from 39 to 45 DKK" opens that method with the new price staged.
- "Make home delivery to Sweden free for orders from 500 SEK" opens the method with the condition staged.
- "Add Norway to my PostNord business delivery at 89 NOK" opens the method with the country and its price staged.
- "Pause PostNord over the holidays" opens the method with `enabled: false` staged for the merchant to confirm.
- "Add a pickup point method for Finland" opens your new-method form with what the merchant said prefilled.

Shops often have many methods, one for each country, carrier, service, and price step. The intent takes the merchant to the right one, and the merchant saves the change in your app.

Don't register this type for Shopify's own shipping options, which the merchant edits in the Shopify admin under **Settings** > **Shipping and delivery**. That includes rates that your app writes into the merchant's delivery profiles through the GraphQL Admin API: they are Shopify shipping options, not your app's methods. Register only for methods that your app prices, such as the answers of your carrier service, or the options of a delivery profile that your app owns and that the Shopify admin shows as read-only.

## Example: register the intents

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Create shipping method"
description = "Create a shipping method offered at checkout"
handle = "create-shipping-method"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/shipping-methods/new"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/shipping-method"
  action = "create"
  schema = "./shipping-method-create-schema.json"

[[extensions]]
name = "Edit shipping method"
description = "Open a shipping method offered at checkout and stage changes to its price, countries, conditions, or texts"
handle = "edit-shipping-method"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/shipping-methods/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/shipping-method"
  action = "edit"
  schema = "./shipping-method-schema.json"
```

`create` uses a schema without `value`, because a new method has no identity yet. A declared `value` is validated on every call, so sharing the edit schema would stop create calls from matching. `edit` opens an existing method identified by `value`, and it also covers read-only viewing.

## Example: the input schema

For `edit`, `./shipping-method-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned shipping method reference, for example gid://application/shipping-method/123",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/shipping-method.json",
    "type": "object",
    "properties": {
      "price": {
        "type": "number",
        "minimum": 0,
        "description": "The price in the method's currency",
        "mapTo": "query_param"
      },
      "enabled": {
        "type": "boolean",
        "description": "Requested state. Omission leaves the state unchanged; the merchant confirms any change.",
        "mapTo": "query_param"
      }
    }
  }
}
```

For `create`, `./shipping-method-create-schema.json` uses the same `inputSchema` and omits `value`.

`value` identifies the method. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/shipping-method/123` opens as `/shipping-methods/123`. It's an app-owned identifier, not a Shopify resource GID. Don't add a second method ID to `inputSchema`.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | Optional app-owned method identifier. Use top-level `value` to identify the method for `edit`. |

`additionalProperties: true`: declare your own prefill fields in your `inputSchema.properties`, as in the example above. The example's `price` and `enabled` fields are app-declared, not part of the shared baseline. Don't declare `required` fields.

**Fields commonly proposed for inclusion** (open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to push for any of these):

- `country_codes`: destination countries, as ISO 3166-1 alpha-2 codes (one method can serve several)
- `carrier` and `service`: for example, "GLS" and "Pickup point"
- `delivery_type`: `home`, `business`, or `pickup_point`
- `name` and `description`: what the buyer sees at checkout
- `price` and `currency`: the price in the method's own currency, as an ISO 4217 code
- `enabled`: whether buyers can choose the method

Price steps by weight, order amount, or item count, prices for each country, postcode zones, and delivery days stay app-declared.

## Common pitfalls

- **Editing a Shopify shipping option.** "Make home delivery free over 500 SEK" can also mean the free shipping condition of a Shopify shipping option, or a free shipping discount, which uses `shopify/Discount`. Those are Shopify's objects. Register this type only for methods that your app prices, so that Sidekick can tell the three apart.
- **Using Shopify's ID for your method.** An option that Shopify shows for your app has a Shopify ID, not your method's ID. Return each method from your data extension as a resource link with `mimeType: "application/shipping-method"` and your method's own `uri`, filtered on your server (country, carrier, price), so "open it" has one method to invoke.
- **Which price.** A method can have several prices (price steps, zones, countries), each in that country's currency, which might not be the shop's. `price` alone can be ambiguous: your form shows which price changes, and the merchant saves.
- **Adding a `toggle` action.** Only `create` and `edit` are supported. Switching a method off removes an option that buyers rely on, so stage it as an optional `enabled` field on `edit` that the merchant confirms. Omitting the field must not change the state.
- **Saving from the intent.** Invoking the intent opens your editor. Nothing changes at checkout until the merchant saves in your app.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time. Sidekick might know only the method and the new price; your form fills in and validates the rest.

## Related types

- **[`application/checkout-rule`](./application-checkout-rule.md)**: app-owned rules that hide, rename, or reorder delivery options. A checkout rule acts on options; it doesn't own an option or its price.
- **[`application/delivery-estimate`](./application-delivery-estimate.md)**: delivery date rules shown with an option, not the option itself.
- **[`application/fee-configuration`](./application-fee-configuration.md)**: fees and surcharges added to the cart, not the shipping price.
- **[`application/shipment`](./application-shipment.md)**: a consignment after the order. A shipping method comes before the order: it is the option and its price.

## Discussion history

- Original proposal: [#84 — application/shipping-method](https://github.com/Shopify/app-intent-types/discussions/84). The proposal also accepted the name `application/shipping-rate`. This entry keeps `shipping-method`, because a rate is the result for one checkout, and the method is the object the merchant edits.
