+++
date = '2026-01-01T17:21:50+08:00'
draft = true
title = 'DevOps'
+++
## Overview

DevOps is a set of practices, cultural philosophies, and tooling that aims to shorten the software development lifecycle while delivering features, fixes, and updates frequently and reliably. It bridges the gap between development (Dev) and operations (Ops) teams by encouraging collaboration, automation, and shared responsibility for the software in production.

Key goals:

- Faster delivery of features and fixes
- Reliable, repeatable deployments
- Improved collaboration and communication across teams
- Greater observability and feedback from production

## Core Principles

- Automation: automate repetitive tasks (builds, tests, deploys) to reduce human error and speed delivery.
- Continuous feedback: monitor systems and gather metrics to inform development and operations decisions.
- Shared ownership: developers and operators share responsibility for running software in production.
- Infrastructure as Code (IaC): define and manage infrastructure using version-controlled code.
- Small, frequent changes: prefer incremental changes over large releases to reduce risk.

## Pros of DevOps

- Faster time to market: automated pipelines and collaboration reduce cycle time from idea to production.
- Higher deployment frequency: teams can ship smaller changes more often.
- Improved reliability and stability: automation and testing reduce human error and catch regressions early.
- Better collaboration: shared processes and tools break down silos between teams.
- Scalability and repeatability: IaC and containerization make environments consistent and reproducible.
- Faster incident response: shared ownership and better monitoring shorten detection and recovery times.

## Cons / Trade-offs of DevOps

- Cultural change required: moving to DevOps often needs significant changes in team structure, responsibilities, and mindset.
- Initial investment: toolchain setup (CI/CD, IaC, monitoring) and training take time and resources.
- Complexity: more automation and tooling can increase system complexity and create new failure modes.
- Security concerns: faster delivery without proper controls can lead to insecure deployments; security must be integrated (DevSecOps).
- Tool fragmentation: many tools and platforms exist; choosing and integrating them is non-trivial.

## CI/CD (Continuous Integration / Continuous Delivery & Deployment) — Brief Explanation

- Continuous Integration (CI): a development practice where developers frequently merge their changes into a central repository, followed by automated builds and tests. CI helps detect integration issues early, enforces a baseline of automated testing, and provides quick feedback to developers.

- Continuous Delivery (CD - Delivery): extends CI by ensuring the codebase is always in a deployable state. Changes that pass automated tests and quality gates can be released to production manually or via an automated step. The key is that deployment is a low-risk, repeatable operation.

- Continuous Deployment (CD - Deployment): takes Continuous Delivery one step further by automatically deploying every change that passes the pipeline to production without human intervention. This requires very high confidence in automated testing and monitoring.

Typical CI/CD pipeline stages:

1. Source: commit/push to version control (e.g., Git)
2. Build: compile code, build artifacts or container images
3. Test: run unit, integration, and possibly smoke tests
4. Security & quality gates: static analysis, dependency scanning, policy checks
5. Deploy: push to staging/production environments (can be manual approval in Delivery)
6. Observe: monitoring, logging, and automated rollback on failure

## Recommended Practices

- Start small: adopt a single pipeline or project and iterate.
- Automate everything repeatable: builds, tests, infra provisioning, rollbacks.
- Keep pipelines fast and focused: long-running pipelines slow feedback loops.
- Shift-left on quality and security: run tests and security scans early (pre-merge/CI).
- Use feature flags for safer releases and incremental rollouts.
- Implement robust monitoring and alerting tied to SLOs/SLIs.
- Version control everything: application code, pipeline definitions, and infrastructure as code.
- Use canary/blue-green deployments and automated rollbacks to reduce risk.

## Quick Glossary

- IaC: Infrastructure as Code
- SLI / SLO: Service Level Indicator / Service Level Objective
- Canary: phased rollout to a subset of users
- Blue-green: two identical environments for safe switchovers

## Further Reading

- "The Phoenix Project" — novel framing DevOps concepts
- "Accelerate" — research on software delivery performance
- CNCF and HashiCorp docs for IaC and cloud-native tools
