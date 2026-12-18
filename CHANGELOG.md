# Changelog

## 1.0.0

- Docs: the Cursor Marketplace build is maintained by Cursor in github.com/cursor/plugins (third_party/signal-house). This repository's manifest still targets Grok Bot.
- First release, listed for Grok Bot only (`grokbot` and `sand` 0.49.0, `cursor` never).
- Connects to Signal House's hosted MCP server at `https://mcp.signalhouse.io/mcp`. It declares
  `"placement": "server"`, so Grok Bot (desktop and mobile) connects through its hosted service
  and shows a connect card.
- Signs in with Signal House's public OAuth client `signalhouse-grok-bot`, so Grok Bot skips
  dynamic client registration.
- Adds three skills: `signalhouse` (approval rules and routing), `signalhouse-messaging`, and
  `signalhouse-10dlc`.
