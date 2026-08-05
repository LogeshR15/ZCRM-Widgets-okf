---
type: Reference
title: Widget Development Quick Reference
description: Quick reference guide for Zoho CRM Widget development, covering common SDK issues, event registrations, ZET CLI commands, and pitfalls.
tags: [zoho-crm, widgets, sdk, rules, zet-cli]
---

# Widget Development Quick Reference

This document provides a quick reference for developers building Zoho CRM widgets, detailing the development loop, CLI commands, common SDK pitfalls, and MCP tool integrations.

## How It Works

1. **Check for existing project** — Look for `plugin-manifest.json` in the working directory. If missing, scaffold with `zet init`; never create the manifest manually.
2. **Check MCP tools** — If `mcp__ZohoCRM__*` tools are visible, use them to pull live record data for testing widget logic (field names, IDs, deal stages). Never ask the user to copy-paste IDs.
3. **Identify what to build** — Widget type/location, data it needs, UI framework preference (vanilla JS, React, or plain HTML).
4. **Load the relevant reference** — Manifest schema, SDK methods, dev workflow, or deploy steps.
5. **Write the widget** — Scaffold `app/widget.html` and any supporting JS/CSS. Always initialize with `ZOHO.embeddedApp.on("PageLoad", ...)` + `ZOHO.embeddedApp.init()` before any API calls.
6. **Dev loop** — `zet run` → open `https://127.0.0.1:5000` → authorize cert → test inside CRM widget sandbox.
7. **Deploy** — `zet validate` → fix errors → `zet pack` → upload the generated `.zip` to Sigma Marketplace or CRM extension install.

## Never Invent an SDK Method

The [SDK Reference](sdk.md) is transcribed from Zoho's published JSDoc dataset and is the **only** authority. Widely-circulated third-party material about this SDK documents methods that do not exist. Before writing any `ZOHO.*` call, confirm the name against that file.

Here is a quick lookup for common SDK traps:

| Wrong | Right |
|-------|-------|
| `ZOHO.CRM.API.addRecord` | `ZOHO.CRM.API.insertRecord` |
| `ZOHO.CRM.CONFIG.getFields` / `getModules` / `getLayouts` | Same names on `ZOHO.CRM.META` |
| `ZOHO.CRM.CONFIG.getParameter` | `ZOHO.CRM.API.getOrgVariable` |
| `ZOHO.CRM.CONFIG.getPickListValues` | `META.getFields` → `field.pick_list_values` |
| `ZOHO.CRM.META.getEnvironment` / `getPortalInfo` / `getAppInfo` | `CONFIG.getCurrentUser` / `CONFIG.getOrgInfo` / the `PageLoad` payload |
| `CONNECTION.makeRequest` / `CONNECTOR.makeRequest` | `CONNECTION.invoke(name, req)` / `CONNECTOR.invokeAPI(ns, data)` |
| `BLUEPRINT.getTransitions` | `API.getBluePrint` (+ `API.updateBluePrint`) |
| `WIZARD.proceed` | `WIZARD.post(record_data)` |
| `UI.Dialer.open` / `.close` | `maximize()` / `minimize()` / `notify()` — all zero-arg |
| `ZDK.Client.on` / `.getConfig` / `.resize` | `ZOHO.embeddedApp.on` / `API.getOrgVariable` / `UI.Resize` |
| A `Fields` param on `getRecord` | No such param — use `API.coql` to project |

`ZOHO.CRM.CONFIG` has exactly **3** methods. `ZOHO.CRM.META` has **6**. `ZOHO.CRM.API` has **28**.

## SDK Version and Script Tag

Target **v1.5** — it is a superset of v1.4 (identical `ZOHO.CRM.*`, plus 7 extra `ZDK.Client` UI helpers). Pin the version explicitly; Zoho's own "latest" aliases disagree with each other.

```html
<script src="https://live.zwidgets.com/js-sdk/1.5/ZohoEmbededAppSDK.min.js"></script>
```

> [!NOTE]
> The filename misspelling `ZohoEmbededAppSDK` (one `d`) is authentic.

## Events — All Six

`ZOHO.embeddedApp.on` does not validate event names, so a typo fails **silently and permanently**.
The complete set: `PageLoad`, `Dial`, `DialerActive`, `Notify`, `NotifyAndWait`, `ContextUpdate`.

There is no `App.Load`. Subscribe before calling `init()`.

In `PageLoad`, `data.EntityId` is a **string** for related-list placements and an **array** for button placements — branch on `Array.isArray()`.

## Pre-flight: Never Do This

- Do NOT run `zet init` if `plugin-manifest.json` already exists — it overwrites the project.
- Do NOT call any `ZOHO.CRM.*` API before the `PageLoad` handler fires.
- Do NOT assume a resolved Promise means success — status lives in the payload (`code`/`status`/`message`), and the envelope shape differs per method.
- Do NOT code against numeric CRM error codes as if the widget SDK defined them; it publishes none.
- Do NOT use `http://` for the widget URL in production — CRM only loads HTTPS widget URLs.
- Do NOT create `key.pem`/`cert.pem` manually — `zet run` generates them automatically.
- Do NOT put secrets in `plugin-manifest.json` config values unless `"secure": true`.
- Do NOT assume `ZDK.Client` / `$Client` exist — CRM injects them only for Client Script and popup contexts. Feature-detect.
- Do NOT leave a v1.5 loader showing — an active loader blocks every other pop-up. Pair `showLoader()` with `hideLoader()`.

## ZET CLI — Non-interactive Init

```bash
# CRM supports non-interactive init — use this instead of interactive zet init
zet init --zoho-service CRM --project-name MyWidgetName

# Other commands
zet run            # Start HTTPS dev server at https://127.0.0.1:5000
zet validate       # Validate manifest + file rules before packing
zet pack           # Create widget.zip for Sigma upload
zet push           # Push to Sigma (requires zet login first)
zet pull           # Fetch extension from Sigma
zet cloud_run      # Run in Sigma cloud sandbox
zet cloud_stop     # Stop Sigma cloud run
zet login          # Authenticate with Sigma account
zet whoami         # Show current login + workspace
zet list_workspace # Switch workspace
```

## MCP Integration

When `mcp__ZohoCRM__*` tools are available, use them to enrich widget development:

| Task | MCP tool to use |
|------|----------------|
| Get field names for a module | `mcp__ZohoCRM__get_crm_record` on a sample record |
| List deal stages for config | `mcp__ZohoCRM__get_pipeline_stages` |
| Test widget data fetch live | `mcp__ZohoCRM__search_crm_records` |
| Verify record IDs for testing | `mcp__ZohoCRM__list_deals` or `search_crm_records` |
