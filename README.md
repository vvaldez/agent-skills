# Agent Skills

Developer workflow and automation skills for AI coding agents. Built for daily use, not demos.

## Skills

### Dev Workflow

| Skill | Description |
|-------|-------------|
| `/tidy` | Gentle git housekeeping — fetch, prune, report branches, auto-delete merged, confirm unmerged |
| `/ship` | Unified MR/PR workflow — detect state, branch, commit, push, create merge/pull request |
| `/stats` | Session statistics dashboard — slash commands, tool calls, MRs, commits, doc edits |
| `/issue-to-spec` | Take an underspecified GitLab issue to a fully spec'd, agent-ready issue — gap-grill, spec into the description, `workflow::ready-for-agent` |
| `/spec-to-mr` | Take a spec'd GitLab issue to a pushed MR — worktree implementation, full code review, Linux test VM verification, MR push |
| `/mr-followthrough` | Drive a GitLab MR from reviewer feedback to merged — triage findings, fix, delta re-review, pipeline, gated merge |
| `/drain` | Drain the session's residue into its sinks — propose new lessons, flag undrained issues, report git state (defers cleanup to `/tidy` and `wt clean`) |

### Automation

| Skill | Description |
|-------|-------------|
| `/ansibleize` | Audit and refactor any codebase to follow battle-tested Ansible patterns — module hierarchy, vault/security, role structure, tagging, idempotency. Converts bash/PowerShell scripts to proper Ansible. |

### Diagrams

| Skill | Description |
|-------|-------------|
| `/diagram` | Red Hat branded process flow diagrams — self-contained HTML with auto-PNG export. Nodes, arrows, decisions, dividers, watermarks. |

### Skill Extras

| Skill | Description |
|-------|-------------|
| `/grill-harness` | Adversarial grilling harness — assembles expert panel from `~/.claude/agents/`, adds structured decision tables, enhanced GLOSSARY.md format. Extends upstream `/grilling`. |
| `/triage-override` | Policy override for upstream `/triage` — suppresses the AI-generated disclaimer prepended to issue comments. Activates alongside `/triage` automatically. |
| `/team-review-override` | Policy override for upstream `/team-review` — suppresses AI-generated disclaimers from MR comments and review output. Activates alongside `/team-review` automatically. |

### Handoff Extras

| Skill | Description |
|-------|-------------|
| `/handoff-issue` | Session handoffs as GitHub issues — labeled `handoff`, close-when-consumed, dedup against existing tracked work. Extends upstream `/handoff`; falls back to markdown when no tracker. |

### Local Model

| Skill | Description |
|-------|-------------|
| `/local-review` | Cheap first-pass diff review by a locally-hosted model — working tree, staged, or a branch against `main`. The diff goes to the GPU; only a short candidate list comes back, so it costs almost no context. Findings are pointers to check, not verdicts. |

### Presentations

| Skill | Description |
|-------|-------------|
| `/deck-to-gslides` | Convert a markdown deck (quick-deck companion markdown or generic markdown) into a native, co-editable Google Slides presentation. Deterministic pandoc + Drive-conversion pipeline with built-in post-upload verification; with `--into <deckId>`, rebuilds an existing deck in place preserving its URL. Drive/Slides CLI is parameterized via `DECK_GSLIDES_DRIVE_CLI`. |

## Install

### Claude Code

From the terminal:

```bash
claude plugins marketplace add vvaldez/agent-skills
claude plugins install dev-workflow@vvaldez-agent-skills
claude plugins install automation@vvaldez-agent-skills
claude plugins install diagrams@vvaldez-agent-skills
claude plugins install skill-extras@vvaldez-agent-skills
claude plugins install handoff-extras@vvaldez-agent-skills
claude plugins install local-model@vvaldez-agent-skills
claude plugins install presentations@vvaldez-agent-skills
```

Or from inside a Claude Code session:

```
/plugin marketplace add vvaldez/agent-skills
/plugin install dev-workflow@vvaldez-agent-skills
/plugin install automation@vvaldez-agent-skills
/plugin install diagrams@vvaldez-agent-skills
/plugin install skill-extras@vvaldez-agent-skills
/plugin install handoff-extras@vvaldez-agent-skills
/plugin install local-model@vvaldez-agent-skills
/plugin install presentations@vvaldez-agent-skills
/reload-plugins
```

To update after new releases (CLI only — `/plugin update` is not available in-session):

```bash
claude plugins update dev-workflow@vvaldez-agent-skills
claude plugins update automation@vvaldez-agent-skills
claude plugins update diagrams@vvaldez-agent-skills
claude plugins update skill-extras@vvaldez-agent-skills
claude plugins update handoff-extras@vvaldez-agent-skills
claude plugins update local-model@vvaldez-agent-skills
claude plugins update presentations@vvaldez-agent-skills
```

Then reload in your active session:

```
/reload-plugins
```

### Ambient Ansible Patterns (CLAUDE.md Integration)

The `/ansibleize` skill includes comprehensive Ansible pattern references. You can make
these patterns available as ambient context for **all** Ansible work — not just explicit
`/ansibleize` audits — by adding this to your project's `CLAUDE.md`:

```markdown
## Ansible Patterns

Follow the patterns in the /ansibleize skill's reference documents for all Ansible work.
When the agent-skills plugin is installed, the references are at:

  ~/.claude/plugins/cache/vvaldez-agent-skills/automation/*/skills/ansibleize/references/

Read `ansible-patterns.md` for core Ansible patterns.
Read `ansible-automation-platform-patterns.md` for AAP-specific patterns (content tiers, secure logging).
Read `ansible-cop-baseline.md` for Red Hat Community of Practice baseline standards.

For a full codebase audit, invoke `/ansibleize`.
```

This gives you two access paths to the same source of truth:
- **Everyday coding**: CLAUDE.md points the agent to the reference docs. Patterns are
  consulted automatically when writing Ansible.
- **Deliberate audit**: `/ansibleize` runs a structured audit-then-fix workflow with
  categorized reporting and approval gates.

### Other Agents

Skills follow the [Agent Skills](https://agentskills.io) open standard. Copy the relevant
`SKILL.md` files into your agent's skill directory.

## Requirements

- **`/tidy`**: `git`
- **`/ship`**: `git` + `glab` (GitLab) or `gh` (GitHub) — auto-detected from remote URL
- **`/stats`**: `python3`
- **`/ansibleize`**: Ansible knowledge (reads bundled reference docs, no external deps)
- **`/diagram`**: Puppeteer for auto-PNG (`npx -y @mermaid-js/mermaid-cli` installs it)
- **`/grill-harness`**: Optional: `~/.claude/agents/` with expert personas (e.g., from [agency-agents](https://github.com/msitarzewski/agency-agents)). Works without agents but panel feature is skipped.
- **`/handoff-issue`**: `gh` (GitHub CLI, authenticated). Without it, falls back to upstream `/handoff` markdown behavior.
- **`/issue-to-spec`**: `git`, a GitLab CLI wrapper with vault-backed auth, and an unlocked Bitwarden vault, plus the `/grill-with-docs` skill (optional — degrades to inline gap-grilling when absent). Team-specific values (host, CLI) come from a gitignored `CLAUDE.local.md` — the shipped skill contains no team hostnames, accounts, or handles.
- **`/spec-to-mr`**: `git`, a GitLab CLI wrapper with vault-backed auth, an unlocked Bitwarden vault, `shellcheck`, a pipeline-polling helper, and a team-review setup with reviewer subagents. Same `CLAUDE.local.md` convention as `/issue-to-spec`.
- **`/drain`**: `git`; optionally a GitLab CLI wrapper with vault-backed auth + an unlocked Bitwarden vault (issues sink degrades to "skip, say so" when locked), the `wt` helper (git-state sink, for the recommended `wt clean`), and the personal-rules seeder at `~/repos/agent-rules/scripts/seed-personal-rules.sh` (lessons sink; the skill reports and stops if it is absent).
- **`/local-review`**: OS check up front, then one of two stacks, both **not bundled here**. Windows: PowerShell 5.1, an LM Studio worker with a model loaded, and the `localllm` tooling (set `LOCALLLM_HOME` if it is not at `~/tools/localllm`). macOS: `opencode` + `python3`, a read-only `local-reviewer` opencode agent (created once via the agent-tools `local-agent` SETUP), and a model registered in `opencode.jsonc` (default `deepseek-r1:8b` via Ollama). Without its stack the skill reports the missing piece and stops; it deliberately does not fall back to reviewing the diff itself, since that would spend the context the skill exists to save.
- **`/deck-to-gslides`**: `pandoc` and `python3`, plus a Drive-capable CLI configured via `DECK_GSLIDES_DRIVE_CLI` (single executable speaking the Drive-API file create/get convention — and the Slides `presentations get`/`batchUpdate` convention for `--into` — shown in the skill). Auth wrappers are user-local — the shipped skill contains no CLI names, accounts, or hosts, per the `CLAUDE.local.md` convention.

## License

MIT
