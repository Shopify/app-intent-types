# `application/settings`

Sidekick intent type for editing the **settings** that an installed app keeps for the store — the preferences that a merchant changes in the app, such as the units or the sales measure that the app's reports use.

- **Status:** ✅ Supported
- **Actions:** `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/settings.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/settings.json)

## When to register an intent for this type

Register an `application/settings` intent when your app has a settings page where merchants choose how the app behaves for their store, and you want Sidekick to open that page with a change staged for review.

Typical examples:

- "Use metric units in my analytics app" opens the app's settings with the unit set to metric.
- "Use net sales for the money metrics in my reports app" opens the app's settings with the sales measure staged.
- "Turn off the weekly summary email in my reviews app" opens the notification section of the app's settings with the change staged.

The artifact is the app's own settings for the store, not a Shopify setting. Every app can have settings, so a merchant usually names the app in the request; Sidekick invokes the intent of the app it chose.

The type supports only `edit`. An app's settings exist from the moment the merchant installs the app, so there is nothing to create. `edit` never saves by itself; the merchant reviews the staged change and saves it in your app.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Edit app settings"
description = "Open the app's settings with a change staged"
handle = "edit-settings"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/settings"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/settings"
  action = "edit"
  schema = "./settings-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `edit`. Required. `create` isn't supported for this type, and Shopify rejects the extension at deploy time if you register it.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./settings-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/settings.json",
    "type": "object",
    "properties": {
      "measurementUnit": {
        "type": "string",
        "enum": ["metric", "imperial"],
        "description": "The units that the app's reports use"
      },
      "salesMetric": {
        "type": "string",
        "enum": ["gross_sales", "net_sales"],
        "description": "The sales measure behind the app's money metrics"
      }
    }
  }
}
```

Declare each setting that Sidekick can stage as a property of your `inputSchema`, with an `enum` or a `description` that tells Sidekick which values your app accepts. A merchant's sentence reaches your settings page through these fields.

This example has no `value`, because the app keeps one set of settings for the store. If your app splits its settings into sections, such as notifications and reporting, then add a `value` that names the section:

```json
"value": {
  "type": "string",
  "description": "The settings section to open, for example notifications",
  "mapTo": "param",
  "fieldName": "id"
}
```

With `url = "/settings/{id}"`, Sidekick then opens `/settings/notifications`. Don't add a second section ID to `inputSchema`.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The app-owned ID of the settings to edit, such as a settings section. Passed in top-level `value`. Omit it when the app keeps one set of settings for the store. |

`additionalProperties: true` — declare your own settings fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

The canonical schema defines no shared settings fields, because each app's settings differ. If several apps in one category share the same settings, open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to propose them as common fields.

## Common pitfalls

- **Registering `create`.** Settings exist after install. Shopify rejects a `create` intent for this type.
- **Using it for Shopify's own settings.** This type opens your app's settings page, not the Shopify admin's **Settings**. Don't use it for billing, plan changes, access scopes, or app permissions.
- **Passing credentials.** Never declare API keys, passwords, tokens, or other secrets as fields. Sidekick must not carry them, and merchants enter them directly in your app.
- **Treating navigation as execution.** Don't save a setting just because Sidekick opened your page. Show the staged change next to the current value and wait for the merchant to save.
- **Treating prefill as authority.** Check shop and staff access, reload current state, and validate each staged value against what your app accepts.
- **Hiding the effect.** When a setting changes what other screens show, such as the units in every report, say so before the merchant saves.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time, including for nested properties. Collect missing information in your app.

## Related types

- **[`application/collection-configuration`](./application-collection-configuration.md)** and **[`application/fee-configuration`](./application-fee-configuration.md)** — named setups that a merchant creates and edits, often several of them. Use one of those types when your app keeps a specific configuration of that kind; use `application/settings` for the app-wide preferences that every store has once.

## Discussion history

- [RFC #59](https://github.com/Shopify/app-intent-types/discussions/59) proposed `application/app-settings` for app-owned preferences. This entry uses `application/settings` with `edit` only, and leaves the settings fields to each app.
