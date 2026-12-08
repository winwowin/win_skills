---
name: session-handoff
description: Preserve verified coding or debugging progress across agent sessions without carrying forward failed approaches or stale assumptions. Use when the user asks to create a handoff, checkpoint before ending or clearing a session, switch agents, resume from handoff.md, or continue in a fresh context after a long or repeatedly stalled session. When a debugging loop repeats without new evidence, suggest a handoff rather than silently resetting. Do not invoke for ordinary code edits, generic summaries, or routine debugging that does not involve a session transition.
---

# Session Handoff

Transfer the minimum reliable state required to continue the same task in a fresh session. Preserve the user's goal, current evidence, and ruled-out approaches, not the entire conversation. Keep existing project instructions and workflow boundaries intact.

## 1. Choose the mode

- **Save:** the user is ending, resetting, switching, or checkpointing the current session.
- **Resume:** the user is starting or continuing from a handoff.
- If repeated failures suggest a reset but the user has not requested a handoff, suggest saving one; continue only within the current authorization. Never clear a session automatically.

## 2. Save a handoff

1. Identify the active task and the user's explicit constraints and success criteria. Do not expand scope.
2. Inspect only relevant files and current repository state. In a Git repository, use lightweight read-only checks such as `git status --short`, `git diff --stat`, and targeted diffs (including staged changes when relevant). Distinguish this session's changes from unrelated or pre-existing work. Do not rerun expensive tests or scan the whole repository just to write a handoff.
3. Reconcile conversation claims with observed evidence. Label assumptions as unverified; record test commands, results and error signatures only when actually observed. Do not claim unrun tests passed.
4. Write or update `handoff.md` in the project root (or the user-specified location). If an existing handoff belongs to another task, preserve it and use a distinct task-specific filename. Keep only actionable facts, relative paths, and short evidence; omit credentials, tokens, personal data, raw logs and unnecessary transcript excerpts.

Use these six headings in order. Keep each section brief; use bullets and mark missing information explicitly.

```markdown
# Session Handoff

## 1. Goal
- Objective, constraints, and measurable success criteria.

## 2. Where things stand
- Verified current state; remaining work and blockers.
- Branch/revision if relevant; test results and unverified assumptions.

## 3. Files involved
- `relative/path` — purpose and current state.

## 4. What changed
- Actual changes and their rationale; unfinished changes.

## 5. What failed and why
- DO NOT REPEAT — approach; observed outcome; reason or unknown cause; conditions under which new evidence would justify retrying.
- UNVERIFIED — plausible but untested hypotheses, if relevant.

## 6. Next step
- One concrete first action; how to verify it; remaining steps only if needed.
```

5. Check that all six sections exist, evidence and assumptions are separated, failed approaches are explicitly marked, and the next action is executable. If writing is unavailable, return the complete Markdown for the user to save; do not claim a file exists.
6. Report the path and give the user a fresh-session prompt: `Read handoff.md, verify the current relevant files and repository state, and continue from the next step. Do not repeat ruled-out approaches without new evidence.` Adjust the path if necessary. Ask the user to start a new session (or use the host's reset command if supported) after reviewing the handoff. Do not commit, stash, discard changes, reset Git, or edit implementation files as part of saving.

## 3. Resume in a fresh context

1. Read the requested handoff and applicable project instructions. If the file is absent, ask for its location or explain the missing state; do not invent prior progress.
2. Inspect the current branch, relevant files, diffs and any changed prerequisites. Treat the working tree as evidence of current state, the user's instructions as authority, and the handoff as a potentially stale record. Surface material discrepancies. Never revert newer or unrelated work to match a handoff.
3. Keep failed approaches ruled out under the recorded conditions. Reconsider only when relevant new evidence or changed conditions justify it; state the reason before retrying. Do not confuse an untested hypothesis with a failed approach.
4. Continue from the first valid next step. If stale, identify the smallest revised next step consistent with the original goal. Use the project's existing development, debugging and testing conventions; do not redesign them.
5. Make and verify only authorized changes. Report what was actually verified and what remains uncertain. Refresh the handoff if the user requests another checkpoint.

Prefer a concise handoff over a full transcript. This skill manages session continuity, not code architecture, debugging methodology, or general project rules. It requires only access to the working files; no external service is needed.
