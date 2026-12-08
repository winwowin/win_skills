---
name: project-lessons
description: Capture verified lessons and reusable project conventions in repository notes. Use when the user asks to remember a recurring mistake, a version-specific workaround, a proven diagnostic check, or a lasting maintainer decision.
---

# Project Lessons

1. Check for an existing place for durable project notes, such as a maintainer guide, decision record, or the location named by the user. Reuse it. If the user asks for a notes file and the project has no convention, use a short Markdown file under its documentation directory.
2. Save a lesson only when a future maintainer can apply it. Include the condition, the action to take, and the evidence that verified it. Record the revision or version when it changes how the lesson applies. Keep credentials, real customer records, private logs, and environment-specific paths out of the note.
3. Decide which artifact should own the observation. A next step for unfinished work belongs in a handoff. A still-unconfirmed explanation belongs with the issue or investigation. A confirmed rule that applies again belongs in the durable notes.
4. Merge duplicate entries and update superseded advice when new evidence changes the answer. Report what you recorded and link to the existing documentation or test that supports it.

Example for a version-specific lesson

- **Condition** An app supports multiple Frappe versions.
- **Action** Check the deployed version before selecting a DocType class extension hook.
- **Evidence** Link the version-matched hook documentation and the focused test for the custom event.
