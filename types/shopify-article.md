# `shopify/Article`

Sidekick intent type for creating or editing a **Shopify blog article** in an app-provided editor.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Input schema:** [`shopify/article.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/article.json)
- **GID schema:** [`shopify/article/gid.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/article/gid.json)

## When to register an intent for this type

Register a `shopify/Article` intent when your app writes or edits the merchant's blog articles in its own editor, such as an AI writing or SEO app that drafts an article, lets the merchant review it, and then publishes it to the Online Store blog.

Typical examples:

- A content app registering `create` so Sidekick can hand off "write a post about how to choose a running shoe size" to a new draft in your editor.
- A content app registering `edit` so Sidekick can open an existing article for "open the article about winter boot care and make the intro shorter".
- An editorial calendar app registering `edit` so Sidekick can open an article for "move next week's article to Friday".

The resource is the Shopify article, identified by `gid://shopify/Article/{id}`. The intent carries only that GID. Your app reads and writes the article's title, body, blog, and publish date with the GraphQL Admin API. An ID that only your app knows, such as a draft in your app's database, is not the resource.

Sidekick can also write and edit blog articles itself. Say in your extension's `description` and `instructions.md` which requests your app handles, such as an article that your app researches or that the merchant reviews in your app.

The intent opens your app's UI. It doesn't publish or change an article by itself. Obtain merchant confirmation in your app before you publish an article.

## Example: register the intents

In your extension's `shopify.extension.toml`:

```toml
api_version = "2026-10"

[[extensions]]
name = "Write blog article"
description = "Research and draft a blog article for the merchant to review"
handle = "write-article"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/articles/new"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "shopify/Article"
  action = "create"
  schema = "./article-create-schema.json"

[[extensions]]
name = "Edit blog article"
description = "Open a blog article in the app's editor to revise it"
handle = "edit-article"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/articles/{id}"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "shopify/Article"
  action = "edit"
  schema = "./article-edit-schema.json"
```

Register each action separately. A create intent opens a new-article route and omits the top-level `value`, because no article exists yet.

## Example: the intent schemas

`./article-edit-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify-intent.json",
  "value": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/article/gid.json",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/article.json",
    "type": "object"
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "id": {
        "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/article/gid.json"
      }
    }
  }
}
```

`./article-create-schema.json` has the same shape without `value`. It can add optional app-specific properties alongside the baseline, such as the topic that the merchant asks for:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify-intent.json",
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/article.json",
    "type": "object",
    "properties": {
      "topic": {
        "type": "string",
        "description": "What the article is about, in the merchant's words"
      }
    }
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "id": {
        "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/shopify/article/gid.json"
      }
    }
  }
}
```

`topic` has no `mapTo`, so it defaults to `form_data` and arrives through the incoming intent rather than the URL. Add `"mapTo": "query_param"` to put it in the query string instead.

The shared input baseline is an object with `additionalProperties: true` and no standardized properties. It doesn't define a title, body, blog, status, or second article identifier. The existing article's identity belongs in top-level `value`.

## Fields the schema describes

| Field | Type | Notes |
|---|---|---|
| `value` | Shopify Article GID | The existing article the merchant wants to edit. `edit` only. |
| `inputSchema` | object | References the article baseline. Don't declare `required` fields. |
| `outputSchema.properties.id` | Shopify Article GID | The article your app created or edited, returned through `shopify.intents.response.ok`. |

With `mapTo: "param"` and `fieldName: "id"`, a value of `gid://shopify/Article/123` fills `{id}` with `123`. The app route receives the bare ID, not the full GID.

## Common pitfalls

- **Keeping drafts only in your app.** `edit` receives the GID of an article that exists in Shopify. To let Sidekick open a draft that the merchant hasn't approved yet, save it as a hidden article (`isPublished: false`) first. If the merchant discards the draft, delete the hidden article with [`articleDelete`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/articleDelete).
- **Using the wrong ID as `value`.** `value` accepts only `gid://shopify/Article/{id}`, not `gid://shopify/OnlineStoreArticle/{id}` or an app draft or job ID.
- **Treating the intent as authorization.** Reading, writing, or deleting articles still requires the `read_content` or `read_online_store_pages` and `write_content` or `write_online_store_pages` access scopes. See [`articleCreate`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/articleCreate), [`articleUpdate`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/articleUpdate), and [`articleDelete`](https://shopify.dev/docs/api/admin-graphql/latest/mutations/articleDelete). Intent registration grants no access.
- **Publishing during navigation.** Opening the editor must not publish an article or change a live one. Obtain merchant confirmation in your app first.
- **Declaring `required` in `inputSchema`.** Sidekick collects missing fields from the merchant and rejects required fields at deploy time.

## Related types

- **[`application/page`](./application-page.md)** — pages whose sections and layout live in a page builder, rather than a blog article.
- **[`application/optimization-plan`](./application-optimization-plan.md)** — an app-owned plan of proposed improvements, such as SEO fixes, rather than one article.

## Discussion history

- Original proposal: [#81 — application/blog-article](https://github.com/Shopify/app-intent-types/discussions/81).
