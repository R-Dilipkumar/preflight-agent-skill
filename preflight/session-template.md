# session.md rules

- One `session.md` per project, in the project root. Create it if missing.
- Local only: add `session.md` to `.gitignore` unless the user asks to commit it. Never delete it.
- It records every conversation about the project, not just code changes: one dated log entry per request.
- Update it at the end of each piece of work, before saying you're done (not after every step).
- The top part is the current truth: rewrite it so it stays correct. The Log is history: add to it, newest at the bottom, dated, and never rewrite old entries.
- "Start here" must be enough for a fresh session to pick up the work without reading the whole log.
- To read it: "Start here" and the last 3 log entries. Search older entries only when hunting a past snag. Add new entries without loading the whole file.
- Past 400 lines: move all but the last 10 log entries into `session-archive.md` next to it (also gitignored, never deleted) and leave a pointer line.
- Plain words. Dates as YYYY-MM-DD (add a time if useful).
- No passwords, keys or tokens in it.
- Each log entry ends with a "Snags → lessons" line, so snags feed the lessons files (SKILL.md step 3).
- When the user asks whether session.md is up to date, check that it covers every request since the last entry.

# Template

```markdown
# session.md — <Project name>

## Start here
_Last updated: <YYYY-MM-DD>_

**What this is:** <one or two lines: what it does, the stack, repo link>

**Current state:**
- <version / what's released>
- <what works, what's not tested yet>

**Key decisions and why:**
- <decision>: <why> (<date>)

**Open / next:**
- <next step>

**Useful commands:**
- Build / test: `...`
- Run / install: `...`
- Release: `...`

---

## Log (newest at the bottom)

### <YYYY-MM-DD>: <short title>
- Prompt: "<what the user asked, short quote or close paraphrase>" (plus any follow-ups or mid-way messages)
- Answer / decided: <reply to questions, options offered, what the user picked, what was decided and why>
- Done: <what changed: files, features, builds, installs, releases, pushes>
- Found: <anything learned about the code, device or tools>
- Not done / open: <skipped, untested, waiting on the user>
- Snags → lessons: <snag> → <saved to lessons/<file>.md, or "nothing to save">
```
