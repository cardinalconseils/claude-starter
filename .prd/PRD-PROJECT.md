# CKS — Project Context

## Project
**Name:** Claude Code Starter Kit (CKS)
**Type:** Claude Code Plugin
**Stack:** Markdown (commands, agents, skills), Bash (hooks, scripts), JSON (config)
**Deployment:** GitHub (`cardinalconseils/claude-starter`), installed via `claude /plugin add`

## What It Does
A Claude Code plugin that turns vibecoding into production-grade software. Provides the full feature lifecycle — discover, design, sprint, review, release — with AI agents that enforce senior engineering discipline.

## Maturity Stage
**Pilot → Candidate** — Real users, evolving feature set, moving toward full CI/CD.

## Architecture
Command (thin dispatcher) → Agent (skills: loaded, tools: declared) → Skill (domain expertise) → Workflow (progressive disclosure)
Hooks: automation (logging, guarding) — no agent dispatch.
