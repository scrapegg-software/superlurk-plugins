# OpenAI submission status

**0.3.9 — 27 November 2026:** this version synchronizes the canonical OpenAI package, its generated Codex projection and the Claude Code marketplaces at 0.3.9. It includes the 0.3.8 changes, prepared on 16 November but never published (the current Claude Code native-versus-web search guidance), and the free empty results rule of 27 November 2026. It is published for manual installation from the public plugin-only repository; the existing directory drafts remain 0.3.7 and unsubmitted. Actual client acceptance is a separate gate. The current OpenAI design remains on hold; no adapter is included. The eight tools, OAuth/browser login and charging from the connected Superlurk account are unchanged. This source says that a search with no results is free, up to 5 a day, and uses its quoted credits after that, the rule the service follows from the workflow release on; customers get that wording in a plugin version after 0.3.9.

**Current checkpoint — 16 November 2026:** version 0.3.7 is manually available from public plugin-only main
`c9c36333b430577ec9d6eb372cbe9e4ebfe3a10f` and uploaded to the existing OpenAI and Claude drafts. Neither
directory listing is submitted or published. The database recovery migration is applied. The r0039 widget
rollout has partial actual-host evidence; complete widget and retained-client acceptance remain open. A later
customer fix is still being qualified, so final source pins, archives and deployment must be reconciled before
further paid testing. Earlier source-bound allowances do not transfer automatically.

OpenAI's operation-exposure, accepted reviewer-access and existing-wallet policy questions remain unresolved.
The final five positive/three negative cases, real walkthrough URL, current MCP scan and complete review
information remain required. No password feature, reviewer bypass or reduced client scope is selected.
Detailed deployment and test receipts are retained in the private application repository and omitted from this
package. Older preparation and compliance statements below retain their original dates.

<details>
<summary>Historical preparation, observations and submission guidance through 14 November 2026</summary>

**0.3.7 status: Prepared source metadata.** Free saved-item reading pages keep saved rows, whole identities
and links reachable; clients follow the returned `pages` and `page_size`. Supported TikTok profile source URLs
are restored from validated public handles. Terminal `run_search` replies report the settled charge rather than
the earlier reservation; replayed starts and status/saved-item reads remain free.

Group status polling follows the outer state, including mixed `partly_done` outcomes, and retains completed
results against stale running snapshots. Automatic reads use one two-minute budget per run in the widget
context, at least ten seconds between reads, server rate-limit delays, and visibility/page lifecycle pauses.
An explicit free status check does not reopen that automatic budget. No actual production caller is attributed
by these source fixes. Final source freeze, archives, rollout and client readbacks are pending. No 0.3.7 public
release, directory upload, submission or approval is established.

**Current observed distribution and drafts, 14 November 2026:** public plugin-only Git main
`1b0eb25694bde497767367f85e4e7c58a6817e71` supplies the 0.3.6 manual-install candidate. The company OpenAI
0.3.6 draft was reuploaded and read back at 13:15 UTC: four skills passed, the existing MCP app is Authorized and
the domain is verified; it is not submitted or published. Claude's existing bundle scanned the same public
0.3.6 source with seven checks passed and five warnings; it remains unsubmitted. Its one unregistered MCP
server is optional for bundle submission; the separate connector listing remains unsubmitted/unverified.
The source version does not invent a separate portal version label. Historical observations below retain their dates.

Before an authorized future draft replacement, preserve the same company publisher, app, MCP endpoint,
OAuth, verified domain, countries and translations; inspect that review has not started. The 0.3.6 readback
has all supported countries, no translations, four skills and eight tools. The category finding was non-blocking.
Reupload resets attestations and does not rescan the server or execute cases.

OpenAI Support case **19960253** still needs determinations on generic catalog-operation exposure, code-free
reviewer access versus the email-code portal option, and existing-wallet eligibility/indirect upsells. Do not
resend the questions. `review.commerce: false` declares no in-app checkout; it is not a policy exception.
The required walkthrough URL is blank; a script or screenshots are not a recording. The MCP scan is old and
Needs attention, not a current pass. No review cases ran in the 13:15 UTC segment; expected cases are not passed
cases. Reviewer initialization/sample data and the final five positive/three negative vendor cases remain
unqualified until actually verified against the saved release. Legal attestations remain unchecked for the owner.

The current dc4/r0036 campaign must stop and reconcile before source rollout. Review/merge the saved-row,
settled-charge reporting and group-polling fixes on the then-current UI main before freezing 0.3.7. Root reported continuity PASS for backend `dc4e58c6` and web `a586eb90`; this is not a 0.3.7 deployment.
Keep all earlier archives and actual receipts version-bound. The owner replaced the remaining exhaustive live
catalog gate with a source-bound representative selection; exhaustive offline coverage remains and product
capabilities are retained. No per-endpoint live pass or complete client acceptance follows from that change.
Actual retained-client, billing/isolation/OAuth/lifecycle and vendor cases keep their own evidence requirements.
iOS access is unavailable; Android was omitted from the campaign by the owner. Neither is a native-device pass.

<details>
<summary>Historical preparation and coordination record, before the later 0.3.6 draft reupload</summary>

The following retains its original source, versions and observations. It is not the current draft, deployment,
budget or submission status; use the current checkpoint above. In particular, older 0.3.5 draft statements and
a mandatory connector-first sequence are superseded. Historical receipts are unchanged.

**Source candidate 0.3.6:** quote-only warning/balance disclosure and discovery guidance are being qualified
locally. The public Git distribution and existing vendor drafts remain 0.3.5; no update, submission, publication
or production deployment is established by this candidate. Historical checkpoints below keep their original
versions and dates.

**14 November 2026: the company 0.3.5 draft is uploaded, not submitted or published.** The verified company
owner publishes as **Scrapegg Software Private Limited**. Four skills passed package checks. Version 0.3.5
adds MIT licensing, preserves the upstream validation schemas' Apache 2.0 notice and uses the public
[plugin-only repository](https://github.com/scrapegg-software/superlurk-plugins) at reviewed commit
`882e65ec6e202a5e8b9a9e0be01929795c6ade22`. The application repository stays private. Package checks and
business verification do not establish a completed client journey or review acceptance.

The internal 12 November production report (private application repository; omitted from this package)
records the earlier private 0.3.2 upload. Preserve it as historical ingestion evidence; it does not describe the
current company draft or certify refreshed widgets. Internal release-next-steps and dated coordination records
retain the source/deployment boundary separately from this package.

## Resolve the OpenAI review gates

OpenAI Support case **19960253** has a human response, with no subsequent determination observed in the latest
approved browser check. It is not a formal rejection or preapproval. Support already has the three questions
and said they need not be resent:

- **Operation exposure:** current [tool guidance](https://developers.openai.com/plugins/plugin-guidelines#tool-independence-and-exposure)
  requires individually exposed model-callable operations and disallows discovery/selection plus a generic
  executor enabling operations not individually exposed for review. Superlurk's catalog → generic quote inputs
  → executor structure needs a review-team determination or an explicitly selected adapter design. Eight named
  tools, owner-bound quotes and spending controls do not establish an exception. Preserve the shared eight-tool
  backend/accounting contract for other clients; a fixed-capability OpenAI adapter is not implemented or approved.
- **Reviewer access:** the portal offers email-code sign-in, while the
  [written submission requirements](https://developers.openai.com/plugins/deploy/submission#complete-review-information)
  require a dedicated sample-data account that works without email/SMS codes, magic links or MFA approvals.
  Support has not confirmed that option as an exception or confirmed first-time account initialization. Ordinary
  customer OAuth continues to reuse the website's Google/email-code login. No password feature, special bypass,
  personal customer credentials or session tokens are authorized. The optional profile tool is not a prerequisite
  for this login; do not add a ninth tool merely for authentication.
- **Existing-wallet eligibility:** current [commerce guidance](https://developers.openai.com/plugins/plugin-guidelines#commerce-and-monetization)
  permits existing subscription entitlements but prohibits digital credit/service sales and indirect upsells.
  Existing prepaid-wallet deductions have no confirmed exception. Review the shared errors, OpenAI skills,
  test-case copy and price widget that say “Top up in Superlurk”; plain text without checkout links is not an
  established exemption. Do not change billing or declare this model accepted without the required decision.

## Qualify the submitted release

The shared ChatGPT/Codex identity contains one MCP server and four skills. The five positive and three negative
cases in `plugin.json → extensions.com.openai.review.test_cases` describe expected behavior, not completed tests.
Run each case from a clean actual client against the final pinned release and retain sanitized evidence. The
saved-comment follow-up case needs an owned YouTube comment result with an eligible Replies item; prepare it
through the ordinary quoted path within the exact approved allowance rather than inventing provider context.

Before submission:

- Reconcile the source, schema, catalog, capability state, deployed API/worker/scheduler and artifact versions and
  hashes. The initial `400ea6a7` API clock rollout and `r0036` catalog alignment passed, including authenticated
  exhaustive discovery and a strict 16-sample/900-second watch. The later 0.3.6/widget/0061 source candidate still
  requires its own production and client readbacks. Preserve historical receipts at their original source and time.
- Complete real install, sign-in, quote/decline/approve/run/poll, saved-result reuse, bulk, follow-up,
  continuation/refresh, export, restart, token refresh, isolation, revocation and package lifecycle checks for every
  retained client surface. Public Codex 0.3.5 installation and bounded CLI balance/results reads are supporting
  evidence, not full desktop/IDE/ChatGPT acceptance. Native-device gaps remain blockers under the retained scope.
- Validate `https://mcp.superlurk.com/mcp`, its eight tool definitions, resource metadata, authorization issuer,
  callback and CIMD/DCR behavior over public HTTPS. Reconnect through browser login where required. No credential
  or bearer token belongs in the package. New connections have no daily-cap selector/default cap; legacy capped
  grants retain their existing limits.
- Re-run the actual portal MCP scan against the final deployment and inspect each tool's live/held findings,
  including the upstream MCP-schema/OpenAI-extension mismatch. Earlier scans and local projected-schema checks
  do not establish current portal acceptance.
- Check the verified publisher's website, contact, privacy and terms URLs in `interface`. Review actual data
  categories, purposes, retention, deletion/revocation, provider authorization and disclosures before attestation.
- Verify the exact built and shipped Midnight Studio template hashes and content-hashed resource URIs, refresh
  host metadata and start a new conversation. Exercise 20 layouts and 25 network labels, safe images/links,
  spacing/columns/buttons, narrow/light/dark, keyboard/accessibility, table/fullscreen, restored state,
  quote expiry, repeated clicks and interrupted/partial-bulk/error cases in actual hosts. Test MCP Apps and the
  OpenAI bridge separately, retaining complete text/structured fallback. Synthetic renders remain separate evidence.
- Check both CSP conventions and the OpenAI widget origin. Fetch/connect lists stay empty; price/results may load
  images only through the signed first-party `https://img.superlurk.com` relay. Balance keeps an empty resource
  list. Do not add provider domains or wildcards. Read back `MCP_WIDGET_DOMAIN=https://superlurk.com` through
  `openai/widgetDomain`. The shared server does not inject host-specific standard `ui.domain`. Confirm nested
  standard UI metadata and both CSP conventions. Earlier separate-widget-subdomain proposals are historical.
- Preserve the existing domain-verification challenge. If a new one is required, use the exact prescribed origin
  and value without overwriting another plugin's challenge. Keep challenge values outside the package.
- Qualify reviewer access once its supported route is confirmed. The dedicated reviewer Auth identity is prepared;
  ordinary first sign-in/product initialization, a populated sample-only account, usable access and allowance
  remain unqualified. Enter accepted access information only in the secure portal review fields, never in the ZIP
  or chat. Do not share a real customer account or fabricate an ordinary first login.
- Record the real ChatGPT test cases and functionality with an accessible video walkthrough. **No demo recording URL is established.** Set `review.demo_recording_url` only when it exists, then rebuild/revalidate
  the versioned artifact. Personal 0.3.2, Copilot screenshots and synthetic renders do not establish this journey.
- Inspect all imported 0.3.5 fields, package checks and final MCP findings. Complete accurate review details,
  five actual positives, three negatives, screenshots and release notes. Submit only after retained claims pass
  or the owner explicitly changes scope. Review new binding agreements with the owner at the time of acceptance.
  Approval, publication and public-directory installation verification are later distinct stages.

## Budget and final declarations

The distinct second QA identity has been supplied; its isolation checks still need evidence tied to the tested
release. The existing two-operation reviewer allowance remains **2 credits / USD 0.002 / two physical provider
HTTP attempts**, unspent, limited to the exact Reddit standing-desks and YouTube comments cases in the internal
release-next-steps record (private application repository; omitted from this package). Rebind technical prerequisites before execution; it does not
approve a larger campaign, retries, refresh, continuation, replacement or top-up. Generate a complete final
catalog/client preflight before seeking any larger credit/provider-dollar ceilings. Historical totals, authored
reservations and fixture success are not execution approval or full-catalog acceptance.

Country targeting and translations are omitted rather than guessed; confirm them in the portal before publication.
`review.commerce: false` is the developer's declaration that no purchase flow exists, not a platform decision that
wallet debits or indirect credit-purchase prompts comply. Retain the actual determination with the submission receipt.

Reference: [OpenAI upload and submission guide](https://developers.openai.com/plugins/deploy/submission).

</details>

</details>
