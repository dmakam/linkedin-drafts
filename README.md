  [linkedin-drafts-README.md](https://github.com/user-attachments/files/27309657/linkedin-drafts-README.md)
# linkedin-drafts

Draft LinkedIn posts captured from Claude sessions. Maintained by the `linkedin-post-extractor` skill.

## How this works

1. Working in Claude (chat, Cowork, or Claude Code), Dhiraj produces substantive work — an audit, a debugging arc, a new skill, a process insight.
2. Either Dhiraj asks Claude to "extract a post," or Claude proactively asks "is this worth a post?" at a natural endpoint.
3. Claude drafts the post in Dhiraj's voice (specific, hook-first, ends with a real question) and commits it here as a markdown file.
4. Dhiraj reviews, edits, and posts manually to LinkedIn. No auto-publishing.
5. After posting, frontmatter `status` is updated to `posted`.

## File naming

`YYYY-MM-DD-slug.md`

Examples:
- `2026-05-02-cta-tagging-audit.md`
- `2026-05-04-figma-vs-sop-divergence.md`

## Frontmatter schema

```yaml
---
date: YYYY-MM-DD
status: draft | scheduled | posted | archived
topic: short-tag (e.g., analytics-audit, skills, sop, debugging)
char_count: 1247
session_context: short description of where this came from
---
```

## Folder structure

Flat for now. Reorganize by topic if it grows past ~50 drafts.

## Status values

- `draft` — extracted, not yet posted
- `scheduled` — planned for a specific day
- `posted` — live on LinkedIn (add `posted_url` to frontmatter)
- `archived` — decided not to post; keep for reference

## Cadence target

3 posts/week, Tue/Wed/Thu mornings (CT). Don't drain the queue all at once.
