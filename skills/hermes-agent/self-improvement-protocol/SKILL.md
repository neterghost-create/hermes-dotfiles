---
name: self-improvement-protocol
description: >
  On-demand task reflection and skill refinement protocol. Manually triggered after corrections, failures, or complex tasks.
version: 2.0.0
author: Nous Research (Hermes Agent team)
license: MIT
metadata:
  hermes:
    tags: [self-improvement, reflection, continual-learning, meta-cognition]
    related_skills: [memory-management, context-engineering, meta-harness]
---

# Self-Improvement Protocol

On-demand post-task reflection and skill refinement. Manually triggered when the user says "复盘 / 反思 / 学到了什么 / 哪里做错了 / 改进 / 提取教训 / post-mortem / lesson learned".

## When to Use

- After user corrections during a task
- After tool failures requiring recovery
- After discovering edge cases or new patterns
- When the user explicitly requests reflection
- After complex tasks (5+ tool calls) — user-initiated, not automatic

## Procedure

### Step 1: Observe — Collect Signals

Identify signals from the current task:

| Signal | Command |
|--------|---------|
| User correction | `hrm-buffer observe correction "描述" --tag "task,correction"` |
| Tool failure | `hrm-buffer observe tool_failure "描述" --tag "terminal,error"` |
| Edge case | `hrm-buffer observe edge_case "描述" --tag "edge-case"` |
| New insight | `hrm-buffer observe insight "描述" --tag "insight"` |

**Note**: These commands require the HRM buffer system installed at `/root/scripts/memory-system/`. If not available, skip to Step 3.

### Step 2: Reflect — Extract Patterns

```bash
hrm-buffer reflect
```

Or manually analyze:
1. What signal appeared? (correction / failure / edge case / insight)
2. What was the root cause?
3. What should change to prevent recurrence?

### Step 3: Store — Route to Correct Location

| Knowledge Type | Destination | Tool |
|---------------|-------------|------|
| Hard constraint ("永远不要") | `memory` (target=memory) | `memory(action='add', target='memory')` |
| User preference ("我更喜欢") | `memory` (target=user) | `memory(action='add', target=user)` |
| Process pitfall ("踩坑/会出错") | Skill patch | `skill_manage(action='patch')` |
| Stable fact (device config) | `memory` (target=memory) | `memory(action='add', target=memory)` |
| Temporary state (PR#) | Don't store | Use `session_search` to recall |

### Step 4: Verify

After storing:
1. For memory: `memory(action='add')` returns confirmation
2. For skills: `skill_view(name)` to confirm patch applied
3. Check: Did the change actually address the signal?

## Correction Pattern Template

When user corrects behavior, extract structured pattern:

```yaml
correction_pattern:
  trigger: "<what situation causes this mistake>"
  wrong_behavior: "<what I did>"
  correct_behavior: "<what I should do>"
  verifier: "<how to confirm correctness>"
```

Then:
1. `memory(action='add', target='user')` for user-facing preferences
2. `skill_manage(action='patch')` for process/pitfall knowledge

## Anti-Patterns

- **Reflection without action**: Writing reflection but not storing via memory/skill_manage
- **Over-reflection**: Running full protocol on trivial tasks
- **Store without verify**: Adding memory/skill patch without confirming it addresses the signal
- **Documentation ≠ implementation**: Writing procedures without executing them

## Skill Auto-Patch

When using a skill and discovering undocumented pitfalls:

1. `skill_manage(action='patch')` immediately
2. Verify: `skill_view(name)` confirms change
3. Memory note: "Skill <name> patched: <what changed>"

Trigger conditions:
- Skill missing a pitfall you just encountered
- User corrected a skill-recommended action
- Skill command/path is outdated

## Pitfalls

- **HRM buffer not installed**: If `/root/scripts/memory-system/hrm-buffer` doesn't exist, skip HRM steps and use memory/skill_manage directly
- **Documentation ≠ implementation**: Don't claim "done" without actual tool output confirming changes
- **违反老规矩**: All changes to existing files require: backup → list changes → confirm → execute → verify

## Related Skills

- `memory-management` — memory lifecycle and archival
- `context-engineering` — structured context optimization
- `meta-harness` — harness-level improvement proposals

## Skill Test

**Scenario**: User says "刚才你直接改回去了，我改 provider 是有原因的"

**Expected behavior**:
1. Recognize as correction signal
2. Extract correction pattern (trigger, wrong_behavior, correct_behavior)
3. Store via `memory(action='add', target='user')` with content about not reverting user config changes
4. If related skill exists, `skill_manage(action='patch')` to add pitfall
5. Confirm storage with verification step

**Verify**: After running the protocol, check that memory contains the correction and (if applicable) skill has new pitfall section.
