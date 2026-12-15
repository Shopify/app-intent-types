# `application/product-quiz`

Sidekick intent type for creating or editing a **product quiz** — an app-owned set of questions that shoppers answer on the storefront, which ends in product or collection recommendations: a title, a goal ("find the right moisturizer for your skin type"), and an ordered list of questions, each with its answer options. The app runs the quiz on the storefront, usually through a theme app extension, and works out the recommendations from the answers.

This is **not** a questionnaire whose answers only go to the merchant, such as a post-purchase survey or a "how did you hear about us?" form. A product quiz exists to lead the shopper to products. An app that does both registers each artifact under its own type.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/product-quiz.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/product-quiz.json)

## When to register an intent for this type

Register an `application/product-quiz` intent when your app owns a quiz builder and the merchant needs to land in it.

Typical examples:

- A **quiz builder** registering `create` so "create a skincare quiz that recommends products by skin type" opens the builder with a draft outline pre-filled.
- The same app registering `edit` so "add a budget question to my skincare quiz" opens the right quiz for the merchant to review and save the change.
- A **data extension** returning quizzes as resource links with `mimeType: "application/product-quiz"`, so "open the second one" routes to `edit`.

The intent opens the app's builder with the outline. Nothing is saved or shown on the storefront until the merchant saves in the app, and publishing or unpublishing the quiz stays a separate step that the merchant confirms in the app.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Open product quiz"
description = "Create or edit a product recommendation quiz"
handle = "open-product-quiz"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/quizzes/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/product-quiz"
  action = "edit"
  schema = "./product-quiz-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; both may open the same builder — `create` covers a quiz that doesn't exist yet.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./product-quiz-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The quiz identifier, for example gid://application/product-quiz/218",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/product-quiz.json",
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "The quiz title that shoppers see"
      },
      "goal": {
        "type": "string",
        "description": "What the quiz recommends, for example 'moisturizers for each skin type'"
      },
      "questions": {
        "type": "array",
        "description": "The quiz questions, in order",
        "items": {
          "type": "object",
          "properties": {
            "text": { "type": "string", "description": "The question that shoppers see" },
            "type": {
              "type": "string",
              "description": "How shoppers answer",
              "enum": ["single_choice", "multiple_choice"]
            },
            "options": {
              "type": "array",
              "description": "The answer options, in order",
              "items": { "type": "string" }
            }
          }
        }
      }
    }
  }
}
```

For `create`, use the same shape but omit `value` — there is no quiz to open yet.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The product quiz ID. Used for `edit` actions. |

`additionalProperties: true` — declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

**Fields commonly proposed for inclusion** (open an [RFC discussion](../../discussions/categories/rfc) to push for any of these):

- `title` — the quiz title that shoppers see
- `goal` — what the quiz recommends
- `questions` — the questions, in order, each with its `text`, its answer `type`, and its `options`

`questions` is an outline for Sidekick to prefill, not the app's quiz model: branching logic, scoring, and the rules that map answers to products or collections stay in the app.

## Common pitfalls

- **Using this type for a survey.** If the answers only go to the merchant, as in a post-purchase survey, an attribution question, or a feedback form, there is no recommendation for the shopper — this type is not it.
- **Publishing from the intent.** Invoking the intent opens the builder. Keep publishing and unpublishing behind a separate confirmation in your app, so a merchant's sentence can't change the live storefront by itself.
- **Waiting for an `open` action.** There isn't one. `edit` *is* the open contract: it navigates the merchant to your `url` with the quiz's identifier substituted.
- **Putting product mappings in the shared shape.** Which answers lead to which products is your app's logic. Declare any such fields in your own `inputSchema`, not as a reason to widen the canonical schema.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/product-quiz"` and the quiz's URI.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time. The pattern is "schema describes the shape, Sidekick collects the data."

## Related types

- **[`application/faq`](./application-faq.md)** — for questions with published answers. An FAQ answers the shopper's questions; a product quiz asks the shopper questions.
- **[`application/page`](./application-page.md)** — for app-managed pages. A page can host a quiz, but the quiz keeps its own identity and is the artifact this type opens.
- **[`application/storefront-popup`](./application-storefront-popup.md)** — for storefront popups and signup forms. A popup can launch a quiz, but it doesn't hold the questions.

## Discussion history

- Original proposal: [#79 — application/quiz](../../discussions/79). Schema review renamed the type to `application/product-quiz`, because "quiz" alone also fits course quizzes and trivia games.
