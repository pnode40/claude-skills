# Critique This: setup and use (Discovery Education)

## What it does

When Claude gives you a substantial work output, like a recommendation for a leader, a Copilot or Delphi prompt, a template, or a plan, type **critique this**. Claude then acts as a harsh critic. It works out what the output is supposed to achieve, builds a scoring rubric for that goal, scores the output, fixes the weak spots, and gives you the improved version with a scorecard showing what changed.

## Install (about 2 minutes)

1. Download **critique-this-enterprise.zip**. Do not unzip it.
2. Open Claude in a web browser or the desktop app and go to **Settings**.
3. Find the **Skills** section and choose the option to upload a skill.
4. Select the zip file.
5. Make sure the skill shows up in your list and is turned on.

**If you don't see an upload option,** your workspace admin may manage skills for the organization. Contact the AI Enablement team.

Claude's settings layout changes from time to time. If you can't find the Skills section, see Anthropic's help article: https://support.claude.com/en/articles/12512198-how-to-create-custom-skills

**Claude Code users:** unzip it into `~/.claude/skills/` so you have `~/.claude/skills/critique-this/SKILL.md`. Then type `/critique-this`.

## How to use it

After Claude produces something you want improved, type:

> critique this

You can also point at something specific:

- "critique this recommendation" (when there's more than one thing in the chat)
- Paste text or upload a file, then type "critique this"

## When it's worth using

It uses more time and effort than a normal reply, so save it for outputs that matter:

- Comparisons for a leader that end in a rank, pick, or retire recommendation
- Prompts, personas, or skills for Copilot, Delphi, or another AI
- Templates or standards other teams will copy
- Who-can-build, share, or edit layouts
- Merging several stale context documents into one
- Scored data or pipeline reviews with named priorities
- Plans and rollouts
- Code and data-fix scripts

**Skip it for** emails, LinkedIn posts, short messages, quick lookups, research for your own reference, and diagrams built from a style you supplied. For those, just tell Claude what to change.

## What you'll see

1. **Target and goal:** what Claude critiqued and what it thinks the output is for. If the goal is wrong, say so.
2. **Top fixes:** up to 3 things it changed.
3. **The improved output**
4. **Scorecard:** each criterion scored before and after, with the reason.

## Tips

- **Disagree with a score?** Give Claude your reason. It will re-score if you add new information, but not just because you pushed back.
- **Running it twice** on the same output usually gives small gains. Claude will tell you when it's reached that point.
- **The scores are Claude's judgment of its own work.** Read the evidence column to decide whether you agree, and apply your own review before sending anything to a leader.
- **Data rules still apply.** The skill doesn't change what you're allowed to paste into Claude. Follow Discovery Education's AI and data policies.
