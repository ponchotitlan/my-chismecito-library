---
type: pitchcraft-session
saved_at: 2026-12-02T19:05:00Z
stage: abstract
---

# Session: Democratising AI platform engineering with Open Source

## Context
- **Event:** 
- **Theme:** 
- **Session type:** 
- **Audience level:** 
- **Tone:** 
- **Language:** English
- **Starting point:** Existing title and abstract provided
- **Limits:** 
- **Guardrails:** 
- **Writing style:** none
- **Idea:** AI platform engineering, meaning the authentication, authorization, tooling and observability that keep AI agents safe in your environment, is usually either a pile of parts you assemble yourself or someone else's black box. CAIPE, a CNCF Sandbox project, offers a third path by combining swappable open source components into one platform for agents, skills and tools.
- **Key takeaway:** Five questions to ask of any agent deployment, and a clear place to start
- **Must mention:** CAIPE (CNCF Sandbox), Keycloak, OpenFGA, agentgateway, OpenTelemetry, the worked incident scenario repository, lessons learned from running it, the Splunk Forge success case (built on CAIPE; 300+ engineers, 90+ Slack channels, about 32% of 200+ daily questions resolved with no human, response time from 3.7 hours to minutes)

## Title
- **Status:** in progress
- **Current:** Democratising AI platform engineering with Open Source (54 chars)

## Abstract
- **Version:** 2 (adds the Splunk Forge success case to the closing)
- **Format:** Markdown with links

AI platform engineering is all the moving parts that keep AI agents happy and safe in your environment: authentication, authorization, tooling, observability, and beyond. Right now it usually means one of two things: a pile of components you assemble yourself, or a leap of faith in someone else's black box.

This session explores a different path. [CAIPE](https://caipe.io/) is a [CNCF Sandbox project](https://landscape.cncf.io/?group=projects-and-products&view-mode=card&item=provisioning--automation-configuration--caipe#artificial-intelligence--machine-learning) that brings together open source, swappable components like [Keycloak](https://www.keycloak.org/), [OpenFGA](https://openfga.dev/), [agentgateway](https://agentgateway.dev/), [OpenTelemetry](https://opentelemetry.io/) and many more into one platform for designing and running your agents, skills and tools, with authentication, authorization and observability built in. Every agent, tool and permission is open to read, run and change, so a small team can start small and decide how much freedom its agents get.

Through a [worked incident scenario](https://github.com/ponchotitlan/ai-platform-for-the-many-caipe), you'll leave with five questions to ask of any agent deployment and a clear place to start.

It also works in production. Splunk's platform engineers built Forge, an always-on AI assistant, on CAIPE instead of from scratch. It answers questions in Slack and a web portal, and when an alert fires it reads the logs, finds the likely cause and drafts a fix for an engineer to approve. Within a month of launch, 300+ engineers were using it across 90+ Slack channels. About 32% of its 200+ daily questions are now resolved with no human, and average response time fell from 3.7 hours to minutes.

Open source gives you a running start and the freedom to change it. In return, you run it. We did, so you get the lessons along with the architecture.
