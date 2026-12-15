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

Cline reads global skills from `~/.cline/skills/` (`%USERPROFILE%\.cline\skills\` on Windows), so symlink each skill there:

```bash
mkdir -p ~/.cline/skills
for skill in ~/claude-skills/*/; do
  ln -s "$skill" ~/.cline/skills/$(basename "$skill")
done
```

On Windows, symlinks need Developer Mode or an elevated shell, so copy the folders from PowerShell instead:

```powershell
git clone https://github.com/pnode40/claude-skills.git $env:USERPROFILE\claude-skills
$dst = "$env:USERPROFILE\.cline\skills"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
'planning-mode','critique-this' | ForEach-Object {
  Copy-Item -Recurse -Force "$env:USERPROFILE\claude-skills\$_" "$dst\$_"
}
Get-ChildItem "$dst\*\SKILL.md"
```

Open the Skills tab (the scale icon at the bottom of the Cline panel) to see the installed skills and toggle any of them off, then invoke one as `/skill-name` — for example `/planning-mode` or `/critique-this`.

If a skill doesn't appear in the `/` menu: check that `SKILL.md` sits directly inside the skill folder (not one level deeper, which happens when a zip unpacks into a second folder), confirm the skill is listed in the Skills tab, and reload the window. Cline reads the skill list when a task starts, so a task opened before the copy won't see it. Older Cline builds without a Skills tab can still run the same files as workflows — copy the `SKILL.md` into `.clinerules/workflows/planning-mode.md` and `planning-mode` shows up as a `/` command.

Rules that matter when copying a skill by hand: the folder name must match the skill's `name` field exactly, and the `description` must be 1,024 characters or shorter. Every skill in this repo already complies.

Cline also reads project skills from `.cline/skills/`, `.clinerules/skills/`, `.claude/skills/`, and `.agents/skills/` inside a workspace, so a skill installed for Claude Code in a project works without a second copy. `~/.claude/skills/` is not read by Cline — use `~/.cline/skills/` for personal installs.

Global installs are shared by every Cline client — the desktop app, the IDE extension, and the CLI — and apply to every project. A global skill also takes precedence over a same-named project skill, so nothing in a workspace can shadow these. The Skills tab lists them globally; each skill has one toggle, not one per project.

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
