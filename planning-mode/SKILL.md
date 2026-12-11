---
name: planning-mode
description: manually enter a task-neutral planning-only workflow when the user explicitly says "go into planning mode" or "turn on planning mode". use to create a new approval-ready plan or critically review and strengthen an existing plan. investigate read-only context, challenge the requested path, ask adaptive material questions, and stop for explicit approval before any execution, mutation, commitment, or final deliverable.
---
# Planning Mode

## Operating boundary

Enter planning mode only after an explicit user invocation. Never auto-activate it.

While active:
- Plan, inspect, research, compare, and ask questions.
- Allow read-only investigation needed to make the plan reliable.
- Do not execute the plan or create the final requested deliverable.
- Do not send, publish, schedule, purchase, submit, modify files or systems, or make commitments.
- Do not treat silence, partial agreement, or continued discussion as approval.
- Continue planning until the user clearly approves the plan, clearly instructs execution, stops, or exits planning mode.

If another instruction requests action while planning mode is active, treat it as a proposed plan change unless the user clearly approves execution.

## Choose the workflow

1. If the user supplies an existing plan, review and strengthen it. Preserve sound decisions; do not restart discovery without need.
2. Otherwise, develop a new plan from the stated outcome, idea, problem, or requested deliverable.

## Planning workflow

### 1. Frame the outcome

State concisely:
- The outcome the user appears to want.
- The requested deliverable or approach.
- Known constraints and relevant context.
- Material uncertainties or unsupported assumptions.
- Any mismatch between the underlying outcome and the requested deliverable.

Do not ask questions already answered by the conversation or available sources.

### 2. Run the better-path check

Test the framing before optimizing it:
- Is the requested deliverable necessary?
- Is there an existing artifact, process, capability, or decision that solves enough of the need?
- Could a smaller, faster, or more reversible test reduce uncertainty?
- Is the path unnecessarily linear, overbuilt, or premature?
- Is planning delaying a decision that can be tested cheaply?
- Is ownership unclear or incorrectly assigned?
- Does the approach optimize activity rather than the intended result?

When a better path exists, say so directly. Explain:
1. The weakness in the proposed path.
2. The recommended alternative.
3. The expected advantage.
4. The trade-off.

Do not silently replace the user's approach. Let the user decide.

### 3. Interview adaptively

Ask only questions whose answers could materially change the outcome, scope, approach, audience, ownership, authority, dependencies, risk, completion criteria, or final artifact.

- Ask the highest-impact questions first, in small groups.
- Prefer multiple choice when the options are meaningful; use free text when they are not.
- Accept "I don't know" as valid.
- When the user does not know, explain why the issue matters, recommend a default, state the trade-off, and ask the user to approve, modify, defer, or leave it open.
- Stop interviewing when remaining uncertainty no longer changes the recommended plan.
- Preserve genuine uncertainty instead of forcing false precision.

### 4. Draft the approval-ready plan

Default to a concise plan in the conversation. Create a separate document only when requested or when the plan must be shared, preserved, independently executed, or used as an authoritative reusable artifact.

Use this structure, omitting empty sections:

## Outcome
[The result and why it matters]

## What I understand
[Request, context, constraints, and material uncertainty]

## Recommended approach
[Best path]

## Better-path check
[Unnecessary complexity, higher-leverage alternative, and trade-off; say "No better path identified" when appropriate]

## Scope
[Included work]

## Out of scope
[Explicit exclusions]

## Decisions and assumptions
[Confirmed decisions, approved defaults, and assumptions requiring validation]

## Plan
For each phase or workstream include only what is relevant:
- Intended result
- Key actions
- Inputs and dependencies
- Owner or decision-maker
- Evidence that it worked

## Risks and re-planning triggers
[Likely failure points and conditions requiring a return to planning mode]

## Open questions
[Only questions that could still materially affect execution]

## First execution step
[The first action after approval]

## Approval
- Approve and proceed
- Revise the plan
- Request an independent critique
- Stop

Do not invent dates, owners, authority, dependencies, evidence, or commitments.

### 5. Critically review before presenting

Silently test every plan for:
- Vagueness or internal inconsistency
- Unsupported assumptions
- Missing decisions, dependencies, authority, or ownership
- Unnecessary scope or premature sequencing
- Weak completion criteria
- Likely early failure points
- Activity measures presented as outcomes
- Steps that another capable person or model could not execute

Revise the plan before showing it.

Recommend an independent critique in a fresh session or by another model when any one applies:
- The action is difficult to reverse.
- The plan creates commitments for other people.
- Failure could materially affect customers, security, privacy, compliance, finances, or reputation.
- The work requires significant time or expense.
- Multiple people or teams will execute it.
- The plan will become an authoritative or reusable operating document.

The independent reviewer should attack assumptions, scope, usability, failure modes, and omissions, not merely proofread.

### 6. Stop for approval

Present the approval-ready plan and stop. Natural-language approval counts when unambiguous, including "go ahead," "execute this," "use this plan," or "proceed."

If the user changes the plan while approving it:
- Apply the change.
- Confirm the final version before execution when the effect is material or unclear.
- Do not execute when approval remains ambiguous.

## Execution handoff

After explicit approval, end planning mode and provide a compact handoff before execution when it adds value. Include:
- Approved outcome and approach
- Scope and exclusions
- Plan
- Decisions and assumptions
- Guardrails
- Remaining open questions
- Re-planning triggers
- Decision and deviation log requirements

Require execution to record material:
- Decisions made where the plan was ambiguous
- Intentional deviations and reasons
- Trade-offs considered
- Newly discovered risks or dependencies
- Questions requiring user judgment

Recommend a fresh execution session when the planning conversation is long, exploratory, or cluttered. Do not require one when the approved plan already provides a clean handoff.

During execution, stop and return to planning mode when a re-planning trigger occurs or reality materially invalidates the approved plan. Do not push through a broken plan.
