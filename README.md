<p align="center">
  <img src="docs/hero.png" alt="pf-vault-memory v1.2.2: a second brain for your AI coding agents. A plain-markdown vault with KERNEL.md (who you are and the map), wiki/ (curated pages), state/ (working state per project) and raw/inbox/ (every session, captured on exit). Works with Claude Code, Codex, and Gemini/Antigravity." width="880">
</p>

<p align="center">
  <a href="https://github.com/panditfloki/pf-vault-memory/releases"><img alt="version" src="https://img.shields.io/github/v/release/panditfloki/pf-vault-memory?label=version&color=d93f2a"></a>
  <img alt="license" src="https://img.shields.io/badge/license-MIT-2f8878">
  <img alt="works with" src="https://img.shields.io/badge/works%20with-Claude%20Code%20·%20Codex%20·%20Gemini%2FAntigravity-14110f">
  <img alt="obsidian" src="https://img.shields.io/badge/Obsidian-optional-8e9297">
</p>

**A persistent, cross-device second brain for Claude Code and Codex: an LLM-maintained wiki you
*query*, not a context blob you preload.**

Most memory setups append everything to one file or a vector store and push it back into
context. That loses where a fact came from, drifts without anyone noticing, and buries the one
page that mattered. pf-vault-memory keeps an **untouched raw layer** and a **curated wiki
layer**, syncs the folder across your devices, and loads **the map, not the whole brain** into
each session.

## Install

<p align="center">
  <img src="docs/install.png" alt="Running VAULT_PATH=~/second-brain bash install.sh: it creates the vault, installs the two hooks and the /capture, /ingest and /newproject skills, merges settings.json, and asks for one line in ~/.claude/CLAUDE.md." width="880">
</p>

```bash
# 1. clone
git clone https://github.com/panditfloki/pf-vault-memory && cd pf-vault-memory

# 2. install on THIS machine (creates the vault on the first run)
VAULT_PATH=~/second-brain bash install.sh              # macOS / Linux
#   $env:VAULT_PATH="$HOME\second-brain"; ./install.ps1   # Windows, see Known issues

# 3. the one manual step it prints: add this line to ~/.claude/CLAUDE.md
#    @~/second-brain/KERNEL.md

# 4. Codex on Windows (after install.ps1)
#    ./install-codex.ps1
#    Then open Codex, run /hooks once, trust the SessionEnd hook, and restart Codex.
```

Then sync the vault folder however you like (git, iCloud, Dropbox, Syncthing, Obsidian Sync) and
run the installer once on each other device. **The vault syncs; the hooks and skills are
installed per machine.** That split is deliberate.

## Works with

| Agent | Skills | Loads your KERNEL | Captures on exit | Start-of-session notice |
|---|:-:|:-:|:-:|:-:|
| **Claude Code** (macOS, Linux, Windows) | ✓ `~/.claude/skills` | ✓ `~/.claude/CLAUDE.md` | ✓ | ✓ |
| **Codex** (Windows, via `install-codex.ps1`) | ✓ `~/.agents/skills` | ✓ `~/.codex/AGENTS.md` | ✓ after one `/hooks` review | — |
| **Gemini / Antigravity** | — | ✓ `GEMINI.md` per project, written by `/newproject` | — | — |

The Windows paths have not been run end to end yet. See [Known issues](#known-issues).

## How it works

<p align="center">
  <img src="docs/how-it-works.png" alt="Two loops. Flush: you work in Claude Code or Codex, the session is captured into raw/inbox/, and /ingest promotes it into wiki/ when you decide. Recall: a new session loads KERNEL.md and the index map, the agent reads the one page it needs, and answers with a citation." width="880">
</p>

- **`raw/`** keeps the evidence: sources you drop in, plus every session captured on exit.
  Nothing in it is edited or deleted, so it is the audit trail for everything in `wiki/`.
- **`wiki/`** holds the curated pages (people, projects, concepts, syntheses, sources), linked
  with `[[wikilinks]]`.
- **`KERNEL.md`** is the single entry point every session loads: who you are, your standing
  rules, and the map (`wiki/index.md`). It is kept short on purpose.
- **`state/`** holds working state per project. A project's file loads only inside that
  project's folder.
- **`_system/`** holds the hooks and skills that travel with the vault.

**Flush loop (knowledge in).** When a session ends, a hook writes it to `raw/inbox/`, so nothing
is lost even if you forget. When you choose, `/ingest` promotes the durable parts into `wiki/`
with you in the loop.
**Recall loop (knowledge out).** `KERNEL.md` loads the map, and the agent reads the exact page it
needs from disk. It never loads the whole vault.

## Architecture

What lives where: the agents on each machine, the loop every session runs through, and the one
folder that syncs.

<p align="center">
  <img src="docs/architecture.png" alt="Architecture. Left: Claude Code (skills, start hook, CLAUDE.md pointing at KERNEL, automatic capture), Codex on Windows (skills, AGENTS.md pointing at KERNEL, automatic capture after a /hooks review) and Gemini/Antigravity (a GEMINI.md per project from /newproject). Middle: 1 session starts and KERNEL.md plus the map load; 2 you work and the agent reads one wiki page; 3 the session ends and the capture hook writes it to raw/inbox/. Right: the vault, with KERNEL.md and wiki/index.md loading every session, wiki/ and state/ read on demand, and raw/inbox/ and raw/&lt;year&gt;/ captured and never deleted; 4 /ingest promotes raw/inbox/ into wiki/. 5 The vault syncs; the installer runs once per machine." width="880">
</p>

## Skills

| Skill | What it does |
|---|---|
| `/capture` | Saves a decision or an analysis mid-session, in your words |
| `/ingest` | Promotes captured sessions into wiki pages. You run it; it never runs on its own |
| `/newproject` | Wires a project folder into the vault: a working-state file plus three pointers (`CLAUDE.md`, `AGENTS.md`, `GEMINI.md`), so the project's context loads in Claude Code, Codex and Gemini/Antigravity alike |

Or just ask: "what did we decide about X?" The agent reads the map, then the page.

## Do I need Obsidian?

No. The vault is a folder of markdown files. Open it in [Obsidian](https://obsidian.md) for
clickable links, backlinks, the graph view and a phone app, or in VS Code, or in nothing at all.
The agents read the files directly.

## Why it's different

| Most memory setups | pf-vault-memory |
|---|---|
| Append to one flat file or vector DB | An untouched `raw/` plus a curated `wiki/`, so every fact keeps its source |
| Preload everything into context | Load the **map**, read the **page** on demand |
| Synthesise automatically and drift | Capture is automatic; promotion (`/ingest`) waits for you |
| Overwrite when something changes | Conflicts are flagged (`⚠️ superseded by …`), never overwritten |
| One machine | One synced folder on every device, with a per-machine installer |

<details>
<summary><b>The engineering that makes it survive real use</b></summary>

- **A watermark, not a flag.** Sessions last for days and get resumed. `/ingest` stamps
  `ingested_at_turns: N`, and a capture goes back in the queue only when it has more than N turns.
  A plain `ingested: true` flag either brings back notes you already promoted or hides a resumed
  session's new turns.
- **It finds notes anywhere under `raw/`.** After ingest, notes are filed to `raw/<year>/`. The
  hook looks through all of `raw/`, so a resumed session updates its filed note instead of
  writing a duplicate.
- **Explicit UTF-8.** On Windows, Python defaults to cp1252 and garbles anything outside ASCII.
  Every read and write states `encoding="utf-8"`.
- **Both transcript shapes.** Claude Code stores a typed prompt as a plain string and a prompt
  with attachments as a list of blocks. Reading only one shape drops turns without any error.
- **Drift check.** The start hook flags hooks or skills the synced vault carries that this
  machine never installed.

</details>

## Update

`git pull`, then run the installer again. It is idempotent and never edits your notes.

## Known issues

These are listed on the [v1.2.2 release](https://github.com/panditfloki/pf-vault-memory/releases/tag/v1.2.2)
with workarounds:

- **Windows `install.ps1`** needs PowerShell 7, its settings step can stall, and it registers a
  Unix-style hook command, so Claude Code capture does not run on Windows yet. `install-codex.ps1`
  wires its own Codex hook, but it has not been run end to end on Windows. Until this is fixed, use
  [pf-vault-memory-enterprise](https://github.com/panditfloki/pf-vault-memory-enterprise), whose
  installer works on Windows. Its defaults differ: no sync, and capture exclusions are on.
- **Symlinked workspace paths are skipped.** Set `VAULT_WORKSPACE` to the real path (`pwd -P`).
- **The default workspace is the vault's parent folder.** To capture sessions anywhere under your
  home folder, install with `VAULT_WORKSPACE=~`.
- **Same-name skills are replaced.** The installer replaces an existing `capture`, `ingest` or
  `newproject` skill without keeping a backup.

## What's in the repo

```
pf-vault-memory/
├── SKILL.md              # how the agent operates the system
├── install.sh / .ps1     # per-machine installer for Claude Code (idempotent)
├── install-codex.ps1     # Codex on Windows: skills, AGENTS.md, SessionEnd capture
├── codex-AGENTS.md.tmpl  # rendered into your Codex home on each machine
├── hooks/                # vault_capture.py (SessionEnd) · vault_queue_nudge.py (SessionStart)
├── skills/               # capture/ · ingest/ · newproject/
├── vault-template/       # CLAUDE.md (schema) · GEMINI.md · KERNEL.md · wiki/
└── docs/                 # the images above, and their HTML sources in docs/art/
```

**Requirements:** Claude Code and/or Codex · Python 3.9+ · any file-sync tool if you use more than
one device.

## License

MIT. See [LICENSE](LICENSE).

---

<sub>© 2026 dydxfx · [dydxfx.com](https://dydxfx.com) · by Pandit Floki (`panditfloki`) · ∂knowledge/∂t > 0</sub>
