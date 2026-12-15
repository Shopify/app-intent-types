# `application/calendar-event`

Sidekick intent type for creating or editing an app-owned **store calendar event**, such as a workshop, class, tasting, or pop-up shop that a merchant manages in a calendar or event app.

- **Status:** ✅ Supported
- **Actions:** `create`, `edit`
- **Schema:** [`https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/calendar-event.json`](https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/calendar-event.json)

## When to register an intent for this type

Register an `application/calendar-event` intent when your app owns dated store occurrences that a merchant creates, opens, and edits in a calendar or event editor. Store calendar apps, workshop and class apps, and in-store event apps are typical providers.

Typical examples:

- "Create a wine tasting next Saturday at 6pm" opens your new-event form with the details staged.
- "Change the location of tomorrow's pottery class" opens that existing event.
- "Open the holiday pop-up on my calendar" opens that event for review.

The artifact is the event occurrence that the app stores. It isn't a customer's booking, a payment, or an admission ticket.

`create` opens a new-event workflow. `edit` opens an existing event for review or changes. Neither action saves, publishes, cancels, sells tickets, or sends invitations by itself; the merchant reviews and confirms in your app.

## Example: register the intent

In your extension's `shopify.extension.toml`:

```toml
[[extensions]]
name = "Open calendar event"
description = "Open or edit a store calendar event"
handle = "open-calendar-event"
type = "admin_link"

  [[extensions.targeting]]
  target = "admin.app.intent.link"
  url = "/events/{id}/edit"
  tools = "./tools.json"
  instructions = "./instructions.md"

  [[extensions.targeting.intents]]
  type = "application/calendar-event"
  action = "edit"
  schema = "./calendar-event-schema.json"
```

Four things to notice:

1. **`type`** is the MIME type from this catalog. Required.
2. **`action`** is `create` or `edit`. Required. Register one block per action if you support both; point `create` at a new-event page, such as `/events/new`, because a new event has no ID yet.
3. **`schema`** points to a local JSON Schema file. Required. It must `$ref` the canonical schema for this type, and it **must not declare `required` fields** — Sidekick collects missing fields from the merchant before invoking your extension.
4. **`target`** is `admin.app.intent.link` to navigate the merchant to a page you already render, or `admin.app.intent.render` to render an admin UI extension inline instead.

## Example: the input schema

`./calendar-event-schema.json`:

```json
{
  "$schema": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/intent.json",
  "value": {
    "type": "string",
    "description": "The app-owned event to open, for example gid://application/calendar-event/abc-123",
    "mapTo": "param",
    "fieldName": "id"
  },
  "inputSchema": {
    "$ref": "https://extensions.shopifycdn.com/shopifycloud/schemas/v1/application/calendar-event.json",
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "description": "The title of the store calendar event",
        "mapTo": "query_param"
      },
      "start": {
        "type": "string",
        "description": "When the event starts, as an ISO 8601 date and time with a UTC offset, for example 2026-12-05T18:00:00-05:00",
        "mapTo": "query_param"
      }
    }
  }
}
```

`value` carries the existing event's identity for `edit`. With `mapTo: "param"` and `fieldName: "id"`, Sidekick substitutes the identifier's bare tail into the `{id}` placeholder, so `gid://application/calendar-event/abc-123` opens `/events/abc-123/edit`. It's an app-owned identifier, not a Shopify resource GID. Don't add a second event ID, such as `eventId`, to `inputSchema`. For `create`, omit `value` — the new event has no identity yet.

`title` and `start` are examples of app-declared prefill fields, not shared baseline fields. Declare only the prefill fields your app supports. Your app defines and validates its date and time formats, time zones, all-day boundaries, recurrence, and URLs. When a field holds a time, say in its description which time zone the value is in, or ask for a UTC offset as the example does.

## Fields the schema describes

**What the canonical schema captures today:**

| Field | Type | Notes |
|---|---|---|
| `id` | string | The app-owned calendar event ID. Used for `edit` actions, passed in top-level `value`. |

`additionalProperties: true` — declare your own prefill fields in your `inputSchema.properties`, as in the example above. Sidekick won't validate them, but they are how a merchant's sentence reaches your UI.

**Fields commonly proposed for inclusion** (open an [RFC discussion](https://github.com/Shopify/app-intent-types/discussions/categories/rfc) to push for any of these):

- `title` — the event's title
- `description` — the event's description
- `start` / `end` — when the event starts and ends
- `all_day` — whether the event lasts the whole day
- `timezone` — the IANA time zone of the event, when the shop's time zone isn't enough
- `location` — the venue or place
- `external_url` — a page for tickets or more information
- `status` — whether the event is a draft or published
- `capacity` — how many people can attend
- `recurrence` — how the event repeats

## Common pitfalls

- **Treating `edit` as a mutation API.** It's also the open and navigation handoff. Saving, publishing, and cancelling belong in your app or its page-level tools, with merchant confirmation.
- **Duplicating identity.** Use top-level `value` for an existing event, not a parallel `eventId` or `data.id`.
- **Using an edit URL for create.** A new event has no existing ID. Use a new-event route and omit `value`.
- **Sending times without a time zone.** "2026-12-05T18:00" can mean the shop's time, the venue's time, or UTC. Ask for an offset, or name the time zone in the field's description.
- **Inventing a Shopify resource GID.** Keep the app-owned event identity distinct from Shopify marketing events and activity timelines. Don't label an app record `gid://shopify/CalendarEvent/...`.
- **Treating prefill as authority.** Resolve the event within the current store and staff permissions, reload its current state, and validate prefill before saving. Never put secrets or attendee details in resource URIs.
- **Confusing the event with a booking or ticket purchase.** This type opens the event occurrence, not a customer's reservation, payment, or admission ticket.
- **Forgetting the resource-link `mimeType`.** A search result only becomes actionable when the `mimeType` on the resource link your data extension returns matches the intent `type`. Return `mimeType: "application/calendar-event"` and a stable `uri` for the event.
- **Declaring `required` in your `inputSchema`.** Sidekick rejects the extension at deploy time, including for nested properties. Collect missing information in your app.

## Related types

- **[`application/campaign`](./application-campaign.md)** — marketing that promotes an event across channels. A campaign isn't the scheduled occurrence itself.
- **[`application/email`](./application-email.md)** — an event invitation or reminder message, not the event record.
- **[`application/page`](./application-page.md)** — an authored event landing page, not the event record.
- **[`application/storefront-popup`](./application-storefront-popup.md)** — a popup or signup form on the storefront. A pop-up shop on your calendar is a calendar event.
- **[`application/ticket`](./application-ticket.md)** — a support conversation, not an event admission ticket.

## Discussion history

- [RFC #56](https://github.com/Shopify/app-intent-types/discussions/56) proposed `application/calendar-event` for app-owned store events.
