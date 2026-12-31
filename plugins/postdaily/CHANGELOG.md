# Changelog

All notable changes to this plugin are documented here.

## 1.1.8

- `posting`: when PostDaily's tools are missing in a chat on your own computer,
  the agent says first that the plugin works in cloud chats, and names the two
  ways on: **Run in Cloud**, or **Add to Grok Build** in PostDaily. It used to
  ask you to sign in, which does not help there.
- The README says the same, as a step of its own, and gives the current number
  of tools.

## 1.1.7

- LinkedIn is a supported network again, for personal profiles and Company
  Pages; `release-posts` writes for it.
- `posting`: to get more access or another workspace, the agent names the
  current button in PostDaily: the **⋯** menu next to the app, then
  **Change access…**.

## 1.1.6

- `posting`: to get more access or another workspace, the agent now points to
  **Edit** in PostDaily under Settings → AI agents instead of asking you to
  disconnect and sign in again.

## 1.1.5

- `posting`: answer in plain words instead of pasting raw tool output (a
  Grok Build cloud chat pasted list_channels' JSON as its answer).

## 1.1.4

- The repository moved to `GalaxyWayAI/postdaily-grok-plugin` (Galaxyway AI
  Ltd, the company behind PostDaily). The old
  `mehedihasan2810/postdaily-cursor-plugin` address redirects.
- `posting`: publish now only after the exact text was shown in this
  conversation.

## 1.1.3

- Cursor is now Grok Build: the README, the description and the `posting`
  skill name the app and its current menus (**Customize → MCPs → Sign In**).
- The MCP server sets `"placement": "server"`, like Cursor's own third-party
  plugins: it works in Grok Bot and in Grok Build cloud chats. Local Grok Build
  chats do not load hosted servers; the README and `posting` skill say how to
  add the server for them.
- The README describes exactly what the hook asks about, and that PostDaily's
  server is what refuses an unconfirmed publish, reply or cross-workspace
  write.
- `hooks/confirm-publish.sh` is no longer executable; it always ran through
  `sh`.
- `posting`: the agent's own yes-check, not the hook, is the guard.

## 1.1.2

- The confirmation hook also asks before `reply_to_comment` posts a reply
  (`confirmReply: true`): a reply appears publicly under the comment at once.

## 1.1.1

- The confirmation hook also asks before a write that carries
  `confirmCrossWorkspace: true`: PostDaily refuses a write into one workspace
  soon after the agent worked in another until the person agrees.
- `posting`: what to do when a write comes back `NEEDS_CONFIRMATION`.

## 1.1.0

- Requires Cursor 3.13.0 or later (`minClientVersions`).
- The README covers installing from the marketplace, what the plugin runs and
  what it sends.
- Settings paths name Cursor's **Customize** page (Browse Marketplace, MCPs).
- `local-media`: the agent writes the upload command itself from the URL and
  headers PostDaily returns.
- `release-posts`: works from pasted release notes when there is no
  repository, and writes for Facebook instead of LinkedIn.
- LinkedIn removed from the supported networks.
- Opaque square logo.

## 1.0.0 — initial release

- PostDaily's remote MCP server (`https://mcp.postdaily.app/mcp`, OAuth).
- Skills: `posting`, `local-media` and `release-posts`.
- A `beforeMCPExecution` hook that asks before PostDaily publishes now,
  retries, deletes, cancels or schedules a batch.
