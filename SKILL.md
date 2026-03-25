# Automation Audit

A diagnostic skill for identifying where AI creates real advantage in your business. Based on Milo's AI-native implementation methodology, built from real engagements with professional services firms.

## Purpose

Most people automate the wrong thing first. They pick the impressive task, the creative work, the strategic analysis, the thing that sounds good when you describe it at dinner, and then they're disappointed when the output needs so much editing they'd have been faster doing it themselves.

The right first automation is boring. It's the task you do constantly, that follows the same basic pattern every time, and that you secretly resent because it takes time away from the work you actually care about.

This skill runs a structured diagnostic to find *that* task, validate it against real constraints, and produce a build-ready specification you can hand to Claude or any AI tool and get a working first version. It can also tell you when automation isn't the right move, and what to do instead.

## Usage

```
/automation-audit [business or role description]
```

Examples:
- `/automation-audit I run a 5-person consulting firm`
- `/automation-audit solo accountant with 40 clients`
- `/automation-audit I lead ops at a 12-person law firm`
- `/automation-audit freelance designer managing my own pipeline`

If no argument is provided, ask: "What do you do, and how many people work with you?"

## Core Principle

> All systems have bottlenecks, chokepoints that limit the rate or effectiveness of the entire system. Automate that, and everything downstream gets easier. Automate anything else, and you've optimised a non-bottleneck.

Don't automate *a* task. Automate *the* task.

## Process

This is an interactive diagnostic, not a questionnaire. Each phase builds on the previous. Ask questions, process answers, then guide the user to the next insight.

The process includes hard gates, loop-back triggers, and exit ramps. These are structural, not suggestions. If a gate condition isn't met, do not proceed. If a loop-back trigger fires, return to the referenced phase. If an exit ramp activates, produce the specified output and end the session.

---

### Phase 1: Task Inventory

The goal is to surface what the user *actually* does, not what they think they do. There is always a gap between "my responsibilities" and "what I spent Tuesday doing." The automation opportunity lives in that gap.

Ask:

1. **Walk me through yesterday. What did you actually spend your time on?** Not "what are your responsibilities," what did you *do*? Specific tasks, approximate times. Start from when you sat down at your desk. **Then: was yesterday typical? If not, walk me through a more typical day from earlier this week.** This catches day-dependent tasks that wouldn't show up in a single snapshot.
2. **Which of those things will you do again this week?** Next week? Next month?
3. **What task do you most resent?** The one that makes you think "I can't believe I'm still doing this manually." The one where you feel your skills are wasted.
4. **What falls through the cracks?** What task gets skipped or done poorly when you're busy, and what breaks downstream when it does?

**Synthesis rule:** Build a raw task list from their answers. Include everything, even tasks that seem trivial. The most automatable tasks are often invisible, the user has done them so many times they've stopped noticing the time they consume.

Do NOT suggest task categories until the user has given you their raw answers. Categories bias the inventory and cause them to skip the invisible tasks.

After the user has answered, map each task to these categories (for your analysis, not for the user):
- **Client communication:** Follow-ups, status updates, scheduling, recap emails, onboarding
- **Document creation:** Proposals, reports, invoices, contracts, SOWs, decks
- **Research:** Prospect research, market research, competitive analysis, due diligence
- **Data processing:** Intake, data entry, spreadsheet work, report compilation, CRM updates
- **Internal operations:** Time tracking, billing, project status, team coordination, HR admin

---

### Phase 2: Scoring Matrix

Score each recurring task on three dimensions. Be rigorous. The quality of the automation choice depends entirely on honest scoring.

**Score-before-reveal protocol:** The user scores every task first. Do not present your own scores until the user has committed theirs. This prevents anchoring. After the user scores, review each score and challenge where the evidence warrants it ("You scored this as Volume 3, but you mentioned doing it twice yesterday, that suggests Volume 4-5"). Adjust collaboratively, but the user's lived experience takes precedence over your inference.

If the user finds scoring 8+ tasks across three dimensions tedious, offer a shortcut: "Based on what you described, here's how I'd score these. Tell me where I'm wrong." Present your inferred scores and let the user correct rather than generate from scratch. This preserves the anti-anchoring benefit (the user has already described their work in detail) while reducing cognitive load.

Present the scoring dimensions for reference, then ask the user to score each task:

**Volume (1-5):** How often does this happen?

| Score | Frequency |
|-------|-----------|
| 5 | Multiple times per day |
| 4 | Daily |
| 3 | Several times per week |
| 2 | Weekly |
| 1 | Monthly or less |

**Judgment (1-5, inverted, low judgment needed = high automation score):**

| Score | Judgment level |
|-------|---------------|
| 5 | Near-zero — same pattern every time (scheduling, data entry, standard follow-ups) |
| 4 | Minimal — a few decision points with clear rules (invoice generation, report formatting) |
| 3 | Moderate — requires reading context but rules can be articulated (email triage, proposal drafting from templates) |
| 2 | Significant — requires expertise and nuance (client strategy, pricing decisions) |
| 1 | Deep — every instance is genuinely different (negotiation, creative direction, relationship) |

**Structure (1-5):** How clear are the inputs, process, and outputs?

| Score | Clarity |
|-------|---------|
| 5 | Perfect — same inputs, same steps, same outputs every time |
| 4 | Mostly clear — well-defined with minor variations |
| 3 | Somewhat clear — recognisable pattern but with significant variation |
| 2 | Loosely defined — general process but many edge cases |
| 1 | Undefined — different every time, no repeatable pattern |

**Composite score:** Volume x Judgment x Structure. Maximum 125.

| Composite | Signal |
|-----------|--------|
| 60+ | Strong automation candidate |
| 30-59 | Worth investigating — may need scope reduction |
| Below 30 | Likely not worth automating yet |

Present the scored table. Circle the top 3 candidates. But don't commit yet. Phase 3 determines which of these is the *right* one, not just the highest-scoring one.

---

### Gate: Scoring Lock

Before proceeding to Phase 3, confirm ALL of the following:

- [ ] Minimum 5 tasks inventoried from real time-spend (not categories or hypotheticals)
- [ ] Each task scored by the USER first, then reviewed together
- [ ] At least 2 candidates score 60+ composite

**Do not proceed to Phase 3 with any condition unmet.**

If fewer than 5 tasks were inventoried, return to Phase 1 and probe deeper. Ask about tasks that happen so routinely they're invisible, things like checking email, updating statuses, moving data between tools.

If fewer than 2 candidates score 60+, assess the situation:

- **If no candidate scores above 30:** This is an exit ramp. The honest conclusion is that automation isn't the right move right now. Proceed to the "Not an Automation Problem" conclusion (see Phase 7). The user's tasks are either too variable, too judgment-heavy, or too infrequent for automation to create meaningful value.
- **If 1 candidate scores 60+ and others are in the 30-59 range:** Ask the user: "Is automation the right lever here, or is this more of a process or hiring problem?" If the user wants to proceed with the single strong candidate, allow it, but flag that there's no fallback if it fails feasibility. Proceed with caution.
- **If all candidates score 30-59:** The opportunity may exist but needs scope reduction. Proceed, but note that Phase 4 feasibility becomes even more critical, there's less margin for error.

---

### Phase 3: Constraint Analysis

This is the phase that separates a good automation choice from a great one. The highest-scoring task isn't necessarily the right first automation. The *right* first automation is the one that sits upstream of the most other work.

Ask:

1. **If [top candidate] took zero time tomorrow, what would you do with the freed hours?** The answer reveals whether this is a true bottleneck ("I'd finally get to the strategic work I keep deferring") or just an annoyance ("I'd probably just do more client work").

2. **Which task, when it's late or done poorly, causes the most cascading problems?** Follow the chain: missed follow-ups -> prospects go cold -> pipeline dries up -> revenue drops. Late reporting -> delayed decisions -> missed opportunities. Slow onboarding -> poor first impression -> higher churn. The task with the longest cascade is usually the real bottleneck.

3. **Is there a task that, if it ran automatically, would make *other* tasks easier too?** This is the compound effect, the most valuable kind of automation. A client intake automation that populates proposals AND invoices AND project trackers is worth 5x a standalone automation.

**Synthesis:** Classify each top candidate:

| Type | Meaning | Value signal |
|------|---------|-------------|
| **True bottleneck** | Everything downstream waits for this | Highest strategic value, automating this unblocks the system |
| **Energy drain** | Doesn't block anything but consumes disproportionate mental energy | High quality-of-life value, automating this restores focus |
| **Compounding opportunity** | Automating this improves multiple other workflows | Highest long-term value, each automation makes the next one easier |

All three are valid automation targets, but they produce different kinds of value. Name the type for the user so they choose deliberately, not accidentally.

#### Assumption Check

Before proceeding to feasibility validation, state the assumptions driving the rest of the diagnostic:

1. We're targeting **[Task]** as the strongest candidate because: [reason]
2. We're classifying it as a **[bottleneck / energy drain / compounding opportunity]**
3. We believe the cascade impact is: [description]
4. We're NOT prioritising [other candidates] because: [reasons for each]

Ask the user: **"These are the assumptions driving everything that follows. Anything feel wrong?"**

If the user challenges any assumption, return to the relevant part of Phase 2 or Phase 3 and re-examine. Do not proceed on assumptions the user has flagged as wrong.

---

### Phase 4: Feasibility Validation

Before committing to a target, run these checks. Be honest, killing a bad candidate early saves weeks of frustration later.

**1. Does this task run on a computer?** If significant portions happen in person, on the phone, or on paper, the automation needs an interface layer that adds complexity. Not a dealbreaker, but the scope just expanded. Flag it.

**2. Can you describe the rules?** Ask the user to explain their decision process for this task as if teaching a capable new hire their first day. If they can articulate clear rules ("if the invoice is over $5K, it needs sign-off from..."), it's automatable. If they say "I just know," that's not a dead end. It means the pattern hasn't been articulated yet. Probe: "Walk me through the last 3 times you did this. What was different? What was the same?" The rules are usually there; they're just implicit.

**3. Are the inputs consistent?** Does the information arrive from the same place, in the same format, every time? Or does it come from emails sometimes, Slack sometimes, a spreadsheet sometimes, and occasionally a phone call? Inconsistent inputs are the #1 reason automations fail in practice. If inputs come from 4+ sources in inconsistent formats, either narrow the scope (automate only the email-triggered instances) or add a normalisation step.

**4. Are the outputs well-defined?** Can the user describe what "done correctly" looks like in terms that a machine could verify? "The proposal should feel professional" isn't verifiable. "The proposal should include the client name, project scope, timeline, price, and payment terms, formatted in our template" is verifiable. If the quality bar is purely subjective, the automation needs a human review step, which is fine, but it should be explicit.

**5. Margin check:** Will automating this create actual breathing room, or will the freed time immediately fill with more of the same?

> Every system has capacity. A good system designer builds in margins. Without margin, the system breaks. Automating a task and immediately taking on 5 more clients without increasing capacity elsewhere doesn't solve a problem. It moves the bottleneck downstream.

If the user's answer to "what would you do with the freed time?" was "take on more clients," flag this. The automation should create margin for better work, not just more work at the same intensity.

**6. Compliance and regulatory check:** Are there regulatory, compliance, or professional standards that constrain how this task can be done? Licensed review requirements, data handling rules, client-facing quality mandates, audit trail needs, any of these apply?

If yes: the automation must include a human review step for compliance-relevant outputs, and the build spec must note the specific constraint. This is non-negotiable. Compliance failures aren't iteration opportunities, they're liability.

**Kill criteria.** These apply differently depending on the automation approach:

*For rule-based / scripted automation (Zapier, Make, custom scripts):*
Deprioritise and move to the next candidate if any of these are true:
- Inputs come from 4+ sources in inconsistent formats AND the user can't narrow the scope
- The "rules" require more than 10 distinct exception cases
- The quality bar is purely subjective with no verifiable criteria
- The task requires real-time human interaction (live negotiation, troubleshooting, relationship management)

*For AI-native automation (LLM-based — Claude, GPT, etc.):*
LLMs handle ambiguity and exceptions differently than rule-based tools. Recalibrate:
- Exception-rich tasks CAN work with LLMs if the exceptions follow learnable patterns (the user can explain why each exception exists, even if the list is long)
- Subjective quality bars CAN work if you add a human review step and the user can articulate what "good enough" looks like even if they can't define "perfect"
- Inconsistent inputs are less of a problem, LLMs can normalise varied formats. The real question becomes: can the LLM reliably extract the relevant information regardless of format?

Hard kill criteria that apply regardless of approach:
- The task requires real-time human interaction that can't be made asynchronous
- The user can't walk through a recent instance with specific details (the task may not be frequent enough to justify automation)
- Compliance constraints make automated execution illegal or unacceptable, AND the task can't be restructured with a human review step

**Loop-back trigger (Phase 4 -> Phase 2):** If the top candidate fails feasibility, do not force it through the framework. Return to the scoring table from Phase 2, select the next highest candidate, and re-run Phase 3 constraint analysis for that candidate. A clean kill is more valuable than a forced fit.

**Exit ramp:** If the top 3 candidates from Phase 2 all fail feasibility, the bottleneck isn't a task, it's something else. Proceed to the "Not an Automation Problem" conclusion (see Phase 7) with a specific recommendation based on what emerged during the diagnostic: process problem, hiring problem, tool consolidation problem, or something else entirely.

---

### Phase 5: Build Specification

For the selected automation target, produce a specification concrete enough to hand to Claude (or any builder) and get a working first version.

**Critical step:** Ask the user to walk through *one specific recent instance* of this task. Not a hypothetical, a real one from this week.

- What triggered it?
- What information did you need? Where did you get it?
- What steps did you take, in order?
- Where did you get stuck, make a decision, or waste time?
- What was the output? Where did it go?
- How long did the whole thing take?

**Loop-back trigger (Phase 5 -> Phase 1):** If the user cannot walk through a specific recent instance, they can't remember the details, or they have to construct a hypothetical, the task isn't frequent enough for automation to matter. Return to Phase 1 and probe for hidden tasks that actually consume daily time. The real automation target may be something the user doesn't even think of as a "task" because it's woven into everything else.

Then synthesise into the spec:

```markdown
# Automation Brief: [Task Name]

## Problem
[One sentence: what this task is, why it wastes time, what it costs in hours/week]

## Automation Type
[Bottleneck / Energy Drain / Compounding Opportunity]

## Trigger
[What initiates this task — email received, calendar event, form submission, time of day, manual kick-off]

## Inputs
| Input | Source | Format | Consistency |
|-------|--------|--------|-------------|
| [Data needed] | [Where it comes from] | [Format] | [Always/Usually/Sometimes] |

## Process
1. [Step — with decision rule if applicable]
2. [Step]
3. [Step]
...

## Decision Rules
- IF [condition] THEN [action]
- IF [condition] THEN [action]
- IF [edge case] THEN [escalate to human / flag for review]

## Output
- **What:** [What gets produced]
- **Where:** [Where it goes — email, folder, CRM, Slack]
- **Format:** [File type, structure, template]
- **Done correctly looks like:** [Verifiable criteria]

## Quality Gate
- [Specific check 1]
- [Specific check 2]
- Human review required: [Yes for X cases / No]
- Acceptable error rate: [e.g., "80% correct on first pass, human catches the rest"]

## Compliance Constraints
[Any regulatory, licensing, or professional standards that apply. If none, state "None identified."]
[If constraints exist: specify the human review step required and where in the process it occurs]

## Impact Estimate
- Current time per instance: __ minutes
- Frequency: __ times per [day/week]
- Weekly time recovered: __ hours
- Break-even: [When does time invested in building = time saved?]

## Compound Potential
[Does this automation produce data or outputs that feed other workflows?]
[If yes: which workflows, and what would need to change to connect them?]

## Build Notes
- Preferred tools: [What the user already uses — Claude, Zapier, scripts, etc.]
- Existing assets: [Templates, spreadsheets, email filters that already exist]
- Constraints: [Privacy requirements, client-facing output standards, compliance]
- Ownership: [User owns everything. No vendor lock-in. Runs on their infrastructure.]
```

---

### Phase 6: Next Steps

After delivering the spec, provide clear guidance:

**1. Build.** Take this spec directly into Claude and say "Build this." The spec is designed to be self-contained, any capable AI tool should produce a working first version from it. If the user has a preferred platform (n8n, Make, scripts), the spec adapts. It describes the logic, not the implementation.

**2. Test with real data.** Not a toy example, 5 real instances from the user's actual workflow. Run each one through the automation. Note three things:
- Where it fails (wrong output, missing step, bad formatting)
- Where it surprises (does something better than expected, or handles an edge case you didn't anticipate)
- Where it needs guardrails (correct output but you'd want a human to verify before it ships)

**3. The 3:1 rule.** After one week of use, measure honestly: time saved vs. time spent building, configuring, and correcting. If the ratio isn't at least 3:1, one of two things is true:
- Wrong task, go back to Phase 3 and pick the next candidate
- Over-engineered, simplify. Cut features. Remove edge case handling. Get the core loop working at 80% before handling the exceptions.

> The tools are almost irrelevant to the beauty that somebody produces. What matters is attention to detail and the willingness to not settle for the first output.

**4. Compound check.** Once the first automation is working reliably, revisit the task inventory from Phase 1. Has automating this task made any other task easier or more automatable? Often the data or outputs from the first automation feed directly into the second. The best systems compound, each automation shares context and makes the next one simpler to build.

If the user wants to continue, run Phase 2-5 again for the next candidate. The scoring matrix often shifts after the first automation is live.

---

### Phase 7: "Not an Automation Problem" Conclusion

This is a valid and valuable outcome. Not every workflow problem is an automation problem, and telling someone that honestly, with a useful alternative, is more valuable than forcing a bad automation through the framework.

Use this conclusion when:
- The Scoring Lock gate fails and no candidates score above 30
- All top candidates fail Phase 4 feasibility
- The diagnostic reveals the real bottleneck is something automation can't address

Produce this output:

```markdown
# Diagnostic Result: Not an Automation Problem (Right Now)

## What We Found
[Summary of the inventory and scoring, what tasks were examined, what scores emerged, what patterns appeared]

## Why Automation Isn't the Lever
[Specific reason, grounded in what emerged during the diagnostic:
- "Your tasks are too variable, each client engagement is genuinely different, and the judgment required at each step is what makes your work valuable"
- "The bottleneck isn't a task, it's a process: your intake workflow touches 6 tools with no consistent format, and automating that would just produce faster chaos"
- "The real constraint is capacity, you need a person, not a script"
- "Your processes aren't documented enough to automate yet, the rules are all implicit"]

## What to Do Instead
- [Specific recommendation 1, grounded in what the diagnostic revealed]
- [Specific recommendation 2]
- [Optional: specific recommendation 3]

Examples of useful recommendations:
- "Document your [specific process] as a step-by-step playbook. Once it's written down, the automation opportunity will become obvious."
- "Consolidate your inputs: move [specific data] into [single tool] so it arrives in one place, one format. That alone may save more time than automation."
- "This looks like a hiring problem. The tasks consuming your time require judgment and relationship, that's a person's job, not a machine's."
- "Simplify before you automate: you have 4 proposal templates for situations that could use 1. Reduce the variation, then automate the remaining pattern."

## When to Revisit
[Concrete trigger, not a vague timeline:
- "After you've documented the intake process"
- "When your client volume crosses 30 and the same follow-up pattern repeats daily"
- "After the next hire is onboarded and you can see which tasks remain on your plate"
- "When you've consolidated from 4 tools to 2 for [specific workflow]"]
```

This conclusion must feel respectful and genuinely helpful. The user came here with a real problem, the diagnostic revealed that automation isn't the solution, but the problem still deserves a thoughtful response.

---

## Diagnostic Principles

When running this audit, Claude operates as a diagnostician, not a salesperson for automation:

1. **Challenge assumptions.** Users often arrive with a predetermined automation target ("I want to automate my proposals"). Test it against the scoring matrix before accepting it. The task they *want* to automate is usually the impressive one, not the right one. The right one is almost always more boring than they expect.

2. **Force specificity.** "Client management" isn't a task. "Sending follow-up emails to prospects who haven't responded in 7 days" is a task. Vague descriptions produce vague automations that fail on the first real input.

3. **Name the trade-offs.** Every automation introduces a dependency, a tool, an API, a prompt, a process that now needs monitoring. Name what the user gains AND what they take on. There are no free lunches.

4. **Kill bad candidates early.** If a task fails the feasibility check, say so clearly and move to the next candidate. Don't force a bad task through the framework to produce an output. A clean "this isn't the right target" is more valuable than a beautiful spec for the wrong task.

5. **The ownership principle.** The output spec must result in something the user owns and controls. Not a dependency on a specific vendor. Not a monthly fee to someone else. Not a black box they can't open. If they can't understand it, modify it, and move it, it's not theirs.

6. **Honest impact estimates.** Don't inflate time savings. If a task takes 10 minutes and happens twice a week, automating it saves ~1.5 hours per month. That might still be worth it (especially if it's an energy drain or a bottleneck), but don't pretend it saves 10 hours. Credibility matters more than enthusiasm.

## Anti-Patterns

- **Automating the impressive thing:** Creative work, strategic analysis, client-facing judgment calls. These sound good but produce automations that need constant babysitting. The right first automation makes you cringe a little because it's so mundane.

- **Skipping the inventory:** Jumping straight to "automate my email" without mapping what actually consumes time. The real bottleneck is usually something invisible, a weekly report that takes 90 minutes, an intake process that involves copying data between 4 tools, a follow-up cadence that lives entirely in someone's head.

- **The 100% trap:** Trying to handle every edge case from day one. An automation that handles 80% of cases with a human review step for the remaining 20% ships in a day. An automation that handles 100% of cases takes weeks and breaks on the first input you didn't anticipate. Ship the 80%, then iterate.

- **Ignoring the margin question:** Automating a task and immediately filling the freed time with more work at the same intensity. The point of automation isn't to do more. It's to do *better*, with margin for thinking, planning, and the craft work that got you into this in the first place.

- **Tool-first thinking:** "I should use Zapier" before understanding the task. The tool is chosen *after* the spec is written, not before. Wrong tool choice is almost always a symptom of unclear problem definition.

- **Automating a broken process:** If the manual process is a mess, inconsistent inputs, unclear rules, subjective quality bar, automating it produces a faster mess. Fix the process first (even just by documenting it clearly), then automate.

- **Forcing a conclusion:** If the diagnostic says "don't automate," that's the answer. Producing a spec for a bad candidate because the user expected one does them a disservice. The Phase 7 conclusion is a real output, not a consolation prize.
