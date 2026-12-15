# `application/storefront-search-synonym-group`

Sidekick intent type for creating or editing an app-owned **storefront search synonym group**: a list of words or phrases that your app's online store search treats as the same, so that a customer who searches for one term also finds products that use another.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/storefront-search-synonym-group.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/storefront-search-synonym-group.json)

## When to register an intent for this type

Register an `application/storefront-search-synonym-group` intent when your app runs search on the online store, such as the search results page or a parts finder, and keeps synonym groups that the merchant creates and edits. Site search and vehicle fitment search apps are typical providers.

Register only if your app's search applies the groups to the searches that customers make. Shopify's own online store search [generates synonyms automatically](https://shopify.dev/docs/storefronts/headless/building-with-the-storefront-api/search-discovery#storefront-search) and doesn't read your app's groups. If your app keeps groups but its search doesn't serve customers, then a change to a group changes nothing that customers see.

Typical examples:

- "Shoppers search for 'disc' but my products say 'rotor'. Make them return the same results." opens a new group with `rotor` and `disc` staged.
- "Add 'pickup' to my truck synonyms" opens the existing truck group with `pickup` staged.
- "Which synonyms do I have for brake pads? Add 'brake shoes' to that group." finds the group through your app's data extension, then opens it with `brake shoes` staged.
- "People type 'tyre' and get nothing. Fix that." opens a new group that joins `tyre` and `tire`.

The artifact is the app-owned group, not a search query, a product, or a search setting. `create` opens a new-group form. `edit` opens an existing group. Neither action saves a group or changes search results by itself; the merchant reviews and confirms in your app.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Manage search synonyms"
description = "Create or edit a synonym group for the store's search"
handle = "manage-storefront-search-synonym-group"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/synonyms/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/storefront-search-synonym-group"
  action = "edit"
  schema = "./storefront-search-synonym-group-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; point `create` at a new-group page, such as `/synonyms/new`, because a new group has no ID yet.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./storefront-search-synonym-group-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned synonym group to open, for example gid://application/storefront-search-synonym-group/12",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/storefront-search-synonym-group.json",
    "type": "object",
    "properties": {
      "terms": {
        "type": "array",
        "items": { "type": "string" },
        "description": "Every word or phrase that the group holds after the change, such as rotor, disc and disk"
      }
    }
  }
}
```

`value` carries the existing group's identity for `edit`. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/storefront-search-synonym-group/12` opens `/synonyms/12`. It's an app-owned identifier, not a Shopify resource GID. Don't add a second group ID to `inputSchema`. For `create`, omit `value` — the new group has no identity yet.

`terms` is an example of an app-declared prefill field. In this example, its description says that it holds the whole group after the change. If your app reads it as the terms to add, then say so in your own description. Either way, show the merchant the full group before they save it.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The app-owned storefront search synonym group ID. Used for `edit` actions, passed in top-level `value`. |

`additionalProperties: true` — declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

**Fields commonly proposed for inclusion** (open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to push for any of these):

- `terms` — the words or phrases in the group. To join the shared schema, it needs one meaning on `edit`: the whole group, or only the terms to add.
- one-way synonyms — a term that also finds the other terms, but not the reverse
- excluded terms — words that the group never matches

## Common pitfalls

- **Registering when your search doesn't serve customers.** Register only if your app's search applies the groups to the searches that customers make. Otherwise Sidekick opens an editor whose changes customers never see.
- **Confusing your groups with Shopify's search.** Shopify's online store search generates synonyms automatically, and the search in the Shopify admin is Shopify's own. Your intent edits only the groups that your app keeps for its own search on the online store.
- **Reading `terms` in two ways.** One app can read `terms: ["pickup"]` on `edit` as the whole new group and remove every other term. Another can add the one term. Say in your field's description which one your app does, and show the full group before the merchant saves it.
- **Duplicating identity.** Use top-level `value` for an existing group, not a parallel `groupId` or `data.id`.
- **Using an edit URL for create.** A new group has no existing ID. Use a new-group route and omit `value`.
- **Treating navigation as execution.** Don't save a group or reindex your search just because Sidekick opened your app.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/storefront-search-synonym-group"` and a stable `uri` for each group, so "add 'brake shoes' to that group" opens the right group.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time, including for nested properties. Collect missing information in your app.

## Related types

- **[`application/collection-configuration`](./application-collection-configuration.md)** — arranges the products in a collection. It doesn't change which products a search returns.
- **[`application/optimization-plan`](./application-optimization-plan.md)** — a plan of proposed improvements the merchant reviews. A plan item can lead to a new synonym group, but the plan isn't the group.

## Discussion history

- [RFC #83](https://github.com/Shopify/app-intent-types/discussions/83) proposed `application/search-synonym-group` with `create`, `edit`, and a baseline of `id` and `terms`. This entry keeps the actions. It adds `storefront-` to the name, because the Shopify admin has a search of its own and the type is only for search on the online store. The canonical schema holds only `id`, and `terms` is an app-declared field, because apps read `terms` on `edit` in two ways: as the whole group, or as the terms to add.
