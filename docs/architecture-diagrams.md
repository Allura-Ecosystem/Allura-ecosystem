# Architecture diagrams

These diagrams expand on the [memory lifecycle](../README.md#how-it-works). For the current implementation, the [developer code map](https://github.com/Allura-Ecosystem/Allura_Memory/blob/main/DEVELOPMENT.md#follow-a-change-through-the-code) traces capture, review, and retrieval to their source files.

## Framework and tools

![PostgreSQL memory, workflow controls, MCP tools, and evaluation in the Allura framework](images/framework-and-harness.png)

## Evidence and reviewed knowledge

![The storage model separates recorded activity from reviewed knowledge and preserves its sources](images/persistent-agent-memory.png)

## Request flow

![An agent request moves from intent through workflow and tool calls to a response](images/agent-runtime-request-flow.png)

## Evidence behind an answer

![An answer links to its source evidence, approved memory, and review decision](images/an-answer-can-show-its-work.png)

## Revision history

![A correction supersedes an earlier version while preserving the record of what changed](images/memory-keeps-its-history.png)

## Governance controls

![Policy checks, human approval, and audit evidence around a governed workflow](images/enterprise-governance-safety.png)
