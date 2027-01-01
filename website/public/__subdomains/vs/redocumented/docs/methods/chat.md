# `chat.*` — messages

Mix of officially documented methods (improved here with observed quirks) and
two undocumented methods (`chat.command`, `chat.shareMessage`).

## `chat.scheduleMessage` (documented)

- **Docs:** https://docs.slack.dev/reference/methods/chat.scheduleMessage
- **Observed quirk not obvious from the docs:** on this workspace (Hack Club,
  Enterprise Grid), calling this with a session token — **either** the team xoxc
  or the enterprise xoxc, on **either** `slack.com` or `hackclub.slack.com` —
  always returns `{"ok": false, "error": "not_allowed_token_type"}`. This is a
  hard token-class gate, not a scope/permission issue: no xoxc/xoxd combination
  gets through it. The web client itself does not use this method for its
  "Schedule for later" UI — it uses the undocumented `drafts.create` instead
  (see `drafts.md`). If you have a real xoxb/xoxp app token with
  `chat:write` scope, that's the supported path for this method; we did not
  test that here (out of scope — this project only had session tokens for chat
  scheduling work).
- **Live-verified this session:** the `not_allowed_token_type` rejection, both
  token scopes, both hosts. Not verified: successful use with xoxb/xoxp (no
  such call was made against this method).

## `chat.scheduledMessages.list` (documented)

- **Docs:** https://docs.slack.dev/reference/methods/chat.scheduledMessages.list
- **Same quirk:** `not_allowed_token_type` for both xoxc token scopes, both
  hosts. Use `drafts.list` (enterprise xoxc only) instead to see what the web
  client itself considers "scheduled" on this workspace.

## `chat.command`

- **Status:** UNDOCUMENTED.
- **Purpose (inferred from name + source):** runs a slash command server-side,
  as if it had been typed into the message composer and submitted — i.e. the
  server-side counterpart to typing `/remind ...` and hitting enter, rather than
  the outbound webhook mechanism apps register for (`commands.list` /
  `POST /interactive-endpoint`-style command dispatch is documented; this is the
  reverse, client-invoking direction).
- **Existence:** confirmed via oracle (`invalid_auth` for a garbage token, not
  `unknown_method`).
- **Live-tested:** **no.** Running an arbitrary slash command is inherently
  state-changing (many slash commands post messages, some do much more) — this
  is explicitly excluded from live-testing under the hard safety rules. Do not
  call this against real tokens without first confirming exactly which command
  string you're passing and that its effect is something you want.
- **Token type:** unknown/not tested.
- **Provenance:** `slack-ruby/slack-api-ref`,
  `methods/_undocumented/chat/chat.command.json`.
- **Params (cross-referenced from `ErikKalkoken/slackApiDoc`, not independently
  verified here):** `token` (required — their notes say the `post` scope isn't
  available through normal OAuth app config, so a legacy token is needed),
  `channel` (required, public channel ID to run the command in), `command`
  (required, e.g. `/who`, leading slash required), `text` (optional, args to
  the command). Response: `{"ok": true, "response": "..."}` for commands that
  answer inline (e.g. `/who`); most slash commands instead just post their
  output into the channel and `response` is absent.

## `chat.shareMessage`

- **Status:** UNDOCUMENTED. This is the web client's native "forward message" call.
- **Params:** `channel` + `timestamp` identify the original message. `share_channel`
  is the destination channel. Optional: `text` (comment added with the forward),
  `blocks`, `skip_dlp_user_warning`.
- **Response:** `{"ok": true, "channel": ..., "ts": ...}`, where `ts` is the new
  forwarded message in the destination.
- **Live-verified 2026-11-26:**
  - A user token (`xoxp`) returns `not_allowed_token_type`.
  - An enterprise session (`xoxc` sent as form field `token`, plus `Cookie: d=<xoxd>`
    and an `origin: https://app.slack.com` header) against
    `https://hackclub.enterprise.slack.com/api/chat.shareMessage` returned `ok: true`.
    It posted a native forward as the session's user. The test forwarded a message
    back into the same channel.
- **Side effect:** the successful call posts a message, so it is a write. Only call it
  with a message and destination you mean to forward.
- **Not tested:** a bot token (`xoxb`), and forwarding into a channel the session's
  user is not a member of.

### Forwarding a forward: nesting, and the two-level limit (seen 2026-12-18)

- **What changed:** since the morning of 2026-12-18 (US Eastern), forwarding a
  message that is itself a forward keeps the inner forward, so the result shows
  as a forward with a second forwarded message inside it. The first report we
  saw was the Out of Context bot on the Hack Club workspace: users forward a
  message to it in a DM, and its post in the channel now shows the user's DM
  message, with the message they meant nested inside. Users there reported that
  its posts up to 2026-12-17 showed only the message they meant.
- **Nothing in the web client changed for this:** the forward render code
  (`BaseMessageAttachmentSlackMessage.renderFiles`) is the same in the
  2026-12-17 and 2026-12-18 builds (`208a0865ec4f` and `9694596e1fba`), and
  since 2026-12-05 the only change to it is the quote-reply child. The client's
  message schema lists the same attachment fields on 2026-12-17 and 2026-12-18,
  and `children`, `is_forwarded`, `is_msg_unfurl` and `message_blocks` were all
  in it by 2026-12-05. No new constant, API method or param for forwarding
  showed up in sdmp's diffs. So the change is most likely server-side: the
  server now keeps a forward's own `is_msg_unfurl` attachment when the message
  is forwarded again. We have not looked at the raw API JSON of one of these
  messages, so the exact server shape is inferred from how it renders. Slack's
  changelog and the "Forward messages" help article say nothing about it.
- **The limit of two is a client render limit:** under the experiment
  `forward_message_attachments` (sdmp first saw it 2026-10-23; it has read as
  `on` in every reading since that tracking began on 2026-11-10; Android has
  `android_forward_message_attachments` and, since 2026-12-05, the shared flag
  `forward_message_attachments`), a forward's child attachments render in
  three groups:
  - external unfurls, React key prefix `forwarded-attachment`, rendered with their children
  - message-link unfurls (`is_msg_unfurl: true`), key prefix `forwarded-msg-unfurl`, rendered with `children: undefined`
  - other attachments, key prefix `forwarded-plain-attachment`, also without children

  So a forwarded message inside a forward is drawn without its own child
  attachments. The client shows two levels: the outer forward and one inner
  forwarded message. A third level is dropped. This code was already in the
  client on 2026-12-05, so the limit only became visible once the server started
  nesting. The render groups go by `is_msg_unfurl` alone; the message editor
  also counts an attachment with both `is_share` and `is_forwarded` as a
  forward.
- **Shape of a forward** (from `data/methods.json` and the client's message
  schema): one attachment with `is_msg_unfurl`, `is_share`, `from_url`,
  `channel_id` and `message_blocks: [{team, channel, ts, message}]`, where
  `message` is an untyped object in the schema. Attachments also have a
  `children` array, which is what the client renders nested attachments from.
  With nesting, the inner forward should be one more `is_msg_unfurl`
  attachment in the outer attachment's `children` (raw JSON not yet seen).
- **For bots that re-post what users send them:** whether the bot re-forwards
  with `chat.shareMessage` or links to the message, the message it points at
  is the user's DM message, wrapper and all. To get the message the user
  meant, read the DM message's `attachments`, take the one with
  `is_msg_unfurl: true`, and use its `message_blocks[0].channel` and
  `message_blocks[0].ts` (for `chat.shareMessage`, as `channel` and
  `timestamp`; `from_url` has the same permalink). That needs a session token
  (see above), and the session's user has to be able to see the inner
  message's channel. If the bot reads `attachments[0].message_blocks[0].message`
  to get the text, check `attachments[0].children` (and, to be safe,
  `message_blocks[0].message.attachments`) for an `is_msg_unfurl` attachment and
  go one level deeper.

## `chat.postMessage` with Block Kit: review-card gotchas (documented method)

- **Docs:** https://docs.slack.dev/reference/methods/chat.postMessage
- **What it's from:** the HMojis submission review cards, which a bot posts
  into a review channel with approve and decline buttons. Observed on the
  Hack Club workspace on 2026-09-23 and 2026-09-24.
- **`action_id` must be unique within a message.** Four buttons sharing one
  `action_id` (with the verb carried in `value`) make Slack reject the
  entire message. Give each button its own id, for example
  `hm_review:yes` and `hm_review:no`.
- **Image blocks only render PNG, JPEG and GIF.** For other types (WebP was
  the case hit), post a section with a link instead, or convert the image
  first.
- **Linking an image you also show makes Slack show it twice.** The card's
  text linked the same URL the image block used, and Slack unfurled that
  link as a second copy. Two fixes, both now used:
  - keep the URL out of the text
  - pass `unfurl_links=false` and `unfurl_media=false`
- **Image URLs are fetched with no auth headers.** An `image_url` has to be
  reachable without an `Authorization` header, so a private image needs a
  capability in the URL instead: a random, per-image `?cap=` value written
  only into the card and checked by the server.
- **Posting to a user id as the bot.** `chat.postMessage` with
  `channel=U…` (bot token, `chat:write`) delivers to the bot's DM with that
  user, with no `conversations.open` step needed.

## `chat.postMessage` as an RSS-style bot: identity, newer blocks, threads (documented method)

Observed 2026-10-28 on the Hack Club workspace with a bot `xoxb` that has
`chat:write`, `chat:write.customize` and `files:write`. Everything below was
called for real unless marked otherwise.

- **Custom name and icon.** `username` and `icon_url` were accepted on the
  same call as `blocks`, and again on a **thread reply** (`thread_ts` set), so a
  reply can look like it came from the same persona. We did not test a bot
  without `chat:write.customize`, so what happens without it is unconfirmed.
- **Newer blocks post fine as a bot.** A message with a `section` (button
  `accessory`) and a `context` block, then a thread reply with a
  `data_visualization` block (a `bar` chart with a negative series, and a
  `line` chart), a `table` block and a `section`, all returned `ok:true`.
  `conversations.replies` then listed the reply's blocks as
  `['data_visualization', 'table', 'section']`. We did not check how they
  render. Per the docs a message may hold at most 2 `data_visualization`
  blocks, and `alert` blocks are modal-only (docs, not tested).
- **`table` + `column_settings`.** The docs say to use `null` for a column
  that should keep the defaults. `blocks.validate` rejects that:
  `invalid_blocks`, `{"code":"invalid_type","message":"must provide an object","pointer":"/1/column_settings/0"}`.
  An explicit object per column (`{"align": "left"}`, `{"align": "right"}`)
  passed. A table cell used here was `{"type":"raw_text","text":"…"}`.
- **Top-level `text` is still the notification fallback** when `blocks` are
  present; send a short plain summary there.
- **Escape feed text.** `&`, `<` and `>` in text you did not write must be
  escaped (`&amp;`, `&lt;`, `&gt;`) or `<!channel>` / `<@U…>` in it will
  notify people.
- **Attachments with mrkdwn.** For legacy `attachments`, `text` is only parsed
  as mrkdwn if the attachment lists it in `mrkdwn_in` (`["text"]`); the
  `<url|label>` link syntax, `*bold*` and bullets then render.

### `blocks.validate` (documented method)

- **It needs no token.** Called with no `Authorization` header, it returned
  `{"ok": true}` for valid blocks and the `invalid_blocks` shape above for
  invalid ones (live, 2026-10-28). It also works with a bot token.
- **Error shape.** `{"ok":false,"error":"invalid_blocks","errors":[{"code":…,"message":…,"pointer":"/1/column_settings/0"}]}`
  — `pointer` is a JSON pointer into the `blocks` array you sent.
- **Passes:** `section` with a `button` accessory, `context` with `mrkdwn`,
  `table`, and `data_visualization` (`bar` and `line`) validated `ok:true`.
- **Pass the array as `blocks=<json>`** (form-encoded). A whole message works
  as `message=`, a modal/home view as `view=`, per the docs.

### What Slack's own RSS app posts (source: a message event the site owner pasted, not an API call)

- `subtype: "bot_message"` with the feed item title as `text`, the feed's name
  as `username` (for example `xkcd.com`), `bot_id`, and an `edited` object stamped
  about 2 seconds after `ts` (presumably Slack adding the unfurl; not confirmed).
- `icons.image_36`, `image_48`, `image_72`: `https://a.slack-edge.com/…/img/services/rss_<size>.png`.
- One `attachments` entry per item: `title`, `title_link`, `from_url`,
  `original_url`, `fallback` (`"<feed>: <title>"`), `author_name`/`author_link`
  (the feed's site), `service_icon`, `text` (here the xkcd alt text),
  `image_url` with `image_width`/`image_height`/`image_bytes`, and
  `media_type: "external_link"`. The `blocks` are a single `rich_text` link to
  the item. That is the shape to copy for an RSS-like bot.
- **Where the native bot's fields come from** (inferred by putting a native post next to the item's feed XML on 2026-10-28; not tested by
  subscribing a feed): xkcd's item `description` is only
  `<img src="…" title="…" alt="…">`, and the native post's `image_url` is that `src` while its `text` is
  `[Title text] "<the img title>"`. So the bot reads the first `<img>` for the image and an image's `title` attribute for the text. For a feed
  whose `description` is a whole HTML document (sdmp.izie.top before 2026-10-28), the post's text was the tags stripped with nothing
  between list items (`…(6)+ ai.alpha.…`), so a plain-text `description` with its own separators reads far better, with the full markup
  in `content:encoded` for readers.
- **Legacy attachment fields accepted by `chat.postMessage`** (xoxb, live 2026-10-28, `ok:true`; rendering not inspected): `footer`,
  `footer_icon` (we passed a site's `.ico` favicon, which may not render, since the docs list image types), `ts` (shown beside the
  footer), `author_name`/`author_link`, `color`, `title_link`, `from_url`, `image_url`, and `mrkdwn_in: ["text"]`.
- **Slack's RSS app, per its help page** (docs, not tested by us; <https://slack.com/help/articles/218688467>): `/feed subscribe <address>`,
  `/feed list` (shows each feed's unique ID number), `/feed remove <ID>`, `/feed help`; feeds can also be managed across channels from the
  app's page in the Marketplace. It keeps a bookmark with the date of the last item and only posts items dated later, so an item that
  arrives with an older date is never posted. Everyone except guests can use it. RSS and Atom only.
- **Guests in the API** (docs): `users.info` returns `is_restricted` (multi-channel guest) and `is_ultra_restricted` (single-channel guest) on the
  `user` object; either being true is how you recognise a guest. We use that to keep guests out of a feed command.
- **`footer` text is linkified.** A bare domain sent as `footer` (`xkcd.com`) came back from `conversations.history` as
  `<http://xkcd.com|xkcd.com>` (live, 2026-10-28), so Slack auto-links it. Sent `ts` came back unchanged as the attachment's `ts`.
- **`conversations.history` shows custom-identity posts with a `username`** (the persona name) alongside the bot's `bot_id`; the text and
  attachments are returned as sent.
- **`blocks` and `attachments` in one `chat.postMessage`** (xoxb, live 2026-10-28): both are accepted, and `blocks` render above the
  attachment card. Passing `blocks` means Slack no longer adds its own `rich_text` block for `text`; `text` is then only the notification
  fallback. A `section` with a `button` accessory that has a `url` and an `action_id` passed `blocks.validate` and posted. Use it to
  keep a call to action (a podcast's Listen button) from being cut off under a long attachment `text`.
- **Where a button ends up** (observed 2026-10-28 in the site owner's client): a `section` block's `accessory` button is drawn on the **right** of
  its text, and blocks are drawn **above** a message's `attachments`, so a button put in `blocks` next to an attachment card sits at the
  very top of the message. Buttons in an `actions` block are drawn at the **left**, under the content above them. To get a card with the
  button at the bottom left, build the whole card from blocks and drop the attachment.
- **The `container` block works in a bot message** (xoxb, live 2026-10-28; `blocks.validate` `ok:true`, `chat.postMessage` ok, and
  `conversations.history` returns it as `blocks[0].type == "container"`): `title` (plain_text, 150), `subtitle` (we sent `mrkdwn`, including a
  `<!date^…|fallback>` token), `width: "wide"`, an `icon` image, and `child_blocks` of `section`, `image`, `context` and `actions` were all
  accepted. This is the block `ingoau/huddlefm` builds its player message from (`src/coordinator.ts`). Card and carousel are covered in the next bullet. An icon URL ending in `.ico` is a poor bet; stick to png/jpg/gif.
- **`carousel` and `card` blocks in a bot message** (xoxb, live 2026-10-28; `blocks.validate` `ok:true`, `chat.postMessage` ok): a `carousel`
  takes 1 to 10 `card` blocks. A `card` accepted a `plain_text` `title`, a `mrkdwn` `subtitle` (with a `<!date^…|…>` token), a `hero_image`
  (`image` element), a `mrkdwn` `body` (docs: 200 chars) and `actions` buttons (docs: up to 3). Button `action_id`s must be unique across the
  whole message, so number them per card. We use one carousel when a feed has several new items at once.
- **`data_table` block in a message** (docs read 2026-10-28, a message with it validated and posted; the same limits as `table` but richer): the
  first row is the header, every row needs the same number of cells, header cells need non-empty text (an empty header cell is rejected with
  `must be more than 0 characters`), `caption` is required, `page_size` 1-100, up to 200 body rows and 20 columns. A cell can be `raw_text`,
  `raw_number`, `rich_text` (not in the header) or an `action_cell` holding a `button` with an optional `fallback` cell for clients without
  action cells. Per the docs the buttons are disabled in a shared or copied message, and a `data_table` can't sit inside a `container`.
- **`data_table` with button cells, as built and validated by us** (live 2026-10-28, `blocks.validate` `ok:true` for the channel-scoped and the
  all-channels versions, and a message with one posted ok): header cells as `raw_text`; a number column as `raw_number` with `value` and `text`;
  a link as a `rich_text` cell containing a `link` element; a channel as a `rich_text` cell containing a `channel` element
  (`{"type":"channel","channel_id":"C…"}`); and a button as an `action_cell` with `element` (a `button` with `action_id` and `value`) and a
  `fallback` `raw_text` cell. We put the row's id in the button `value` and its verb in the `action_id`
  (`feed_pause_3`), then answer the click with one `app.action` regex handler. A click arrives as a normal `block_actions` payload.
- **Mobile.** Slack's blog post on the new blocks (slack.dev/build-richer-agent-experiences-with-block-kit) says they render natively on web,
  desktop, iOS and Android and lists Card, Alert and Carousel as available and Data Table as "coming soon"; neither it nor the block docs
  give a per-client matrix or say what an unsupported client shows. We have not tested a phone. Always send a useful top-level `text`.
- **Link buttons still send a click to the app.** A button with `url` opens the link in the client, but Slack also delivers a
  `block_actions` payload for it, so the app should acknowledge it. Give the button a fixed `action_id` and register one no-op handler; with a
  Bolt app and no handler the click is "unhandled" (the app returns a 404). We did not test how the client shows an unacknowledged click.
- **Reading custom-identity posts back.** `conversations.history` returned each message's own `username` correctly with both a bot and a
  user token (live, 2026-10-28). A reader that labels messages by `bot_id` can show them all under one name: the Slack MCP channel reader we
  tried named every message from our bot after the oldest custom `username` in the page it read (6 messages -> the first name; the newest 3 ->
  the oldest of those 3). The site owner's own Slack client showed the correct names, so this is the reader, not what Slack stores. Don't
  trust a bot_id-keyed name when checking what a persona posted; read `username` per message.
- **A pasted bare domain** (`blog.izie.top/feed.xml`) arrives with `text` as the
  bare text and a `rich_text` `link` element whose `url` is the full
  `https://…` and `truncated: true` (message event, pasted by the site owner).

## Message cards: forwards, link unfurls and copies (live, 2026-12-25)

What it takes to show one message inside another. "Bot" is an `xoxb` token, "session" is
`xoxc` + the `d` cookie. The private source was the session account's own self-DM, which the bot
can't see. Results are what `conversations.history` stored unless a screen is mentioned.

| Call | Result |
|---|---|
| bot `chat.shareMessage`, source it can see | Works; posts a forward. |
| bot `chat.shareMessage`, source it can't see | `channel_not_found`. |
| session `chat.shareMessage`, private source | Native card (`is_msg_unfurl` and `is_share`); files are kept. Posted by the session account. |
| session `chat.postMessage` with the private permalink, `unfurl_links: true` | Native card (`is_msg_unfurl`). |
| bot `chat.postMessage` with the same permalink | Posts, with no card. |
| `chat.postMessage` with the permalink of a public-channel message, bot | Native card. |
| session `chat.postMessage` with `unfurl: [{ "url": …, "id": "x" }]` | `invalid_unfurl_format`. |
| `chat.postMessage` with a hand-written attachment (`is_msg_unfurl`, `is_share`, `from_url`, `author_id`, `channel_id`), bot or session | Accepted, but those five fields are stripped. `author_name`, `author_link`, `author_icon`, `text`, `footer` and `ts` stay. |
| session `chat.update` with new `blocks` and `metadata` on a shared message | Accepted; the card stays. |

**Forwarding a forward.** The inner message is two cards deep. On iOS only the outer card was
drawn, reading "From a private conversation" with no text. Share the original to avoid it.

**`fallback`** on an attachment is a plain string, so it can't carry a block layout.

### Copying a message the poster can't share

A [`container`](https://docs.slack.dev/reference/block-kit/blocks/container-block/) block gets close
to the native card: `icon` for the avatar, `rich_text_title` with a `link` (author) and a `date`
element, and a `subtitle` such as `Posted in <#C…>`. The `icon` element has no link field.

- A file uploaded by the bot with `files.completeUploadExternal` and no `channel_id` can be used as
  `{ "type": "image", "slack_file": { "id": "F…" } }` inside `child_blocks`; posting the message
  shared it into the channel.
- A container read back from `conversations.history` also has a `title`. Sending that back with
  `rich_text_title` was rejected (`/blocks/1/title/text` "must be less than 151 characters"), so
  delete `title` before `chat.update`.

## `<#D…>`: a DM ID written as a channel mention (seen 2027-01-01)

A DM's ID (`D…`) put in channel-mention syntax, `<#D…>`, renders as a clickable channel mention even though a DM is not a channel. The label is a person's name, the other side of the DM.

Hovering it opens the channel card: that name with a presence dot, "2 people in this channel", "Last message today" and a **View channel** button.

Source: one screenshot of the client. Not reproduced with an API call, and what someone outside the DM sees is untested.
