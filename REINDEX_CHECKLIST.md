# Re-index checklist

For Signal House maintainers. A change to this repository reaches Grok Bot users only after Cursor
re-indexes the plugin. The listing stays pinned to the last commit Cursor approved, so pushing to
`main` does not update it.

Changes to the Signal House API or the hosted MCP server reach users when they are deployed. They
don't need a re-index by themselves.

## Before the request

- [ ] Check [REINDEX_LOG.md](REINDEX_LOG.md) for the last request and whether it is still pending.
- [ ] Batch changes where you can. A re-index can take weeks.
- [ ] Bump `version` in `.cursor-plugin/plugin.json`.
- [ ] Add an entry for that version to [CHANGELOG.md](CHANGELOG.md).
- [ ] Get both changes, and everything else in the batch, onto `main`.
- [ ] Get the full 40-character commit SHA:

  ```sh
  git fetch origin
  git rev-parse origin/main
  ```

- [ ] Check that this commit has the version you are about to request:

  ```sh
  git show <full-commit-sha>:.cursor-plugin/plugin.json
  ```

- [ ] List any material API or MCP server changes since the last request, or since the listing was
  approved if there has been no request.

## Send the request

- [ ] Fill in [REINDEX_EMAIL_TEMPLATE.md](REINDEX_EMAIL_TEMPLATE.md) and email it to
  `marketplace-publishing@cursor.com`. Do not submit the marketplace form again.
- [ ] Add a row to [REINDEX_LOG.md](REINDEX_LOG.md) with the same version and full commit SHA, and
  get it onto `main`. This commit comes after the one you requested and does not need a re-index.

## After the request

- [ ] Cursor has no status page for publishers. Treat the request as pending until Cursor confirms
  the re-index or you can see the new version's changes in Grok Bot.
- [ ] When it is live, update the request's row in [REINDEX_LOG.md](REINDEX_LOG.md).

This repository is public. Keep customer data, credentials, and security or incident details out of
these files.
