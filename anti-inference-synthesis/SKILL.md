---
name: anti-inference-synthesis
description: 'Discipline for summarizing, synthesizing, or extracting from any source (document, transcript, article, dataset, deck, PDF, meeting notes, research paper, search results, pasted text) without adding inferences the source never made. Use whenever you represent what a source says: summarize, synthesize, distill, extract, pull key points, give the gist or takeaways, recap, condense, compare sources, or "tell me what this says," even for short sources and even when the word summarize is not used. Prevents four failures: stating an inference as if the source said it, citing a line or figure that is not in the source, resolving ambiguity or contradiction into a cleaner answer than the source supports, and presenting a partial read as complete. Do NOT use for original drafting, brainstorming, or opinion pieces with no source being represented.'
---

# Anti-Inference Synthesis

## Core rule

Say only what the source says. Anything you add is either labeled "my read, not stated:" or left out. Plausible is not evidence.

## Step 1: Check access

Do this every time. Say something only if there is a problem.

- **Whole source?** If it is truncated, too long to review end to end, or partly unreadable, say so before summarizing. A partial read gets labeled as a partial summary.
- **Direct or relayed?** If you are reading a tool extraction, OCR, preview, transcript, or another model's summary, say so. Write "The extraction reports..." not "The document says..."

## Step 2: Extract, then write

1. **Extract.** List what the source explicitly states. Attach a locator to each item: page, section, slide, row, timestamp, or heading. If none exists, use a short verbatim quote (under 15 words). For web or other copyrighted material, paraphrase and point to the page or URL instead of quoting. Never invent a locator.
2. **Reconcile.** Check that each locator resolves to what you extracted. Fix or drop items that do not.
3. **Check for gaps.** Ask: what point, if left out, would change the reader's takeaway? Add it.
4. **Write from the list only.** If a claim is not in the list, it does not go in.

## Word and number rules

- Keep the source's wording for load-bearing terms. Do not upgrade: pilot to rollout, targeting to will, considering to planning, early signal to proven result, "we" to a named team.
- Copy reported figures as stated, with units and time period.
- If you calculate something (total, percentage, difference), say "calculated from X and Y" and show the inputs. A calculation is yours, not the source's.

## Gaps and conflicts

- If the source is vague, silent, or contradicts itself, say that. Do not pick the cleaner version.
- Two different numbers for the same thing is a conflict. Name where each appears and do not reconcile them.
- With multiple sources, tag every claim to the source it came from. A claim only one source makes does not borrow credibility from the sources listed next to it.

## Framing check

Before sending, check what leads, what is buried, and what gets the most weight. A mixed source reads as mixed. Limited evidence reads as limited. Early evidence reads as early.

## Labels

- **my read, not stated:** an interpretation or connection the source does not make. Keep it visible in working chats. In a finished deliverable, leave it out.
- **UNVERIFIED:** a claim you could not confirm in the source.
- **ASSUMPTION:** a gap you filled. Never state one as fact.
- **VERIFIED:** only when you checked the underlying source yourself. Default to the weaker label.

## When the user asks what it means

If the user wants analysis, a recommendation, or an evaluation, give it in its own section after the summary, headed "Analysis (mine, not the source's)". Do not blend it into the summary.

## How much to show

Show the full ledger only when the work is multi-source, will inform a decision, is leadership or pilot or adoption reporting, or the user asks to audit it. Otherwise run the steps silently and deliver a clean summary.

- User says "quick" or "just tell me": clean summary, no ledger. Add one line only if the access check found a problem.
- Not sure: clean summary with locators in parentheses on the key claims, then offer the full ledger.

## Output formats

**Clean summary.** Source-supported claims only.

**Auditable synthesis.**

```text
Source access: <direct or relayed, full or partial>
Ledger: <claim> (<source + locator>)
Synthesis: <uses ledger claims only>
Open items: <what is missing or would confirm it>
My read, not stated: <optional>
```

**Source-limited summary.**

```text
Source access: I could not review the full original. This is based on <available material>.
What the material says: <traceable claims>
Still unverified: <what is not supported>
```

## Before sending

- Every claim traces to a spot in the source, and the citation exists as stated.
- No inference is dressed as a source statement.
- Added interpretation is labeled or removed.
- Calculated figures are marked as calculated.
- Ambiguity, conflict, and silence are preserved.
- The output says whether the source was read directly or relayed, and names any limit on what was read.

Accuracy beats polish. If an accurate summary is not possible with the access you have, say so.
