# Superlurk plugins

This repository contains the Superlurk plugin files only. No access to the private application repository is required.

Version 0.3.11 adds public search and workflow support for ten Chinese platforms. The source commit is `0f49c0ab8710fb821952f7f71ffbadeba16947f9`. [File checksums](./SOURCE.json)

Install from the public repository:

```sh
codex plugin marketplace add https://github.com/scrapegg-software/superlurk-plugins --ref main --json
codex plugin add superlurk@superlurk-release --json
claude plugin marketplace add https://github.com/scrapegg-software/superlurk-plugins --scope user
claude plugin install superlurk@superlurk-release --scope user
```

For an extracted release directory, use `.` as the marketplace source and omit Codex's `--ref main` option.

The Codex marketplace selects `plugins/codex`, the generated transport compatibility projection of the same Superlurk identity, version, skills and icon. `plugins/openai` is the canonical ChatGPT package and retains its OpenAI OAuth extension; it is not a second Codex install.

Restart Codex, then run `codex mcp login superlurk`. In Claude Code, open `/mcp`, select `plugin:superlurk:superlurk`, and choose Authenticate. Sign in to your own Superlurk account in the browser; OpenAI or Claude account sign-in is separate. Never paste tokens in chat. Use either the plugin connection or a direct MCP connection in a test session, so tools are not duplicated.

## Searches and workflows

Ask your assistant to list current searches for RedNote (Xiaohongshu), Douyin, Weibo, Bilibili, Zhihu, WeChat, Kuaishou, Toutiao, Xigua or Pipixia. Each search describes the public records it can return and shows its credit quote before it runs.

Use the workflows skill to find a ready-made workflow, see its maximum cost and read a saved report. A search with an empty result is free up to five times a day. Later empty results use the quoted credits.

These packages are available for manual installation. The hosted MCP endpoint also serves clients connected directly. App stores and third-party directories manage their own listings.

## License

Superlurk's plugin files are licensed under [MIT](./LICENSE), copyright 2026 Scrapegg Software Private Limited. Vendored validation schemas retain Apache 2.0; see [third-party notices](./THIRD_PARTY_NOTICES.md). The private application repository, hosted service and customer/provider data are outside this plugin-only distribution.
