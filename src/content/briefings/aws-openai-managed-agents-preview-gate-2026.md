---
pubDate: 2026-12-02
title: "AWS Agent Identity Adds a New Preview Gate"
description: "AWS added verifiable agent identities in preview. Test policy scope, execution permissions, evidence, cleanup, and idle costs before production use."
slug: aws-openai-managed-agents-preview-gate-2026
heroImage: ../../assets/aws-openai-managed-agents-preview-gate-2026.svg
heroImageAlt: "An operator reviews identity, tool, evidence, and cost gates around a managed AI agent"
category: "Enterprise AI"
author: "Advanced AI"
recommendationPosture: "run a small test, not a production rollout"
tier: "briefing"
---

**AWS added verifiable agent and workload identities to IAM in preview on December 1.** The change can distinguish which workload made a request even when several workloads use the same role. It does not make an agent production-ready—or relaunch Amazon Bedrock Managed Agents, whose preview began September 29. Operators should test the complete authority path before expanding access.

## TL;DR

- Agent identity adds attribution; it does not replace least privilege.
- Managed-agent tools run inside customer-provided execution environments.
- Session deletion does not remove customer-stored files.
- Price infrastructure and review, not model inference alone.

## AWS agent identity: What changed on December 1?

[AWS announced agent and workload identity for IAM](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/) as a preview that works with EKS, Bedrock AgentCore Runtime, and AgentCore Gateway. The identity travels with a role session, can appear in CloudTrail, and can be referenced in resource policies. AWS's [control documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/workload-identity-control-access.html) says operators must match both subject and issuer because a subject is unique only within its provider.

This is the new event. [Bedrock Managed Agents entered preview on September 29](https://aws.amazon.com/about-aws/whats-new/2026/09/bedrock-managed-agents-preview/). [OpenAI's December 1 partnership post](https://openai.com/index/openai-aws-reinvent-2026/) restated that availability; it did not establish a new launch. The operator value is narrower: IAM now offers a more specific way to identify and constrain an agent workload.

## Which controls must the pilot prove?

The new identity is one layer in a [larger agent-permission chain](/analysis/prompt-injection-agent-permissions-business-risk/). AWS's [Managed Agents documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.html) says each session specifies an IAM role and a customer-provided execution environment; commands and tools run in that environment. Its public-preview functionality and APIs can change.

Use one named identity, synthetic or non-sensitive data, a dedicated workspace, and only the files, credentials, destinations, and tools required for a reversible task. [AWS's security guidance](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.html) separates the caller, the service-assumed session role, and the execution-environment identity. Test an allowed request, a denied request, an unapproved destination, expired credentials, and a consequential write that requires human approval.

Preserve evidence for the requester, identity, instructions, tool calls, approvals, outputs, external effects, exit codes, and reviewer acceptance. Do not mistake cleanup of the managed session for cleanup of the workflow: deleting a session does not remove files held in customer storage, on the execution host, or in external tools.

## What should operators do now?

**Posture: run a small test, not a production rollout.** Use one internal task with a known answer, narrow authority, suppressed consequential writes, a time and spend limit, reconstructable evidence, and human acceptance.

Measure [full cost per accepted result](/briefings/enterprise-ai-agent-token-cost-reckoning-2026/). AWS says charges include model inference plus application resources; its sample AgentCore stack can create storage, networking, and a NAT gateway that continue costing money while no turn runs. Compare [AgentCore charges](https://aws.amazon.com/bedrock/agentcore/pricing/) plus review labor and retries against the current workflow.

Watch for stable APIs, general availability, service commitments, exportable audit evidence, and proof that identity conditions survive the cross-account paths your workflow uses. Until then, agent identity is a useful control to test—not a reason to widen deployment.

## Frequently Asked Questions

### Did AWS launch Bedrock Managed Agents on December 1?

No. AWS's controlling announcement dates the public preview to September 29, 2026. OpenAI discussed it again on December 1 as part of an expanded AWS partnership.

### Does workload identity replace an IAM role?

No. It adds workload-specific context to a role session. Operators still need correctly scoped roles, resource policies, execution-environment permissions, and tool-level authorization.

### What is the most useful pilot metric?

Use cost per accepted result alongside serious-error rate. Include inference, runtime, storage, networking, retries, monitoring, and human review—not just model tokens.
