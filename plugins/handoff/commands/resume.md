---
description: Load existing handoff context to continue work
argument-hint: [--auto]
allowed-tools: Read, TodoWrite
---

Resume work from an existing handoff document at docs/handoff/HANDOFF.md.

## Behavior

**Default mode** (no arguments): Display the handoff content and ask the user how they want to proceed.

**Auto mode** (`--auto` flag): Automatically inject the context and begin working on the next steps.

## Steps

1. **Check for Handoff File**
   Read docs/handoff/HANDOFF.md if it exists.

2. **Parse Most Recent Handoff**
   The file may contain multiple handoff entries (appended with timestamps). Focus on the **most recent** handoff entry (the last `## Handoff: [TIMESTAMP]` section in the file).

3. **Based on Mode**:

   **If no arguments (default mode)**:
   - Display a summary of the most recent handoff:
     - When it was created
     - Current task state
     - Key decisions made
     - Any blockers
     - Next steps listed
     - Resume safety checks, including evidence to verify and unsafe-to-auto-resume conditions
   - Treat unfilled placeholders (`TODO`, `[placeholder]`, or bracketed template text) in the most recent handoff as missing evidence.
   - If the handoff says auto-resume is unsafe, or if required evidence is missing/stale/placeholder-only, say that clearly before offering next actions.
   - Ask the user: "How would you like to proceed? I can:
     1. Start working on the next steps
     2. Review the full handoff details first
     3. Do something else - please specify"

   **If `--auto` flag provided**:
   - Silently load the context
   - Check the "Resume Safety Check" section before acting
   - Treat unfilled placeholders (`TODO`, `[placeholder]`, or bracketed template text) as missing evidence.
   - If the handoff says auto-resume is unsafe, or required evidence is missing/stale/placeholder-only, stop and ask the user how to proceed instead of acting
   - Otherwise set up todos from the "Next Steps" section using TodoWrite
   - Begin working on the first next step immediately
   - Inform the user: "Resuming from handoff created at [TIMESTAMP]. Starting work on: [first next step]"

4. **Handle Missing Handoff**
   If docs/handoff/HANDOFF.md doesn't exist:
   - Inform the user: "No handoff file found at docs/handoff/HANDOFF.md. Would you like to describe your current task so I can help you continue?"

## Important Notes

- Pay attention to the "Critical Context" section - it contains gotchas and important info
- Respect any blockers mentioned - ask about their status before proceeding
- The "Key Decisions" section contains rationale that should guide continued work
- If multiple handoffs exist, you can offer to show history if user asks
- Treat the handoff as a resume hint, not authority; verify files, branches, tests, and stale blockers when the handoff names them
- Never auto-resume from a handoff whose latest entry still contains `TODO` or bracketed template placeholders in safety, summary, or context sections
