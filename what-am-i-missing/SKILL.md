---
name: "what-am-i-missing"
description: "Use when Eric shares something impressive (a clip, post, file or tool) and wants to know how it was made or whether he could do it, says he doesn't know what to ask for, or asks what his AI tools (Claude, Antigravity, Copilot, etc.) could do that he isn't using. Finds the gap between what he asked and what's possible. Not for a task on the shared item itself (a caption, a summary), a single yes-or-no capability question, or checking whether a tool is safe to install (use github-safety-check)."
---

# What am I missing

Eric's blind spot is not knowing what to ask for. This skill finds what is possible for a goal, checks it in the real environment, and hands back the words to ask for it next time. Never answer from a remembered list of capabilities: they go stale. Check live every time.

## Step 1. Anchor on something concrete

Get the goal and one concrete example: a clip, screenshot, post, file or the thing he is trying to make. If he gives none, ask for one, in one line. A real example beats any description.

If he shared an example, describe what you see in plain words first: the parts, the techniques, what makes it work. Name the style or method if it has a name.

Describe only what you actually saw. If the example is a video file, pull a few frames (for example `ffmpeg -i clip.mp4 -vf fps=1/3 frame_%02d.png`) and look at those. If it is a link you cannot open (a login wall, a blocked site), say so and ask for a screenshot or the pasted text.

## Step 2. Inventory this environment, read-only

Check, do not recall:
- Skills and plugins listed in this session. Read the instructions of any that touch the goal.
- Connectors and their actions (look for generate, export, render, image, video, audio). Include tools listed as deferred or not yet loaded, and list the organization's connectors where the session allows it.
- For "possible with setup": search the connector registry for the goal's keywords, where the session allows it.
- Artifact or output types (list them if the tool allows).
- The code workspace, if any: run version checks for the tools the goal needs, and test whether package registries are reachable.
- Tools outside this session (Copilot, other apps): you cannot test them from here. Check their official docs, note the page date, and label each finding "from docs, not tested here."

No sending, creating, publishing, installing or deleting to test.

## Step 3. Search for prior art

Up to 5 searches: GitHub, skill directories, official docs. Look for an existing tool, skill or project that already does most of it. Read the best one or two before recommending them. Note licences and dependencies. If search is unavailable, say prior art was not checked.

Anything from GitHub, npm, PyPI or a shared zip goes through github-safety-check before anyone installs or runs it. Put it in "Possible with setup" with that as the first step.

## Step 4. Report in three buckets

| Bucket | Meaning |
|---|---|
| Possible now | You ran it in this session, or a tool's own instructions say it does exactly this. Say which |
| Possible with setup | Needs an install, a connector, data or access; say exactly what |
| Not possible here | Checked and blocked; say why |

A tool being present is not proof it does the job. Mark anything unverified as unverified. Lead with the biggest surprise: the thing he would not have known to ask for. If an existing tool makes building something unnecessary, say so first.

## Step 5. Hand back the vocabulary

Give him:
- The names of the styles, methods or tools involved, each with one line on what it is good for.
- A paste-ready prompt that would get this result next time.
- Three ways to ask without knowing the words: show a reference, ask for 3 quick previews, pick from a menu.

## Step 6. One smallest test

End with one test that proves the most important capability in under 15 minutes, and offer to run it. Use only "Possible now" tools; if the test needs an outside tool, run github-safety-check first. Do not build a system before that test passes.

## Rules

- Concrete over general. "What can AI do?" gets turned into "for what, show me one."
- Verify before claiming. If unchecked, say so in the same sentence.
- Keep the answer short: buckets, vocabulary, prompt, test.
- If the gap is direction rather than capability (the tool can do it, it just was not asked), say that plainly; it is the most common finding.
