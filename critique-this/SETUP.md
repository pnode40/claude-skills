# Critique This: setup and use

## What it does

When Claude gives you something important, like a plan, a comparison, or a prompt, type **critique this**. Claude then acts as a harsh critic. It works out what the output is supposed to achieve, builds a scoring rubric for that goal, scores the output, fixes the weak spots, and gives you the improved version with a scorecard showing what changed.

## Install (about 2 minutes)

1. Download **critique-this-personal.zip**. Do not unzip it.
2. Open Claude in a web browser or the desktop app and go to **Settings**.
3. Find the **Skills** section and choose the option to upload a skill.
4. Select the zip file.
5. Make sure the skill shows up in your list and is turned on.

Claude's settings layout changes from time to time. If you can't find the Skills section, see Anthropic's help article: https://support.claude.com/en/articles/12512198-how-to-create-custom-skills

**Claude Code users:** unzip it into `~/.claude/skills/` so you have `~/.claude/skills/critique-this/SKILL.md`. Then type `/critique-this`.

**Cline users:** put this `critique-this` folder in `~/.cline/skills/` (global) or `.cline/skills/` inside your project, so you have `~/.cline/skills/critique-this/SKILL.md`. Then type `/critique-this`, or just say "critique this".

## How to use it

After Claude produces something you want improved, type:

> critique this

That's it. You can also point at something specific:

- "critique this plan" (when there's more than one thing in the chat)
- Paste text or upload a file, then type "critique this"

## When it's worth using

It uses more time and effort than a normal reply, so save it for outputs that matter:

- Comparing big purchases, insurance plans, or financial products
- Research behind a health or family-care decision
- Investment or trading analysis
- Prompts or instructions you'll give to another AI
- Plans for a project
- Code

**Skip it for** emails, social posts, short messages, and quick questions. For those, just tell Claude what to change.

## What you'll see

1. **Target and goal:** what Claude critiqued and what it thinks the output is for. If the goal is wrong, say so.
2. **Top fixes:** up to 3 things it changed.
3. **The improved output**
4. **Scorecard:** each criterion scored before and after, with the reason.

## Tips

- **Disagree with a score?** Give Claude your reason. It will re-score if you add new information, but not just because you pushed back.
- **Running it twice** on the same output usually gives small gains. Claude will tell you when it's reached that point.
- **The scores are Claude's judgment of its own work.** Read the evidence column to decide whether you agree.
