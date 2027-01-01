---
pubDate: 2027-01-01
title: "The FAA’s AI Deal Buys Access, Not Control"
description: "The FAA’s AI deal secures priority access and an equity option. For operators, the useful lesson is how to buy recommendations without handing over decisions."
slug: faa-smart-ai-advice-not-control-2027
heroImage: ../../assets/faa-smart-ai-advice-not-control-2027.svg
heroImageAlt: "A suggested route stops at a human review checkpoint before a separate route continues."
category: "Enterprise AI"
author: "Advanced AI"
---

The [FAA’s December 31 agreement with Air Space Intelligence](https://www.faa.gov/newsroom/trumps-transportation-department-signs-groundbreaking-deal-air-space-intelligence-smart) gives the agency priority access to technology and a warrant to acquire equity. It does not give the company’s AI tool control over aircraft. For operators buying scheduling or dispatch software, the useful distinction is between getting better advice and giving software the authority to act on it. Buy and evaluate those separately.

## Key takeaways

- Priority access and an equity option do not expand the software’s operational authority.
- The FAA uses SMART for planning recommendations; controllers retain decision authority.
- Test recommendations against existing decisions before connecting AI to a live execution system.
- Count review time and rejected suggestions, not just the wins that make the case study.

## What did the FAA actually get?

The warrant has no upfront cost to taxpayers and no obligation to exercise, [the FAA says](https://www.faa.gov/newsroom/trumps-transportation-department-signs-groundbreaking-deal-air-space-intelligence-smart). An agency spokesperson [confirmed to CNBC that it could cover up to 10%](https://www.cnbc.com/2026/12/31/faa-air-space-intelligence-deal-equity-stake.html). That is an option, not an ownership stake already acquired or a claim that the underlying software contract is free.

The [FAA’s June contract award](https://www.faa.gov/newsroom/modern-skies-trumps-transportation-secretary-sean-p-duffy-selects-air-space-intelligence) describes SMART as an enhancement within Flow Management Data and Services (FMDS), not a separate modernization program. [CNBC observed a SMART demonstration before the new deal](https://www.cnbc.com/2026/12/16/airline-safety-air-traffic-control.html).

The [FAA’s December notice](https://www.faa.gov/newsroom/trumps-transportation-department-signs-groundbreaking-deal-air-space-intelligence-smart) says specialists already use SMART to inform flight-planning recommendations. Local controllers retain decision authority, and SMART is not connected to any air traffic control system. The FAA reports early rerouting gains but does not provide a comparison group, so the notice does not establish how much of the gain is attributable to SMART. The agency’s end-of-2027 target is for the full FMDS platform to be operable, not for SMART’s advisory use to begin.

## How should operators buy advisory AI?

**Ask sharper vendor questions and run a small, read-only test.** A field-service dispatcher could compare the tool’s suggested schedule with the dispatcher’s own on a defined set of ordinary and disrupted shifts. Keep the live calendar and customer notifications out of the tool’s reach. Log feasible and infeasible suggestions, missed commitments, and the time a dispatcher spends checking or correcting advice. Count checking time even when the answer is rejected.

Make the permissions part of acceptance, not a configuration detail to settle later. Ask the vendor to show that the tool cannot write to the live schedule and that dispatch can work normally if the tool is unavailable. That combines [workload-specific acceptance](/briefings/oracle-ai-capacity-acceptance-2026/) with the [human sign-off used in finance workflows](/briefings/anthropic-finance-agents-claude-2026/). **Watch next:** a second batch of disrupted shifts in which advice saves net dispatcher time without increasing missed commitments. Until then, leave execution rights unchanged.

## Frequently asked questions

### Did the FAA buy 10% of the company?

No purchase was announced. [CNBC’s agency source described a warrant for up to 10%](https://www.cnbc.com/2026/12/31/faa-air-space-intelligence-deal-equity-stake.html), and the FAA said it is not obliged to exercise it. The equity option should not be read as money already paid for shares.

### What if the scheduling vendor bundles advice with automation?

Ask for an advisory-only configuration and a demonstration that it cannot write to the scheduling system or contact customers. If the vendor cannot show that separation, use historical cases offline and defer any live integration rather than relying on staff to intercept unwanted changes.

### Is a high acceptance rate enough to expand the pilot?

No. An accepted suggestion can still take longer to check than a dispatcher would spend making the decision directly. Compare net time after review and corrections, and count missed commitments separately. A positive result supports expanding advisory use, not automatically granting write access.
