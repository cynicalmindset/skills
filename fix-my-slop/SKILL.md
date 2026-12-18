---
name: fix-my-slop
description: Clean up AI-generated or overengineered code in a diff, commit range, or named files while preserving behavior. Use when asked to fix slop, deslop a change, or simplify a patch before review.
---

# Fix My Slop

Use the scope the user gives. When no scope is given, inspect staged and unstaged changes and identify any relevant new files. Read nearby code and the affected callers before editing. Use repository conventions and actual call paths to decide which code is redundant. Preserve unrelated edits already in the workspace.

- Delete comments that repeat the code. Keep rationale, invariants, compatibility notes, and workarounds that explain why the code exists.
- Flatten pass-through wrappers and speculative options when callers gain nothing from them. Reuse existing project helpers when their behavior matches. Prefer a readable local expression for logic that has no meaningful reuse.
- Remove dead branches, duplicate conversions, and redundant defaults only when types, validated inputs, or callers establish that the simpler path is equivalent. Preserve handling for invalid input, existing data, and failed operations.
- Match the surrounding style and test conventions. Keep tests that cover observable behavior and preserve API contracts, error behavior, and accessibility.

Review the final diff for scope and behavior, then run the smallest existing checks that exercise the touched code. Report what you simplified and which checks ran. Flag any suspicious code whose behavior would need to change before it could be simplified.
