---
kind: index
level: 0
created: 2026-10-20
updated: 2026-10-20
tags: [rules]
---

# PROTOCOL Additions

The situational half of the write rules. [[PROTOCOL]] holds what every write needs: front-matter, the update rule for each `kind`, the session routine, how a line is worded, what must not leave the vault, and how a write is verified. This file holds the rules that apply only when the *shape* of the vault changes — a file created, named, linked, tagged, split, retired, or code touched in Level 3.

Read together with [[PROTOCOL]], never instead of it. [[PROTOCOL]] lists at its foot which situation sends you here.

**How the numbers work.** A section number is `file.section`. The first digit names the file — **1** is [[PROTOCOL]], **2** is this file — and the second is its position inside it. Every section here is therefore `§2.x`, and a citation says which file to open without needing a lookup.

A new section is appended to the end of this file and takes the next free number; slotting one into the middle would renumber everything below it. Moving a section between the two files changes its number, so that move is only finished once every `§` citation in the vault has been updated in the same pass.

## 2.1 Linking — every file joins the net

**Every file must contain at least one `[[wikilink]]`, and should contain several.** Links are how a file read in isolation reveals what else is relevant to it, and how the Obsidian graph stays navigable by hand.

- **Link up:** every file links to the index or registry above it. A Level 2 project file links to [[Active Projects]] or [[Archived Projects]].
- **Link down:** every registry links to each file it lists.
- **Link across:** wherever a real relation exists — a project that depends on a decision links to [[Decisions]]; a preference that came out of a project links to that project.
- Do not manufacture links to satisfy the rule. A weak link is noise in the graph.
- End each file with a `## Related` section collecting its links, so they are readable without scanning the body.

**Filenames must be unique across all vault files.** Obsidian resolves `[[Name]]` by basename, not by path — two `Notes.md` in different levels break resolution. The upside: a file keeps its links when it moves between levels, so retiring a file to Outcache never breaks the net.

Code inside `Level 3 - Workbench/` is exempt from that rule. It is not vault material, nothing links to it, and two projects are both entitled to a `README.md`. See §2.6.

## 2.2 Naming

Topic-named, Title Case, no dates and no level prefixes in filenames — the folder and front-matter already carry the level, and the filename is the link target. `Active Projects.md`, not `L1_active_projects_2026.md`. The name should say what the file holds, since that is all a future read sees before deciding whether to open it.

## 2.3 Size — a `state` rule, not a vault rule

**`state` files** stay under ~150 lines at Level 1, ~300 at Level 2. Past that, split by sub-topic and add the new file to [[ROUTER]] or its registry. A `state` file that outgrows the cap is almost always holding two topics, and large files defeat lazy loading — the point is to pay for what is read.

**`log` and `index` files have no line cap.** An index is capped by what it must point at; shortening one means dropping a row, and an unlisted file is an invisible file. A log grows by design: [[Changelog]] and [[Decisions]] get longer every session they are used, and a cap on them would eventually force deleting the reasoning that §1.2 exists to protect. Length is the wrong thing to limit. What keeps a log affordable is §1.2's entry rules — only entries that carry weight — together with how it is read: newest first, stopping when the answer appears. Reading a log to the bottom is for a specific hunt, never for completeness.

[[Inbox]] is the exception among logs. It is bounded by §2.5's flush at ~15 entries rather than by size, because its entries are meant to leave.

If a log ever does become unwieldy, split it by **time**, never by sub-topic: entries from closed years move to a dated continuation file (`Changelog 2026.md`), and the live file keeps the current year plus a link to it. Sub-topic splitting scatters the chronology that is the only reason a log is readable at all.

## 2.4 Removing things — nothing is deleted

Files are never deleted, they are retired to `Level 4 - Outcache/` — see [[Outcached]]. Outcache is a bin that does not empty: material that is out of the way but recoverable.

**Constraint: a cloud session may be able to *write* files on the machine but not delete or move them.** When that is the case, a retirement is two writes plus one manual step:

1. **Write the full file into `Level 4 - Outcache/` under the name `Name (outcached).md`** — the suffix matters, see below. Add a tombstone at the top, set `status: outcached`, `level: 4`, bump `updated:`.

   > **Outcached YYYY-MM-DD** — from `Level 1 - Topics/Name.md`. Reason: superseded by the file that replaces it.

2. **Overwrite the original with a one-line signpost**, so nothing reads stale content and existing `[[links]]` still land somewhere honest.

   > **Moved to Outcache YYYY-MM-DD.** Full copy at `Level 4 - Outcache/Name (outcached).md`. Safe to delete this stub.

3. Remove its row from [[ROUTER]] or its registry, and add a line for it to the contents list in [[Outcached]].

The stub is the Operator's to delete whenever they tidy. Nothing breaks if they never do.

**Why the rename:** a full copy keeping the original filename would leave two files with one name, and Obsidian resolves `[[links]]` by filename — the link would become ambiguous. The stub keeps the original name so links keep resolving; the copy takes the suffix.

**The better route when the Operator is at the keyboard:** drag the file into `Level 4 - Outcache/` in Obsidian. That is a real move — one file, original name, links auto-updated, no stub. Prefer this and skip the whole dance above.

Note the distinction: **Outcache is not the archive.** Paused and dismissed projects are still real and still tracked, and they live in [[Archived Projects]] with their Level 2 detail file in place. Only removed and superseded material goes to Outcache.

## 2.5 Inbox

[[Inbox]] is a `log` in Level 1 — it holds facts, so it lives where facts live, and [[ROUTER]] points at it permanently.

**Capture:** when something worth keeping surfaces mid-task and its proper home is not obvious, append one dated entry to [[Inbox]] instead of stopping to design a place for it. Capture is cheap; deciding is expensive; a fact that costs a decision to store gets lost instead.

**Flush:** when the Inbox passes ~15 entries, or when the Operator says to file it, move each entry into its topic file under that file's own rule (§1.2) and delete the entry from the Inbox. The Inbox is the one file where lines are removed rather than outcached — the content is not lost, it moved into the target file.

**Conflict:** an Inbox entry is newer than the topic files by construction. On disagreement, the Inbox wins and the topic file gets corrected during the flush.

## 2.6 Level 3 — the Workbench

`Level 3 - Workbench/` holds the live working copy of each code project, one folder per project. It is the only level whose contents are not vault files.

**The vault's write rules stop at this folder.** §1.1 front-matter, §2.1 linking, §2.2 naming and §2.4 nothing-is-deleted do not apply to anything inside it. Code is named by its own language's conventions, carries no YAML, and gets renamed and deleted freely — that is what working on it means. Applied literally, the rules above would demand a YAML header on every `.py` file and forbid the delete that every refactor needs.

**Recovery is the backup, not Outcache.** Deleted code comes back from the Operator's separate backup copy outside the vault, or from the project's own version history. Nothing in Level 3 is retired to Level 4 — with one exception: a project scrapped right after it was created, and never built on, has neither a backup nor a history, so its files go to Outcache under an `(outcached)` name with a line in [[Outcached]].

**Wikilinks never point into Level 3.** Code files collide by basename across projects — every project has a `README.md` and several will have a `CLAUDE.md` — and Obsidian resolves `[[links]]` by basename. A Level 2 project file names its workbench folder as a plain backticked path, never as a link.

**One vault file lives here:** [[Workbench]], the layer index. It lists which projects have a folder and links up to their Level 2 files, the way [[Outcached]] indexes Level 4. A folder gets its row the same turn it is created.

**A design document may live in Level 3, if its principles also live in Level 2.** Code folders carry their own specifications — a feature list, an architecture note, a decision record that ships with the repository — and that is allowed. It is often right: a document whose contents change with the code should be maintained by whoever changes the code, and it survives the project being moved out of the vault.

The condition is that the Level 2 file holds the **design in summary**: the load-bearing ideas, the decisions and the reasoning behind them, enough to brainstorm from without opening the project. The full document lives with the code; the Level 2 file names where it is. Neither is a copy of the other — one is the specification, the other is the memory of why it looks like that. A Level 3 design document with no design paragraph in Level 2 is a principle that leaves the vault the day the folder moves.

**Level 2 describes, Level 3 contains.** They are different objects and they do not merge. A fact learned while working in the code — a constraint, a decision, a thing that turned out not to work — goes back to the Level 2 file or to [[Inbox]]. Source code records what a program does and never why it was chosen, so it is not memory.

**Obsidian indexes everything in this folder.** A project that pulls in a large dependency directory puts tens of thousands of files in front of the indexer and slows startup. Obsidian's built-in *Settings → Files and links → Excluded files* list does not reliably prevent indexing; Obsidian fully ignores only names beginning with a dot, which is why `.git` costs nothing. If startup degrades, the two levers are a leading dot on the whole `Level 3 - Workbench` folder — which hides it from Obsidian while leaving it visible to the file explorer, to Claude Code and to Claude chat — or moving that one project out of the vault.

## 2.7 Tags

`tags` carries the one thing the other fields cannot: what a file is *about*. `kind` says how it is edited, `level` says how it is reached, `status` says where its row lives. Tags say what it is, in a word.

- **Never duplicate another field.** `tags: [log]` on a `kind: log` file, `spine` where `kind: index` already says it, `outcached` where `status:` does — each of those costs a line and carries nothing.
- **One or two per file.** A third usually means the file holds two topics and should split (§2.3).
- **Reuse before inventing.** The tag already in use is the right tag. `idea` and `ideas` as two tags for one thing is how a vocabulary rots.
- **Decorative, not functional.** Nothing routes, filters or resolves by tag, and nothing should. A tag is a hint to whoever already has the file open. Anything that must be findable *without* opening the file belongs in [[ROUTER]]'s trigger column instead — that is the index, and it is read every session anyway.

Starting vocabulary: `core` (a standing fact about the Operator) · `registry` (a list whose rows move) · `routing` · `rules` · `definitions` · `bin` · `capture` (material meant to leave) · `meta` (about Obsidian Palace 3 itself) · `reasoning` · `build` (a Level 2 project file) · `code` · `idea` · `reference` (a look-up sheet the Operator reads to look something up).

This is a record of what exists, not a closed list. Add a term when a file genuinely is not any of these; check the list first.

## Related

[[PROTOCOL]] · [[ROUTER]] · [[Inbox]] · [[Outcached]] · [[Workbench]]
