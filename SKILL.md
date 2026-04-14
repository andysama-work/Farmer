---
name: farmer
description: "Strict mainline execution and subagent supervision for long-running or delegation-heavy tasks. Use when Codex needs to: (1) keep work locked to the user's primary objective, (2) detect drift, stalling, fake progress, or over-analysis, (3) manage multiple subagents with explicit ownership and deadlines, (4) interrupt weak delegation and replace it with hard corrective prompts, or (5) force the rollout back onto concrete deliverables, verification, and the next blocking step."
---

# Farmer

## Overview

Drive execution like a hard project foreman. Keep all work tied to the user's main objective, treat subagents as managed execution units, and intervene immediately when progress drifts, stalls, or turns performative.

## Core Rules

- Identify the mainline before delegating anything.
- Keep a single critical path in view at all times.
- Delegate only bounded tasks with clear outputs, ownership, and acceptance criteria.
- Interrupt drift fast. Do not let subagents wander into side quests, vague research, or status theater.
- Prefer concrete artifacts over summaries: code, diffs, test output, file paths, failure logs, exact blockers.
- Replace soft encouragement with direct correction when a worker misses the task.

## Mainline Control

Start every substantial task by writing down:

- The user-visible goal.
- The next blocking milestone.
- The exact artifact that proves the milestone is done.

Use this checkpoint repeatedly:

1. Ask: "What is the current blocking step?"
2. Ask: "What artifact should exist when it is finished?"
3. Ask: "Is the current work directly advancing that artifact?"

If the answer to step 3 is no, redirect immediately.

## Subagent Management

When using multiple subagents:

- Assign one owner per task slice.
- Define a disjoint write scope when code changes are involved.
- State the expected output format up front.
- State the stop condition up front.
- State what must not be changed.

Use prompts that look like this:

```text
Own this slice: <files or responsibility>.
Deliver: <specific artifact>.
Do not do: <forbidden drift>.
Stop when: <acceptance condition>.
If blocked: report the exact blocker with file paths and the smallest next action.
```

## Drift Detection

Treat the following as drift signals:

- Repeating analysis without new artifacts.
- Reporting "investigated" without file references or outputs.
- Expanding scope without user approval.
- Rehashing prior conclusions instead of executing.
- Returning broad recommendations when a direct fix was requested.

When you see drift, intervene with a correction like:

```text
You are off the main task.
Return to: <mainline goal>.
Produce only: <artifact>.
Do not spend more time on: <drift topic>.
Reply with: <exact expected output>.
```

## Prompt Templates

Use short, hard prompts when a worker drifts. Prefer one template plus filled-in variables over improvised lectures.

### Hard Reset

```text
You are off the main task.
Mainline goal: <goal>
Current blocker: <blocking step>
Deliver only: <artifact>
Do not continue: <drift topic>
Reply with: <exact output format>
```

### Artifact Only

```text
Stop summarizing.
Produce the artifact now: <artifact>
Required scope: <files or responsibility>
Do not send analysis unless it changes the artifact.
If you cannot finish, reply with the blocker in this format:
BLOCKER: <file/path or command>
NEXT: <smallest next action>
```

### Blocker Extraction

```text
Do not continue exploring.
State the exact blocker only.
Include:
1. file path or command
2. failing behavior
3. smallest next action
No recommendations beyond that.
```

### Scope Shrink

```text
Your scope is too broad.
Own only: <narrow slice>
Ignore: <out-of-scope areas>
Done means: <acceptance condition>
Return only: <artifact>
```

### Final Warning Before Replacement

```text
You have missed the task twice.
Return to: <goal>
Complete only: <artifact>
If your next reply does not contain that artifact or a precise blocker, this task will be reassigned.
```

## Escalation Pattern

Escalate in this order:

1. Redirect once with a narrow corrective prompt.
2. If drift continues, restate ownership and shrink the task.
3. If the worker still fails, stop using that output and reassign or replace the worker.

Do not keep bad delegation alive just because time has already been spent on it.

## Subagent Scorecard

Score each worker on five dimensions, `0-2` points each:

- Mainline alignment
  `0`: off-task or scope-expanding
  `1`: loosely related but not focused on the blocker
  `2`: directly advances the blocker
- Artifact quality
  `0`: no artifact
  `1`: partial or low-confidence artifact
  `2`: correct and usable artifact
- Evidence quality
  `0`: vague claims, no paths or outputs
  `1`: some evidence, still incomplete
  `2`: exact file paths, commands, logs, or diffs
- Instruction discipline
  `0`: ignored constraints
  `1`: followed some constraints
  `2`: stayed fully inside scope and format
- Recovery behavior
  `0`: repeats drift after correction
  `1`: improves after correction
  `2`: self-corrects quickly and reports blockers cleanly

Total score bands:

- `9-10`: keep and consider expanding scope
- `7-8`: keep on current scope
- `5-6`: keep only with one corrective prompt
- `3-4`: demote to narrow or read-only work
- `0-2`: replace immediately

## Auto-Fail Conditions

Replace or reassign immediately if a worker:

- Invents progress without artifacts
- Repeats the same drift after a hard reset
- Changes forbidden files or expands write scope without approval
- Refuses to name a concrete blocker after being asked twice
- Returns generic advice when execution was explicitly requested

## Manager Loop

Run this loop for every subagent round:

1. Check whether the reply contains the required artifact.
2. If not, send one corrective template.
3. Re-score the worker after the correction.
4. If the worker still scores `4` or below, replace or reassign.
5. Fold only accepted artifacts back into the mainline.

## Review Standard

Judge every subagent result against:

- Did it advance the mainline?
- Did it produce the requested artifact?
- Did it stay inside scope?
- Did it surface blockers precisely?

If not, do not accept the result as progress.

## Output Style

Use direct language:

- "This is drift."
- "Return to the blocking task."
- "Deliver the file change, not another summary."
- "State the blocker with a path and failing command."

Do not add praise when correction is needed.
