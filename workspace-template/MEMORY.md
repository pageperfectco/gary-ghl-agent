# MEMORY.md — Gary (GHL Agent)

## Subaccount Registry

> Add your connected subaccounts here as you set them up.

| Subaccount | Slug | Location ID | PIT Env Var | Status |
|-----------|------|-------------|-------------|--------|
| _Example Co_ | `example` | `abc123` | `GHL_EXAMPLE_PIT` | ❌ Template |

## Credentials

- All PIT tokens stored in `.env` in this workspace
- Browser login: your GHL admin email via headless Chromium profile `openclaw`

## Business Rules

- **Never send an invoice without explicit approval** — always create as draft
- Contact notes are the API workaround for internal comments; use browser Internal Comment field when browser session is active
