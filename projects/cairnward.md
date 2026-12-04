---
layout: default
title: Cairnward
permalink: /projects/cairnward/
description: >-
  Cairnward is a local privacy and security gateway for AI agents and chat apps. It enforces
  your policy on every model call, tool call and network connection, and keeps a tamper-evident
  audit log.
---

# Cairnward

<p class="lede">A local privacy and security gateway for AI agents and chat apps, for one person on one machine.</p>

<p class="meta">Sole author · Python, Rust, SQLCipher, MCP · Apache-2.0 · v0.1.0 (early)</p>
<p class="meta disclosure">I designed it and directed the work; Claude wrote much of the code.</p>

<p class="actions">
  <a class="button" href="https://github.com/c23075/cairnward">Code on GitHub</a>
</p>

## The problem

AI tools that run on your own computer rarely show what they did, or control what leaves the
machine. A coding agent can read files, call tools and reach the internet with no record and no
limits.

## What Cairnward does

Cairnward sits between your chat apps, coding agents and models. It checks every model call,
tool call and outbound connection against a policy you control. It records them in a
tamper-evident log. It also runs agents in a sandbox whose only route to the network goes
through Cairnward.

<figure class="diagram" markdown="0">{% include diagrams/cairnward-architecture.svg %}</figure>

- **One local endpoint.** An OpenAI-compatible gateway for models and an MCP proxy for tools,
  with a separate API key for each client.
- **Isolation enforced by the operating system.** Agents run in a sandbox with no network of
  their own. Their only way out is an egress proxy that applies your allow-list.
- **Tamper-evident audit log.** A hash-chained record of every action, written before the action
  happens. It stores digests of prompts, not the text. An independent verifier written in Rust
  can re-check an export.
- **Your own copy of conversations.** A searchable, encrypted vault of every chat, whichever app
  you used. Deleting a conversation's key erases it.
- **Approvals outside the model.** Risky actions wait for your answer, and a model can't approve
  its own. Changed MCP tools are detected and disabled.
- **Reviewable agent runs.** The project is snapshotted before and after each agent run, so you
  can see or undo what the agent changed.
- **Built for CPU-only machines.** Limits and wait-time estimates come from benchmarks on a
  desktop with no GPU.

Every protection can be switched off, and switching one off is shown and logged.

## Results so far

Measured on a desktop with an AMD Ryzen 3 3200G, 29 GB of RAM and no GPU:

| Check | Result |
|---|---|
| A coding agent (Aider) fixing a failing test through Cairnward | Passed 3 of 3, in 3 to 7 minutes |
| Extra delay added by the gateway | 7 ms with protections off; 105 ms with the strictest settings and sandboxing |
| Memory and start-up time | 122 MB; starts in about 2.8 s |

## Status and limits

This is the first release (v0.1.0) and isn't ready to rely on yet.

- It has been tested on one Linux machine. On Windows it is meant to run in WSL2, which hasn't
  been tried on a real machine yet.
- Much of the code was written by Claude. It has not had an independent security review.
- Some parts have only been tested against stand-ins, not the real services: remote backups,
  hosted model providers and remote MCP servers.

The [README](https://github.com/c23075/cairnward#readme) has the full details, and the
[threat model](https://github.com/c23075/cairnward/blob/main/docs/threat-model.md) explains what
it does and doesn't protect against.

<p class="no-print"><a href="{{ '/projects/' | relative_url }}">← All projects</a></p>
