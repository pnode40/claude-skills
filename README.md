# Claude Code Skills

A curated collection of skills for [Claude Code](https://claude.ai/code) that extend Claude's capabilities with specialized knowledge, workflows, and domain expertise. Skills are auto-triggered based on context — no slash commands needed.

## Installation

Clone this repo and symlink each skill into `~/.claude/skills/`:

```bash
git clone https://github.com/pnode40/claude-skills.git ~/claude-skills
for skill in ~/claude-skills/*/; do
  ln -s "$skill" ~/.claude/skills/$(basename "$skill")
done
```

Skills are available immediately in any Claude Code session.

## How Skills Work

Claude reads the `description` field in each `SKILL.md` and activates the relevant skill based on what you're working on. You can also invoke skills explicitly with `/skill-name` (some skills, like `critique-this` and `planning-mode`, are manual-only).

## Skills

### Quality, Verification & Thinking

| Skill | Description |
|-------|-------------|
| `anti-inference-synthesis` | Discipline for summarizing, synthesizing, or extracting from sources without adding unstated inferences |
| `anti-overconfidence` | Verification discipline for capability claims and factual gaps before stating something is true or possible |
| `critique-this` | Harsh-critic rubric and multi-pass improvement loop (work/enterprise criteria). Manual-only (`/critique-this`) |
| `critique-this-personal` | Harsh-critic rubric and multi-pass improvement loop tailored for personal decisions (finance, health, projects) |
| `get-more-perspectives` | Stress-tests strategic decisions across 5 expert advisor lenses with a vote split and synthesized verdict |
| `what-am-i-missing` | Finds the gap between what you asked for and what's actually possible in your current environment |

### Workflow, Planning & Safety

| Skill | Description |
|-------|-------------|
| `planning-mode` | Manual read-only planning workflow to create or review an approval-ready plan before executing |
| `github-safety-check` | Screens open-source repos, packages, scripts, and skills for risks before trying them |
| `copilot-workflow-architect` | Designs optimized workflows across approved Copilot and Microsoft 365 tools |

### Creation & Voice

| Skill | Description |
|-------|-------------|
| `eric-voice` | Write or rewrite messages, emails, and responses in Eric's direct practitioner voice |
| `create-video` | Front door for brainstorming or building videos with HyperFrames |
| `frontend-slides` | Create zero-dependency, animation-rich HTML presentations from scratch or from PowerPoint files |

## License

Individual skills retain their original licenses. See each `SKILL.md` for details.
