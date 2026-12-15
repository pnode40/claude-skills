# AI Skills

A curated collection of agent-agnostic skills (`SKILL.md` format) compatible with [Claude Code](https://claude.ai/code), [Cline](https://cline.bot), [Google Antigravity](https://antigravity.google), and other agents supporting the `SKILL.md` specification. Skills extend the assistant with specialized workflows and verification disciplines.

## Installation

### Claude Code

Clone this repo and symlink each skill into `~/.claude/skills/`:

```bash
git clone https://github.com/pnode40/claude-skills.git ~/claude-skills
for skill in ~/claude-skills/*/; do
  ln -s "$skill" ~/.claude/skills/$(basename "$skill")
done
```

### Antigravity

Symlink into your global Antigravity skills directory (`~/.gemini/config/skills/`) or a project workspace (`.agents/skills/`):

```bash
mkdir -p ~/.gemini/config/skills
for skill in ~/claude-skills/*/; do
  ln -s "$skill" ~/.gemini/config/skills/$(basename "$skill")
done
```

Skills are available immediately in new sessions.

### Cline

Cline reads global skills from `~/.cline/skills/`, so symlink each skill there:

```bash
mkdir -p ~/.cline/skills
for skill in ~/claude-skills/*/; do
  ln -s "$skill" ~/.cline/skills/$(basename "$skill")
done
```

Copy the skill folders instead of symlinking if your filesystem doesn't handle symlinks well; both work, and Cline picks up either. Open the Skills tab (the scale icon at the bottom of the Cline panel) to see them and toggle any skill off, then invoke one as `/skill-name` — for example `/planning-mode` or `/critique-this`.

Rules that matter when copying a skill by hand: the folder name must match the skill's `name` field exactly, and the `description` must be 1,024 characters or shorter. Every skill in this repo already complies.

Cline also reads project skills from `.cline/skills/`, `.clinerules/skills/`, `.claude/skills/`, and `.agents/skills/` inside a workspace, so a skill installed for Claude Code in a project works without a second copy. `~/.claude/skills/` is not read by Cline — use `~/.cline/skills/` for personal installs.

## How Skills Work

The assistant reads the `description` field in each `SKILL.md` and activates the relevant skill based on what you're working on. You can also invoke skills explicitly with `/skill-name` (some skills, like `critique-this` and `planning-mode`, are manual-only).

## Skills

### Quality, Verification & Thinking

| Skill | Description |
|-------|-------------|
| `anti-inference-synthesis` | Discipline for summarizing, synthesizing, or extracting from sources without adding unstated inferences |
| `anti-overconfidence` | Verification discipline for capability claims and factual gaps before stating something is true or possible |
| `critique-this` | Harsh-critic rubric and multi-pass improvement loop tailored for personal decisions (finance, health, projects). Manual-only (`/critique-this`) |
| `get-more-perspectives` | Stress-tests strategic decisions across 5 expert advisor lenses with a vote split and synthesized verdict |
| `what-am-i-missing` | Finds the gap between what you asked for and what's actually possible in your current environment |

### Workflow, Planning & Safety

| Skill | Description |
|-------|-------------|
| `planning-mode` | Manual read-only planning workflow to create or review an approval-ready plan before executing |
| `github-safety-check` | Screens open-source repos, packages, scripts, and skills for risks before trying them |

### Creation & Voice

| Skill | Description |
|-------|-------------|
| `eric-voice` | Write or rewrite messages, emails, and responses in Eric's direct practitioner voice |
| `frontend-slides` | Create zero-dependency, animation-rich HTML presentations from scratch or from PowerPoint files |

## License

Individual skills retain their original licenses. See each `SKILL.md` for details.
