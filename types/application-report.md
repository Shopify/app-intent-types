# `application/report`

Sidekick intent type for creating or opening a **report**: a saved report that an app keeps over its own data, such as a report definition with its filters, columns, and an optional delivery schedule, that the merchant comes back to.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/report.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/report.json)

## When to register an intent for this type

Register an `application/report` intent when your app owns saved reports on data that the app holds or computes, such as inventory valuation in a bookkeeping app, subscriber churn in a subscriptions app, or return reasons in a returns app. The artifact is the saved report: its definition, filters, columns, and optional schedule. It isn't one run of the report or one exported file.

Typical examples:

- A bookkeeping app registering `create` so "make a monthly inventory valuation report by location" opens its report builder with the period and the grouping filled in.
- A subscriptions app registering `create` so "build a churn report for subscribers who joined this year" opens a new report with those filters.
- Any reporting app registering `edit` so "add the cost column to my inventory valuation report" opens that report, with the change staged, for the merchant to review and save.

The intent opens your app's UI. It doesn't run, export, or send a report by itself. If your app delivers reports by email or another channel, the merchant chooses the recipients and the schedule in your UI and confirms them before your app sends anything.

Don't register this type for Shopify's own reports on sales, orders, customers, or online store traffic, which merchants build in Shopify Analytics. A one-off question about your app's data, such as "how many units did I sell wholesale last week?", is a read: answer it from your data extension, not with a `create` intent.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Open report"
description = "Open or edit a saved report of the app's data"
handle = "open-report"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/reports/{id}"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/report"
  action = "edit"
  schema = "./report-schema.json"
```

Register `create` separately when your app supports creating a new report. A create intent opens a new-report route and omits the top-level `value` because there is no existing report to identify.

## Example: the input schema

`./report-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The report ID to open",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/report.json",
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "The report name that the merchant sees"
      },
      "period": {
        "type": "string",
        "description": "The time range the report covers, such as last month"
      }
    }
  }
}
```

`value` is the identity of the existing report for `edit`. Because it maps to the `{id}` URL parameter, it declares `fieldName: "id"`. The value is a string supplied by the app; it doesn't need to be a Shopify GID.

For `create`, use the same shape but omit `value`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/report.json",
    "type": "object",
    "properties": {
      "title": { "type": "string" },
      "period": { "type": "string" }
    }
  }
}
```

## Fields the schema describes

The canonical schema intentionally captures only the report identity today:

| Field | Type | Notes |
|---|---|---|
| `id` | string | The report ID, used when editing an existing report. |

`additionalProperties: true` allows apps to pass app-specific fields through their local `inputSchema`. Fields such as `title`, `period`, `filters`, `columns`, and `schedule` aren't standardized by this type yet; an app may define the fields it needs without treating them as part of the canonical contract.

The original proposal also had two fields that the canonical schema leaves out:

- **`type`**, the kind of report. A property with this name reads like the intent's own `type`. If your app needs one, use a name such as `reportKind` in your local `inputSchema`.
- **`email`**, an address to send the report to. An email address is personal data, and delivering a report is a send that the merchant must confirm. Apps that deliver reports keep their recipients in their own schema and UI.

## Common pitfalls

- **Putting the report ID in `inputSchema`.** Use the top-level `value` for the existing report's identity. Don't add a parallel `reportId` property.
- **Including `value` for `create`.** A new report has no existing identity, so create omits `value`.
- **Declaring `required` in `inputSchema`.** Sidekick collects missing fields from the merchant and rejects required fields at deploy time.
- **Expecting a `run`, `export`, or `send` action.** Every `application/*` type supports exactly `create` and `edit`. Running, exporting, and sending are operations on a report that is already open, so declare them in `tools.json` for the opened page, and send nothing until the merchant confirms.
- **Treating a recipient in the prefill as consent.** An address that Sidekick passes to your UI is a suggestion for the merchant to review, not a go-ahead to send.
- **Describing the intent as all reporting.** Scope your intent's description to the reports your app keeps on its own data, so that Sidekick can tell your app apart from Shopify Analytics.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/report"`, or "open it" has nothing to invoke.

## Related types

- **[`application/alert-rule`](./application-alert-rule.md)** — a standing rule that notifies the merchant's team when a store event happens. A scheduled report delivers a summary on a schedule; an alert fires on an event.
- **[`application/optimization-plan`](./application-optimization-plan.md)** — a plan of proposed improvements that the merchant reviews and applies. A report shows data and applies nothing.

## Discussion history

Proposed in [RFC #27](https://github.com/Shopify/app-intent-types/discussions/27) as a `create`-only type with `type` and `email` fields. The catalog entry adds `edit`, with the app's report ID in `value`, so that the merchant can come back to a saved report. It keeps the canonical schema to `id` and leaves delivery recipients to each app.
