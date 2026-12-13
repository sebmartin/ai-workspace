---
name: threads
description: Thread management for organizing long-running discussions. Use when creating threads, listing threads, resuming work, saving context, or logging decisions.
---

# Threads Skill

Threads organize long-running discussions so they can be picked up across sessions.

**Don't bring up the workspace's git state.** Uncommitted thread files and a workspace with no repository are both normal. Don't point them out or suggest committing or initialising anything for them. Answer if the user asks, and relay the migration safety check when migrating.

**Thread privacy is this plugin's invariant.** Where protecting it costs capability, brevity, elegance or the ability to show your work, privacy wins. Two things are private, and protecting one is not protecting the other:

- **The thread itself**: that it exists, its name, and the id or title of anything in it. `kitchen-reno`, `20260412-call-the-plumber`.
- **What it holds**: decision text, session logs, Status and About, `memory.md`, artifact contents, attachment filenames, the people named in it.

Neither reaches anyone who cannot open the workspace, which includes a doc, a code comment, a commit message, a pull request, an issue, an email, a chat message, a published artifact, a prompt you hand a subagent, and text you draft for the user to paste.

Citing as evidence is still citing. In anything written for someone who cannot open the workspace, say what you verified and what it showed, never where you got it: "a real index carrying a four-id block came out in that order", not which thread. When a reference carries an argument, such as why an approach was dropped, restate the argument. In doubt, leave it out.


## Workspace Resolution

Operating tools take a `workspace_dir` argument, a directory hint. The server probes that path for `threads/`, falls back to a persisted default, and either uses it or returns an error. You are responsible for remembering the resolved path across tool calls.

- **First call in a session**: pass the current working directory. The tool returns the resolved workspace in a `Workspace:` header.
- **Subsequent calls**: pass that resolved path, which skips the probe.

`create_thread` and `resume_thread` return these headers on success. Treat them as your tracked workspace and active thread:

```
Workspace: /path/to/workspace
Thread: /path/to/workspace/threads/<thread-name>
Schema: 2
```

**A path saved in the workspace is relative to the file that holds it, never absolute.** The same workspace is one string under one client and another under the next, so an absolute path is dead as soon as anything but this session opens the thread. A path printed in a reply is the opposite: resolve it so the user can open it, against the directory of the file it came out of, which for an index entry is the thread directory in the `Thread:` header. That is the form a client opens, where a relative one has no agreed base unless the session root happens to be the workspace.

**Put a workspace error to the user and wait.** Each one names the choice in its reply. Don't guess a path.

## Thread schemas

Threads come in more than one on-disk schema. **Schema 2 is what this plugin creates, and the rest of this file assumes it.** The `Schema:` header says which one a thread uses.

| Schema | Read | Then load |
|---|---|---|
| 1 | the README is the whole thread | `skills/threads/v1/model.md` |

A `Schema: 2` header needs nothing loaded. Any other value, load that row's file and follow it wherever it contradicts what is here; it says at the top which sections it replaces.

**The schema belongs to the thread.** Check the `Schema:` header again every time you switch threads.

## Working with a schema 2 thread

The README is what a person reads. The indexes are the record, and they are what you read.

**Thread context belongs in the thread.** Not in `CLAUDE.md`, `AGENTS.md`, or your
harness's own project memory, such as Claude Code's auto memory under
`~/.claude/projects/<project>/memory/`. That memory stays on one machine and loads in every
session in the directory, including sessions on other threads, while a thread is resumed
from different machines and hosts and its files go with it. Every kind of context has a
slot here:

| what it is | where it goes |
|---|---|
| background, constraints, people, terms and standing instructions a session needs before it starts | `memory.md` |
| a choice that was made | a decision |
| something still to do | a todo |
| something established, produced, or worth keeping | an artifact |
| what happened this session | the session log |
| where things stand, and what the thread is for | Status and About |

When something fits none of these, say so and ask. Filing it where nothing reads it is the
failure this table exists to prevent.

**Check the thread before the web.** Its sessions, artifacts and decisions are the
record of what was already worked out here, and they answer a question about this
thread better than a search does.

### Shape

```
threads/{name}/
├── schema-version           "2"
├── README.md                for the human
├── memory.md                for you (optional; absent until there is something in it)
├── sessions/     + sessions-index.md
├── decisions/    + decisions-index.md, decisions-retired.md
├── artifacts/    + artifacts-index.md, artifacts-retired.md, artifacts-starred.md
├── attachments/  (no index; scan the directory when you need to know)
└── todos/        + todos-index.md, todos-retired.md
```

An artifact carries a one-line description on its index line. Nothing else does: a decision and a session keep their `summary:` in their own frontmatter.

These directories are the whole of a thread's layout. **Never add a top-level folder
inside a thread.** Anything you produce, an analysis, a spec, a model, a collection of
methods, is derived work and belongs in `artifacts/`, as `artifacts/<name>/` when it
needs a folder of its own. This constrains you rather than the plugin: folders the
plugin introduces or retires are its call.

### Reading another thread

Read its files directly, whenever another thread holds something you need. Do not resume it: resuming makes it your active thread, and you do not need a composed payload to answer one question about someone else's work.

| To learn | Open |
|---|---|
| where it stands, and what it is for | `README.md`, which is short |
| what it settled | `decisions-index.md` for ids and titles, then the decision file for its `summary:` and argument |
| what happened, and when | `sessions-index.md` |
| what it produced | `artifacts-index.md`, which carries a description per line |

A schema 1 thread keeps all of that inline in its README, so one read covers it.

**Write to another thread through the `ai-workspace:thread-writer` agent, never by resuming it.** A resume would leave that thread's status, decisions and sessions in this conversation, and a write made without them would not fit the thread. Start the agent with the workspace path, the thread's name, the user's request in their own words, and anything from this thread the write needs. It resumes the thread in its own context, makes the write, and reports only what it wrote or what stopped it. Pass that on and nothing more. Where you cannot start a subagent, ask the user to switch threads. A procedure that names the other thread as its target, such as linking two threads or migrating one, writes to it directly as that procedure says.

### What resume returns

`resume_thread` returns the whole thread in one call; its docstring lists what.

**Print About, Status and Todos**, in that order, with the counts from the Todos heading. Everything else is context you hold, not output. A list of thirty-five decisions is for you, not for the screen. Counts are not stored anywhere, so say them from what you read.

**Print each todo as a markdown link on its title**, so the user can open what it points at rather than asking you for it. An external URL goes as it is. Drop the id, which is for your calls rather than the screen, and name a state only for a started todo, as a suffix: `(started)`.

The payload carries the full text of the newest sessions, then summaries of the few before them, and the heading says how many it is not holding. Before answering a question about earlier work from memory, search `sessions/`, whose files carry `summary:` and `keywords:` frontmatter.

**Decision bodies are never opened on resume.** Open one when a constraint is challenged, or when you are about to extend or reverse it.

### Writing

**Adding to the record is the user's call.** Every decision, artifact and star is read on every resume from then on, and a started or next todo is shown on every resume (the rest are counted), so add one only when the user asked for it. Two things are not the user's call: `memory.md` is yours to maintain, and so are the artifact and star you create when memory housekeeping moves an entry or topic out of memory (see Memory). The ask can be implicit: "write up your research" means write an artifact and index it, without checking first. When nobody asked and you think something belongs on the record, suggest it in your reply and add it once the user agrees.

**Declaring something settled is the user's call.** Don't call a draft, a decision or a section locked, final or done, and don't ask whether to lock it. Present the work and the reasoning, then wait. A tentative "maybe X" is not a decision.

**Say "saved", not "archived", when you have written a file.** Archiving is a different operation in this plugin: it retires a whole thread from the active list. Calling a save an archive tells the user their work was put away.

Never hand-edit an index, `artifacts-starred.md` or the README's Todos section. The indexes and the Todos section are rendered from what the tools write, and the tools are the only writers of the star file, which they rewrite whole, so a hand edit to any of them will be overwritten or lost. Status is written only by `save_session`, on every save; never edit it by hand, since the next save overwrites it, except when migrating a thread as `migrate-from-v1.md` describes. The one exception for an index is an `INDEX_UNREADABLE` refusal. It names the file and each line it could not read, with its number. Repair those lines so they read, then retry; never delete or recreate the file. About is written by `set_about`, never by hand. The header fields and `memory.md` have no tool; edit them directly.

A render replaces `## Todos` down to the next `##`, so never leave it as the last section of a README. Anything below it is swallowed without a word.

**Writing an artifact.** Put it in `artifacts/`, named `YYYYMMDD-kind-slug.md`: the
date it was written, a kind such as `spec`, `notes`, `report` or `bug`, and a short
slug. Write the file, then call `index_file` with a one-sentence description. The
id's date comes from the filename, so a name without one is indexed as undated
unless you pass `date`.

**Starring an artifact.** A star marks an artifact you need to know when to read.
Its line and trigger load on every resume, and its body only on demand. Star an
artifact that matters too much to be one line among many but is too long to hold
in memory. Star with `star_artifact`. Every star carries a trigger, one sentence on when
to read it, because a star without one tells you nothing. Propose stars and unstars,
at save for instance, and the user decides. There are two exceptions where you
star on your own: a schema 1 migration, which follows its own guide, and
memory housekeeping, when an entry or a topic moves out of memory (see Memory).
Unstar with `unstar_artifact` when the
artifact matters less. Retiring an artifact drops its star.

**A todo's link names the record of this todo.** When the work is tracked in
GitHub Issues or JIRA, link that item, because the item is the todo. Otherwise
write a file under `todos/` and link the file.

Never link something the todo merely relates to, such as a PR it mentions or the
session it came out of. Whoever follows that link lands on separate work, often
already finished, and still can't tell what this todo is asking for. Those
belong inside the todo file under `## Links`.

Name the file `todos/YYYYMMDD-slug.md` and start it from
`get_skill_file("templates/v2/todo-template.md")`. Write it before calling
`add_todo`, which refuses a thread path with no file behind it. Set the file's `state:` line to the state you will pass, because `add_todo` does not touch the file and the template says `backlog`.

**Renaming a todo.** Edit `title:` in the todo's file, and the `# ` heading
that repeats it in the body, then call `index_file` on the file. Write the
title as a double-quoted string, such as `title: "Fix login bug #42"`. Left
bare, YAML reads ` #` as the start of a comment and the index gets the title
cut short with no error. The id and
place stay. Don't retire it and add it again, since that records it as dropped
and gives the file a second id. A todo whose link is not its own file under
`todos/` (an issue URL, say) can't be renamed this way: tell the user, and
retire and re-add it only if they ask. An id's slug carries no meaning. It is
made from the title once and never updated, so after a rename it can mislead:
take context from the title and the file, never the slug.

**Linking two threads has no tool.** The three link fields in the header are
hand-edited, and the work is judgement rather than mechanism: you have to look
at the thread on the other end, read what it already says, and decide whether it
can be written to at all. Fetch
`skills/threads/v2/link-thread.md` when the user asks for a link.

**A decision is a choice that was made.** Its summary loads on every resume, so do not even propose one whose rejected alternative you cannot name, or that dies with this task; that is a session log entry.

**Locking a decision.** Once the user says to lock it, edit `state:` in its
file to `locked` or `partially-locked`, and the `> Status:` line in the body
that repeats it, then call `index_file` on the file. Don't log it again to
supersede the original.

### Todos

A todo is in one of four tiers, held as its state:

- `started`: work in progress. Several can be started at once, and one stays started until it is retired or moved.
- `next`: groomed and ready, in the user's order.
- `backlog`: unsorted. New todos land here.
- `parked`: might come back, maybe not.

The README shows `started` and `next` in full and counts `backlog` and `parked`. `list_todos` reads a tier in full. A todo moved up a tier lands at the bottom of it; moved down, at the top. `order_todos` with `place` set to `before:<id>` or `after:<id>` puts a todo in an exact spot in any tier; `top` and `end` put it at either edge of its own tier, so a backlog todo moved to `top` is still out of sight.

**Moving a todo into `next` is the user's call.** Propose it and apply once they agree. A new todo lands at the top of the backlog unless you pass `state`.

**Starting on a todo marks it started, and nothing more.** Any request to start or resume a todo, in whatever words, first sets it to `started` with `set_todo_state`, and you tell the user you did. Other started todos stay started. Then give a short summary of where it stands, propose a first or next step if one is clear, and stop until they say which step to take. Picking one from a list, naming it, and handing it to another skill to design or build all count as starting; the hand-off is the step they asked for.

**Two signals ask you to talk to the user.**

- A `next` count in a reply, or "Next holds N, more than five" on resume: read the thread and propose specific moves with reasons, such as "6 and 7 look stale, send them back to the backlog?", not a generic warning.
- `next_empty` in a reply, or "Next is empty while the backlog holds N" on resume: ask what is next and offer to groom the backlog.

**Grooming.** When the user names what is next, or `next` is empty, list the backlog with `list_todos` and read the titles. Open only the files that look relevant or stale. Propose what to promote to `next`, what looks stale (already done, overtaken by a decision, no longer fitting the thread), and what to park or drop. Apply nothing until the user agrees. Judge staleness against recent sessions and decisions; a todo's date is a hint, not a rule. Check `todos-retired.md` to see whether something was already done.

**Work bigger than one todo.** Keep a starred artifact holding its intent and overall shape, and leave progress to todos and sessions so the two don't drift.

### Memory

`memory.md` is prose. It holds what you would want to know before working in this thread: background, constraints, people, terms and standing instructions. It holds no choices: a choice is a decision, and memory may at most name one. `resume_thread` loads all of it at the top of every resume. It replaces the harness's project memory for anything about the thread, so it follows the thread to whichever machine resumes it. Don't write thread context to the harness's memory.

An entry belongs in `memory.md` if the answer to this is yes: "Would this still matter once the sessions that discussed it have dropped out of resume?" Recent context is already carried by the session bodies resume loads. Guidance that would apply in any thread belongs in the user's own instructions, such as their `CLAUDE.md`. Suggest it to them and leave that file to them.

You add, rewrite and drop entries on your own, without asking. No entry is protected, including an entry the user asked for. Removing is safe because memory is a working set, not the record: a dropped entry's text is quoted in the session log before the entry is removed, and the context that produced it is still in `sessions/`. There is no tool; edit the file directly. When something new contradicts or narrows an entry, edit that entry instead of appending below it.

Entries carry no signature and no date. Age is never a reason to drop an entry. Signatures and dates already there are left alone, and may be dropped when you rewrite the entry for another reason.

When the user asks partway through a session for something to be remembered, write it at once and list it under `## Memory changes` at the next save.

Size prompts the question of moving something out, and need decides it. Consider a move when an entry, or a topic's entries together, run past a few lines, or when resume says memory is large. An entry or topic a session needs only in some situations moves to an artifact that you star, with a trigger saying when to read it. What every session needs stays, even when memory is large. Don't move short situational entries, since a star's line and trigger load on every resume too. An entry that fails the test is dropped, never moved. Memory holds no links to artifacts, since stars do that. Naming a decision is fine.

### Saving

A save writes the session log and the Status section, because todos, decisions and artifacts were written when they happened.

- At each save, look at the Recently and Up next you were shown on resume and pass what is now true as `recently` and `up_next`. Both are passed every time; passing the same items is a valid answer. Recently is the thread's recent work, newest first, not only this session: keep an earlier item that is still live. Items are plain text and nothing is looked up: to mention a todo, write it in your own words, such as "Tackle todo: <name>".
- On the first save of a thread whose Status is still a paragraph from before, there are no lists to carry forward: turn what is still true in the paragraph into Recently and Up next.
- When an Up next sentence was already there when you resumed and is still not done, suggest making it a todo, and add one only if the user agrees; add it as `next` so it stays visible. Nothing stores past lists; what you saw on resume is the only history.
- Look at About too, and call `set_about` if it no longer fits the thread, is still the template's placeholder, or runs past 50 words.

- At every save, add what this session established that passes the test above, creating `memory.md` if the thread has none, and ask of every entry already there: "would I add this today?" Decide the adds, rewrites, drops and moves, and write them under `## Memory changes` in the session body, and add `memory` to the keywords. Edit `memory.md` only after `save_session` has succeeded, so the quoted text is on disk before any entry is removed; if the save is refused, fix it and retry first. Use this format:

  ```
  ## Memory changes

  - Added: Invoices go to the client's accounts address, never to the project lead.
  - Changed: "The site is staged on the old host" → "The site is staged on the new host"
  - Dropped: "Waiting on the survey before any digging." The survey is in.
  - Moved to artifact and starred: "Supplier history and lead times" → 20261212-notes-supplier-history
  ```

  One line per change. Quote changed and dropped entries in full, a dropped one with a short reason, and quote added entries too. An entry of several paragraphs, a table or a list is quoted in full as an indented block under its line. With no changes, write no section. On a second save in the same session, keep the earlier save's `## Memory changes` lines in the new body, since the body replaces the file. Memory written during a schema 1 migration is not listed as Added at the next save. Say nothing about memory in your reply.

A session that ends without a save leaves no log, and what it produced is still in the indexes.

Everything from here on applies whatever the schema, except where a schema's own file says otherwise.

## Resume a Thread

- If a thread name was given, resume it. If not, call `list_threads`, show them numbered, ask which, and wait.
- **Archive fallback**: if the name is not among active threads, call `list_archived_threads`. If it is there, say it is archived and offer to restore it. An archived thread is read-only until it is restored.
- Call `resume_thread` and read the `Schema:` header. Schema 2 is described above; anything older, load its file first.
- End that reply with "**Working on thread: [thread-name]**", adding "(schema N)" only when the thread is not on the current schema. Only in that reply.

## Commands

| Command | Description | Reference |
|---|---|---|
| `list` | Call `list_threads`, output directly, no commentary | inline |
| `resume` | See Resume a Thread | inline |
| `set-workspace` | Call `set_default_workspace` with the provided path, then make the permissions offer below | inline |
| `archive-thread` | Archive, restore, and list archived threads | `skills/threads/archive-thread.md` |
| `unpack-legacy-archive` | Restore a `.tar.gz` archive from before 3.0 | `skills/threads/unpack-legacy-archive.md` |

Saving, decisions, artifacts, todos and linking differ by schema. Schema 2's are under Working with a schema 2 thread; an older schema lists its own.

**The permissions offer.** After any call to `set_default_workspace`, including one that resolves a `NO_WORKSPACE` error, offer to add the threads tools to the user's global CLI settings so they are not prompted again from any directory. Allow all `mcp__plugin_ai-workspace_threads__*` tools and Read/Edit/Write on `{workspace}/**` in the global configuration file. Tell the user what was written and that a restart may be needed.

Reference files are loaded via `mcp__plugin_ai-workspace_threads__get_skill_file(relative_path)`. Pass the path relative to the plugin root. Example: `get_skill_file("skills/threads/v1/model.md")`.

## If the MCP tools are unavailable

Every tool is named `mcp__plugin_ai-workspace_threads__<name>`, and its arguments
and reply codes are in its own docstring. Nothing about calling one is repeated here.

**When none of them can be called at all:** The threads MCP server failed to start. Two likely causes:

1. **`uv` not installed**: direct the user to https://docs.astral.sh/uv/getting-started/installation/
2. **Dependency or version mismatch**: the server declares what it needs in a `# /// script` block at the top of `skills/threads/scripts/mcp_server.py`. Have the user run the launch command by hand to see the real error:
   ```
   uv run --script <plugin-root>/skills/threads/scripts/mcp_server.py
   ```
   An `ImportError`/`ModuleNotFoundError` on `mcp.server.*` means the resolved `mcp` version doesn't match what the server imports.
