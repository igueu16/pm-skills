# PM Skills

A curated set of Claude skills for product management work: writing specs, synthesizing research, prioritizing, digging into metrics, planning launches and writing updates.

I went through a lot of the PM skill repos out there and kept the ones I'd actually use. Each one was picked for being specific and opinionated rather than a generic template. All of them are written by other people and shared under open licenses, so see [CREDITS.md](CREDITS.md) for authors and sources.

## What's in here

**Specs and requirements** (`skills/specs`)
- `write-spec` turns a problem or idea into a full PRD with goals, non-goals, metrics and acceptance criteria
- `create-prd` writes a lean 1 to 2 page PRD built around jobs to be done
- `spec` writes or grades a PRD, PR-FAQ or Shape Up pitch against lessons from Lenny's Podcast guests
- `prd` asks a few clarifying questions, then writes a spec ready to hand to a coding agent
- `pm-spec-quality-audit` reviews a PRD for untestable requirements and happy-path-only thinking
- `make-requirements-great` audits or rewrites requirements against 18 quality checks

**Research and discovery** (`skills/research`)
- `synthesize-research` turns interviews, surveys and tickets into ranked themes
- `discover-interview-synthesis` pulls patterns and insights out of interview and usability notes
- `interview-script` builds a customer interview script based on The Mom Test and JTBD
- `mom-test` scores an interview plan or transcript against Mom Test rules
- `jobs-to-be-done` helps write job statements and map switching forces

**Prioritization** (`skills/prioritization`)
- `define-prioritization-framework` runs RICE, ICE, MoSCoW, Kano and weighted scoring on one list and shows where they disagree
- `prioritize` turns a pile of requests into a scored roadmap and OKRs
- `rice-prioritisation` RICE scoring with a small Python helper
- `prioritization-frameworks` quick reference on when to use which framework

**Strategy** (`skills/strategy`)
- `product-brainstorming` a sparring partner that pushes back on ideas
- `competitive-brief` competitor and feature-area briefs
- `pm-win-loss-analysis` win/loss interview guide and report
- `positioning-strategy` create or pressure-test positioning
- `pricing` packaging, tiers and value metrics for SaaS

**Metrics and experiments** (`skills/metrics`)
- `metrics-review` weekly or monthly metrics reviews with a scorecard
- `metrics` north star, metric tree and guardrails as a one-page spec
- `sql-queries` dialect-aware SQL for Snowflake, BigQuery, Databricks and Postgres
- `measure-experiment-design` and `pm-experimentation-ab` for designing A/B tests
- `ab-test-analysis` reads results and makes a ship, extend or stop call

**Planning, launch and updates** (`skills/delivery`)
- `roadmap-update` Now / Next / Later roadmaps and handling slips
- `pre-mortem` finds launch risks before they happen
- `launch` and `pm-gtm-plan` launch strategy and go-to-market plans
- `stakeholder-update` and `status-update-writer` turn notes into clear updates for execs, eng or customers

**Feedback and prototyping**
- `feedback-triage` clusters tickets, NPS and reviews by frequency, severity and fit
- `prototype-ready-spec` converts a PRD into a prompt for v0, Bolt, Lovable or Cursor

## Using them

Claude Code picks up skills from `~/.claude/skills`. Copy the folders you want:

```bash
git clone https://github.com/igueu16/pm-skills.git
cp -R pm-skills/skills/specs/write-spec ~/.claude/skills/
```

Or grab everything:

```bash
for d in pm-skills/skills/*/*/; do cp -R "$d" ~/.claude/skills/; done
```

In the Claude app, you can upload a skill folder as a zip under Settings > Capabilities.

## Also worth a look

These are great but use licenses that don't allow redistribution here, so they're linked instead:

- [deanpeters/Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) has the most complete PRD, research synthesis, launch plan and roadmap skills I found, plus a strong product sense interview coach (CC BY-NC-SA 4.0)
- [amplitude/builder-skills](https://github.com/amplitude/builder-skills) for metric trees and Amazon-style working backwards docs
- [anthropics/skills](https://github.com/anthropics/skills) `doc-coauthoring` for drafting specs and decision docs

## License

Each skill keeps the license it was published under (MIT or Apache 2.0), included in its folder. See [CREDITS.md](CREDITS.md).
