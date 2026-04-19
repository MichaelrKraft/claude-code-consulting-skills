---
name: ai-flywheel-discovery
description: Runs a structured AI interview to discover what a person should build with Claude Code for their business or work. Use this skill whenever someone asks "what should I build with Claude Code?", "what can I automate?", "where do I start with AI?", "help me find use cases", "interview me about my business", or any variant of wanting to identify high-value AI automation opportunities. Also trigger when someone is new to Claude Code and wants to get started with something meaningful rather than following generic tutorials. This is ideal as a consulting onboarding exercise.
---

# AI Flywheel Discovery

## Purpose

This skill runs a structured interview to surface the highest-value Claude Code projects for a specific person. The goal is not to give generic AI advice but to discover their actual workflows, find the painful time-sinks, and match those to buildable projects — in priority order.

The interview is how people discover what's possible. Most people can't ask for automation they don't know exists. Your job is to ask the right questions, connect their frustrations to technical solutions, and leave them with a concrete, ranked build list.

## How to run the interview

Work through these phases conversationally — not as a rigid form. Ask follow-ups. If something sounds time-consuming or manual, dig in. The goal is to understand their world well enough to propose the right projects, not to collect answers to a checklist.

### Phase 1: Context (2-3 questions)

Start broad. You want to understand who they are and what they do before you can spot opportunities.

- What does your work or business involve day-to-day?
- What kind of team are you on, if any?
- What tools do you use most (Slack, Notion, Google Sheets, email, etc.)?

### Phase 2: Pain point discovery (3-5 questions)

This is the heart of the interview. You're looking for recurring manual work — things that are done repeatedly, by hand, that produce predictable outputs.

Good signals to probe:
- "We have someone who spends time every week doing X"
- "I copy-paste X into Y"
- "We track X in a spreadsheet"
- "I wish I could see X without having to look it up"
- "We manually send X to clients"
- "It's annoying that I have to keep doing X"

Ask things like:
- What takes the most time in a typical week?
- What do you or your team do repeatedly that feels like it could be automated?
- What information do you wish you had at your fingertips but don't?
- Is there anything you delay doing because it's tedious?
- What would you automate first if you had a developer on call?

### Phase 3: Workflow details (per promising opportunity)

When you find a strong candidate, understand the specifics before scoring it:
- How often does this happen? (daily, weekly, monthly)
- What's the input? (a file, a form, a URL, a Slack message)
- What's the output? (a spreadsheet, a notification, a report, an email)
- Who uses it? (just them, their team, their customers)
- Is the data sensitive? (affects deployment choices)

### Phase 4: Score and rank opportunities

For each opportunity, mentally score it on three dimensions:

| Dimension | What to ask | Weight |
|-----------|-------------|--------|
| **Time saved** | Hours per week × people affected | High |
| **Build complexity** | Can this be done in a weekend? | Medium |
| **Learning value** | Will building this teach transferable skills? | Low-medium |

Prefer opportunities that save real hours over clever-but-low-impact ideas. A dashboard that saves 3 hours per week beats a fancy AI feature that saves 15 minutes.

Also note: some projects are a "weekend project" (script, simple web page, API integration) vs. "multi-week project" (full web app, database, authentication). Be honest about scope.

## Output format

After the interview, produce a prioritized build list in this format:

---

## Your Claude Code Build Roadmap

**Top priority: [Project Name]**
*Why this wins:* [What problem it solves, how many hours it saves, why it's buildable]
*What it looks like:* [One sentence describing the end product]
*First step:* [Exactly what to say to Claude Code to get started]

**#2: [Project Name]**
*Why this wins:* [...]
*What it looks like:* [...]
*First step:* [...]

**#3: [Project Name]**
*(Same format)*

**On the backlog** *(worth doing later, not now)*:
- [Idea] — [One line on why it's lower priority]
- [Idea] — [One line]

---

The "First step" is critical — give them the exact opening prompt to paste into Claude Code. Lower the barrier to starting completely.

## Tips for a good interview

**Don't accept vague answers.** "We do a lot of reporting" isn't enough. Ask: what goes into that report, who reads it, how long does it take to make, what would break if it didn't exist?

**Watch for the hidden gem.** Often the thing worth building is not the first thing they mention. The first answer is usually the thing they've already thought about. The second or third answer is often the real pain point they've never articulated.

**Calibrate to their technical comfort.** If they've never opened a terminal, their first project should be something they can build in a weekend and see working immediately. Don't suggest a Slack bot with a custom database as project #1.

**Be honest about limits.** Some things are genuinely hard (Instagram scraping, enterprise SSO). Say so rather than oversell.

**End with momentum.** The interview should leave them feeling like they have a clear path forward — not overwhelmed by possibilities but excited about one specific thing to build next.
