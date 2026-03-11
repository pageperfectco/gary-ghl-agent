# Gary — GoHighLevel Agent for OpenClaw

A ready-to-run OpenClaw agent that manages GoHighLevel (GHL) CRM operations: contacts, pipelines, invoices, agreements, conversations, and workflows across any number of subaccounts.

## What's Included

```
├── skills/gohighlevel/       # GHL skill — API patterns, browser routing, invoice schemas, gotchas
├── workspace-template/       # Drop-in workspace files for the agent
│   ├── IDENTITY.md           # Agent identity + white-label rules
│   ├── SOUL.md               # Persona + voice
│   ├── TOOLS.md              # Tool patterns + connection setup
│   ├── AGENTS.md             # Role definition + team collaboration
│   ├── MEMORY.md             # Subaccount registry (you fill this in)
│   ├── USER.md               # Your info (customize)
│   ├── subaccounts/          # Per-subaccount configs
│   └── memory/               # Daily notes (auto-created)
└── openclaw-agent-entry.json # Sample agent entry for openclaw.json
```

## Setup (5 minutes)

### 1. Copy the workspace

```bash
cp -r workspace-template ~/.openclaw/workspace-ghl
```

### 2. Install the skill

```bash
cp -r skills/gohighlevel ~/.openclaw/workspace-ghl/skills/
```

Or if published to ClawHub:
```bash
openclaw skills install gohighlevel
```

### 3. Add the agent to `openclaw.json`

Open `~/.openclaw/openclaw.json` and add this to the `agents.agents` array:

```json
{
  "id": "gary",
  "name": "Gary",
  "workspace": "~/.openclaw/workspace-ghl",
  "model": "anthropic/claude-sonnet-4-6"
}
```

If you want Gary on Telegram, add a routing rule under `agents.routing`:

```json
{
  "agentId": "gary",
  "match": {
    "channel": "telegram",
    "accountId": "gary"
  }
}
```

Then set up a Telegram bot for Gary via BotFather and add the token to your OpenClaw config.

### 4. Customize the workspace

Edit these files in `~/.openclaw/workspace-ghl/`:

- **`USER.md`** — Your name, timezone, email
- **`MEMORY.md`** — Your subaccount registry (add entries as you connect subaccounts)
- **`IDENTITY.md`** — If you white-label GHL under a different brand, update the brand name (default: "Sales Liftoff")
- **`SOUL.md`** — Adjust persona if desired

### 5. Connect your first subaccount

Gary knows how to connect subaccounts via browser automation. Just tell him:

> "Connect the [Business Name] subaccount"

He'll:
1. Log into GHL via headless browser
2. Navigate to the subaccount → Settings → Integrations → Private Integrations
3. Create a PIT (Private Integration Token) with all scopes enabled
4. Save the token to your `.env` file
5. Query the API to build a `subaccounts/{slug}/config.json` with pipeline IDs, custom fields, etc.

**Or manually:** Create a PIT in GHL, add it to `~/.openclaw/workspace-ghl/.env` as `GHL_{SLUG}_PIT=pit-...`, and create the subaccount config (see template in `subaccounts/.example/`).

### 6. Store credentials

Create `~/.openclaw/workspace-ghl/.env`:

```bash
# GHL Agency API key (optional, v1 only)
GHL_AGENCY_TOKEN=your-agency-token

# Per-subaccount PITs
GHL_MYCOMPANY_PIT=pit-xxxxxxxxxxxxxxxxxxxxxxxx
```

> ⚠️ Never commit `.env` files. Add to `.gitignore`.

## What Gary Can Do

### Via API (automated)
- Search/create/update contacts
- List and manage opportunities across pipelines
- Create and send invoices
- Send SMS and email through conversations
- Read conversation history
- Manage workflows
- Calendar operations

### Via Browser (when API doesn't cover it)
- View document/agreement status (Sent/Viewed/Signed)
- Copy agreement signing links
- Post internal conversation comments
- Resend agreements

## Key Design Decisions

- **All PIT scopes enabled** — Gary never selectively scopes. This avoids 403s when new features are needed.
- **Subaccount isolation** — Each subaccount has its own config and PIT. Gary loads the right one before any operation.
- **API-first, browser-fallback** — Gary uses the API whenever possible. Browser is reserved for operations GHL hasn't exposed via API (documents, internal comments).
- **Draft invoices by default** — Gary never sends an invoice without explicit approval.
- **White-label aware** — Customer-facing output never mentions "GoHighLevel" or "LeadConnector". Configure your brand name in IDENTITY.md.

## Customization

### Adding your own white-label brand

In `IDENTITY.md`, replace "Sales Liftoff" with your brand name. Gary will use it in all customer-facing output.

### Adding webhook handlers

Gary can run webhook servers for advanced automations (e.g., dynamic pricing, agreement-signed triggers). See the `scripts/` examples in the original repo or build your own.

### Removing audio replies

The template includes references to audio reply skills (voice responses via Telegram). If you don't use voice, remove the audio-reply references from `SOUL.md` and `TOOLS.md`.

## Requirements

- [OpenClaw](https://github.com/openclaw/openclaw) installed and running
- A GoHighLevel account (agency or sub-account level)
- Node.js 18+ (for OpenClaw)

## License

MIT
