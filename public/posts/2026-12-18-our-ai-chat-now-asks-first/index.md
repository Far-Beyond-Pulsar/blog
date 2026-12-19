---
title: "An AI chat that asks before it changes anything"
date: "2026-12-18"
author: ["tristanpoland"]
tags: ["rust", "pulsar", "editor", "ai", "tooling", "security"]
description: "On 13 and 14 December we rebuilt the chat panel in the Pulsar editor: tool calls that change things now wait for approval, API keys moved into the operating system's credential store, messages can carry images, and the agent got git checkpoints and every tool the engine publishes."
thumbnail: ./assets/thumb.jpg
---

Until the morning of 14 December, when the model in our editor's chat panel asked for a tool, the editor ran it. There was no shell and no general file access, but there was `level_editor_delete_objects`, and a model that decided your level had too many rocks in it could act on that.

Over the 13th and 14th we rebuilt most of the panel. This is what changed.

## Asking first

Every tool is now classed as one that runs or one that asks (the code calls them read-only and mutating, which turns out to matter below). A call that asks puts a card in the conversation and the worker waits on it. A name nobody has classified is mutating, so a tool added next month asks until someone says otherwise:

```rust
pub fn risk_for(tool_name: &str) -> ToolRisk {
    if let Some(risk) = curated_risk(tool_name) {
        return risk;
    }
    crate::mcp_bridge::catalog_risk(tool_name).unwrap_or(ToolRisk::Mutating)
}
```

![Diagram of one tool call: the model asks, the project's rules and the tool's risk class are checked, and the call either runs, waits for the user, or is refused with an error the model receives](./assets/gate.svg)
*A router such as `call_plugin_tool` is judged by the tool it routes to, so approving one plugin edit doesn't approve all of them.*

![The approval card: the tool name, its arguments, and Approve, Always allow and Deny](./assets/approval-card.png)

"Always allow" is remembered per tool name in `.pulsar/agent_permissions.json`, along with a `deny` list that beats everything. If that file is missing or corrupt, there are no rules and everything mutating asks. If you stop the chat while a card is open, the answer is no.

The classification itself took more judgement than the gate. Proposing a code edit counts as read-only, because nothing is written until you accept the hunks in the editor, and asking twice for the same change is just noise. Moving or spawning objects in a level also runs unasked: undo covers it and nothing reaches disk until a save. Saving, deleting, committing and pressing play ask.

Subagents have no window to show a card in, so they are only offered tools that change nothing, and a call to anything else is refused. Otherwise "spawn a subagent to do it" would be the way round the whole thing.

## Three modes

The composer has a mode menu: Agent, Plan and AFK.

![The mode menu: Agent, Plan and AFK with their descriptions](./assets/mode-menu.png)

Plan mode tells the model to investigate and write a plan, and offers it only tools that change nothing.

"Doesn't need approval" and "doesn't change anything" are different lists. Spawning and moving level objects runs unasked, and it still changes your level. So there are two lists, and Plan mode asks the second:

```rust
fn plan_mode_keeps(name: &str, plan_mode: bool) -> bool {
    !plan_mode || agent_chat_tools::is_read_only(name)
}
```

A tool is on that list only if someone put it there, or if it is one of the engine's own catalogue tools that declares itself read-only. Plugin tools are left out, whatever they say about themselves, so a plan can't use a plugin's queries. We would rather lose those than guess. Leaving a tool out of the offered list also isn't enough, since a model can ask for a name it was never given, so the same check runs again when the call arrives, for subagents too.

AFK is for walking away. A text reply doesn't end the run: the panel waits 1.8 seconds, tells the model to carry on, and keeps doing that until the model calls `complete_task` on its own with `verified: true` and a summary. The 50-round cap that applies to the other modes doesn't apply here. Stop ends it, and so does switching project. It doesn't skip approvals, so you can come back to an agent that has spent the whole time waiting on a card. We think that's the right way round, and it does make the name a bit optimistic. There's also no spending limit, so a model that never calls the tool keeps going.

## Git as the undo

The agent has five git tools built on `git2`: status, diff, log, commit and restore. Finished pieces of work can land as commits the model names, and you can go back to any of them. `git_restore` asks, because it overwrites the working tree.

`git_commit` asks every time, AFK included. Called without a list of paths it commits every change in the repository, including the ones you were halfway through. Nothing is lost, and you may still not thank us for it. The card has no "Always allow", a rule saved in the permissions file doesn't cover it, and it lists the message and the files that would go in:

![The git_commit card lists the added, modified and deleted files, with only Approve and Deny](./assets/commit-card.png)

The list is taken when the card appears. If you save another change to one of those files before pressing Approve, that goes in too.

The same day, the chat also got the engine's whole tool catalogue, the one behind [the MCP server](/2026-12-08-your-editor-has-an-api-for-ai). It is re-read for every message, so a plugin enabled a minute ago is callable without restarting. A catalogue tool runs unasked only if it declares itself read-only, or, for the editor's older plugin tools, which declare nothing, if its name has a word like `get` or `list` in it and no word like `save` or `delete`.

## Where the API key was

Saved connections have been around since September. Until the afternoon of the 13th, the key you typed into one was written into `ai_providers.json` along with the name and the address, in plain text. It sat in the editor's app data and not in your project, so it wasn't going to be committed, but any program running as you could read it.

Fields marked sensitive now go to the operating system's credential store, and the file keeps a marker saying to look there.

![Diagram: the connection form splits into ai_providers.json, which holds name, template and address, and the OS credential store, which holds the sensitive fields](./assets/credentials.svg)
*Windows Credential Manager, macOS Keychain or Linux Secret Service, through the `keyring` crate.*

Existing connections are moved the next time the chat panel is built. The store is written first and the file is only rewritten if that worked. If the store is unavailable, the old file is left as it was and a warning is logged, which does mean the key is still in it. Removing a connection removes its credentials.

The other thing that now survives a restart is the setup of built-in providers, which the panel used to forget, and your choice of model. There are two choices: one for chat, and one for the background suggestions of what to ask next, which can be a smaller model or "Same as chat". If the saved model is gone, the panel says so.

All of this moved to an AI page in Editor Settings, with saved connections, templates and built-in providers in one searchable list.

![The AI settings page: connections on the left, the models of the selected provider, and which model does what](./assets/ai-settings.png)

## Pictures in messages

You can paste an image into the composer or attach files: PNG, JPEG, WebP or GIF, up to four a message, 5 MB and 24 megapixels each. Click one in the transcript and it opens in its own window with pan and zoom.

Showing the thumbnail was the easy half. Each provider builds its own request body from the message text, so images had to be wired into them one at a time: the OpenAI shape, Anthropic's, and Ollama's, which wants a separate `images` list.

The panel does not know which models can see. Send a screenshot to a text-only model and you get whatever its provider does about that.

Images are stored inside the chat's JSON. To stop a long conversation resending all of them forever, the request keeps the newest ones up to roughly four full-size images' worth and drops the older ones.


The agent can send pictures back. It has a scratch folder per chat and a memory folder per project, under `.pulsar/`, and `show_chat_image` puts a file from the scratch folder into the conversation. Writing a file asks first. A file can be 5 MB and a folder 64 MiB or 512 files, and Project Settings can clear them.

![The Temp Files page: project caches, AI memories and chat scratch folders with their sizes and Clear buttons](./assets/temp-files.png)

## Commands in the repository

Put a Markdown file in `.pulsar/commands/` and its name becomes a command. With `review-level.md` there, typing `/review-level the cave` sends the file's text with `$ARGUMENTS` replaced by "the cave". Only a leading slash counts, a command that doesn't exist is reported to you instead of being sent to the model as text, and the transcript shows the expanded prompt.


The same requests also carry the project's `AGENTS.md` and the name of the file open in the code editor, so "this file" means something.
