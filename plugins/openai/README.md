# Superlurk for ChatGPT and Codex

Ask your assistant to list the searches currently available on the network you need. Try a WeChat article by link, a Douyin video with its comments, a Bilibili creator profile, or posts about a phrase on Weibo. Other guides cover RedNote image notes, Kuaishou videos, Zhihu questions, Toutiao articles, Xigua videos and Pipixia posts. Each search lists its inputs and shows a credit quote. [Platform guides](https://superlurk.com/platforms#chinese-platforms)

For a report with sources, ask the assistant to find a workflow such as Douyin video topics or WeChat article monitor. It can show which searches the workflow runs and quote the maximum cost for your brief. The hosted server has 14 tools. Only `run_search` and `start_workflow` spend credits. The website and the plugin share your Superlurk account, balance and saved results. [Workflow directory](https://superlurk.com/research-workflows)

The manual-install packages are published by Scrapegg Software Private Limited. The public repository records the version, source commit and file checksums of the package available to install. [Public plugin distribution](https://github.com/scrapegg-software/superlurk-plugins)

## Plugin-only distribution

To install Superlurk in Codex, add the public marketplace and sign in to the hosted server.

```bash
codex plugin marketplace add scrapegg-software/superlurk-plugins --json
codex plugin add superlurk@superlurk-release --json
codex mcp login superlurk
```

The distribution's `plugins/openai` folder is the canonical ChatGPT package, and `plugins/codex` is its generated
Codex transport projection. Install one intended Superlurk connection. ChatGPT uses the OpenAI directory package
and its own connection flow; adding the Codex marketplace does not install it in ChatGPT.

## Package and developer checkout

| Component | Purpose |
| :-- | :-- |
| `plugin.json` | Portable identity, OpenAI listing, onboarding and five positive/three negative review cases. |
| `mcp.json` | Streamable HTTP connection to `https://mcp.superlurk.com/mcp`. |
| `skills/setup` | Browser sign-in and free discovery/balance checks. |
| `skills/search` | Discovery, exact prices, approval, bulk and contextual follow-ups. |
| `skills/results` | Free history and saved pages; separately quoted load-more and refresh. |
| `skills/balance` | Credits, plan and optional connection cap. |
| `skills/workflows` | Ready-made workflows: find, read, quote, start only after approval, and present the report with its sources. |
| `assets/icon.png` | Existing Superlurk Dome mark, copied from the repository's existing square Claude plugin icon. |
| `validation` | Offline checks and unchanged, hash-receipted upstream schemas. |

OAuth prefers CIMD and leaves the runtime's DCR fallback available. Discovery supplies endpoints
and scopes; no client ID, credential, token, header, environment secret, lifecycle hook or
registered application ID is embedded. The server's tools are listed in `docs/integrations.md` §4, independently of the
number of social networks. Its ChatGPT UI resources are hosted by that
server from `integrations/chatgpt-app`; the package does not duplicate the templates.

The repository marketplace is `.agents/plugins/marketplace.json`, named `superlurk-local`,
with `source.path: ./integrations/codex-compat-plugin` relative to the **repository root**.
That generated Codex projection has this canonical package's identity, version, skills and icon;
only its MCP transport declaration differs for older Codex compatibility. The canonical package
in this folder retains ChatGPT's documented OAuth extension. There is one authoring package and
public Superlurk identity, with separate client artifacts.

For a developer application-repository checkout only, install the local Codex artifact from that repository root:

```bash
codex plugin marketplace add . --json
codex plugin add superlurk@superlurk-local --json
codex mcp login superlurk
```

Complete browser authentication in your own Superlurk account. Restart the desktop app after a
local package refresh and start a fresh chat. Release ZIPs have their own `superlurk-release`
marketplace and installation README. The Codex-only ZIP includes that marketplace wrapper;
the OpenAI ZIP contains the canonical package for ChatGPT packaging and review. Installation,
authentication and actual workflows still require separate observations in each client.

Use the packaged setup workflow after installation. If a standalone Superlurk MCP connection
already exists, select one connection path for testing and avoid duplicate registration. Never
paste secrets into chat. A successful free setup check proves discovery and balance access;
quote/run, rich UI, token refresh, restart persistence and revocation need their own evidence.

Sign in to your own Superlurk account through the client's browser flow. Your ChatGPT or Codex
account sign-in is separate. Every Superlurk plan, including free, can connect, and all authorized
clients use your existing Superlurk wallet, usable free or paid credits, prices and saved results.
A plan does not replace the usable credits needed for a paid run. At zero balance you can still
connect, discover searches, check balance and read your own saved results for free.

Eligible people may claim 10 trial credits, valid for 30 days, after completing Superlurk's existing
website email/CAPTCHA browser verification. This is a one-time trial per person, checked against
the account, verified email, source IP and browser, rather than an allowance per plugin or connection.
Installing or connecting the plugin does not guarantee a grant. Complete any pending verification
on the Superlurk website and check the returned balance. Plans and top-ups are purchased only on
the website; never paste credentials or payment details into chat.

### Older Codex compatibility projection

Codex CLI 0.162.1 rejects the documented OpenAI OAuth extension in a portable
`mcp.json` server entry. Keep this canonical package unchanged for ChatGPT. Generate
its Codex transport projection into a fresh ignored directory with:

```bash
python integrations/openai-plugin/validation/codex_projection.py .local/plugin-release/codex-projection
```

The generated bundle retains the same plugin name, version, manifest, skills and
icon. Only `mcp.json` changes to the standard Streamable HTTP URL declaration.
The same backend still requires browser OAuth, discovered by the host; the projection
contains no token or alternate backend. It does not complete login or prove runtime
acceptance. Register its generated directory in an isolated local marketplace to test
the bundled server, then use `codex mcp login superlurk` when authentication is authorized.
Do not create a second direct MCP entry as a substitute for the plugin test.

This is a generated compatibility artifact from one authoring package and identity,
not a separately maintained public plugin. Its runtime, OAuth and paid workflow
evidence remain separate from the canonical package's validation.
The checked-in `integrations/codex-compat-plugin` contains eight runtime members: seven canonical copies and
portable `mcp.json`. Release packaging verifies every member against the canonical source and rejects stale
skills, identities or transport settings. Regenerate it after any canonical content or version change.

## Validate locally

From the repository root, with its locked Python dependencies available:

```bash
PYTHONPATH=services/python python integrations/openai-plugin/validation/validate.py
PYTHONPATH=services/python python -m pytest tests/test_openai_plugin.py -q
```

The validator uses the unchanged upstream Agent Plugins 1.0.0 schemas captured in
`validation/upstream/provenance.json`. **Known external mismatch:** the published MCP schema
currently rejects the OpenAI server `extensions` object that OpenAI's packaging guide
requires for OAuth configuration. We validate the portable MCP projection against that schema
and the OAuth object separately against OpenAI's documented fields. The report explicitly does
not claim full upstream MCP schema acceptance or portal acceptance. Do not remove OAuth or
silently alter the upstream schema to hide this mismatch.

Schema validation, skill checks, fixture execution, real client tests, live provider tests,
portal scanning, review and publication are distinct statuses. See [SUBMISSION.md](./SUBMISSION.md)
for the remaining public-release gates.

## Charging and limitations

`run_search` and `start_workflow` are the only spending tools; each requires an exact quote and authorization. A valid
empty answer is free, up to 5 a day, and is charged after that; provider/input failures and reusing your own saved results are free. New plugin connections default to no daily connection cap; the usable wallet balance still
limits spending. Existing connection caps remain enforced. Purchases stay on the website. The MCP
tools cannot publish social posts, buy credits, create monitors, or invoke server exports.

Native data and web-discovered pages are labeled separately; web sources do not supply native
likes, views or follower counts. Available networks, searches and prices come from discovery,
not a number hard-coded into the skills.

Official references checked for this package on 12 November 2026:
[packaging](https://developers.openai.com/plugins/build/plugins),
[authentication](https://developers.openai.com/plugins/build/auth), and
[submission field reference](https://developers.openai.com/plugins/deploy/submission).

## License

Superlurk's plugin files are licensed under [MIT](./LICENSE), copyright 2026 Scrapegg Software Private Limited. The hosted service and provider/customer data are outside this package; service use remains subject to Superlurk's terms.

Vendored validation schemas retain their Apache 2.0 license; see [third-party notices](./THIRD_PARTY_NOTICES.md).
