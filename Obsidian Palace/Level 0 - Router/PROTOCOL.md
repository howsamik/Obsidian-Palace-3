---
kind: index
level: 0
created: 2026-10-20
updated: 2026-10-20
tags: [rules]
---

# PROTOCOL

Write rules for the Obsidian Palace vault. Read together with [[ROUTER]] before any write. Level definitions live in [[The Operator]].

This file holds what **every** write needs. The rules that only apply when the shape of the vault changes — creating, naming, linking, tagging, splitting, retiring a file, or touching Level 3 — live in [[PROTOCOL Additions]] and are listed at the bottom of this file.

## 1.1 Front-matter — required on every file

```yaml
---
kind: state | log | index
level: 0 | 1 | 2 | 3 | 4
status: active | paused | archived | outcached   # projects only
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []
---
```

**Project status — the four states, and where the row lives:**

- `active` — being worked on. Row in [[Active Projects]].
- `paused` — not being worked on right now, but still live and expected to resume. **Row stays in [[Active Projects]], marked paused.** A pause is not an exit — it keeps its tie to the active side.
- `archived` — finished, dropped, or shelved for good. Row moves to [[Archived Projects]]. The Level 2 detail file stays where it is.
- `outcached` — retired to Level 4. See [[PROTOCOL Additions]] §2.4.

Dates are ISO, always. `updated:` is bumped on every write — no exceptions. Without it there is no way to tell which of two contradicting facts is the live one.

## 1.2 `kind` — the update rule

Three kinds, three update operations. This is the distinction that decides how a file is edited; level and topic do not determine it.

**`state` — describes how things are now.** [[Identity]], [[Preferences]], the registries, Level 2 project files. Correct operation is **overwrite in place**. A superseded line is not history, it is a contradiction: leave it and a future read has two answers and no tiebreak. Replace the line, bump `updated:`, and if the old version is worth keeping, it goes to Outcache (§2.4) — not to the bottom of the file.

**`log` — records what happened at a point in time.** [[Decisions]], [[Changelog]], [[Inbox]], any journal. Correct operation is **append only, newest first**. A decision that no longer holds is not edited away; a new dated entry is appended that supersedes it and says so.

Two limits on what a log accumulates, so it stays worth opening:

- **Only decisions that carry weight get an entry.** If nothing downstream depends on the call, do not log it. A log nobody reads because most of it is filler protects no reasoning at all.

  "Carries weight" is a judgment, and judgments fail at the end of a long session, so the usual skips are named outright. **Do not write an entry for:** a check that came back clean or a search that came back empty · a step that did exactly what it was supposed to do with nothing surprising in it · a restatement of something already recorded this session, or already true in a `state` file · a preference the Operator repeated rather than changed.

  **When skipping, skip silently.** Do not write "nothing else worth logging" — that sentence is the filler the rule exists to prevent.
- **A superseded entry may be folded into the entry that supersedes it**, leaving one entry carrying the outcome and the reasoning that still matters. Consolidating is allowed. Rewriting a decision into a tidy summary that drops the *why* is not — that reasoning is the only reason the log exists.

If a standing constraint is the only durable part of a dropped entry, move it to the `state` file it constrains, where it will actually be read.

Entry format for logs:

```markdown
### YYYY-MM-DD — short title
What was decided or captured. One or two lines.
Why: the reason, if there is one worth keeping.
Links: [[Related File]]
```

**Entry budget.** A [[Changelog]] entry fits on a phone screen: title, two or three lines, one line of *why*, links — about six lines. A [[Decisions]] entry may reach ten where the reasoning is itself the durable thing, which is that file's whole purpose. Not further.

Past the budget one of two things is true, and both have the same fix: the entry is two changes and should be two entries, or it is carrying an argument that belongs in the conversation.

**Never in an entry:** the rejected alternative, unless someone is likely to propose it again — then one clause, not a paragraph · how the change was carried out: counts, file lists, the order of operations · cross-references to other entries, since a reader can search · **any sentence written to persuade the Operator**. A log is read by a session that needs the outcome and the reason, never by someone who needs convincing.

How the line itself is worded — in any kind of file — is §1.4.

**`index` — locates or governs the files below it, and is read before them.** [[ROUTER]], this file, [[PROTOCOL Additions]], [[The Operator]], [[Outcached]], [[Workbench]]. Correct operation is **insert**: new material goes where it belongs in the existing order — a row into the middle of a table, a line into the section it concerns — not appended at the end and not written over the top. An index is the one kind whose *structure is the content*. A row in the wrong place is a row that will not be found, which is the same failure as no row at all.

One exception: where an index carries **stable identifiers** that other files cite — the `§` numbers of this file and [[PROTOCOL Additions]] — new material is appended to the end rather than slotted in, because renumbering would silently falsify every citation pointing at the old number. Insert wherever the identifiers are positional; append wherever they are named.

`index` files carry no line cap (§2.3). An index is capped only by what it has to point at, and dropping a row to stay short is the failure mode [[ROUTER]] names as the one that kills the whole system.

If a file needs two kinds, it is two files.

## 1.3 Session routine

- **Start:** read [[ROUTER]], then [[Inbox]], then only the rows the task triggers.
- **During:** capture to [[Inbox]]; write to topic files directly when the home is obvious.
- **End:** anything learned this session is captured before the session closes. An unwritten fact does not survive — but a session with nothing durable in it writes nothing, and says nothing about having written nothing. See the skip list in §1.2.

## 1.4 Writing an entry — the line, not the session

Applies to every file, `state` and `log` alike.

**Record the finding, not the process.** An entry says what is now true, or what was learned. It does not say what was done to learn it. The process is over; the finding is the only part with a future.

| Not this | This |
|---|---|
| Reviewed the three links and evaluated them | Only one of the three links was a plugin; the other two were tutorials |
| Discussed the vault structure and updated the files | Level 2 files are reached through their registry, never through `ROUTER` |
| Tested the export and looked into the problem | The export drops every row whose date field is empty |

The tell is the verb. *Reviewed, discussed, analysed, explored, tracked, updated* describe a session. *Is, does, now supports, turned out, cannot* describe a fact.

**Every line must survive being read alone.** A future session opens one file with none of this conversation behind it, and may read a single line out of it. So: no pronouns pointing outside the entry, no "as decided above", no "the other option". Name the file, the tool, the project, the value. If a line stops making sense when it is the only line on screen, it is not finished.

## 1.5 Sensitive material

Some of what this vault holds is not secret, but should not travel: personal details about people who are not the Operator, the Operator's own background and circumstances, private or internal URLs, unreleased plans, money figures, names of clients or partners. [[Preferences]] says what the Operator wants kept in; this section is how it gets marked.

**The marker** is the literal text `**[sensitive]**`. At the start of a line it marks that line. On its own line directly under a heading it marks that whole section, until the next heading of the same or higher level.

What the marker obliges:

- Read it and reason with it freely. It is memory, not a locked drawer.
- **Do not let it leave the vault.** Not into drafts, documents, deliverables, published Artifacts, messages, code or commit text, and not into a search query or prompt sent to a third-party service.
- Do not restate it in a session summary or a recap unless the Operator asked for exactly that.
- If output genuinely needs it, ask first. Once per thing, not once per session.

This is a handling rule for Claude, not a security control. The vault is plain Markdown on the Operator's disk — anyone holding the folder reads it regardless. The marker exists so that material the Operator never has to re-explain also never gets repeated somewhere they did not choose.

## 1.6 Verifying a write

A write is not done until it is confirmed on the Operator's disk. After writing a vault file from a cloud session, read it back — a byte count, a `grep` for the new line, or an md5 checksum compared against the source. A write can report success and still not land.

Known pitfalls of writing through the desktop bridge (as of 2026-10):

- Committing a second version of a file from the same staging path can write the older copy again. Stage each new version under a fresh path, and check the result.
- Images committed through the bridge can gain a content-credentials (C2PA) metadata chunk, so their md5 differs from the source while the pixels are identical. Compare decoded pixels, not checksums, for images. Text files arrive byte for byte.
- The bridge may refuse to stage a file nested very deep below the connected folder. Pack deep files into one archive first.

## Also in `PROTOCOL Additions`

The rules above cover an ordinary write: a line replaced in a `state` file, an entry appended to a `log`. Everything below changes the *shape* of the vault, and is read only when its situation comes up.

| § | Rule | Read before |
|---|---|---|
| §2.1 | Linking | Creating a file, or adding a `[[wikilink]]` |
| §2.2 | Naming | Naming a new file |
| §2.3 | Size | Splitting a file, or judging whether one has outgrown itself |
| §2.4 | Removing things | Retiring a file to Outcache |
| §2.5 | Inbox | Flushing the Inbox into its topic files |
| §2.6 | Level 3 — the Workbench | Touching anything inside `Level 3 - Workbench/` |
| §2.7 | Tags | Choosing a file's tags |

**How the numbers work.** A section number is `file.section`: the first digit names the file — **1** is [[PROTOCOL]], **2** is [[PROTOCOL Additions]] — and the second is its position inside that file. So `§2.4` is readable on sight as *the fourth rule in Additions*, and a citation says where to look without a lookup.

**A new section is appended to the end of its file** and takes the next free number. Never slot one into the middle: that renumbers everything below it and silently falsifies every citation pointing at the old number.

**Moving a section between the two files renumbers it, and is therefore a rename-everywhere job.** The move is not finished until every `§` citation in the vault has been updated in the same pass. This is the one operation in the vault that touches dated log entries: a section number is a pointer, not a claim, so repointing it keeps an old entry findable instead of rewriting what it says.

## Related

[[ROUTER]] · [[Inbox]] · [[PROTOCOL Additions]] · [[The Operator]]
