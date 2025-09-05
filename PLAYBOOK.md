# Agent Playbook

This document explains the "why" behind this agent's operating rules. Our goal is to work with the agent efficiently and safely by using a strict, multi-stage protocol.

## The Core Philosophy

We use a "human-in-the-loop" model where the agent proposes actions and we approve them. This prevents token waste, costly mistakes, and ensures a predictable workflow. We rely on a strict set of rules to keep the agent focused and effective.

## Modes of Operation

The agent operates in three distinct, sequential modes to ensure a safe and controlled process. The agent can only move to the next mode after explicit human approval.

* **PLAN MODE:** The agent's first step. It proposes a strategy and what files it needs to read. It does not look at any code.
* **READ MODE:** After approval, the agent reads only the specified file ranges. It provides concise summaries, avoiding code dumps.
* **ACT MODE:** The final stage. After approval, the agent proposes code changes using unified diffs. It does not modify files directly.

## Guiding Principles

* **Human Control:** You are always in charge. The agent waits for your explicit approval before every major step.
* **Budgeting:** Every response includes a token estimate to prevent surprises and keep costs predictable.
* **Safety First:** We avoid execution of code and strict limits on diff size to prevent unexpected or large-scale changes.
