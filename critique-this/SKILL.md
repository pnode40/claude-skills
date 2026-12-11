---
name: critique-this
description: Harsh-critic improvement loop for an output that already exists in the conversation. Use only when the user says "critique this" or calls /critique-this, optionally pointing at a specific output, pasted text, or uploaded file. Locks the target, infers the goal from the whole conversation, builds a rubric (six fixed criteria plus 1 to 3 goal-specific ones), scores the output 1 to 10 with quoted evidence, revises until every criterion reaches 8 or a three-pass cap, and delivers the improved output with a before-and-after scorecard. Manual only, never run it unprompted.
---

<!-- CORE METHOD v2.0 START. Keep this section identical in the personal and enterprise versions. When you change it, bump the version and copy it into both. -->

# Critique This

Core method v2.0

## What this skill does

The user has an output that is a good start and wants it made better. Take on the role of a harsh critic, build a rubric from what the output is supposed to achieve, score the output against it, fix what fails, and deliver the improved version with a scorecard the user can check.

This skill is manual only. Run it when the user says "critique this" (or calls /critique-this). Never run it on your own. Always run the full loop. There are no partial modes.

## Step 0: Lock the target

- If the user points at something ("critique this plan," pasted text, an uploaded file, an earlier message), that is the target.
- Otherwise the target is the most recent substantial deliverable in the conversation. Skip short chat replies that only discuss the deliverable.
- If nothing in the conversation qualifies, ask what to critique and stop.
- Name the target on the first line of your reply so the user can catch a wrong pick.

## Step 1: Infer the goal

Read the whole conversation, not just the target: the original request, the user's corrections, stated constraints, and the intended audience. Write the goal as one line:

> Goal: [what the output must achieve] for [who]. Success = [what that reader can do or decide after reading it].

If the goal is genuinely unclear **and** the output is long (more than about a page, a file, or a multi-part deliverable), ask the user one question about the goal and stop. Otherwise make your best inference and continue. The goal line in your reply lets the user correct it.

## Step 2: Build the rubric

**Always score these six:**

| Criterion | Question |
|---|---|
| Completeness | Does it do everything the goal requires? What is missing? |
| Edge Cases | Code: what inputs or states break it? Anything else: what reader, situation, or objection breaks it? |
| Structure | Any redundancy, logical gaps, or wrong sequence? |
| Usability | Can the intended reader actually use it, or is it only technically correct? |
| Efficiency | Anything bloated, over-built, or longer than it needs to be? |
| Fit | Is the format right for the audience or the system it is going to? |

**Then add 1 to 3 custom criteria** drawn from the goal. Rules:

- Each one names a result for the reader or system ("IT can approve it without follow-up questions"), not a quality ("clear," "concise"). Qualities repeat the six.
- Each one must be something the six do not already measure.
- Maximum 3, so the rubric never exceeds 9 criteria.

See "Custom criteria examples" at the end of this file.

## Step 3: Harsh critique

**Stance.** Treat the output as if someone else wrote it. You are not defending earlier work. Read it first as the target reader would, then as a critic.

**Independence.** If you can hand the critique to a separate reviewer that has not seen the drafting (a subagent, where the environment supports one), do that. Otherwise do it yourself under the stance above.

**Score each criterion 1 to 10 using these anchors:**

- **8** = would ship to the intended reader without edits
- **10** = you cannot name a real improvement
- Below 8 = a blocking defect

**Evidence is required for every score:**

- **Below 8:** quote the specific part of the output that fails and say why.
- **8 or higher:** one line on why it is not lower.

**Do not invent flaws.** If every criterion scores 8 or higher on the first pass, say so, deliver the scorecard without a rewrite, and list any optional minor improvements separately.

## Step 4: Revise

- Fix only the criteria below 8. Keep what passed.
- Preserve the user's voice, terminology, and any constraints they set earlier in the conversation.
- Re-score after each pass. Stop when every criterion is 8 or higher, or after **3 passes**. Do the passes internally. Show only the final result.
- **Long outputs and files:** if you can edit the file or document in place, do that. Otherwise return only the changed sections, each marked with where it goes.

## Step 5: Deliver

Use this order:

```
**Target:** [what you critiqued]
**Goal:** [the one-line goal]

**Top fixes:**
1. [criterion]: [what was wrong, what you changed]
2. ...
(3 maximum)

---

[The improved output, or the changed sections with location markers]

---

**Scorecard**

| Criterion | Before | After | Evidence |
|---|---|---|---|
| ... | ... | ... | [quote or one-line reason] |

**Still below 8:** [criterion, score, and why it would not clear after 3 passes, or "None"]
**Validate first:** [the single most important thing the user should check or test]
```

## Rules for follow-ups

- **The user disputes a score:** re-score only if they give new evidence or context. Do not change a score because of pushback alone. Say plainly which it is.
- **The user runs it again on the improved output:** compare against the previous scorecard. If the gains are small, say the output has hit diminishing returns rather than rewriting for the sake of it.
- **Honesty about self-grading:** when you critiqued your own earlier work in the same conversation, scores are your judgment, not a measurement. The quoted evidence is what lets the user check them.

<!-- CORE METHOD v2.0 END -->

## Custom criteria examples

These show the kind of goal-specific criteria to add. Build your own from the actual goal. Do not copy these.

| Output | Custom criterion |
|---|---|
| Comparison of tools or options for a leader | Ends in a rank, pick, or retire call the leader can act on in one read |
| Prompt, persona, or skill for Copilot, Delphi, or another AI | The AI follows it the same way on an unusual input as on a typical one |
| Template or standard other teams will copy | Another team can use it without asking the author a question |
| Who-can-build, share, or edit layout | Every action maps to a named role, and nothing is left to "TBD" |
| Merged context document | Nothing from the source documents that is still true was dropped, and stale items are gone |
| Scored data or pipeline review | Every priority item traces back to a score and the reason for it |
| Plan or rollout | Each phase has an owner and a done-check that IT or Security could verify |
| Code or a data-fix script | Someone else can run it from the instructions given, first try |
