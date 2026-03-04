---
name: anti-slop-agentic-engineering
description: |
  Guidelines for ensuring AI agents produce production-quality code and avoid technical debt. Use this when managing multi-agent swarms or optimizing autonomous workflows to prevent 'slop'. Use when user says: "stop writing slop", "improve agent code quality", "setup a multi-agent swarm", "apply anti-slop patterns".
source: "/tmp/anti-slop-transcript.txt"
extracted: "2026-03-03"
---

# Agentic Engineering And High-Quality Llm Code Generation.

## Core Rules

- Never fix bad output manually; diagnose the root cause, reset the run, and restart from scratch.
- Implement hooks as a first layer of defense to log actions and block destructive changes.
- Enforce the strictest possible linting and type-checking rules for all agent-generated code.
- Maintain a 100% test pass rate; no work should move forward if any test fails.
- Adopt an anti-mocking philosophy: never mock what can be used for real in tests.
- Isolate agents using work trees to prevent them from overwriting each other's work.
- Follow the 'one agent, one task, one prompt' rule to maximize agent focus and correctness.
- Write hyper-detailed specs with exact file names, line numbers, and snippets to eliminate ambiguity.
- Standardize tool usage, prompt structures, and learning storage across all agents.

## When to Apply

- When running multiple agents or swarms simultaneously on a single codebase.
- When agents are producing 'slop' or code that requires manual fixing.
- When establishing quality gates for autonomous PR generation.
- When moving from human-in-the-loop to fully autonomous agentic workflows.

## Anti-Patterns

- Don't manually fix technical debt or bugs produced by an agent; fix the prompt or environment instead.
- Avoid allowing agents to mock complex logic that should be tested with real implementation.
- Don't allow agents to push code to remote repositories without manual human verification.
- Avoid providing vague instructions that force agents to infer your intent.
- Don't let multiple agents operate in the same directory without work tree isolation.

## Workflow

1. Decompose the project goal into focused, single-purpose tasks.
2. Write comprehensive specifications for each task, including file paths and code examples.
3. Initialize isolated work environments (e.g., git worktrees) for each agent.
4. Configure hooks and hard blocks to restrict unauthorized tool usage like 'git push'.
5. Set up strict quality gates including linting, type-checking, and mandatory test coverage.
6. Execute the agent using a single prompt per task and monitor for completion.
7. If an agent fails or produces low-quality code, diagnose the issue, reset the branch, and rerun.

## Examples

- Instead of fixing a syntax error an agent made, the developer reset the run and added a strict linting gate to the agent's environment.
- A developer blocked the 'git push' tool for all agents to ensure no code reached production without manual PR review.
- Using 15 separate git worktrees to allow a swarm of agents to work on different modules without stepping on each other's toes.
