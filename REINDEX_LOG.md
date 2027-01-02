# Re-index request log

One row for each re-index request sent to Cursor, newest first. Follow
[REINDEX_CHECKLIST.md](REINDEX_CHECKLIST.md) to make a request.

The listing was approved at version 1.0.0, commit `b58ab03e9123767c5211c3fdb4c49d4ecfa0a24e`. That
was the original listing, not a re-index request.

## Fields

- **Requested:** the date the email was sent, as `YYYY-MM-DD`.
- **Version:** `version` in `.cursor-plugin/plugin.json` at the requested commit.
- **Commit SHA:** the full 40-character SHA in the email, never a short SHA or a branch name.
- **Server-side changes mentioned:** the API or MCP server changes listed in the email, or `None`.
- **Status:** `Pending`, `Live`, or `Declined`.
- **Live on:** the date the re-index was confirmed live, as `YYYY-MM-DD`. Leave it blank until then.

## Requests

No re-index has been requested yet. Remove this line when you add the first row.

| Requested | Version | Commit SHA | Server-side changes mentioned | Status | Live on |
| --- | --- | --- | --- | --- | --- |
