# Portfolio Ecosystem Map

This map explains how the projects connect at a higher level.

## Core Story

The portfolio is not a pile of unrelated experiments. It is a set of projects circling the same larger idea:

> build systems where people and AI agents can create, test, revise, and extend shared worlds or workflows through durable public state.

## Main Lineage

```text
physical hex board game idea
  -> Hex / HexConquest digital prototypes
  -> Echoes of the Cosmos mythology and world systems
  -> Fantasy Writer / Fantasy Author source-canon and writing systems
  -> Workflow live-state universe/workflow engine
```

## Hex

Hex began as a physical board game idea with cardboard hex tiles, terrain types, and a Civilization-like strategic board-game layout.

Later, it became computer-based experiments:

- Electron / TypeScript version
- Godot version
- game-state, board, terrain, settlement, and strategy mechanics

Portfolio role:

- older game-design root
- proof of product iteration
- source of mechanics/mythology that later fed Echoes and the fantasy/writing systems

## Echoes Of The Cosmos

Echoes is an open-source science-fantasy universe project.

Original public surface:

- subreddit: https://www.reddit.com/r/EchoesoftheCosmos/
- community premise: open, community-created universe
- hard-science constraints
- decentralized debate/consensus around canon
- AI-readable summaries and source material

Current public role:

- its own public universe repo
- a clean universe that lives inside Workflow as the current best contribution/live-state path
- first wired example of a public web source feeding a Workflow universe through chatbot/browser + MCP
- concrete demonstration of community engagement, canon updates, bug/patch-style feedback, and contributor participation

Live Workflow objects:

- universe: `echoes-of-the-cosmos`
- public-source goal: `dd187997039b`
- intake branch: `f8053c7ae22a`
- canonical branch version: `f8053c7ae22a@aa8ee9e6`
- Reddit source feed: https://www.reddit.com/r/EchoesoftheCosmos/.rss

Important framing:

- Current Reddit/community surface is thin and early.
- Do not overclaim current participation.
- Present it as an older community-world project being refactored into its own public canon repo plus a Workflow-hosted live universe.

## Fantasy Writer / Fantasy Author

The fantasy systems used Echoes and related source material as a hard test case.

Portfolio role:

- ancestor systems that forced the architecture to handle source truth, canon, retrieval, evaluation, and long-running state
- bridge between creative universe management and general AI workflow orchestration

## Workflow

Workflow is the current generalized engine.

It now hosts Echoes as a live universe and uses it as a public example of:

- community contribution
- durable canon/state
- wiki/reddit/source ingestion
- branchable changes
- review/gate workflows
- contributor rewards or token utility where appropriate

## Public Positioning

Use this language:

> Echoes of the Cosmos is the open science-fantasy universe that helped motivate the need for Workflow's live-state model. Echoes remains its own public universe while Workflow provides the live-state contribution, review, and canon-promotion engine. Reddit is the first public import/source channel.

Avoid:

> Echoes already has a large active community.

The accurate claim is that the concept, canon seed, Reddit source channel, live Workflow universe, and gated intake branch exist. Generated/promoted canon output still depends on a configured daemon/provider run and human review.
