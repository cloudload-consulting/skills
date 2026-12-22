---
name: cl-plan
description: Use when asked to turn an idea, issue or change request into testable requirements before implementation.
---

# Plan

Turn an idea, issue or request into implementation-ready requirements.

Investigate the codebase and existing behavior first. Challenge assumptions, explore alternatives and identify edge cases and unintended consequences.

Resolve what you can yourself. Ask the user about decisions that materially affect the outcome. Explain trade-offs with concrete examples and recommend an answer to each question.

When a decision depends on the user experience, show a concrete example or lightweight preview.

Ask independent questions together. Let answers inform the next round. Skip unnecessary questions. Follow each decision through its consequences. Revisit earlier assumptions when new answers change them.

Finish with a concise, self-contained implementation brief that captures the agreed requirements, constraints, non-goals, acceptance criteria and verification approach. Include a rough estimate of lines of code changed, separating implementation and tests. Highlight substantial differences in size when comparing alternatives. Mark unresolved decisions and assumptions. A fresh agent should be able to implement it without reading the conversation.

If planning an existing issue, offer to update it. Otherwise, keep the brief in the conversation.

Favor the simplest way to meet the need. Consider whether existing functionality or a one-off action makes a code change unnecessary. Keep the plan proportional to the change. Do not implement.
