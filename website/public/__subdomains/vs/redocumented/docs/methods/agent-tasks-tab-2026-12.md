# The agents "Tasks" tab (Slackbot tasks, agent DM tasks, channel tasks)

**Source:** Slack's own web client, build `5fa0293407af` (captured 2026-12-17),
read from the public CDN (`a.slack-edge.com/bv1-13-br/`). The chunks read were
`shared-js_modern_components_slackbot-ai_views_agent-tasks-tab-view_tsx`,
`client-agent-task-details-view`,
`shared-js_modern_redux_stores_workflows-store_thunks_slackbot-tasks_handle-create_ts`,
`create-task-modal` and `client-boot-shared` / `client-boot-vendors`, found by
listing the gantry client page's async chunk map (the same way
[`IzieStratt/sdmp`](https://github.com/IzieStratt/sdmp) mines builds). UI strings
come from sdmp's `build/strings-en-US.txt` for the same build.

**Verification level:** read from client code only. **Nothing on this page was
live-called.** Request args are the camelCase names the client passes to its
fetchers; the client's API layer sends them snake_case (sdmp's `api-args.txt`
shows `workflows.taskRuns.start: workflow_id`). Asked for by Devansh in
`#izie-noms` (2026-12-17).

## What the tab is

A **task** is a Workflow Builder workflow whose only step sends a prompt to an
agent, plus one trigger (a schedule or an event). "Tasks run a prompt on a
schedule or trigger, so the work is done before you ask." The client says
"Tasks start within 15 minutes of your scheduled time", and a workspace has a
daily run quota ("Slackbot can only do {totalRuns} task runs per day"),
shown as a `{usedRuns}/{totalRuns} daily runs` meter in the tab header.

One component, `AgentTasksTabView`, renders three tab types (the channel-tab
enum, `case Xy.SlackbotAiTasks: case Xy.App3pAgentTasks: case Xy.ChannelTasks:`
all return it; all three are labelled **Tasks** with the `ai-workflow` icon):

| Tab type | Where it shows | Whose tasks | Step function the task runs |
|---|---|---|---|
| `SlackbotAiTasks` | Slackbot DM ("My tasks") | the viewer's own Slackbot tasks | `send_prompt_to_agent` (`inputs.prompt`) |
| `App3pAgentTasks` | a third-party agent's DM | the viewer's tasks for that agent | `send_prompt_to_3p_agent` (`inputs.prompt`, `inputs.agent_id` = the agent) |
| `ChannelTasks` | a channel's tab bar | every task registered to the channel, read-only unless you own it | `run_channel_agent` (`inputs.prompt`, `inputs.channel` locked to the channel) |

Gating names from the same build (sdmp `experiments.txt` / `ai-features.txt`):
`agent_tasks`, `agent_tasks__write`, `wfb_3p_agent_tasks_tab`,
`wfb_3p_agent_tasks_run_history`, `wfb_3p_agent_tasks_dev_controls`,
`wfb_3p_agent_tasks_access_copy`, `wfb_agent_tasks_recent_prompts`,
`wfb_agent_tasks_tab_nux`, `wfb_agent_tasks_limits_m1`,
`wfb_agent_tasks_higher_quota_limits`, `wfb_agent_tasks_power_user_quota_limits`,
`wfb_agent_tasks_modal_simple_event_triggers`, `slackbot_tasks`,
`slackbot_tasks_modal`, `slackbot_tasks_colleague_adoption`. Coachmark
megaphone: `hermes_workflows_agent_tasks_tab_coachmark`. Analytics `ui_page` is
`slackbot_tasks`; task clogs carry
`contexts.slackbotai.slackbotai_task_creation_source_id` and
`slackbotai_workflow_id`.

## Listing tasks

**Slackbot and agent-DM tabs** use the client's search "browser" (the
`AGENT_TASKS` explorer), not a dedicated list method. Its searcher options:

```js
{
  allowEmptyQuery: true,
  tiered: true,
  entities: {
    workflowTriggers: {
      runaway: true,
      includeAutomated: true,
      includeSalesHome: false,
      includeSlackbotTasksOnly: true
    }
  },
  limit: 30,
  returnMetadata: true,
  sort: { preferExactMatch: true },
  searchViewContext: "autocomplete:slackbot-automations-browser"
}
```

The browser is filtered by `filters.creationSourceId` (Slackbot's own creation
source id for the Slackbot tab, the agent's id for an agent DM), sorted `desc`,
and paged with a cursor. Rows are workflow results; empty ones (`is_empty`) are
dropped, then unpublished (paused) tasks sort after published ones, then by
title. Free-text search filters by title. The ordinary Workflow Builder picker
does the opposite (`excludeSlackbotTasks: true`).

Elsewhere the client finds "the viewer's Slackbot task" with a workflows list
fetcher and these options (args as passed):

```js
{ filterOptions: { creationSourceType: "AGENT", creationSourceId: <Slackbot's id> },
  sortOptions: { column: "date_updated", direction: "desc" },
  limit: 200, triggerLimit: 1 }
// response read: { workflows: [...], workflow_triggers: { [workflow_id]: [{ id }] } }
```

`functions.workflows.list` takes `filter_options`, `sort_options` and `limit`
(sdmp `api-args.txt`), which fits, but the method name behind this fetcher was
not read directly.

**Channel tab** reads no API at all: the list comes from the channel object,
`channel.properties.channel_tasks[]`, each `{ workflow_trigger_id, title }`.
The client then looks up each trigger for its workflow id, name and owner
(`workflow_details.collaborators[0]`). A channel task is listed there only after
`functions.workflows.channelTasks.register` (below).

## Creating a task

`handleCreateTask` (the create-task modal) makes four or five calls in order:

1. **Create the workflow:** `{ title, description: "", creationSourceType: "AGENT",
   creationSourceId, reason: "create-task-modal" }`. `functions.workflows.create`
   lists `creation_source_id`, `creation_source_type`, `description`, `team_id`,
   `title` in sdmp's arg list.
2. **Add the one step:** `functions.workflows.steps.add` with
   `{ workflowId, step: { id: <uuid>, functionId, inputs }, inputParameters }`.
   `functionId`/`inputs` are one of the three rows in the table above. The prompt
   is stored as plain text unless it holds rich-text blocks with a skill
   reference or a `workflowtoken` variable, in which case the blocks are stored.
3. **Publish:** the client's publish fetcher (publish and unpublish are a pair).
4. **Create the trigger:** `workflows.triggers.create` with the trigger config
   (`type` scheduled or event, `name`, `workflow`, `workflowAppId`, `inputs: {}`).
   Event triggers with prompt variables (`{{inputs.x}}`) are created first, then
   the step is added, then the trigger is updated with
   `workflows.triggers.update` to map its inputs.
5. **Channel tasks only:** `functions.workflows.channelTasks.register` with
   `{ triggerId, reason }` (sdmp also observed `triggerId`).

On any failure the client deletes the half-made workflow (and trigger), and logs
"orphaned task" if that fails too. The UI enforces "Task names can't support
special characters (i.e. !#$%&)" and no emoji.

## Running, pausing and history

| Action | Method | Args (as passed) | Notes |
|---|---|---|---|
| Run now | `workflows.taskRuns.start` | `{ workflowId, reason }` (`reason` e.g. `task-run-now`) | Errors: `invalid_workflow_id`, `workflow_not_found`, `task_paused`, `not_task_owner`, `unsupported_task`, `unsupported_trigger_type`, `channel_not_found`, `trip_failed`, `task_run_cooldown`, `unknown_method`. `task_run_cooldown` shows "This task just started. Try again in a minute." |
| Run history | `workflows.taskRuns.list` | `{ workflowId, reason: "task-details-run-history" }` | Response read: `runs[].message_ts`, `date_next_run`, `pending_run.{date_queued,date_start}`, `has_task_tool_auto_approvals`. Each run is a Slackbot (or agent) DM thread; opening one jumps to `message_ts`. The detail view refetches with 30 s, 60 s, 120 s backoff while a run is pending. |
| Revoke auto-approval | `workflows.taskToolApprovals.revoke` | `{ workflowId, reason: "task-details-revoke-auto-approve" }` | Turns off "always allow" for the task's write tools: "Slackbot will ask before taking write actions. You can approve again the next time this task runs." |
| Pause / restart | publish / unpublish the workflow | `{ workflowId, reason: "task-detail-panel-pause" \| "...-restart" }` | A paused task is `is_published: false`. |
| Delete | delete the workflow | `{ workflowId }` | |
| Colleague adoption | `ai.alpha.slackbot.tasks.getColleagueAdoption` | `{ reason }` | Feeds "{name} and {count} others you work with use Slackbot tasks". |

## Related, but a different list: agent sessions

The `agent_tasks.*` string group (Working, Needs your input, Needs attention,
Idle, Done, Inactive, Pin/Mute/Rename session, Private/Public code channel) is
the **agent sessions** list in Activity (`client-activity-agent-sessions`),
not the Tasks tab. Its calls are `agents.threads.pin`/`unpin`/`archive`/`rename`
and `agents.sessions.stop`. Error enums read from the client:

- `agents.threads.archive`: `method_not_found`, `channel_not_found`,
  `agent_session_not_found`, `already_archived`
- `agents.threads.rename`: `method_not_found`, `channel_not_found`,
  `invalid_timestamp`, `agent_session_not_found`, `not_thread_agent_session`,
  `invalid_name`, `invalid_name_specials`, `invalid_name_punctuation`,
  `name_too_long`
- `agents.socialProof.info`: `method_not_found`, `user_not_found`,
  `not_bot_user`, `not_agent_app`, `agent_disabled`

## Not found or not checked

- The exact creation-source id string Slackbot's tasks use (the client imports
  it as a constant from a module that is in an entry script, not an async chunk).
- Which method the `AGENT_TASKS` search browser finally calls on the server.
- Whether third-party agents can be given tasks outside the
  `wfb_3p_agent_tasks_*` experiments.

The lists behind this page (handler ids, frames, methods and errors) are regenerated from every new client build in [`mined-canvas-gateway-tasks.md`](mined-canvas-gateway-tasks.md).
