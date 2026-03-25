# Automation Audit

You know AI could save you time. You just don't know where to start. This skill finds the answer in 30 minutes, and gives you a spec you can build from.

Most people automate the wrong thing first. They pick the impressive task and wonder why the output needs constant editing. This skill finds the *right* task: high-volume, low-judgment, clear structure, upstream of everything else.

Built on AI-native implementation methodology from [Milo](https://getmilo.dev), developed through real engagements with professional services firms.

## What it does

An interactive diagnostic that walks you through:

1. **Task inventory** — surface what you *actually* do, not what you think you do
2. **Scoring matrix** — rate each task on volume, judgment, and structure clarity
3. **Constraint analysis** — find the task upstream of all other constraints (not just the highest-scoring one)
4. **Feasibility validation** — kill bad candidates before they waste your time
5. **Build specification** — a concrete, build-ready spec you can hand directly to Claude
6. **Compound check** — does this automation feed other workflows?

The output is a one-page automation brief with trigger, inputs, process, decision rules, outputs, quality gates, and impact estimates. Take it straight into Claude and say "build this."

## Install

### Claude Code (CLI)

Add to your project's `.claude/skills/` directory:

```bash
mkdir -p .claude/skills/automation-audit
curl -o .claude/skills/automation-audit/SKILL.md \
  https://raw.githubusercontent.com/smillunchick/automation-audit-skill/main/SKILL.md
```

### Claude Code with Cowork

```bash
claude cowork install smillunchick/automation-audit-skill
```

## Usage

```
/automation-audit I run a 5-person consulting firm
/automation-audit solo accountant with 40 clients
/automation-audit I lead ops at a 12-person law firm
/automation-audit freelance designer managing my own pipeline
```

## Example output

```
# Automation Brief: Weekly Client Status Reports

## Problem
Compiling weekly status reports for 8 clients takes 3 hours every Monday
morning — copying data from project tracker, formatting in template,
writing summaries, sending individually. Bottleneck: delays all Monday
client work by half a day.

## Automation Type
True bottleneck — everything Monday waits for this

## Trigger
Every Monday at 7am

## Inputs
| Input | Source | Format | Consistency |
|-------|--------|--------|-------------|
| Task completion data | Asana | API/export | Always |
| Hours logged | Harvest | CSV export | Always |
| Key wins/blockers | Slack #client channels | Messages | Usually |

## Process
1. Pull completed tasks and hours from project tracker
2. Group by client
3. Summarise key wins and blockers from Slack activity
4. Format into client report template
5. Draft personalised opening line based on last week's context
6. Send to each client contact

## Quality Gate
- All 8 clients covered
- Hours match Harvest totals (verifiable)
- Human reviews Slack summaries before send

## Impact Estimate
- Current: 3 hours/week
- Automated: 20 min review
- Weekly time recovered: 2.5 hours
- Break-even: Week 1
```

## Who built this

[Sam Millunchick](https://thinkmetis.co) — builds AI-native systems for professional services firms. Runs [Metis](https://thinkmetis.co): executive communication advisory (Pathos) and AI-native implementation (Milo).

If you want Sam to run this audit with you and build the system: sam (at) thinkmetis.co
