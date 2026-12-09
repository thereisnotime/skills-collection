# Agent Skills

A personal collection of [Agent Skills](https://agentskills.io/) for AI coding agents.

## Install

There is a choice of three install methods below; each one puts the same skills into your agent's skills directory. Pick whichever fits your setup.

<details>
<summary><code>npx skills</code> — the skills CLI (no install step)</summary>

```bash
# Install all skills
npx skills add shaunburdick/skills

# List available skills without installing
npx skills add shaunburdick/skills --list

# Install a specific skill
npx skills add shaunburdick/skills --skill spec-driven-development

# Install globally (available across all projects)
npx skills add shaunburdick/skills -g

# Install to specific agents only
npx skills add shaunburdick/skills -a claude-code -a opencode
```

This is the option to take if you have Node.js. It detects installed agents and lets you choose where skills go.

</details>

<details>
<summary>APM — Microsoft's Agent Package Manager</summary>

```bash
# Install for Claude Code (writes to .claude/skills/)
apm install shaunburdick/skills --target claude

# Install for OpenCode (writes to .agents/skills/)
apm install shaunburdick/skills --target opencode

# Show the plan without writing anything
apm install shaunburdick/skills --target claude --dry-run
```

APM always needs to know which harness to install for. In a project where it can detect one it uses that; in an empty directory it stops with `Error: No harness detected`, so pass `--target`, list the harness under `targets:` in `apm.yml`, or set a default with `apm config set target`. `apm targets` lists the supported values. A first install also writes `apm.yml` to the current directory.

</details>

<details>
<summary>Manual install — clone and copy, for an agent with no package manager</summary>

```bash
# Clone this repo to a temporary directory
tmp="$(mktemp -d)"
git clone --depth 1 https://github.com/shaunburdick/skills.git "$tmp/repo"

# Set this to your agent's skills directory, one directory per skill:
#   Claude Code: ~/.claude/skills
#   OpenCode:    ~/.config/opencode/skills
dest="$HOME/.claude/skills"
mkdir -p "$dest"

# Install one skill
cp -r "$tmp/repo/skills/git-safety" "$dest/"

# ...or every skill at once
cp -r "$tmp/repo/skills/"* "$dest/"

# Clean up
rm -rf "$tmp"
```

Copy whole skill directories rather than only `SKILL.md`: a skill may also carry `scripts/`, `references/`, and `assets/`.

</details>

## Available Skills

### [spec-driven-development](skills/spec-driven-development/)

Structured spec-driven development workflow: a spec exists only when a contract changes, and a plan only when a decision is open. Covers routing the work — new spec, amendment, or no artifact — then writing specs, planning, tasks, and implementation. Use when starting a new feature, building from scratch, or when requirements are unclear.

### [spec-kit](skills/spec-kit/)

Practical setup and usage guide for the spec-kit CLI — covers installation, project initialization for Claude Code and OpenCode, the `/speckit.*` slash commands, helper scripts, and detecting current workflow state. Pairs with the `spec-driven-development` skill: this one covers the tooling, that one covers the methodology.

### [git-safety](skills/git-safety/)

Enforces safe git practices for AI coding agents. Defines branch protection rules (never commit to main/master/develop), commit policies, amend rules, and recommended agent permissions. Use when configuring any agent that writes code and commits to git repositories.

### [ai-attribution](skills/ai-attribution/)

Standardizes `Generated-By` attribution for AI-assisted commits, pull requests, comments, issues, and optional source disclosures. Use when agent-generated content will appear under a human account.

### [code-quality](skills/code-quality/)

Enforces non-negotiable code quality standards: zero lint suppressions (`eslint-disable`, `@ts-ignore`, etc.), strict TypeScript type safety (no `any`), and a mandatory pre-commit verification protocol. Use when any agent writes, edits, or reviews code.

### [project-health](skills/project-health/)

Quantifies where a repository's lines actually go, so documentation and comment bloat becomes a number in a diff rather than a surprise a year later. Reports comment-vs-code share, test lines with test and assertion counts, spec and doc prose (both gathered and scattered), and agent instruction surface. Ships a dependency-free script with calibrated threshold warnings and an opposing-direction ratchet whose bands mean reducing documentation has to be a deliberate baseline change rather than something achieved by deletion. Composition only — no metric here is a quality score.

### [style](skills/style/)

Install @shaunburdick's personal style configuration: shared `.editorconfig` for any project, plus a choice of `eslint-config-shaunburdick` or `biome-config-shaunburdick` for JavaScript/TypeScript projects, with a hand-off to those package skills for detailed setup and debugging.

### [github-actions](skills/github-actions/)

Author secure, maintainable GitHub Actions workflows with security-first defaults. Every third-party action is pinned to a full commit SHA (never a mutable tag), permissions are least-privilege, and dependencies stay current with Dependabot. Covers supply-chain hardening, reusable workflows vs. composite actions, OIDC auth, and the OpenSSF Scorecard. Use for any CI/CD or workflow automation task.

### [web-component-design](skills/web-component-design/)

Design, build, test, and integrate standards-based custom elements and framework-agnostic Web Components. Covers lifecycle timing, Light DOM and Shadow DOM composition, accessibility, registration, SSR boundaries, CSS integration, React interoperability, Vitest/Playwright testing, and package design. Use when building web components, custom elements, or any work involving `customElements.define`, `HTMLElement`, slots, or `attachShadow`.

## Skill Structure

Each skill lives in `skills/<skill-name>/` and contains:

```
skills/
└── skill-name/
    ├── SKILL.md          # Required: YAML frontmatter + agent instructions
    ├── scripts/          # Optional: helper scripts the agent can run
    ├── references/       # Optional: supplementary documentation
    └── assets/           # Optional: templates, schemas, static resources
```

### `SKILL.md` Format

```markdown
---
name: skill-name
description: What this skill does and when to use it. Be specific — agents use this to decide when to activate the skill.
license: MIT
metadata:
  author: shaunburdick
  version: "1.0.0"
---

# Skill Title

Instructions for the agent...
```

See the [Agent Skills specification](https://agentskills.io/specification) for the full format reference.

## Contributing / Forking

Feel free to fork this repo and add your own skills. The `skills/` directory is the canonical location the `skills` CLI searches.

## License

MIT
