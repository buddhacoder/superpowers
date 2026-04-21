---
name: session-handoff
description: Generate a comprehensive session handoff document so the next conversation can instantly pick up where this one left off — covering architecture, decisions, blockers, and next steps
---

# Session Handoff Skill

Long conversations burn context. This skill generates a structured handoff document that captures everything a fresh conversation needs to seamlessly continue your work — across ANY project.

Different from **save-my-place** (which captures a single project's working state). Session handoff captures the full strategic and architectural picture across all repos, design decisions, and open threads.

---

## Usage

Say: **"session handoff"** or **"do a session handoff"**

Or:
- *"handoff so I can close this chat"*
- *"save context for the next session"*
- *"prep a handoff document"*

---

## What It Produces

Creates `session_handoff.md` in the current conversation's artifact directory:

```markdown
# Session Handoff — [Project/Topic Name]
**Date:** [timestamp]
**Conversation ID:** `[conversation-id]`

---

## What We Built This Session
[Concise summary of every feature, module, or component created. Use subheadings per major deliverable.]

## Architecture Overview
[Platform structure, key repos, how systems relate to each other. Include a table if multiple platforms are involved.]

### Key Repo Paths
[Absolute paths to every repo, config file, and important directory touched.]

## Design Decisions Made
[Every non-obvious choice and WHY it was made. Format: **Decision** — Reasoning.]

## Known Issues
[Any warnings, test failures, incomplete work. Be specific about error messages.]

## Potential Next Steps (Not Started)
[Numbered list of logical follow-up work the user may want to tackle.]
```

---

## Instructions for the Agent

When "session handoff" is triggered:

**STEP 1 — Gather project state:**
```bash
# For each repo touched this session:
git log --oneline -10        # recent commits
git status                   # uncommitted changes
git diff --name-only         # modified files
```

**STEP 2 — Reconstruct the narrative:**
Review the full conversation to identify:
- Every feature/component built
- Every design decision and the user's reasoning
- Every repo and key file path
- Any unresolved issues, warnings, or test failures
- The user's stated goals and strategic intent

**STEP 3 — Write the handoff document:**
Fill in every section with specific, actionable detail. No vague placeholders. Include:
- Exact file paths (absolute)
- Exact error messages if anything is broken
- The user's own words for design rationale when possible
- Tables for multi-platform or multi-component summaries

**STEP 4 — Save to artifacts:**
Write `session_handoff.md` to the conversation's artifact directory:
`<appDataDir>/brain/<conversation-id>/session_handoff.md`

**STEP 5 — Confirm:**
*"Handoff saved. In your next chat, just mention this project and I'll pull the context automatically."*

---

## How the Next Session Uses It

The next conversation will automatically have access to this conversation's artifacts via the persistent context system. The agent should:

1. Check KI summaries and conversation summaries for the relevant session
2. Read `session_handoff.md` from the previous conversation's artifacts
3. Brief the user in 3 sentences: what was built, where it left off, what's next
4. Ask: *"Ready to pick up from [first item in Next Steps]?"*

---

## Tags
`[builder]` `[all-personas]` `[context-management]`

## Last tested: April 2026
