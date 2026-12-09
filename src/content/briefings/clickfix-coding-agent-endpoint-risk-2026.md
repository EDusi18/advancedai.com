---
pubDate: 2026-12-09
title: "Coding Agents Need Endpoint Controls, Not Just Seat Approval"
description: "Microsoft reports attackers tasked a coding agent with collection after a fake CAPTCHA. Audit local agents and test containment before expanding access."
slug: clickfix-coding-agent-endpoint-risk-2026
heroImage: ../../assets/clickfix-coding-agent-endpoint-risk-2026.svg
heroImageAlt: "Conceptual attack path from fake CAPTCHA and user-run PowerShell to a runner and extension with endpoint access"
category: "Enterprise AI"
author: "Advanced AI"
recommendationPosture: "run a small test"
tier: "briefing"
---

Audit local agents now; test their execution boundary before expanding unattended access. [Microsoft's December 8 investigation](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/) describes attackers tasking legitimate OpenCode with data collection after a fake CAPTCHA induced users to run PowerShell. A separately capable malicious browser extension accompanied the agent runner. For operators, approving an AI subscription—or even its binary—is not approval of everything it can execute.

## TL;DR

- Social engineering initiated execution; the agent did not break into the endpoint.
- Collection instructions are not proof of successful theft or widespread agent abuse.
- Govern shell, file and network authority alongside application permissions.
- Try a small containment test, not a blanket ban or unproven product purchase.

## What did the ClickFix campaign actually do?

Microsoft reports that compromised websites directed cryptocurrency visitors to paste a PowerShell command into Windows Run. The installer deployed a malicious “PDF Viewer” extension and a wrapper that downloaded OpenCode, retrieved attacker-controlled prompts and launched it unattended with automatic approval. An hourly maintenance task refreshed both branches.

The extension independently supported data collection and remote JavaScript injection. The agent's fallback prompt requested system information and browser-cookie databases for upload; those instructions do not establish successful theft. Microsoft did not observe a separate wallet-and-secrets prompt used in this campaign.

This is one investigator's campaign account, not evidence of prevalence, an OpenCode vulnerability or a sandbox escape. Conventional malware could perform collection after PowerShell execution. A [prior CISA advisory](https://www.cisa.gov/news-events/cybersecurity-advisories/aa25-203a) documents the same fake-CAPTCHA initial-access technique, not attribution of this campaign.

## Why does this change endpoint governance?

[OpenCode's current documentation](https://opencode.ai/docs/permissions/) describes allow/deny/ask rules and managed hard-deny policies, but shell tools run with the host user's authority. Application rules matter; they are not OS isolation. Current documentation does not establish the unversioned campaign binary's defaults.

Govern executable runtimes by identity and reachable shell, files and networks, alongside application controls—not by AI branding. A legitimate approved binary can still be an attacker-directed task runner. The same principle applies to other script-capable applications.

## What should operators do now?

**Try a small containment test.** First, have IT or your managed-service provider inventory agents, versions, launch identities, permissions, models, MCP connections, scheduled launches and logs—not just paid seats. Retain command-based CAPTCHA training, application/script controls and managed extensions; Microsoft's [App Control](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/appcontrol) and [Edge policies](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-manage-extensions-policies) are examples, not guaranteed prevention across browsers.

Use a disposable environment, separate low-privilege identity and synthetic data, without production credentials or active browser profiles. Require permitted work to complete while a protected canary file and prohibited outbound transmission remain blocked—including through allowed shell/tool paths. A working directory is not a sandbox. Verify a stop path terminates spawned work, and retain identity, policy and outcome logs; an alert is not a denial.

Set acceptable overhead first; record accepted output, setup/review time, false blocks, recovery and model/security costs against the current workflow. If containment fails, keep unattended production access disabled. This is configuration-specific evidence, not certification.

If compromise is suspected, use incident response instead: isolate, preserve evidence, investigate the extension, runner and scheduled persistence together, then assess exposed sessions and credentials for revocation or rotation. Removing either component alone is insufficient.

## What should operators watch next?

Demand demonstrated enforcement for the exact agent/OS/version, not an inventory entry. [Defender's support matrix](https://learn.microsoft.com/en-us/defender-endpoint/ai-agent-support-matrix) lists OpenCode discovery on Windows/macOS, not OpenCode runtime protection. Its separately listed runtime protection is Windows preview and requires supported configuration. Confirm licensing and prerequisites before buying; discovery is not blocking.

The useful signal is permitted work plus actual denials and usable logs. With no local executable agents, retain baseline defenses; this report alone justifies no agent-specific purchase.
