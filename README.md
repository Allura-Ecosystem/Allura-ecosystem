<p align="center">
  <img src="docs/images/allura-wordmark.png" alt="Allura" width="190" />
</p>

<h1 align="center">Memory That Shows Its Work</h1>

<p align="center">
  <strong>A governed memory ecosystem for AI agents.</strong><br/>
  Capture activity, govern durable knowledge, and return scoped context with inspectable provenance.
</p>

---

[Install Docker and set up Allura for development](docs/developer-setup.md) · [Follow a change through the code](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/DEVELOPMENT.md#follow-a-change-through-the-code)

## Engineering work you can inspect

**Sabir Asheed · Backend engineering and AI infrastructure.** A legacy memory export needed to return only the records a caller could access in a particular workspace. Sabir authored the merged repair bundle, which preserves the patch alongside PostgreSQL regression tests. The PR records 73 passing Vitest tests and nine passing Python verification tests. [Read the change and its verification](https://github.com/Allura-Ecosystem/Allura_Memory/pull/185/files) · [Read the PR summary](https://github.com/Allura-Ecosystem/Allura_Memory/pull/185)

![Allura review queue showing a proposed 30-day return window, its source note, and the reviewer’s reason for approval](https://raw.githubusercontent.com/Allura-Ecosystem/Allura_Memory/17f07a13470b388e1e6aa99dac795ef95e4e6fe7/public/readme/dashboard-review.png)

*The Allura dashboard uses fictional support data here. A reviewer can compare the proposed return window with the original note before approving the change.*

To inspect Sabir’s export repair, start with the [implementation patch](https://github.com/Allura-Ecosystem/Allura_Memory/blob/f3207655515c601c1e8822f7bdf583d126182825/docs/operations/legacy-runtime-export-repair/memory-export-repair.patch), then read the [PostgreSQL regression tests](https://github.com/Allura-Ecosystem/Allura_Memory/blob/f3207655515c601c1e8822f7bdf583d126182825/docs/operations/legacy-runtime-export-repair/tests/scoped-export.pglite.test.ts) that verify records from another workspace stay out of the export.

| Explore the system | What to look for |
| --- | --- |
| [Review decisions under failure](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/tests/decision-atomic.test.ts) | Two reviewers act on the same proposal, or an approval response gets lost. The tests check that the decision takes effect once. |
| [A plugin from source to distribution](https://github.com/Allura-Ecosystem/allura-plugins/pull/12) | The Sakura Marginalia catalog change pins the source revision and records installation checks for Claude Code and Codex. |
| [Product walkthrough](https://github.com/Allura-Ecosystem/Allura_Memory#how-it-works) | Follow a team's return policy from a source note through human review to a workspace-scoped answer. |

## What Allura is

Allura is the ecosystem built around **one PostgreSQL engine holding governed memory** for AI agents. Its center is **Allura Memory**, a self-hosted, MCP-native memory and governance service. Around it are workflow plugins and runtime coordination protocols that follow the same evidence-first operating contract:

> **Logs are not knowledge. Knowledge is earned, versioned, scoped, and approved.**

### The three promises

| Promise | What it means |
|---|---|
| **Memory** | Agents retrieve useful context across sessions without treating every old trace as truth. |
| **Connection** | Claude, Codex, and specialist workflows coordinate through governed interfaces. |
| **Clarity** | Canonical memory retains tenant scope, lifecycle state, provenance, and version lineage. |

---

## How it works

### 1. One system, five pillars

<p align="center">
  <a href="docs/images/framework-and-harness.png"><img src="docs/images/framework-and-harness.png" alt="Allura Agentic AI Framework & Harness: governed memory, controlled workflows, MCP tools, evidence, evaluation, and repeatability around a PostgreSQL foundation" width="900" /></a>
</p>

Allura is built around one PostgreSQL engine holding **governed memory** (evidence + semantic knowledge), **controlled workflows** (clear intent, guardrails, safe execution), **MCP tools** (integration with Claude, Codex, specialist runtimes), **evidence + evaluation** (traceable sources and repeatability), and **persistent context** (curated memory that evolves while preserving relationships).

---

### 2. The core: one database, two logical layers

<p align="center">
  <a href="docs/images/persistent-agent-memory.png"><img src="docs/images/persistent-agent-memory.png" alt="Persistent agent memory architecture: one PostgreSQL engine with episodic evidence and canonical graph tables, governed retrieval, persistent context, and tenant-aware controls" width="900" /></a>
</p>

Inside one PostgreSQL engine live two distinct layers: **episodic evidence** (raw interactions, observations, and events stored as verifiable records) and **canonical graph tables** (entities, relationships, and facts structured for semantic understanding). Conversations and events flow in → trusted context flows out, with governed access and tenant-aware controls.

---

### 3. Every request follows a controlled path

<p align="center">
  <a href="docs/images/agent-runtime-request-flow.png"><img src="docs/images/agent-runtime-request-flow.png" alt="One request through the Allura agent runtime: from request through intent, workflow, tools+memory, response, to connected result, wrapped in policy and checkpoints" width="900" /></a>
</p>

Understand **intent** → orchestrate **workflow** → use **tools and memory** → deliver evidence-backed **response** → return **connected result**. All governed by policy checkpoints and designed to be repeatable. Quality checks happen at every step.

---

### 4. Answers ground in evidence

<p align="center">
  <a href="docs/images/an-answer-can-show-its-work.png"><img src="docs/images/an-answer-can-show-its-work.png" alt="An answer can show its work: the response is grounded and ready to use, linked to source evidence, approved memory, and decision record" width="900" /></a>
</p>

An approved memory links a claim to its source and review decision. A reader can trace who reviewed the claim and which version they are using.

---

### 5. Humans approve before truth is written

<p align="center">
  <a href="docs/images/people-review-important-changes.png"><img src="docs/images/people-review-important-changes.png" alt="People review important changes: canonical memory requires accountable approval. Proposal → policy check → human review → approved and queued" width="900" /></a>
</p>

Before something becomes canonical truth in Allura's memory, a human reviews it. **Proposal** → **policy check** → **human review** → **approved and queued**. This HITL gate ensures durable knowledge is not written autonomously.

---

### 6. Corrections preserve earlier versions

<p align="center">
  <a href="docs/images/memory-keeps-its-history.png"><img src="docs/images/memory-keeps-its-history.png" alt="Memory keeps its history: new versions supersede old ones without erasing evidence. Version 1 supersedes to Version 2 supersedes to Version 3, built on verified history" width="900" /></a>
</p>

Memory doesn't rewrite itself. New versions **supersede** old ones — the old stays visible and traceable. **Version 1** is preserved, **version 2** records what changed and why, **version 3** is current but built on verified history. Append-only evidence and immutable versioning mean every update is auditable.

---

## Security and governance

<p align="center">
  <a href="docs/images/enterprise-governance-safety.png"><img src="docs/images/enterprise-governance-safety.png" alt="Enterprise governance and safety architecture: policy hooks, human approval, and append-only audit evidence surrounding the agent workflow, leading to queued or authorized materialization" width="900" /></a>
</p>

Workspaces control who can capture, review, and retrieve records. In the rebuild, a different authorized person reviews a proposed change before it becomes approved knowledge. The access tests cover invitations, grants, and changes of administrator. [Workspace access tests](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/tests/access.test.ts)

The public product README lists the remaining hosted setup, real-user, accessibility, and operational recovery checks. [Current project status](https://github.com/Allura-Ecosystem/Allura_Memory#project-status)

---

## Ecosystem

Allura is organized as independent public repositories with explicit source and distribution boundaries.

| Repository | Responsibility | Authority |
|---|---|---|
| [Allura_Memory](https://github.com/Allura-Ecosystem/Allura_Memory) | Governed memory and control plane: MCP/API, PostgreSQL schema and graph tables, RuVector adapter, curator, policy, audit | Canonical memory implementation |
| [allura-team-ram](https://github.com/Allura-Ecosystem/allura-team-ram) | Standalone Team RAM software-delivery harness for OpenCode, Claude Code, and Codex | Canonical Team RAM source |
| [team-durham](https://github.com/Allura-Ecosystem/team-durham) | Brand-production system with 12 canonical roles plus the `openagent` compatibility fallback | Canonical Team Durham source |
| [mortagate](https://github.com/Allura-Ecosystem/mortagate) | Human-supervised mortgage evidence review for Microsoft Copilot Cowork | Canonical Mortgate product source |
| [allura-plugins](https://github.com/Allura-Ecosystem/allura-plugins) | Distribution catalog, runtime manifests, model policy, and release validation | Pinned generated exports are downstream |
| [bumblebee](https://github.com/Allura-Ecosystem/bumblebee) | Sakura Marginalia supply-chain evidence review | Canonical plugin source |
| [.github](https://github.com/Allura-Ecosystem/.github) | Organization profile and community metadata | Maps the public repository surfaces |
| [Allura-ecosystem](https://github.com/Allura-Ecosystem/Allura-ecosystem) | Organization map, shared doctrine, topology, and navigation | This public index |

---

## Quick start

Start on Ubuntu 24.04 with Git, Bun 1.3.14, and Node.js 24.19.0. Docker runs the disposable PostgreSQL integration database. The setup guide includes the Docker installation, Linux client dependencies, browser and model preparation, and the commands for running the checks. [Developer setup](docs/developer-setup.md)

To try the dashboard with your own team, build the core package and connect it to a dedicated database and your authorized identity configuration. [Run an isolated instance](docs/developer-setup.md#run-an-isolated-instance)

For Claude Code, Codex, or Hermes plugin installation, select your runtime in the [plugin catalog](https://github.com/Allura-Ecosystem/allura-plugins).

---

## Documentation

| Need | Resource |
|---|---|
| Full ecosystem inventory | [ECOSYSTEM.md](ECOSYSTEM.md) |
| Brain setup and MCP API | [Allura_Memory README](https://github.com/Allura-Ecosystem/Allura_Memory) |
| Current implementation and code map | [Development guide](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/DEVELOPMENT.md) |
| Earlier architecture and design decisions | [Allura Blueprint](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/docs/allura/BLUEPRINT.md) |
| Decisions and risks | [Risks and Decisions](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/docs/allura/RISKS-AND-DECISIONS.md) |
| Plugin catalog | [allura-plugins](https://github.com/Allura-Ecosystem/allura-plugins) |

---

## Brand system

The README visuals use the canonical Allura system: **Deep Navy `#1A2B4A`** for trust and structure, **Coral `#E85A3C`** for human decision points, **Trust Green `#4CAF50`** for approved flow, **Clarity Blue `#5B8DB8`** for calm information, and **Pure White `#F5F5F5`** canvas.

---

## License

Allura repositories publish their own license terms. Check the target repository before redistributing code or assets.

<p align="center">
  <em>Memory is the foundation. Intelligence is the outcome.</em>
</p>
