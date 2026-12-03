---
kind: index
level: 0
created: 2026-10-20
updated: 2026-10-20
tags: [routing]
---

# ROUTER

Entry point for the Obsidian Palace vault. **Read this first, every session.** It holds no facts — only where facts live.

- Level definitions: [[The Operator]]
- How to write, date and edit files: [[PROTOCOL]] — read before any write
- How to link, name, tag, split and retire files: [[PROTOCOL Additions]] — read only when one of those comes up

## Read order

1. This file.
2. [[Inbox]] — unfiled captures. May hold something newer than the topic files, so it wins on conflict.
3. Only the rows below whose trigger matches the task. Do not stage the whole vault.

## Recall gate

Opening a file and naming it out loud are two separate acts. Both are gated, and they fail differently.

**Open** only the rows whose trigger matches the task — the rule in Read order above. A file staged "to be safe" costs tokens and drags unrelated material into view.

**Name it** — cite a project, decision or fact in the reply — only when one of these holds:

- the task cannot be done correctly without it: [[Preferences]] before a deliverable, [[Identity]] when drafting in the Operator's voice;
- it contradicts what is about to be said — a tool already dropped, an idea already dismissed, a decision already logged;
- the topic genuinely overlaps the one at hand;
- the conversation is building toward it, or the next step will need it;
- the Operator asked.

Outside those cases the fact is used and not mentioned. Knowing the Operator is new to programming changes how an explanation gets written; saying "since you are new to programming" is the failure. A question about business ideas does not reach for a novel idea just because both sit on [[Idea Shelf]].

The gate cuts both ways. A cross-link withheld to look disciplined costs more than the noise it avoids. When a connection would change what the Operator does next, make it — and say in the same breath why it is relevant.

## Map

| File | Holds | Open when |
|---|---|---|
| [[Identity]] | Who the Operator is: role, situation, standing personal facts | The task needs to know who they are, or you are writing as them |
| [[Preferences]] | How the Operator wants work done: tone, format, tools, standing dos and don'ts | Before producing any deliverable or drafting in their voice |
| [[Active Projects]] | Registry of live projects, active and paused: name, status, one line, link to the Level 2 file | Any mention of ongoing work, or "what am I working on" |
| [[Archived Projects]] | Registry of real projects that are done with — finished, dropped or shelved for good | A project name that is not in Active; deciding whether to revive something |
| [[Decisions]] | Dated log of decisions about projects, tools and direction, and the reason behind each | A choice looks already-made, or you are about to re-litigate one |
| [[Changelog]] | Dated log of changes to Obsidian Palace 3 itself: structure, levels, write rules, files created or retired | Changing how the vault works, or a structural rule looks already-settled |
| [[Tooling]] | Which AI tools, apps and services the Operator uses, the role of each, and their computer's specs | Recommending a tool, a question about their hardware or specs, or when another of their tools fits the task better |
| [[Idea Shelf]] | Project ideas not yet started, one block each with its stage | The Operator floats an idea, asks what they could build, or you are about to suggest something already on the shelf |
| [[Inbox]] | Unfiled captures, newest first | Every session that touches memory — see the flush rule in [[PROTOCOL Additions]] §2.5 |

## Levels

| Level | Path | Reached how |
|---|---|---|
| 1 — Topics | `Level 1 - Topics/` | Directly from the rows above |
| 2 — Projects | `Level 2 - Projects/` | Only after a registry names the file. One file per project. |
| 3 — Workbench | `Level 3 - Workbench/` | The live code, one folder per project. Indexed by [[Workbench]]; a Level 2 file names its folder. Vault write rules stop at this folder — see [[PROTOCOL Additions]] §2.6. |
| 4 — Outcache | `Level 4 - Outcache/` | Only when digging for something removed or superseded. Never routed to — browse it directly. Indexed by [[Outcached]]. |

## Maintenance rules

- **Every new file gets a row here in the same turn it is created.** An unlisted file is an invisible file. This is the failure mode that kills the whole system.
- The "Open when" column is a **trigger**, not a summary. Write it as the situation that should make someone open the file.
- Level 2 files get no rows here — they are reached through their registry, not by routing. This is about how a Level 2 file is found, not about keeping this file short: an `index` has no line cap (see [[PROTOCOL Additions]] §2.3).
- A file moved to Outcache loses its row. Outcache is browsed, not routed.
- Update `updated:` above whenever a row changes.

## Related

[[The Operator]] · [[PROTOCOL]] · [[PROTOCOL Additions]] · [[Inbox]] · [[Workbench]] · [[Outcached]]
