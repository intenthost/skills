# Intent Host Skills

**Production-grade engineering skills built for precision, consistency, and real-world reliability.**

Intent Host Skills is a curated, extensible library of structured `SKILL.md` specifications designed to guide AI coding agents and engineering workflows with senior-level discipline, clear decision boundaries, and verifiable standards.

---

## About Intent Host Skills

Most agent prompts are ad-hoc, brief, and inconsistent across tasks and sessions. **Intent Host Skills** replaces fragile, one-off instructions with durable, domain-specific engineering playbooks.

Each skill encodes:
- **Engineering identity & scope** — the exact role, mindset, and boundaries the agent must operate within.
- **Architectural & design standards** — non-negotiable rules grounded in established production engineering practices.
- **Structured execution workflows** — step-by-step discovery, inspection, modeling, challenge, implementation, and validation phases.
- **Mandatory review & severity gates** — systematic checklists to catch critical correctness, security, concurrency, and operational risks before completion.

---

## Why We Built These Skills

- **Close the Seniority Gap:** General-purpose agents optimize for getting something working quickly; production systems demand correctness, maintainability, security, and operational resilience.
- **Eliminate Prompt Drift:** Instead of repeating architectural rules in every conversation, standards live once in version-controlled skill definitions.
- **Enforce Rigor by Default:** Critical checks—such as locking safety, data integrity, least privilege, and failure handling—become built-in defaults rather than afterthoughts.
- **Scale Across Domains:** As the library grows, every engineering domain receives the same structured depth and consistency.

---

## How These Skills Help

| Benefit | What It Changes in Practice |
| :--- | :--- |
| **Predictable Output Quality** | Agents follow a consistent methodology from requirement discovery through final review. |
| **Fewer Production Regressions** | Built-in guardrails surface concurrency hazards, unsafe migrations, and security gaps early. |
| **Clear Architectural Reasoning** | Decisions are weighed against explicit priorities (correctness over convenience, measured bottlenecks over guesswork). |
| **Faster Onboarding & Alignment** | Teams and agents share one transparent, auditable standard per engineering discipline. |
| **Portable & Composable** | Standard `SKILL.md` format with YAML frontmatter works cleanly across skill-aware agent environments. |

---

## Repository Structure

This repository is structured to grow cleanly as new skills are added:

```text
skills/
├── LICENSE
├── README.md
└── database-engineering/
    └── SKILL.md
```

Each skill lives in its own top-level directory containing a self-contained `SKILL.md` specification with metadata frontmatter (`name`, `description`) and structured engineering directives.

---

## Available Skills

### 1. `database-engineering`

> **Path:** [`database-engineering/SKILL.md`](./database-engineering/SKILL.md)  
> **Install:** `npx skills add intenthost/skills@database-engineering`

The flagship skill in Intent Host Skills. It governs the full relational database engineering lifecycle—from initial domain modeling to production operations and disaster recovery.

**Core Domains Covered (17 Parts, 40 Sections):**
- **Architecture & Modeling:** Domain boundaries, topology choices, entity relationships, cardinality, normalization, and ownership.
- **Schema, Types & Integrity:** Table/column design, data types, identifier strategies, constraints, and entity state lifecycles.
- **SQL & Performance:** Query correctness, sargability, query planning, indexing architecture, caching, and workload-driven optimization.
- **Concurrency & Connections:** Transactions, isolation levels, lock management, MVCC awareness, and connection pooling.
- **Security & Isolation:** Least-privilege roles, SQL injection defense, Row-Level Security (RLS), multi-tenancy, and sensitive data protection.
- **Evolution & Operations:** Safe zero-downtime migrations, data lifecycle/audit/JSONB/partitioning, vacuum/storage maintenance, replication, backups, observability, failure handling, testing, and documentation.

---

## Quick Install & Usage

Install via the Skills CLI (`npx skills`):

```bash
# Install all Intent Host Skills into the current project
npx skills add intenthost/skills

# Install globally across user-level agent environments
npx skills add intenthost/skills -g

# Install a specific skill directly
npx skills add intenthost/skills@database-engineering

# List available skills before installing
npx skills add intenthost/skills --list
```

Once installed, skills load automatically into supported agent environments (including Antigravity, Claude Code, Codex, Cursor, and more) whenever a task matches the skill's `description`.

---

## Design Philosophy for Future Skills

Every skill added to **Intent Host Skills** follows the same standards:

1. **Principled, Not Bloated:** Dense, actionable engineering rules without filler or toy examples.
2. **Lifecycle-Complete:** Covers design, implementation, security, testing, and production operations—not just syntax.
3. **Evidence-Driven:** Grounded in official documentation, internals, and proven senior engineering practices.
4. **Honest Validation:** Never claims checks passed unless they were actually executed and verified.

---

*Intent Host Skills — Built for engineering teams and agents that take production seriously.*
