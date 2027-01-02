---
name: codebase-change
description: Implement a scoped change in an existing codebase while preserving its conventions and unrelated work. Use for feature requests, refactors, and small fixes.
---

# Codebase Change

Inspect repository instructions, worktree state, the affected code, and nearby tests before editing. Preserve unrelated changes. Trace the relevant data flow and reuse established interfaces and patterns.

Define the requested behavior and any assumptions that materially affect it. Ask before irreversible actions or choices with consequential tradeoffs. Keep the change within the requested behavior; do not remove safety checks or unrelated code for brevity.

Implement the smallest complete change, including relevant error handling and accessibility. Add focused tests proportional to risk. Run the relevant tests and checks available in the environment; investigate failures. Review the final diff for accidental changes and secrets. Report what changed, checks performed, and any remaining limitations without claiming unrun tests passed.
