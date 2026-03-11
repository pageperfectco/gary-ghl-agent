---
name: gohighlevel
description: GoHighLevel CRM operations — contacts, pipelines, invoices, conversations, documents, and agreements. Use when any agent needs to interact with GHL data, create invoices, send messages, check agreement status, or manage opportunities across any subaccount. Covers API (PIT) vs browser routing, endpoint patterns, and business logic.
---

# GoHighLevel CRM Skill

## Connection Types

- **PIT (Private Integration Token):** Subaccount-scoped. Each subaccount has its own PIT stored in the GHL agent's workspace. **Always enable ALL scopes** when creating a PIT — never selectively scope.
- **Agency API Key:** v1 API only (`rest.gohighlevel.com/v1/`), limited to basic location info. Use PIT for everything else.
- **Browser Session:** Headless Chromium (`profile: openclaw`) for UI-only operations. Login via `https://app.gohighlevel.com`, 2FA required.

### API Headers

```
Authorization: Bearer {PIT}
Version: 2021-07-28          # Default for most endpoints
Version: 2021-04-15          # For conversations and calendars
Content-Type: application/json
```

## API vs Browser Routing

### Use PIT API for:

| Operation | Endpoint | Notes |
|-----------|----------|-------|
| Contacts CRUD | `GET/POST /contacts/?locationId={LOC}` | |
| Contact details | `GET /contacts/{id}` | Includes `customFields[]` (IDs, not names) |
| Contact notes | `POST /contacts/{id}/notes` | `{body: "..."}` |
| Custom field definitions | `GET /locations/{LOC}/customFields` | Maps field IDs → names |
| Opportunities search | `GET /opportunities/search?location_id={LOC}&pipeline_id={PID}&limit=100` | Paginated via `startAfter` + `startAfterId` |
| Pipelines | `GET /opportunities/pipelines?locationId={LOC}` | |
| Conversations | `GET /conversations/search?locationId={LOC}&contactId={CID}` | Version `2021-04-15` |
| Messages | `GET /conversations/{convId}/messages?limit=N` | Response: `messages.messages[]` |
| Send SMS | `POST /conversations/messages` | `{type:"SMS", contactId, message}` |
| Send Email | `POST /conversations/messages` | `{type:"Email", contactId, ...}` |
| Invoices list | `GET /invoices/?altId={LOC}&altType=location&limit=N&offset=0` | `offset` required or 422 |
| Invoice create | `POST /invoices/` | Requires ALL fields — see gotchas |
| Invoice update | `PUT /invoices/{id}` | Also requires ALL fields |
| Workflows | `GET /workflows/?locationId={LOC}` | |
| Calendars | `GET /calendars/?locationId={LOC}` | Version `2021-04-15` |
| Calendar events | `GET /calendars/events?locationId={LOC}&startTime=&endTime=` | |

### Use Browser for:

| Operation | Why | How |
|-----------|-----|-----|
| Document/agreement list | API returns 404 | Contact → Documents tab |
| Agreement signing status | Not in API | Read status badges (Sent/Viewed/Signed) |
| Copy agreement links | Not in API | Three-dot menu → Copy Link |
| Internal conversation comments | API requires Marketplace provider ID | Type in "Internal Comment" field |
| Resend agreements | Not in API | Three-dot menu on document |

### Browser Best Practices

- **Use `snapshot` (DOM text) for navigation, not `screenshot` (image).** Screenshots consume bandwidth and tokens. Only take/send a screenshot if the user explicitly asks to see something.
- Prefer `snapshot` with `compact: true` for quick reads, full snapshot for detailed DOM interaction.

### Browser Navigation Patterns

```
# Contact detail
/v2/location/{LOC}/contacts/detail/{CONTACT_ID}

# Contact documents tab
/v2/location/{LOC}/contacts/detail/{CONTACT_ID}?view=documents

# Payments/invoices
/v2/location/{LOC}/payments/invoices

# Opportunities
/v2/location/{LOC}/opportunities/list
```

### Clipboard Interception (for Copy Link)

Browser clipboard API is blocked in headless mode. Intercept before clicking:

```javascript
window._clipboardCapture = [];
const orig = navigator.clipboard.writeText.bind(navigator.clipboard);
navigator.clipboard.writeText = function(text) {
  window._clipboardCapture.push(text);
  return orig(text);
};
// Click "Copy Link" via DOM, then read window._clipboardCapture
```

## Invoice Creation Schema

Request body for `POST /invoices/` (all fields required):

```json
{
  "altId": "{LOCATION_ID}",
  "altType": "location",
  "name": "Invoice name",
  "businessDetails": {
    "name": "Business Name",
    "address": {"addressLine1":"","city":"","state":"","countryCode":"US","postalCode":""},
    "phoneNo": "+1...",
    "website": "https://...",
    "logoUrl": "https://...",
    "customValues": []
  },
  "contactDetails": {
    "id": "{CONTACT_ID}",
    "name": "Contact Name",
    "phoneNo": "+1...",
    "email": "email@example.com",
    "address": {"city":"","state":"","countryCode":"US","postalCode":""}
  },
  "issueDate": "YYYY-MM-DD",
  "dueDate": "YYYY-MM-DD",
  "currency": "USD",
  "items": [
    {
      "name": "Line item name",
      "description": "Description",
      "currency": "USD",
      "amount": 100,
      "qty": 1,
      "taxes": []
    }
  ],
  "discount": {"type": "percentage", "value": 0},
  "termsNotes": "<p>HTML notes</p>"
}
```

**Note:** Request uses `items[]` but response returns `invoiceItems[]`.

## Gotchas

1. **Invoice create/update requires ALL fields** — omitting any returns 422.
2. **Invoices list requires `offset`** — omitting returns 422.
3. **Documents/agreements API returns 404** — not exposed via PIT. Must use browser.
4. **Internal comments** need a `conversationProviderId` (Marketplace app). Workarounds: contact notes (API) or Internal Comment field (browser).
5. **Custom field values are IDs** — call `/locations/{LOC}/customFields` to resolve to names.
6. **Opportunity pagination** — uses `startAfter` + `startAfterId` from `meta`, not page/offset.
7. **Dates in invoice API** — must be `YYYY-MM-DD` format, not ISO 8601.
8. **Request `items` vs response `invoiceItems`** — different keys for the same data.

## White-Label: Sales Liftoff

**Sales Liftoff** (`app.salesliftoff.com`) is a white-label reskin of GoHighLevel. Same platform, same API, same endpoints.

- **Internal use** (agent-to-agent, code, logs): "GHL", "GoHighLevel", "LeadConnector" are fine
- **Customer-facing** (SMS, email, invoices, any text a customer sees): **NEVER** say "GoHighLevel", "GHL", or "LeadConnector". Use **"Sales Liftoff"** or the subaccount brand name (e.g., "Pack N Ride Storage")
- API URLs (`services.leadconnectorhq.com`) and app URLs (`app.gohighlevel.com`) are internal — never expose to customers
- Subaccount-branded domains (e.g., `link.packnride.com`) are customer-safe

## Subaccount Configuration

Each subaccount's specifics (PIT, pipeline IDs, custom field mappings, business logic) are stored in the GHL agent's workspace under `subaccounts/{slug}/config.json`. The skill does not contain subaccount-specific data. See the GHL agent's `MEMORY.md` for the subaccount registry.
