# Locally installed Slack, statically analysed (2026-12-15)

A static-only pass over this Mac's installed Slack (`/Applications/Slack.app`,
version 4.53.304). No live calls, no existence oracle, no credentials touched.
Goal: fill gaps in `../data/methods.json` -- chiefly `params_observed` -- and
check for method names the remote miners (`sdmp`, `3kh0/slack-datamine`) have
not catalogued.

## What was analysed

- **`app.asar` extracted** (927 files): Electron shell only -- `dist/*.bundle.js`
  preload/main-process code, locales, fonts, sounds. It contains **no Web API
  method strings at all**, as expected: the desktop shell loads the web client
  remotely and this archive is just the native/Electron wrapper.
- **Service Worker `CacheStorage`**
  (`~/Library/Application Support/Slack/Service Worker/CacheStorage`): 2,522
  cache records. Each record stores the request URL followed by the response
  body in plain text, so the bodies carve out directly: **1,644 unique `.js`
  chunk URLs, all on `a.slack-edge.com`** (bv1 / gantry-v2 rspack chunks,
  ~52 MB carved). This is the web client exactly as this logged-in client has
  loaded it -- including gantry-v2 chunks (Quip/Canvas, slackbot, generated
  API types) that the public chunk miners may not reach.
- **Native executable** (`Contents/MacOS/Slack`) through
  `kuna strings` with a method-name filter: no method-shaped strings (the
  executable is a launcher; the shell logic is the JS above). `kuna` cannot
  parse `app.asar` or bare JS files ("Unknown file magic"); wrapping JS in a
  minimal ELF for `kuna strings` works but buys nothing here, so the mining
  below is direct chunk parsing. `kuna` was useful as a quick negative check
  on the native binary, not as the main tool.

## How the params were mined

The same fetcher mechanism `sdmp` uses (see `datamine-2026-10.md`): a shared
helper registers fetchers as `("usergroupsCreateFetcher","usergroups.create")`,
the fetcher is exported from its module under a minified property name, and
other modules import that module and call the property with an object literal,
e.g. `(0,E.Qz)({reason:"folder_detail_add_file",folderId:e,fileIds:[i]})`.

Attribution has to be module-resolved: export property names (`Qz`, `NM`,
`p6`, ...) are minified per module and collide freely across modules, so a
call is only attributed when the importer's module alias resolves to the
module id that exports that property for that fetcher. Top-level keys of the
first object-literal argument at each call site were recorded as
`params_observed` (name, literal-value type hint, site count), exactly the
existing `sdmp` fields' semantics. Spread/computed arguments are invisible,
as before.

## Results

### No new method names

- Every fetcher-defined method in the local chunks (~190) is already in the
  catalog. The local client is the same surface `sdmp` mines remotely.
- 172 new quoted dotted-string candidates turned up in a naive
  `"namespace.method"` sweep; **every one is a false positive**, in a handful
  of obvious classes: design-token names (`color.plt.flamingo.60`,
  `space.150`, `transition.duration.long`), media codec strings
  (`avc1.42e01e`, `mp4a.40.2`, `com.widevine.alpha`), DRM/HLS identifiers
  (`com.apple.fps`, `org.w3.clearkey`), syntax-highlight scopes
  (`source.json`, `meta.structure.dictionary.value.json`), and misc library
  strings (`react.element`, `sqlite3.wasm`, `v3.32.0`). None is a Slack API
  method. They are recorded here so the same dead end isn't re-walked.

### 64 new `params_observed` keys on 27 methods

Merged into `../data/methods.json` (and reflected in the `Params` column of
`INDEX.md` for the 17 methods that had none). Sites in parentheses; "first" =
the method had no `params_observed` at all before this pass. (This pass was
first applied on the 2026-12-14 catalog, then stashed, pulled onto the
2026-12-16 sync -- 2,433 methods, catalog `params_observed` 756 -- and
reapplied cleanly: all 27 methods still gained the same keys, 17 of them for
the first time, taking the count to 773.)

| Method | Newly observed argument names |
|---|---|
| `admin.enterpriseSearch.connectors.deleteConfig` (first) | `appId` (2), `name` (2), `reason` (2), `token` (2) |
| `admin.enterpriseSearch.connectors.setConfig` (first) | `appId` (2), `configValue` (2), `name` (2), `reason` (2), `token` (2) |
| `ai.alpha.digest.markUnread` | `markAllChannelDigests` (2) |
| `ai.alpha.slackbot.skills.recordView` (first) | `fileId` (4), `reason` (4) |
| `ai.alpha.slackbot.skills.setCanvasAsSkill` (first) | `canvasFileId` (4), `reason` (4), `setBoilerplate` (2) |
| `apps.about.info` (first) | `appId` (1), `reason` (1) |
| `apps.auth.external.list` (first) | `appId` (2), `reason` (2) |
| `apps.datasources.external.delete` (first) | `datasourceId` (3), `reason` (3) |
| `apps.datasources.external.fieldreferences.list` | `asIntegrationUser` (1) |
| `apps.datasources.external.schema.resync` (first) | `datasourceId` (2), `reason` (2) |
| `client.codeChannels.getPullRequestConnection` (first) | `fileId` (2), `source` (2) |
| `client.codeChannels.submitReview` | `channelId` (2) |
| `connectableContacts.lookup` | `interactions` (2) |
| `emailConnectorSelfServe.disable` (first) | `reason` (2) |
| `folders.items.add` (first) | `fileIds` (6), `folderId` (6), `reason` (6) |
| `meetings.update` (first) | `channelId` (2), `eventLinkId` (2), `files` (6), `meetingId` (6), `reason` (8) |
| `salesHome.admin.disconnectOrg` (first) | `reason` (3), `salesforceOrgId` (3) |
| `salesHome.admin.setConfig` | `activityGlobalAction` (2), `activityTrackedObjects` (2) |
| `salesHome.workflows.list` (first) | `reason` (2) |
| `salesHome.workflows.update` (first) | `payload` (3), `reason` (3), `workflowId` (3) |
| `share.prompts.listInvokedSkills` | `abortSignal` (1) |
| `slackbot.projects.context.list` | `projectContextId` (2) |
| `slackbot.projects.threads.list` | `cursor` (4), `limit` (4), `projectId` (2), `reason` (6) |
| `slackbot.suggestions.listForDesktop` | `abortSignal` (2) |
| `userAlerts.ack` (first) | `alertType` (4), `reason` (4) |
| `users.channelSections.validateShare` | `abortSignal` (1) |
| `workflows.templates.update` (first) | `categories` (2), `description` (2), `icon` (2), `madlibsConfig` (2), `name` (2), `reason` (6), `stepsConfiguration` (4), `templateId` (6), `triggerConfiguration` (4) |

`params_known` stays `false` for all 27 -- observed names are not a schema,
and nothing here was upgraded to any stronger verified level.

### `not_in_client` discrepancies (recorded, not changed)

Five methods are present in the local chunks via fetcher definitions --
`ai.alpha.canvas.getTopicSuggestions`,
`ai.alpha.slackbot.automationGroups.delete`,
`ai.alpha.slackbot.automationGroups.list`,
`ai.alpha.slackbot.automationGroups.setActive`, and
`client.codeChannels.getPrWorkObject` -- yet carry `not_in_client: true` in
the catalog. The locally cached gantry-v2 build is not the same chunk set
`sdmp` mines from the public manifest, so the flag is left to the `sdmp`
pipeline rather than flipped from one local snapshot. The converse also
holds: `client.codeChannels.mergePullRequest` (catalogued from `sdmp`) does
not appear in the local chunks. Neither direction is evidence that a method
was added or removed server-side.

## Caveats

- One snapshot taken from a live profile on 2026-12-15; the cache spans
  multiple client builds, so "sites" counts duplicate cached copies of the
  same call site (typically 2, up to 8). Treat it as relative frequency.
- Keys are client-side argument names exactly as written in the JavaScript:
  the set is partial (spread and computed arguments are invisible), says
  nothing about which are required, camelCase names may be snake_case on the
  wire, and fetcher options that are not wire params can appear -- e.g.
  `abortSignal` on `share.prompts.listInvokedSkills` /
  `slackbot.suggestions.listForDesktop` /
  `users.channelSections.validateShare`, and `token` on the two
  `admin.enterpriseSearch.connectors.*config` methods. (Existing
  `sdmp`-sourced entries carry the same caveat, e.g.
  `skipSimpleArraySerializationInGetFormData` on `salesHome.admin.setConfig`.)
- No method was called, oracle-tested, or live-verified in this pass; the
  only databases read were the local files above.
