# Changelog

## Unreleased

- Adds the message, analytics, failure, opt-out, and campaign health tools to the skills:
  `list_messages`, `get_message_analytics`, `get_failure_breakdown`, `list_opt_outs`,
  `check_opt_out`, and `get_campaign_health` (reads), and `assign_number_to_campaign` (a write that
  returns a preview and a `confirmToken` first). The README counts 33 tools.
- `list_messages` returns delivery details only, never message text; the messaging skill says so.

## 1.1.0

- Enables Cursor (`minClientVersions.cursor` is `3.26.13`, the first stable release that uses only
  redirect URIs the authorization server actually accepted during OAuth registration). Grok Bot
  remains available at `grokbot` and `sand` 0.49.0.
- Documents Cursor install and OAuth sign-in in the README. Authentication is still the hosted MCP
  server at `https://mcp.signalhouse.io/mcp` with no API key. The bundled MCP config keeps the
  public OAuth client `signalhouse-grok-bot` so existing Grok Bot sign-in is unchanged.
- Adds the public acceptable-use policy link next to the privacy policy and terms.

## 1.0.0

- First release, listed for Grok Bot only (`grokbot` and `sand` 0.49.0, `cursor` never).
- Connects to Signal House's hosted MCP server at `https://mcp.signalhouse.io/mcp`. It declares
  `"placement": "server"`, so Grok Bot (desktop and mobile) connects through its hosted service
  and shows a connect card.
- Signs in with Signal House's public OAuth client `signalhouse-grok-bot`, so Grok Bot skips
  dynamic client registration.
- Adds three skills: `signalhouse` (approval rules and routing), `signalhouse-messaging`, and
  `signalhouse-10dlc`.
