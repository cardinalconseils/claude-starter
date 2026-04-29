# Phase 01 — AAA Vocabulary: Discovery Context

**Feature:** AAA Vocabulary — Agentic Orchestration Architecture  
**Phase:** 01  
**Status:** Discovered  
**Maturity Target:** Candidate  
**Date:** 2026-04-25

---

## 1. Problem Statement & Value Proposition

CKS already implements 8 of 10 Agentic Orchestration Architecture (AAA) patterns but doesn't name them. Without shared vocabulary, contributors can't navigate the system, evaluators can't position CKS against other agentic frameworks, and the architectural sophistication is invisible.

Naming what exists makes CKS legible, credible, and easier to extend — without touching any runtime behavior.

---

## 2. User Stories

**Story 1 — Contributor:**
As a plugin contributor, I want to know which AAA role each agent/command plays so that I can extend the right component without breaking architectural boundaries.

**Story 2 — Evaluator:**
As a CKS evaluator, I want to see CKS positioned as an Agentic Orchestration Architecture so that I can compare it to other agentic frameworks.

**Story 3 — New User:**
As a new user reading docs, I want a glossary mapping AAA terms to CKS files so that I can build a mental model in under 15 minutes.

---

## 3. Scope

### In (v1 — Docs-only)
- `docs/ARCHITECTURE.md` — canonical AAA→CKS mapping, contributors-first, file-path-heavy
- `docs/AAA-GLOSSARY.md` — CKS-specific definitions of all 7 applicable patterns
- Update `CLAUDE.md` — add AAA vocabulary to Architecture Pattern section (must stay ≤150 lines)
- Update `README.md` — add Architecture section using "Agentic Orchestration Architecture" with link

### Out (defer to future phases)
- Renaming or moving existing files/agents
- `aaa_role:` frontmatter on 119 agent/command files
- DOT diagram (visual rendering)
- Implementing GraphRAG or Service Mesh
- Changing any runtime behavior

---

## 4. API Surface Map

**No API surface changes.** This is a documentation-only feature. No commands, agents, hooks, or tools are added, modified, or removed behaviorally.

Files modified:
- `CLAUDE.md` (architecture section update)
- `README.md` (add Architecture section)

Files created:
- `docs/ARCHITECTURE.md`
- `docs/AAA-GLOSSARY.md`

---

## 5. Acceptance Criteria

**Story 1 (Contributor):**
- [ ] `docs/ARCHITECTURE.md` exists with all 7 applicable AAA patterns listed
- [ ] Each pattern includes: CKS-specific definition, file path(s), and example
- [ ] Meta-Controller lists all 3 implementations (prd-orchestrator, sprint-runner, kickstart-orchestrator)

**Story 2 (Evaluator):**
- [ ] `README.md` includes "Agentic Orchestration Architecture" phrase with link to ARCHITECTURE.md
- [ ] AAA terminology is consistent across CLAUDE.md, README.md, and ARCHITECTURE.md (no contradictions)

**Story 3 (New User):**
- [ ] `docs/AAA-GLOSSARY.md` has one-paragraph CKS-specific definitions for all 7 applicable patterns
- [ ] Each entry links to a concrete CKS file as example
- [ ] GraphRAG and Service Mesh explicitly listed as "Not Applicable" with rationale

---

## 6. Constraints & Negative Cases

- MUST NOT rename or move existing files (breaks plugin installation paths)
- MUST NOT modify YAML frontmatter on existing agents/commands
- MUST NOT exceed CLAUDE.md 150-line limit (rule: `.claude/rules/docs.md`)
- MUST NOT introduce vocabulary contradicting existing CKS terms (don't replace "agent" with "actor")
- MUST NOT pick a single Meta-Controller as canonical — all 3 must be listed with their scope
- MUST explicitly address GraphRAG and Service Mesh as N/A
- Vocabulary defined as CKS interpretation (not tied to external spec)

---

## 7. Test Plan

**Unit:** N/A (documentation feature)

**Integration (manual):**
- Markdown lint passes on all new/modified `.md` files
- All file path references in ARCHITECTURE.md and AAA-GLOSSARY.md resolve to real files
- `wc -l CLAUDE.md` ≤ 150 lines

**E2E:**
- Contributor walkthrough: pick a random agent → find its AAA role in ARCHITECTURE.md in < 30 seconds
- README → ARCHITECTURE.md → agent file link chain works end-to-end

---

## 8. UAT Scenarios

**Happy path:** New contributor opens README.md → clicks Architecture link → reaches ARCHITECTURE.md → sees 7 patterns → clicks through to a real agent file.

**Edge case (GraphRAG):** Reader searches glossary for GraphRAG → finds explicit "Not Applicable — local CLI plugin has no graph database" entry.

**Edge case (multiple Meta-Controllers):** Reader looks up Meta-Controller → sees all three listed: prd-orchestrator (PRD lifecycle), sprint-runner (sprint execution), kickstart-orchestrator (kickstart flow).

---

## 9. Definition of Done

- [ ] `docs/ARCHITECTURE.md` written and reviewed
- [ ] `docs/AAA-GLOSSARY.md` written and reviewed
- [ ] `CLAUDE.md` updated, still ≤ 150 lines
- [ ] `README.md` updated with Architecture section
- [ ] All cross-references resolve (no dead links)
- [ ] Markdown lint passes
- [ ] PR created with summary table of AAA→CKS mappings
- [ ] Code review approved

---

## 10. Success Metrics / KPIs

- **Onboarding:** New contributor locates the right component for a feature in < 15 minutes
- **Adoption:** ARCHITECTURE.md referenced from at least 3 other docs/agents within 30 days
- **Positioning:** At least one external reference to CKS as "Agentic Orchestration Architecture" within 90 days

---

## 11. Cross-Project Dependencies

None. Single-project plugin. No sub-projects. Vocabulary is internal-only with no external spec dependency.

---

## AAA → CKS Mapping (Reference)

| AAA Pattern | CKS Component | Key Files |
|---|---|---|
| Meta-Controller | Orchestrator agents | `agents/prd-orchestrator.md`, `agents/sprint-runner.md`, `agents/kickstart-orchestrator.md` |
| Control Plane | Commands + hooks | `commands/*.md` (64 files), `hooks/hooks.json` |
| Multi-Agent | Specialist agents | `agents/*.md` (55 agents) |
| Blackboard | `.prd/` shared state | `.prd/PRD-STATE.md`, `.prd/phases/{NN}-*/` |
| State Machine | 5-phase lifecycle + DOT graphs | `pipelines/sprint.dot`, `pipelines/assess.dot`, `skills/prd/SKILL.md` |
| Event Bus | Hooks system | `hooks/hooks.json` (5 event types), `hooks/handlers/` |
| Reflexive Agent | Verification agents | `agents/prd-verifier.md`, `agents/reviewer.md`, `agents/sprint-reviewer.md` |
| GraphRAG | **Not Applicable** | Local CLI plugin — no graph database |
| Service Mesh | **Not Applicable** | Local CLI plugin — no distributed services |
