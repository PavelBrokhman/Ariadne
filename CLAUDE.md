# CLAUDE.md - Ariadne

## What this folder is

Two things in one place (decided by Pavel, 2026-11-28, the same as Iris for video):

1. **The umbrella for everything about text.** Text sessions with Claude are started from here,
   so the memory of this folder is the shared memory for that work. The projects under it stay
   where they are, each with its own git and its own docs; work on them by absolute path.
2. **Ariadne, the search agent** - finds information in groups of documents, with a vertical per
   tool (books, docs, technical docs, articles, sites). Models through AI Gateway; the reading
   history in AI Ecosystem, in Ariadne's own format and scope. The concept:
   `D:\Projects\Projects Hub\docs\ariadne\README.md`.

## The projects under the umbrella

| Project | Folder | Repository |
|---|---|---|
| AI Reader | `D:\Projects\AI reader\` | https://github.com/PavelBrokhman/AI-Reader.git |
| Ariadne | `D:\Projects\Ariadne\` (here) | https://github.com/PavelBrokhman/Ariadne.git |
| AI Site Reader | none - a dummy in the concept | none |

Also used: AI Gateway (`D:\Projects\AI-Gateway\`, model access), AI Ecosystem
(`D:\Projects\AI Ecosystem\`, data), Claude Hub (`D:\Projects\claude-hub\` - how Claude Code works
with Pavel) and Projects Hub (`D:\Projects\Projects Hub\` - shared code, `sandbox/`, `tmp/`, the
strategy across the services, the Ariadne concept).

Paths are last-known (2026-11-28); check before relying on them.

## How to work here

- **Before working on a project, read its own `CLAUDE.md` and docs** - only the `CLAUDE.md` of this
  folder is read at the start of a session.
- **A decision about one project goes into that project.** Only what concerns more than one of
  them, or text search in general, goes here.
- **Branches** as in Claude Hub's `docs/conventions.md` and Iris: `DEV`, `QA`, `PROD` are teams; a
  child is named by the kind of work (`feature/`, `docs/`, ...); landing into the parent is
  fast-forward only; the parent comes into the child by a plain merge; `start/` and `end/` tags.
  Commit and push only when Pavel says so.
- **Jira** as in Iris (the rules in Projects Hub's `shared/jira/README.md`): space `ARIADNE` at
  https://pavlogix.atlassian.net, the agent's own user `JIRA_AGENT` (ARIADNEAGENT); the keys in
  Ariadne's own `.env` (gitignored), never in the chat. The tool: `venv\Scripts\python
  scripts\jira.py` (`--project` for another space; `link A B` = A blocks B).
- **Scratch** through Projects Hub's `tmp/<project>/`, never the Windows temp folder.
