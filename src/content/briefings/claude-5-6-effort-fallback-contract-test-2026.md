---
pubDate: 2026-12-23
title: "Claude 5.6 Makes Defaults Part of the Contract"
description: "Claude 5.6 changes effort and fallback behavior without changing token prices. Buyers should pin settings and test the full runtime before migration."
slug: claude-5-6-effort-fallback-contract-test-2026
heroImage: ../../assets/claude-5-6-effort-fallback-contract-test-2026.svg
heroImageAlt: "A Claude model contract passing through effort and fallback controls before reaching a verified business output"
category: "Enterprise AI"
author: "Advanced AI"
---

[Anthropic released Claude Sonnet 5.6 and Opus 5.6 on December 21, 2026](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) at unchanged per-token prices. The operator issue is not the benchmark lead. Sonnet’s default effort changed, and some refused requests can be served by an older model. Buyers should **run a controlled migration test, pin every runtime setting, and log which model actually answered**.

## Key Takeaways

- The same model name can produce materially different cost, latency and quality at different effort levels.
- [Sonnet 5.6 defaults to medium effort](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide); Sonnet 5.5 defaulted to high.
- A fallback response may come from an older, less capable model.
- Treat effort and fallback policy as governed production configuration.

## What changed in Claude 5.6 beyond the model number?

Anthropic’s [Sonnet 5.6 migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide) says the default effort drops from high to medium. The model also keeps thinking on, while several older controls—including thinking budgets, sampling parameters, prefill and forced tool use—now return errors. A version swap can therefore change behavior even when prompts and token rates stay constant.

Effort is economically significant. [Artificial Analysis measured](https://artificialanalysis.ai/models/claude-sonnet-5-6) Sonnet 5.6 at 46 on its Intelligence Index at low effort and 59 at maximum effort. On that benchmark workload, cost ranged from $0.56 to $7.89 per task and elapsed time from 2.7 to 21.9 minutes. Those figures are not production ROI, but they show why “Claude 5.6” is not a complete deployment specification.

Anthropic also says Sonnet 5.6 costs about 10% more than Sonnet 5.5 at default settings in Claude Code because it uses more tools and context. That is another reminder that unchanged list price does not guarantee unchanged [cost per completed agent task](/briefings/enterprise-ai-agent-token-cost-reckoning-2026/).

## Why does fallback create an operating risk?

Anthropic applies new safeguards to biology and cryptography work. Its [refusal and fallback documentation](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) says a declined request can still return HTTP 200, so ordinary error handlers may miss it. A fallback can send the request to another model, and the answer may come from a less capable model.

That behavior may be sensible safety engineering. Operationally, however, it creates a lineage question: which model produced the accepted output, after which refusal, retry or reroute? If teams record only the requested model, quality investigations and cost reconciliation can point to the wrong runtime.

## What should operators test before migrating?

**Run a small matched migration test; do not adopt from benchmark rank alone.** Replay 30–50 representative, authorized cases against the old and new configurations. Pin effort explicitly, keep tools and acceptance rules constant, and record requested model, responding model, refusal category, fallback, retries, latency, tokens, review time and accepted output.

Add those fields to the same finance and admin review used for [enterprise AI spend controls](/briefings/openai-enterprise-spend-controls-admin-2026/). Ask the vendor whether effort defaults can change, whether every response exposes the serving model, how fallback is billed, and whether administrators can disable or restrict fallback by workflow.

Watch for independent buyer evidence showing accepted-output rates and fallback frequency across ordinary business queues. Until then, treat model version, effort and fallback policy as one governed contract—not three implementation details.

## Frequently Asked Questions

### Is Claude Sonnet 5.6 the same price as Sonnet 5.5?

Yes. [Anthropic lists Sonnet 5.6](https://www.anthropic.com/claude/sonnet) at $2 per million input tokens and $10 per million output tokens. Actual task cost can still change with effort, tool use, context, retries and fallback behavior.

### Should teams disable fallback?

Not automatically. Fallback can preserve availability when a request is refused, but it can also change capability and cost. Teams should first verify that the serving model, refusal and retry path are observable, then set workflow-specific rules.

### What signal should change the recommendation?

Independent production evidence should report requested and serving models, effort, refusals, fallbacks, accepted outputs, review time, defects and all-attempt cost. That would support broader migration more than a benchmark table alone.
