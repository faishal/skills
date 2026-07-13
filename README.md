# SRE & Engineering Skills

Personal Claude skill pack for day-to-day SRE and engineering work, packaged as a
Claude Code plugin. Each skill lives under `skills/<name>/` with a `SKILL.md` and
supporting `references/` docs.

## Skills

| Skill | Use for |
|---|---|
| [sre-engineer](skills/sre-engineer/SKILL.md) | SLIs/SLOs, error budgets, incident response, capacity planning |
| [devops-engineer](skills/devops-engineer/SKILL.md) | CI/CD, deployment strategies, platform engineering, IaC |
| [cloud-architect](skills/cloud-architect/SKILL.md) | AWS/GCP/Azure architecture, multi-cloud, cost design |
| [kubernetes-specialist](skills/kubernetes-specialist/SKILL.md) | K8s workloads, networking, storage, GitOps, troubleshooting |
| [terraform-engineer](skills/terraform-engineer/SKILL.md) | Terraform modules, state management, provider best practices |
| [monitoring-expert](skills/monitoring-expert/SKILL.md) | Prometheus/OpenTelemetry, alerting, dashboards, capacity planning |
| [chaos-engineer](skills/chaos-engineer/SKILL.md) | Chaos experiments, game days, resilience testing |
| [database-optimizer](skills/database-optimizer/SKILL.md) | Query tuning, indexing, Postgres/MySQL performance |
| [security-reviewer](skills/security-reviewer/SKILL.md) | SAST, secret scanning, infra security review |
| [debugging-wizard](skills/debugging-wizard/SKILL.md) | Systematic debugging strategies and tooling |
| [cli-developer](skills/cli-developer/SKILL.md) | CLI UX patterns and design across Python/Node/Go |

## How to use

### Option 1: Claude Code plugin marketplace

```
/plugin marketplace add /Users/faishal/work/personal/skills
/plugin install sre-eng-skills
```

Once this repo has a Git remote, use the remote URL instead of the local path so
it can be added from any machine:

```
/plugin marketplace add <your-remote-url>
```

### Option 2: `npx skills` CLI

```bash
npx skills add <owner>/<repo>@<skill-name>
```

e.g. `npx skills add <owner>/<repo>@sre-engineer`

### Option 3: Manual symlink

Drop a symlink into `~/.claude/skills/` so Claude Code picks the skill up directly:

```bash
for d in skills/*/; do
  name="$(basename "$d")"
  ln -sf "$(pwd)/$d" "$HOME/.claude/skills/$name"
done
```

Or symlink a single skill:

```bash
ln -sf "$(pwd)/skills/sre-engineer" "$HOME/.claude/skills/sre-engineer"
```

Once installed, skills are model-invoked — Claude automatically pulls in the
relevant skill when your request matches its triggers (e.g. mentioning SLOs,
Kubernetes troubleshooting, Terraform modules, etc.). No manual invocation needed.
