# Obsidian Palace 3

A memory vault for Claude, made by **@whysamik** (Instagram) · **@whysamik_** (Discord). This is version 3; [version 4](https://github.com/howsamik/Obsidian-Palace-4) adds a security gate, project folders, two tools and a guided first run. An independent project, not affiliated with Anthropic or Obsidian.

Obsidian Palace 3 gives Claude a long-term memory that you own. It is a folder of plain Markdown notes (text files with light formatting) on your own computer. Claude reads the notes at the start of every chat and writes what it learns back into them. Over time it knows who you are, what you are working on, what you have already decided and why, and how you like things done, without you explaining it again.

This copy is empty. It has all the structure and rules and none of the original owner's content.

---

## What's in the zip

```
README.md                  ← this file (not part of the vault)
LICENSE                    ← the licence, GPL-3.0
Obsidian Palace/            ← the vault: put this folder on your computer
├── The Operator.md        ← level definitions
├── Level 0 - Router/      ← the rules: ROUTER, PROTOCOL, PROTOCOL Additions
├── Level 1 - Topics/      ← identity, preferences, registries, logs (empty templates)
├── Level 2 - Projects/    ← one file per project (empty)
├── Level 3 - Workbench/   ← code projects, one folder each (index only)
└── Level 4 - Outcache/    ← retired material (index only)
```

---

## What to download

| What | Needed? | Where | Why |
|---|---|---|---|
| **Claude desktop app** | Yes | [claude.com/download](https://claude.com/download) (Windows, macOS; Linux in beta) | Lets Claude read and write the vault folder on your computer |
| **Claude account, paid plan** | Yes | [claude.ai](https://claude.ai) | The system was built and runs on **Claude Pro**. Working with folders on your computer and project instructions need a paid plan, so Pro or higher is the safe choice. |
| **Obsidian** | Strongly recommended | [obsidian.md/download](https://obsidian.md/download) (free) | A note app for reading and editing the vault yourself. It understands the `[[links]]` between notes and draws them as a graph. |
| **Claude Code** | Optional | [docs.claude.com: Claude Code](https://docs.claude.com/en/docs/claude-code/overview) | Only if you build software in Level 3 |
| **Git** | Optional | [git-scm.com](https://git-scm.com/downloads) | Version history (saved snapshots) for code projects in Level 3 |

---

## Install

1. **Unzip** and put the `Obsidian Palace` folder somewhere permanent, for example in `Documents`. Keep the folder name; it carries no version number. If you rename it, change the first line of the instructions below to match.
2. **Open it in Obsidian:** *Open folder as vault* → pick `Obsidian Palace`. You can also drop it into a vault you already have as a subfolder.
3. **Create a Project in Claude** (a workspace with its own instructions). Name it as you like, for example `Obsidian Palace 3`. Paste the prompt below into the project's instructions, and replace `[YOUR NAME]`.
4. **Connect the folder.** In the Claude desktop app, start a chat inside that project and give Claude access to the `Obsidian Palace` folder. Claude can only reach the vault while the desktop app is open and the computer is awake.
5. **Run the first session** with the prompt further down.

---

## The custom instructions (paste into the Project)

```
Use the Obsidian Palace folder as memory. The Operator defines the levels.

Session start: read `Level 0 - Router/ROUTER.md`, then `Level 1 - Topics/Inbox.md`.
Then open only the rows whose trigger matches the task — never the whole vault.
Read `Level 0 - Router/PROTOCOL.md` before any write to the vault.

Recall gate. Using a fact and naming it are separate acts; memory shapes the
answer silently by default. Name a project, decision or preference only when:
the task cannot be done correctly without it; it contradicts what you are about
to say; the topic genuinely overlaps; the conversation is building toward it; or
the Operator asked. A connection that would change what the Operator does next
is worth making — say why it is relevant when you make it. Anything volunteered
outside those cases is noise. A real cross-link withheld to look disciplined is
the same failure inverted.

The Operator is [YOUR NAME].

Session end: capture what was learned. A session with nothing durable in it
writes nothing, and says nothing about having written nothing.

ROUTER on disk is canonical. If these instructions and ROUTER disagree, ROUTER
wins — follow ROUTER and tell the Operator to correct this field.

Be precise. Define technical terms on first use.
```

The last line is a style preference. Change it to taste. If your Claude account shows a different name than yours (a shared or family account, say), add: `Do not use the name on the account.`

---

## First session

Paste this as your first message in the project:

```
This is a fresh Obsidian Palace 3 vault. Run the session-start routine and read PROTOCOL.
Then interview me, a few questions at a time, to fill Identity, Preferences and
Tooling, and register any projects or ideas I mention. Write to the vault as we go.
```

After that, just talk normally. Claude does the reading and writing.

---

## How it works

**Five levels.** Each level is a folder, and Claude only goes as deep as a task needs.

| Level | Holds | Read when |
|---|---|---|
| 0 — Router | `ROUTER` (the map of where every fact lives) and `PROTOCOL` (the write rules) | Every session, first |
| 1 — Topics | Identity, Preferences, Tooling, project registries, Idea Shelf, Decisions, Changelog, Inbox | Only the files whose trigger matches the task |
| 2 — Projects | One detail file per project | Only after a registry points to it |
| 3 — Workbench | The actual code of software projects | When building |
| 4 — Outcache | Retired and superseded files. Nothing is ever deleted. | Only when digging for something old |

**The router.** `ROUTER.md` holds no facts. It is a table of files, each with an *"Open when"* trigger. Claude reads the router, then opens only the files whose trigger fits the task. This keeps every chat fast and cheap, however big the vault grows. **Every new file must get a row in the router**, or Claude will never find it.

**Three kinds of file.** Every note says in its header how it may be edited:
- `state` describes how things are now (Identity, Preferences, the registries). Old lines are **overwritten**, so there are never two conflicting answers.
- `log` records what happened (Decisions, Changelog, Inbox). Entries are **only added**, newest first, each with a date and a *Why:* line.
- `index` points at other files (ROUTER, PROTOCOL). New rows are **inserted** in the right place.

**Inbox.** When Claude learns something and its proper home is unclear, it drops a dated note in the Inbox instead of stopping to decide. Say *"file the inbox"* (or let it pass ~15 entries) and Claude moves each note to its proper file.

**Recall gate.** Claude uses what it remembers quietly. It only brings a past fact up when it matters: it is needed for the task, it contradicts what is being said, or it changes what you would do next. That way the memory helps without turning every answer into a recap of your life.

**Sensitive marker.** A line or section marked `**[sensitive]**` is something Claude may use but will not repeat outside the vault: not in published pages, documents, messages or web searches. It is a rule Claude follows, not encryption. The files themselves are plain text on your disk.

**Nothing is deleted.** Old material goes to Level 4 - Outcache with a note saying when and why. Projects that are finished or dropped move to *Archived Projects*, not to the bin.

**Write icons.** By default Claude ends a reply with a small icon when it changed the vault: 🆕 new file or row · 🔄 something corrected · 🧾 log entry added · 🧹 file retired · ✍️ mixed. No icon means nothing was written. You can change or remove this in `Preferences.md`.

---

## Everyday use

- *"New idea: …"* → goes on the Idea Shelf with its stage (spark → shaped → has assets).
- *"Let's start this as a project"* → a row in Active Projects plus a detail file in Level 2.
- *"We're going with X because Y"* → a dated entry in Decisions, so it isn't argued again later.
- *"What am I working on?"* → read from the registries.
- *"Keep that private"* → the material gets the `[sensitive]` marker.
- *"Change the rules so that …"* → Claude edits PROTOCOL and records the change in the Changelog.

You can edit any note yourself in Obsidian. Keep the header block at the top and update its `updated:` date. To retire a file, drag it into `Level 4 - Outcache` in Obsidian (links update automatically) and remove its row from the router.

---

## Troubleshooting

- **Claude can't see the files:** the desktop app must be open, the computer awake, and the folder connected to the chat.
- **Claude ignores the rules or reads everything:** tell it to *"start from ROUTER"*. Check that the project instructions are pasted in full.
- **Obsidian gets slow** after code projects arrive in Level 3: see `PROTOCOL Additions` §2.6.
- **Something looks wrong in memory:** correct it in plain words (*"that's outdated, I now …"*). Claude overwrites the old line.

---

## Credit and licence

Made by @whysamik (Instagram) · @whysamik_ (Discord). Free and open source under the GNU General Public License, version 3 (GPL-3.0): use it, change it and pass it on. A copy you pass on, changed or not, keeps the credit, stays under this licence and comes with its readable files. What you write in your vault is yours. The full text is in `LICENSE`, and the added terms on credit and on what is yours are in [`Obsidian Palace/NOTICE.txt`](Obsidian%20Palace/NOTICE.txt). An independent project, not affiliated with Anthropic or Obsidian. *Claude* and *Obsidian* are the names of other companies' products, used here only to say what this works with.
