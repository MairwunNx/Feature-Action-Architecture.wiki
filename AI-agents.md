# AI agents

FAA comes with skills for coding agents. Your agent learns the rules of FAA, and four commands let it set FAA up in a project, write a new feature, move a service, or review code. Claude Code, OpenCode, Codex, Gemini CLI, Cursor, and Cursor CLI read them: the skills follow the Agent Skills standard.

## Start with one line

Give your agent this prompt in the root of your project:

```text
Add Feature-Action Architecture to this project: follow https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/SETUP.md
```

The agent installs the skills and adds [one line](#the-line-in-your-instructions) to your instructions file for agents. It shows you each change before it makes it, and at the end offers to move your first service.

A project that still has FAA as a git submodule gets the same prompt: the agent offers to replace the lines that point into the submodule with the skill.

## What to ask

Write what you want after the command, as you would to a colleague:

```text
/faa:faa-setup
/faa:faa-new POST /orders creates an order and emails the buyer
/faa:faa-migrate UserService, keep every route as it is
/faa:faa-review the diff of this branch
```

These are the names of the Claude Code plugin. Other harnesses call them as [Each harness](#each-harness) shows.

## The skills

| Skill | What it does |
|---|---|
| `faa` | The knowledge: layers, rules, structure, DI in each stack, testing, anti-patterns. The agent loads it on its own when it works on code on FAA |
| `faa-setup` | Installs the skills, adds a line to `AGENTS.md`, `CLAUDE.md`, or `GEMINI.md`, replaces an old submodule setup, and lays out a new project |
| `faa-new` | Writes a new feature or entity: the action, the handler, the queries, the wiring, and the tests |
| `faa-migrate` | Moves a service, a controller, or a module to FAA without changing what it does |
| `faa-review` | Checks code, a diff, or a branch against the rules and lists each violation with its file and line |

## Install the skills by hand

### The Claude Code plugin

This turns it on in all your projects:

```sh
claude plugin install faa --marketplace MairwunNx/Feature-Action-Architecture
```

Or **only in this project**: the plugin lands in `.claude/settings.json`, and your team gets it through git:

```sh
claude plugin install faa --marketplace MairwunNx/Feature-Action-Architecture --scope project
```

`--scope local` writes to `.claude/settings.local.json` instead: the plugin is yours alone, in this project only. In a project without FAA the plugin costs only the five skill descriptions, about 500 tokens, since an agent reads a skill’s body when it loads that skill.

The plugin follows `master`. Claude Code before 2.1.275 has no `--marketplace`: run `claude plugin marketplace add MairwunNx/Feature-Action-Architecture`, then `claude plugin install faa@faa`.

### The other harnesses

```sh
npx skills add MairwunNx/Feature-Action-Architecture/plugins/faa/skills
```

It puts the skills into `.agents/skills/` of your project. When it asks for the agents, leave out Claude Code if it has the plugin: otherwise the skills land in `.claude/skills/` too, and Claude Code sees them twice. Without Node.js, the script does the same:

```sh
curl -fsSL https://raw.githubusercontent.com/MairwunNx/Feature-Action-Architecture/master/tools/install-skills.sh | sh -s -- --agents
```

Without `--agents` the script fills `.claude/skills/`, for Claude Code without the plugin. `--global` installs into your home folder, and `--help` lists the rest.

### One folder per project

OpenCode and Cursor read both `.claude/skills/` and `.agents/skills/`. When both hold the skills, OpenCode warns about every name, and Cursor may load each skill twice. When your team mixes Claude Code with another harness, give Claude Code the plugin and the others `.agents/skills/`.

## Each harness

| Harness | Skills of the project | Skills for you alone | How to call a command |
|---|---|---|---|
| Claude Code | The plugin, or `.claude/skills/` | `~/.claude/skills/` | `/faa:faa-setup` with the plugin, `/faa-setup` from a folder |
| OpenCode | `.agents/skills/` | `~/.agents/skills/` | `/faa-setup` |
| Codex | `.agents/skills/` | `~/.agents/skills/` | `$faa-setup`, or pick it in `/skills` |
| Gemini CLI | `.agents/skills/` | `~/.agents/skills/` | Ask by name: “use the faa-setup skill to …” |
| Cursor and Cursor CLI | `.agents/skills/` | `~/.agents/skills/` | `/faa-setup` |

Nobody calls `faa` itself: the agent loads it when it needs it.

## The line in your instructions

`faa-setup` adds one line to the instructions file your project already has, so every agent loads the skill before it touches the code:

```markdown
- The backend follows Feature-Action Architecture: load the `faa` skill before you write, change, or review its code.
```

Next: [Comparison](Comparison).
