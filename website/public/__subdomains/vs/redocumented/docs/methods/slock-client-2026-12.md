# slock as a working client: canvases, the gateway on Grid, and request quirks (2026-12)

**Source:** [itsfelix5/slock](https://github.com/itsfelix5/slock) at commit
`ee37e78` (2026-11-28), Felix Gao's own Slack client (SolidJS + Bun, one plugin
per feature). This pass came from Felix's `#felixs-den` thread on 2026-12-17,
where he pointed at slock's "quip protocol" work and re-shared his
`GATEWAY_EVENTS.md`.

**What was already here:** that `GATEWAY_EVENTS.md` is the same file as
[`gateway-events-2026-10.md`](gateway-events-2026-10.md) (diffed line by line;
this repo's copy only adds its appendix), and the September method catalog he
linked is [`slock-debundle-2026-09.md`](slock-debundle-2026-09.md). Every Slack
method slock calls is already in `data/methods.json`, and all 38 gateway event
types slock handles are already in the gateway doc (its only extra, `_status`,
is slock's own frame to its browser, not a Slack event).

**What is new here:** how slock actually reads and edits canvases (the Quip
document protocol under `/canvas/-/`), how it opens the realtime socket on an
Enterprise Grid org where `rtm.connect` is refused, and the small request
details it had to copy from the real web client.

**Verification level:** read from slock's source. slock is a client Felix uses
against the Hack Club Grid org, so these are request shapes that work for him;
**this project did not live-call any of them.** Field numbers below are
protobuf field numbers as slock decodes them (slock uses a raw decoder, not a
`.proto`).

## Credentials and the API call

slock keeps `{ domain, token, route, slackSession }`: `domain` is
`*.slack.com` or `*.enterprise.slack.com`, `token` is the `xoxc-` session token,
`slackSession` is the `d` cookie (`xoxd-`), and `route` is `"E…:T…"` (the
enterprise id first, the team id last). Every Web API call is:

```
POST https://{domain}/api/{method}?slack_route={route}
Cookie: d={xoxd}
Content-Type: application/x-www-form-urlencoded

token=xoxc-…&<params>
```

with a 15 s timeout (60 s for uploads). Array params are sent as repeated keys.

**Multipart only:** `activity.archive`, `activity.markRead`, `conversations.view`,
`saved.get`, and `messages.list` when it carries `message_ids` are sent as
`multipart/form-data` instead of urlencoded. slock's own guide says why this
matters: "Internal Slack endpoints return `{"ok":true}` even when they ignore
your params. Copy the real web client's request instead of guessing."

**Edge API:** `POST https://edgeapi.slack.com/cache/{enterpriseId}/{path}` with a
JSON body that carries `token` and `enterprise_token` (both the xoxc token) and
the `d` cookie. slock calls `channels/info` with
`{"updated_ids": {"C…": 0}}`, a second accepted shape beside the
`{"ids": [...]}` form in [`edge-api.md`](edge-api.md) (not compared live here),
and `channels/search` with
`{ check_membership: true, count: 40, default_workspace: "T…", filter: "xws",
fuzz: 1, include_record_channels: false, query }`.

## Request shapes for methods the catalog has no params for

| Method | Args slock sends | Reply fields it reads |
|---|---|---|
| `conversations.searchLinks` | `channel_id`, `page`, `query`, `sort: "timestamp"`, `sort_dir: "desc"` | `items`, `pagination.total_count` |
| `saved.get` (multipart) | `items`: JSON `[{ item_id, item_detail: "", item_type, ts }]` | |
| `usergroups.search` | `count`, `query` | `usergroups[].{id, handle, name, user_count}` |
| `quip.getControllerInitData` | none | `quip_user_id` (needed as the comment author id, below) |
| `quip.history.getVersions` | `file_id`, `limit: "300"`, `reason: "quip-history"` | `versions[].{author, created_ms, is_comment_only, sequence, version_id}` |
| `quip.history.restoreVersion` | `file_id`, `reason: "quip-history-restore"`, `sequence`, `version_id` | `created_version_id` |
| `quip.thread.synchronize` | `channel_id`, `thread_ts` | Grid answers `team_is_restricted` for a workspace token; slock ignores it because the reply is already posted |
| `quip.thread.archive` / `unarchive` | `channel_id`, `thread_ts` | resolves / reopens a canvas comment thread |

Others it uses with known shapes: `activity.feed` with
`{ archive_only, automations_only, exclude_automations: "false",
is_activity_inbox: "true", limit, mode: "chrono_v1",
only_salesforce_channels: "false", priority_only: "false", types,
unread_only, cursor? }`; completing a reminder with `saved.update
{ date_due: "0", item_id, item_type: "reminder", mark: "completed",
todo_state: "completed" }`; `saved.list { limit: "40" }`;
`users.prefs.setNotifications { channel_id, global: "false", name, value }`;
`apps.home.dispatchOpenEvent { id, service_team_id, type: "home" }`.

## Canvases: the Quip document protocol

A canvas is a file (`F…`) backed by a Quip thread. The steps:

1. `files.info { file }` gives `file.quip_thread_id` and access. slock maps
   `access` `write`/`owner` to edit (comment-only if `is_locked`), `comment` to
   comment, anything else to view.
2. **Load** the document:

   ```
   POST https://{domain}/canvas/-/load-data/editor/1
   Cookie: d={xoxd}
   Content-Type: application/x-www-form-urlencoded

   request_binary=<base64 protobuf>&token=xoxc-…
   ```

   `request_binary` is `{1: threadId, 3: {1: 1, 2: threadId}, 5: "editor", 6: page}`
   (`page` = 1). The reply is binary protobuf. Errors are HTTP errors whose JSON
   body has `error_description`.
3. **Decode:** root field 2 → field 2 is the document. In it, `3.1` is the
   thread id, `6.1` the document id, `6.42` the "shard chars" (fall back to the
   first 3 characters of the document id), and repeated field `7` is the list
   of section records.
4. **Edit:**

   ```
   POST https://{domain}/canvas/-/edit-document
   data_binary=<base64>&document={documentId}&retry_count=0&sequence=1
   &session=<12 hex chars>&thread={threadId}[&title=…]&token=xoxc-…
   ```

   `data_binary` is repeated field 1, one section record per change. HTTP 400
   means the content was rejected.
5. **Old versions:**
   `POST /canvas/-/call-handler/load-document-version` with `handler=114`,
   `secret_paths={}` and `request_binary` = `{1: threadId, 2: documentId,
   3: versionId, 5: sequence}`. The records sit at path 1 → 1 → 1.

### Section records

| Field | Meaning |
|---|---|
| 1 | section id (`temp:C:{shardChars}{25 hex}` for new ones) |
| 2 | sequence |
| 3 | deleted (bool) |
| 8 | position (a sort key, below) |
| 9 | type |
| 10 | style |
| 11 | section class (`1` = control record: embeds, mentions, comments) |
| 12 | content: `12.1.1` HTML text, `12.58.1` the title, `12.30` a table |
| 13 | parents: `13.1` parent id, `13.4` container style |
| 14 | label |
| 16 | attrs: `16.1` indent, `16.2` checked, `16.4` = 0 |
| 19 | `true` on writes |
| 21 | path / anchor (records sort by `21`, else `8`, else `1`) |
| 25 | `1` on writes |
| 29 | layout parent |

Types: text 0, list 1, image 2, divider 16, columns 26, table 33, file 56,
title 64, callout 69, quote 71. Styles: paragraph 0, h1–h6 = 1, 2, 3, 39, 40, 41,
code 4, bullet 5, ordered 6, checklist 7, image 11, divider 18, columns 21,
table 28, file 44, title 48, callout 49, quote 50. Text is HTML with `&`, `<`, `>`
escaped. Quote and callout wrapping is a layout attribute string such as
`quote` or `callout:{color}`, joined with `/`.

Tables (`12.30`): rows in `1` (`{1: id, 2: key}`), columns in `2`
(`{1: id, 2: key, 3: width as double}`), cells in `3`
(`{1: cellId, 2: rowId, 3: colId, 4: contentId}`). slock repairs a corrupt
`r?w:` row-key prefix to `row:` when reading.

**Positions** are strings that sort lexicographically. To insert between two
neighbours slock increments the left one's last character (`Z` rolls to `a`,
`z` carries), else decrements the right one, else appends `aaaa` to the left,
else uses the right with its last character dropped plus `Aaaaaaa`; `aaa` is
the default for an empty document.

**Control records** (class 1, path `aaaaaaa:temp`):

| Embed | Type | Payload field | Value |
|---|---|---|---|
| comment annotation | 9 | 7 | author = `quip_user_id` from `quip.getControllerInitData` |
| user mention | 50 | 44 | `su:U…`, label `<a  href="https://{domain}/team/U…">@name</a>` |
| channel mention | 49 | 42 | `sc:C…` |
| custom emoji | 54 | 48 | `{2: name, 3: "se:name/E…", 4: url, 5: 18, 6: slack-imgs proxy url}` |
| date | 68 | 62 | `{1: epoch ms}` |
| file | — | 54 | `54.2` = file id |
| link card | — | 56 | `56.3` url, `56.4` title |

### Comments

Each canvas has a hosted channel whose id is the file id with `F` swapped for
`C`. A comment annotation `temp:C:X` is the message thread `Qpc:t:C:X` in that
channel. slock finds comment roots with `conversations.history` (messages that
have `document_comment.thread_id`), reads a thread with
`conversations.replies { channel, inclusive: "true", limit: "1", ts,
content_snippet: <JSON quote of the annotated text> }`, then calls
`quip.thread.synchronize` after replying and `quip.thread.archive`/`unarchive`
to resolve.

## The realtime socket on Enterprise Grid

slock's comment: "`rtm.connect` fails with `enterprise_is_restricted` on
Enterprise Grid, so we mirror the web client's gateway URL." It connects
straight to:

```
wss://wss-primary.slack.com/?batch_presence_aware=1&enterprise_id={E…}&flannel=3
  &gateway_server={teamId}-{1|2|3}&lazy_channels=1&no_query_on_subscribe=1
  &slack_client=desktop
  &start_args=?agent=client&org_wide_aware=true&agent_version={now ms}&eac_cache_ts=true
    &cache_ts=0&name_tagging=true&only_self_subteams=true&connect_only=true&ms_latest=true
  &sync_desync=1&token=xoxc-…
Cookie: d={xoxd}
```

(`start_args` is one URL-encoded value; `teamId` falls back to the enterprise
id.) Keep-alive: `{"id": <now>, "type": "ping"}` every 30 s; treat 90 s of
silence as a dead socket; reconnect with 2 s backoff, 60 s max, 30% jitter.

**Wait for `hello` before subscribing.** slock: "Slack silently drops
subscriptions sent before its hello, even on an open socket." After `hello` it
sends:

- `{"type": "presence_sub", "ids": [U…]}`
- `{"type": "subscription_update", "subtype": "user_change_subscribe_request", "ids": [...]}`
  and the same for `dnd_invalidated_subscribe_request` (and `…_unsubscribe_request`),
  at most 100 ids per frame
- `{"type": "temp_channel_sub", "channel_id": "F…"}` per open file (canvas)
  to get its live events, `temp_channel_unsub` to stop

Other frames it sends: `{"type": "presence_query", "ids": [...]}`,
`{"type": "tickle", "reason": "focus"}`, and typing (below).

**Typing:** `{"channel": "C…", "id": <now>, "thread_ts": "…"?, "type": "typing"}`,
at most once every 3 s per composer, only when the user changes non-empty text.
This is the outgoing frame [`realtime-websocket.md`](realtime-websocket.md)
could not find in the web client bundle; slock sends it, with `thread_ts` for
thread replies, from a client Felix uses daily.

The lists behind this page (handler ids, frames, methods and errors) are regenerated from every new client build in [`mined-canvas-gateway-tasks.md`](mined-canvas-gateway-tasks.md).
