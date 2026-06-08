---
name: clean-notes
description: Transforms rough, messy notes into a clean structured document. Use when the user provides raw meeting notes, brainstorm dumps, voice-transcription output, or any unstructured text and wants it organized into a readable format saved in the notes folder.
---

# Clean Notes

## Purpose

This skill takes rough, unstructured notes and rewrites them into a clear, well-organized markdown document. The cleaned notes are saved in the `workspace/notes/` folder.

Use this skill when:
- The user pastes or references raw meeting notes, brainstorm output, or voice transcriptions
- The user asks to "clean up", "organize", or "structure" their notes
- The input is clearly unpolished text that needs formatting and logical grouping

## Instructions

Follow these steps in order:

1. **Read the raw input carefully.** Understand the full meaning before restructuring anything.

2. **Identify the core content.** Extract facts, decisions, questions, and action items. Do not invent, infer, or embellish information that is not present in the original.

3. **Organize into sections.** Use only the sections that are relevant to the input — omit any section that would be empty:
   - **Summary** — A 2–4 sentence overview of what the notes cover.
   - **Key Points** — The main facts, observations, or discussion topics.
   - **Decisions** — Any choices or conclusions that were explicitly made.
   - **Open Questions** — Unresolved items, unknowns, or things flagged for follow-up.
   - **Next Actions** — Concrete tasks or commitments with owners if mentioned.

4. **Write in plain business language.** Keep sentences short and direct. Avoid jargon unless it appeared in the original notes. Do not add filler or commentary.

5. **Save the output** as a markdown file in `workspace/notes/`. Name the file using a short descriptive slug and the current date, for example: `workspace/notes/team-sync-2026-06-05.md`.

## Output Format

The cleaned file must follow this structure:

```markdown
# Title (derived from the content)

## Summary

Brief overview paragraph.

## Key Points

- Point one
- Point two

## Decisions

- Decision one
- Decision two

## Open Questions

- Question one
- Question two

## Next Actions

- [ ] Action item (owner, if known)
- [ ] Another action item
```

Rules:
- Use `#` for the title, `##` for section headings
- Use `-` bullet lists for Key Points, Decisions, and Open Questions
- Use `- [ ]` task checkboxes for Next Actions
- Omit any section that has no content rather than leaving it empty
- Do not wrap the output in a code fence — write it directly as a markdown file

## Example Prompts

These are examples of user messages that should activate this skill:

1. "Here are my notes from today's standup, clean them up and save them"
2. "Organize these rough meeting notes into something readable"
3. "I dumped some thoughts after the design review — structure them for me"
