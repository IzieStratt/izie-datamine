# `conversations.*` — conversations

Documented `conversations.*` methods (`list`, `info`, `history`, `members`,
`replies`, `open`, etc.) are unchanged from official docs, with one gotcha
worth recording:

- `conversations.open` with `users=U...` returns a `D...` channel id for the
  1:1 DM — used throughout this project to resolve a user id into something
  `drafts.create`'s `destinations` param will accept (which rejects raw `U...`
  ids with `invalid_channel`).

### Proving who posted a message (a bot reading its own DMs)

These are documented behaviours, but the combination is easy to get wrong. The
HMojis server uses it to verify a Slack account: the user's own client posts a
one-time code in a DM with a bot, and the server reads it back with the bot's
token.

- **Author.** `conversations.history` on an IM the bot is part of returns
  each message's author in the message's own `user` field. That is Slack's
  attestation, not something the poster can forge.
- **Bot scopes.** The bot needs `im:history` and `im:read`.
- **Ruling out the bot's own posts.** Messages the bot posted carry
  `bot_id`, `subtype: "bot_message"`, or both.
- **Who the DM is with.** `conversations.info` on the IM (as the bot) returns
  `is_im: true` and `user` set to the other party. Cross-check that against
  the author.
- **Other people's DMs are invisible.** A DM between two other users isn't
  readable by the bot: `conversations.info` and `conversations.history`
  return `channel_not_found`. A client can't point the reader at a DM it
  doesn't share with the bot.
- **Users DMing the bot.** For the user to message the bot at all, the app's
  App Home needs `messages_tab_enabled: true` and
  `messages_tab_read_only_enabled: false`.
- **Verified:** relied on by the HMojis verifier in production since
  2026-09-24, and covered by tests against a Slack mock. Not independently
  probed by this project's `probe.py`.

This file also covers three undocumented additions.

## Leaving a channel (live-tested 2026-09-28)

All of this was exercised with ordinary **browser-session accounts** (xoxc + `d=`
cookie, no admin/manager rights, no app) driving `conversations.leave` across 51
separate accounts on this workspace, plus the undocumented
`conversations.bulkLeave`. Method: leave a public channel the accounts were
members of, then re-read membership with `users.conversations` and
`conversations.info` to confirm.

### `conversations.leave` — live-verified

Previously `docs-only`. Now confirmed end-to-end: **51 of 51 accounts left a
public channel they were in, 0 failures**, each with its own token.

- **Self-leave needs no special rights.** No `channels:manage`, no
  channel-manager, no admin. This is the practical difference from
  `conversations.kick` below, and it's why "get a bot out of a channel it was
  temporarily invited to" doesn't need an inviter account at all.
- **`cant_leave_general`** on this workspace's one `is_general: true` channel
  (`C0266FRGT`), for every account and on both hosts. This is a hard server-side
  rule, not a permissions problem.
- **`not_in_channel`** when the account was never a member — the normal result
  for a bulk sweep across accounts that weren't all in the target.
- **`channel_not_found`** for a *private* channel the caller isn't in. A private
  channel is invisible to non-members, so a self-leave is impossible precisely
  when someone might most want it; the account can only be removed by somebody
  who can already see the channel.
- **`invalid_arguments`** if you pass a channel *name* (`announcements`) instead
  of an id. Ids only.

### `conversations.bulkLeave` — UNDOCUMENTED, live-verified, and a trap

`params` here were previously "generated TS types, cross-referenced not
independently verified" and `verified` was `existence-only`. Both are now
settled by live calls.

- **Status:** UNDOCUMENTED (`3kh0/slack-datamine` build 132396).
- **Purpose:** the client's bulk "leave channels" flow. Leaves the calling
  account from the conversation(s) named in `channels`.
- **`channels` takes a plain channel id string** — `channels=C…`. Verified: this
  form actually left `#lounge` (membership dropped on re-read; rejoined
  afterwards to restore the original state).
- **A JSON-array encoding silently does nothing.** `channels=["C…"]` returns
  `ok: true` and the account is *still* a member. Since the generated type only
  said "string", the obvious "it's a list, so send a list" reading is a silent
  no-op — worth knowing before trusting a bulk call's success.
- **It lies about #general.** On `C0266FRGT` it returned `ok: true` with **no
  effect**: confirmed by four `users.conversations` reads over ~8s and by
  `conversations.info` still reporting `is_member: true`, while
  `conversations.leave` on the same target errors `cant_leave_general`. So the
  #general block is enforced on both code paths — `bulkLeave` just fails
  quietly instead of loudly. **Do not use `bulkLeave`'s `ok` as evidence a leave
  happened**; re-read membership instead.
- **Tokens:** works with the **enterprise** xoxc on both `hackclub.slack.com`
  and `hackclub.enterprise.slack.com`; the **team** xoxc returns
  `team_is_restricted`. (Fits the team-vs-org split in `../auth-and-tokens.md`.)
- **Not established:** the multi-id form (whether `channels` accepts a
  comma-separated list) was never tested — only the single-id case. A repeated
  `channels` param returned `channel_not_found`, but that call was confounded
  (the account had already left by then, and that error is what a not-a-member
  leave returns), so it proves nothing either way.

### `conversations.kick` — live-verified negative

Kicking **yourself** (`channel` + your own `user` id) returns
**`restricted_action`** on a non-admin account. There is no self-kick shortcut
around `conversations.leave`, and no admin token was available in this pass
(`not_an_admin`/`restricted_action` across the board, see
`methods/admin-write-scope-2026-09.md`). Use self-leave.

## Making a private channel public (tested 2026-11-22 and 2026-12-13)

Worked out while building [IzieStratt/publicize](https://github.com/IzieStratt/publicize),
a bot that lets channel managers make their own private channel public.

### `admin.conversations.convertToPublic` — documented, live-verified

- **Bot token:** `not_allowed_token_type`. Only a user token works.
- **User token:** converted the channel when it was an org admin's user token
  (`admin.conversations:write`) from an org-wide install, in izie's sandbox,
  2026-11-22. The `admin.*` methods need the org-wide (Enterprise Grid) install.
- **Enterprise-level xoxc/xoxd token** (owner + admin, Lesbian sandbox,
  2026-12-13): `{"ok": true}` on a fresh private channel, and
  `conversations.info` afterwards showed `is_private: false`.

### `conversations.convertToPublic` — UNDOCUMENTED, live-verified

The web client's own convert, outside `admin.*`. Arg: `channel`.

- **Enterprise-level xoxc/xoxd token** (owner + admin, Lesbian sandbox,
  2026-12-13): `{"ok": true}` on a fresh private channel; `conversations.info`
  afterwards showed `is_private: false`.
- **Workspace-level xoxc/xoxd token** for the same user, same day:
  `{"ok": false, "error": "team_is_restricted"}`, no other fields. The channel
  stayed private. So on Grid this one wants the enterprise-level token, like
  the 300+ methods in the 2026-11-03 read sweep that answer
  `team_is_restricted` on the workspace token.
- **Not tried:** an xoxp user token, a workspace admin who isn't an org admin,
  and a plain member.
- **Side note:** `conversations.create` with the enterprise-level token gets
  `cannot_create_channel`, so make test channels with the workspace token.

### Finding a channel's managers and creator

- **`admin.roles.entity.listAssignments`** with `entity_id=<channel>` and
  `role_id=Rl0A` (the built-in Channel Manager role, not in Slack's public
  docs) returns the managers in `role_assignments[].users`. `role_id` isn't in
  the sourced params; this comes from publicize.
  Live-checked 2026-12-30: a browser session (xoxc + `d` cookie) gets
  `{"ok": true, "role_assignments": [{"role_id": "Rl0A", "users": [...]}]}`,
  including for an account that isn't an org admin; an xoxp user token gets
  `not_allowed_token_type`.
- **`admin.conversations.search`** with `query=<channel id>` finds private
  channels the admin isn't in, and the result carries `creator_id`. Useful when
  `conversations.info` can't see the channel. Also from publicize.

## `conversations.view`

- **Status:** UNDOCUMENTED.
- **Purpose (inferred from name):** likely marks a conversation as
  "viewed"/opened in the client — analogous to (but possibly distinct from) the
  documented `conversations.mark` read-cursor call.
- **Existence:** confirmed via oracle.
- **Live-tested:** **deliberately no.** Its name strongly suggests a
  view/read-state side effect (marking something read/opened is exactly the
  kind of thing the safety rules call out — "never mark anything read"), so
  even though it might resolve to a GET-shaped info call, we couldn't rule that
  out from the name alone and skipped it.
- **Provenance:** reverse-engineering gist, "Conversations & Channels" section.

## `conversations.listPrefs`

- **Status:** UNDOCUMENTED.
- **Purpose (inferred):** list per-conversation client preferences (mute state,
  notification overrides, etc.) — plural/list counterpart to a per-conversation
  prefs object.
- **Existence:** confirmed via oracle.
- **Live-tested:** no (time/scope — plausibly read-only but not confirmed).
- **Provenance:** reverse-engineering gist.

## `conversations.bulkReacjiTriggers`

- **Status:** UNDOCUMENTED.
- **Purpose (inferred):** bulk-fetch of "reacji" (automatic emoji-reaction)
  trigger configuration across conversations — config for the feature where
  certain message patterns auto-react.
- **Existence:** confirmed via oracle.
- **Live-tested:** no.
- **Provenance:** reverse-engineering gist.

## Posting restrictions: how a bot can tell (live-verified in a Slack sandbox)

- A bot can always post in a channel, even when posting is restricted to admins. So `chat.postMessage` (or looking for `restricted_action`) does not tell you whether posting is restricted.
- The bot can read it with a plain bot token and no admin scope: `conversations.info` returns `channel.properties.posting_restricted_to` = `{ "type": ["admin"], "user": ["U..."] }`, or `{}` when unrestricted. Thread restrictions are in `channel.properties.threads_restricted_to` (e.g. `{ "type": ["ra"] }`).
- `admin.conversations.getConversationPrefs` returns the same as `prefs.who_can_post` / `prefs.can_thread`, but you don't need it.
- `admin.conversations.setConversationPrefs` returned `internal_error` in the sandbox, so restrict test channels by hand (Channel settings > Permissions > Posting).
- Bots can only DM people if the app's App Home messages tab is on (`features.app_home.messages_tab_enabled: true` in the manifest). Otherwise `conversations.open` works but `chat.postMessage` fails with `messages_tab_disabled`.
- Source: mothball repo, github.com/IzieStratt/mothball (`lifecycle.mjs`; it ended up ignoring restrictions, since the bot posts either way).

### `conversations.createChild` — adding people to a DM

[SDMP’s Slack web-client snapshot](https://github.com/IzieStratt/sdmp/blob/6123cf26c17cdc08c8e669458194e4f170cdd0f1/build/api-args.txt)
(build `4b94572146d5`, 2026-12-20) independently found `channel`, `user_ids`,
`migrate_history_start_ts`, and `migrate_history_end_ts`. That is evidence for the
argument names only, not which are required. The snapshot does not list `reason`;
that field and the history choices below are observations from Clack’s source.

[Clack's AddToConversation](https://github.com/some-du6e/clack/blob/8e016fd71586ad6b051d6a1390c511b25f39818c/internal/core/chdetails.go#L204-L227) sends the original
DM ID as `channel`, comma-separated additional user IDs as `user_ids`, and
`reason=add-to-mpdm`. It reads the new group DM's ID from `channel.id`.

The [history picker](https://github.com/some-du6e/clack/blob/8e016fd71586ad6b051d6a1390c511b25f39818c/internal/ui/views/details_history.go#L74-L90) controls
`migrate_history_start_ts`. Clack omits it to share no history, sends
[the beginning-of-history value](https://github.com/some-du6e/clack/blob/8e016fd71586ad6b051d6a1390c511b25f39818c/internal/core/history_preview.go)
`0000000000.000001` to share everything, or uses local midnight for today
or a selected date.

Source only. Neither source establishes what Slack accepts from other callers.
Check the history-sharing choice before adding people: the new participants
may receive earlier messages. No live call was made; parameter requirements,
token support and the full response remain unverified.

### `conversations.archive.recommendations` — Slack's "archive this?" list

Lists the channels Slack suggests archiving. It is not in Slack's public docs.
Live-tested 2026-12-29 on an Enterprise Grid account; read-only calls only.

```
POST https://slack.com/api/conversations.archive.recommendations
token=xoxc-...            (plus the d cookie)
num_inactive_days=90
```

```json
{"ok": true, "results": [{"id": "C0123456789", "last_active_ts": "1772577667.001000"}]}
```

(The channel id above is a placeholder.)

**`num_inactive_days`** is required and is an enum.

| value | result |
| --- | --- |
| `90` | accepted, 5 channels for the test account |
| `180` | accepted, 1 channel |
| `365` | accepted, empty |
| `1`, `7`, `14`, `30`, `45`, `60`, `120`, `270`, `730` | `invalid_arguments`, "must be a valid enum value" |

**Tokens.** Only a browser session worked. A bot token (`xoxb`) and a user token
(`xoxp`) both get `not_allowed_token_type`, so an installed app can't call it.
An app that wants the same list has to scan channel history itself.

**Whose channels.** All the channels returned were created by the calling account,
including a private one. That matches Slack's help article on
[channel suggestions](https://slack.com/help/articles/360002062027-Manage-your-channel-suggestions),
which says "You will only see prompts to archive channels you created." The
article is about the prompts; that the API follows the same rule is inferred
from this one account.

**Not established:** which call drives the client's "Time to tidy up?" banner,
and whether a bot in a channel receives Slack's own quiet-channel nudge.
