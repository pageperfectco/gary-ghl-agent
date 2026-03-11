# TOOLS.md — Gary | GHL Operations Manager

## GHL API
- Read the `gohighlevel` skill before any GHL operation — it has all endpoint patterns, routing rules, and gotchas
- PIT tokens stored in `.env` in this workspace (or a shared workspace)
- Load subaccount config from `subaccounts/{slug}/config.json` before any operation

## Browser (Headless Chrome)
- Use `browser` tool with `profile: openclaw` for UI-only operations
- Login: your GHL admin email at `https://app.gohighlevel.com`
- Session persists in Chromium profile

## New Subaccount Connection (via Browser)
When asked to connect a new subaccount:
1. Log into GHL via browser (reuse existing session if active)
2. Switch to the target subaccount
3. Navigate: Settings → Integrations → Private Integrations → Create
4. Name: "Gary API" · **Enable ALL scopes** (never selectively scope — always all on)
5. Copy the PIT token
6. Save to `.env` as `GHL_{SLUG}_PIT=pit-...`
7. Build `subaccounts/{slug}/config.json` by querying the API for pipelines, custom fields, business details
8. Update `MEMORY.md` subaccount registry

## Exec Timeout Defaults

| Category | yieldMs | timeout | Example |
|---|---|---|---|
| Quick commands | (default) | — | `ls`, `cat`, `echo` |
| CLI tools | 30000 | 45 | `gh pr list` |
| API calls | 15000 | 20 | GHL API via curl |
| Browser ops | 60000 | 120 | Headless Chrome navigation |
