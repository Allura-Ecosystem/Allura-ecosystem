<p align="center">
  <img src="docs/images/allura-wordmark.png" alt="Allura" width="190" />
</p>

<h1 align="center">Memory That Shows Its Work</h1>

**Allura gives AI assistants a shared memory of what your team has approved.**

A support team changes its return window from 14 days to 30. The next day, a customer asks, “How long do I have to send this back?” In a fresh chat, an assistant with access can find the approved 30-day policy even though the customer used different words. A teammate looking into an older case can still see when the 14-day policy was replaced and why.

[Watch the 60-second walkthrough](docs/return-policy-walkthrough.md) · [Review Sabir’s work](#engineering-work-you-can-inspect) · [Explore the code](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/DEVELOPMENT.md#follow-a-change-through-the-code) · [Run from source](docs/developer-setup.md)

**Available for source evaluation.** Build Allura Memory and its client from a checkout. See the product README for release status and reuse terms. [Product status](https://github.com/Allura-Ecosystem/Allura_Memory#project-status) · [Verified product CI](https://github.com/Allura-Ecosystem/Allura_Memory/actions/runs/50664909302) · [Reuse terms](https://github.com/Allura-Ecosystem/Allura_Memory#license)

## Engineering work you can inspect

**Sabir Asheed · Backend engineering and AI infrastructure.** A legacy memory export needed to return only the records a caller could access in a particular workspace. Sabir authored the merged repair bundle, which preserves the patch alongside PostgreSQL regression tests. The PR records 73 passing Vitest tests and nine passing Python verification tests. [Read the change and its verification](https://github.com/Allura-Ecosystem/Allura_Memory/pull/185/files) · [Read the PR summary](https://github.com/Allura-Ecosystem/Allura_Memory/pull/185)

![Allura review queue showing a proposed 30-day return window, its source note, and the reviewer’s reason for approval](https://raw.githubusercontent.com/Allura-Ecosystem/Allura_Memory/17f07a13470b388e1e6aa99dac795ef95e4e6fe7/public/readme/dashboard-review.png)

*The Allura dashboard uses fictional support data here. A reviewer can compare the proposed return window with the original note before approving the change.*

To inspect Sabir’s export repair, start with the [implementation patch](https://github.com/Allura-Ecosystem/Allura_Memory/blob/f3207655515c601c1e8822f7bdf583d126182825/docs/operations/legacy-runtime-export-repair/memory-export-repair.patch), then read the [PostgreSQL regression tests](https://github.com/Allura-Ecosystem/Allura_Memory/blob/f3207655515c601c1e8822f7bdf583d126182825/docs/operations/legacy-runtime-export-repair/tests/scoped-export.pglite.test.ts) that verify records from another workspace stay out of the export.

| Explore the system | What to look for |
| --- | --- |
| [Review decisions under failure](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/tests/decision-atomic.test.ts) | Two reviewers act on the same proposal, or an approval response gets lost. The tests check that the decision takes effect once. |
| [A plugin from source to distribution](https://github.com/Allura-Ecosystem/allura-plugins/pull/12) | The Sakura Marginalia catalog change pins the source revision and records installation checks for Claude Code and Codex. |
| [Return-policy walkthrough](docs/return-policy-walkthrough.md) | See independent approval, a differently worded search, and the superseded version in the Memory Map. |

## How it works

**See what applies now and how it changed.** When a reviewer approves a correction, Allura records a new version and links it to the version it replaces. Everyday search presents the current approved version within the caller’s workspace. An authorized history lookup can still follow the older version back to its source and review.

**Find the policy even when the wording changes.** In hybrid search, keyword matches help with terms like “return window,” while semantic matches can help with questions like “When do I have to send it back?” Combining those signals makes it easier to find the approved policy across conversations.

The version history forms a **temporal knowledge graph**. Immutable supersession edges show which version replaced which, and the default search filters to current versions before ranking. In hybrid mode, Allura uses **reciprocal rank fusion** to combine PostgreSQL full-text rankings with cosine similarity over normalized, 384-dimensional embeddings. [Versioning rules](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/migrations/006-corrections.sql) · [Search implementation](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/src/retrieval-index.ts) · [Retrieval tests](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/foundation/tests/retrieval.test.ts)

![Memory lifecycle from source capture through proposal, human review, approval, scoped retrieval, and revision](docs/images/infographic-governed-memory-lifecycle-digital-v1.png)

[Architecture diagrams](docs/architecture-diagrams.md) · [Human review in detail](docs/images/people-review-important-changes.png)

## Security and governance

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

## Support

Use [Allura Memory issues](https://github.com/Allura-Ecosystem/Allura_Memory/issues) for public setup questions and bug reports. Follow the [organization security policy](https://github.com/Allura-Ecosystem/.github/blob/main/SECURITY.md) to report vulnerabilities privately.

## License

The Allura Memory source tree has no root license file. Its README directs anyone seeking reuse or redistribution terms to the project owner. Check each ecosystem repository for its applicable terms. [Allura Memory license statement](https://github.com/Allura-Ecosystem/Allura_Memory#license)

<p align="center">
  <em>Memory is the foundation. Intelligence is the outcome.</em>
</p>
