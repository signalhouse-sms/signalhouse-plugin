# Re-index email template

Work through [REINDEX_CHECKLIST.md](REINDEX_CHECKLIST.md) first. Replace every `<placeholder>`, and
use the full 40-character commit SHA. After sending, record the request in
[REINDEX_LOG.md](REINDEX_LOG.md).

**To:**

```text
marketplace-publishing@cursor.com
```

**Subject:**

```text
Re-index request: Signal House plugin <version>
```

**Body:**

```text
Hello,

Please re-index the Signal House plugin for Grok Bot at this commit:

Repository: https://github.com/signalhouse-sms/signalhouse-plugin
Version: <version>
Commit: <full-commit-sha>

Plugin changes since the listed version:
- <summary of the CHANGELOG entries>

Material server-side changes (already live, no plugin update needed):
- <API or MCP server change, or "None">

Please reply when the re-index is live, or if you need anything from us.

Thank you,
<your name>
Signal House
```
