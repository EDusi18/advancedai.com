---
pubDate: 2026-12-08
title: "Coding-Agent Access Did Not Raise Finished Output"
description: "A six-month Claude Code trial increased use and project starts, but not finished output. Measure accepted work before expanding AI access."
slug: coding-agent-access-finished-output-test-2026
heroImage: ../../assets/coding-agent-access-finished-output-test-2026.svg
heroImageAlt: "A coding agent feeding many project starts into a narrow gate for accepted finished work"
category: "Enterprise AI"
author: "Advanced AI"
recommendationPosture: "run a small test"
tier: "briefing"
---

Giving workers a coding agent can increase use and start more projects without increasing finished output. In a six-month randomized Claude Code trial, treated researchers began more empirical projects but did not submit or post more papers, and an automated grader found no quality gain. Operators should measure accepted deliverables, review effort, and cycle time before treating adoption as productivity.

## TL;DR

- Free access increased coding-agent use and paid conversion.
- Treated researchers started 14% more empirical projects.
- Finished papers and measured quality did not increase after six months.
- Judge pilots by accepted output, not logins, prompts, or project starts.

## What did the Claude Code trial find?

[Anthropic reported December 7](https://www.anthropic.com/research/social-science-rct) that researchers randomly given two months of Claude Code used AI more for data cleaning, analysis, and robustness checks. After the free period, 31% paid for Claude Max, compared with 14% of the control group.

Usage did not translate cleanly into completed work. The treatment group started 14% more empirical projects, but after six months it had not submitted or posted significantly more papers. Its papers also scored no better or worse under the study's automated quality measure. The [full working paper](https://www.anthropic.com/research/working-papers/2026-03/coding-agents-in-the-social-sciences.pdf) says the trial included 400 treated researchers and 560 controls who were not regular coding-agent users at baseline.

That result corrects an easy early-adopter mistake. Anthropic's [March baseline survey](https://www.anthropic.com/research/coding-agents-social-sciences) found that existing coding-agent users produced more early-stage work, but warned that those users may already have been more productive. Random assignment increased tool use and work in progress; it did not reproduce the early adopters' finished-output advantage within the trial period.

## Why does this matter beyond research teams?

The study does not prove coding agents fail in business. Its sample was unusually specialized, six months may be too short for papers to finish, Anthropic supplied access, and Claude Opus 5.5 graded quality. Other settings have produced different results: [three field experiments covering 4,867 software developers](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf) estimated a 26% increase in completed tasks from coding-assistant access.

The operator lesson is narrower and more useful: productivity depends on the unit measured and the workflow bottleneck. More starts can create more review, coordination, and abandoned work. The researchers themselves identified data access and writing as major constraints; accelerating analysis did not remove those downstream limits.

This is why a pilot should separate activity, completed output, and accepted business output. It also updates the case for [measuring coding tools against real delivery](/briefings/ai-coding-tools-dev-productivity-2026/) and using [bounded, human-reviewed pilots](/briefings/document-ai-first-multimodal-pilot-test-plan/), rather than inferring value from adoption.

## What should operators measure now?

**Run a small test, but make accepted output the gate.** Choose one recurring workflow and compare a treatment group with its current baseline. Track completed deliverables, acceptance without rework, reviewer time, defects or reversals, total cycle time, and cost per accepted result. Count project starts only as work in progress.

Do not assume the same design will remain valid as tools spread. [METR changed its developer-productivity experiment](https://metr.org/blog/2026-02-24-uplift-update/) after regular AI use made a clean no-AI control group harder to maintain. Record model, tool, task mix, user experience, and review policy so the result can be interpreted later.

Watch whether accepted output rises after review and rework are included. If usage rises but that measure does not, fix the downstream bottleneck before buying more seats.

## Frequently asked questions

### Does this study show Claude Code does not improve productivity?

No. It shows that access changed tool use and increased project starts for quantitative social scientists, but did not increase submitted or posted papers within six months. Different tasks, users, tools, and time horizons can produce different results. The practical conclusion is to measure the business outcome directly rather than assume access creates value.

### What is the best metric for an AI coding-agent pilot?

Use accepted output per unit of total effort. Define what acceptance means before the pilot, then include generation time, human review, rework, defects, reversals, and tool cost. Logins, prompts, generated code, and project starts are diagnostic measures; none proves that useful work reached customers or operations.

### How long should a business run the test?

Run it long enough to complete several real workflow cycles, not merely to demonstrate the tool. A bounded 30-day test may work for frequent tasks; slower workflows need longer. Keep the scope stable, preserve a baseline, and review results only after downstream approval, rework, and failure handling are included.
