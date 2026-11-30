# Hey! I'm Amir 👋
**Software & systems engineer building LLM applications you can trust.** Vancouver, BC.

For five years I've built and tested control systems where mistakes are expensive: robotic aseptic filling lines in pharma and avionics in aerospace. Now I bring the same habits to AI: measure everything, cite your sources, and design for the failure case.

## What I'm working on

- **Retrieval that knows what it doesn't know.** Q&A over a team's docs that cites its sources and says "not found" instead of guessing.
- **Evals, not vibes.** Every retrieval change is scored against a test set before I keep it.
- **Where AI coding agents fail.** I design benchmark tasks for coding agents on real open-source codebases. The same failures keep coming back: tests reported as passing that never ran, working code broken while fixing a bug, and related code missed in other files.
- **Tools for agents.** MCP servers that let assistants like GitHub Copilot search a team's own docs.

## Featured project

### [Team Knowledge Assistant](https://github.com/amir-gorgy/team-knowledge-assistant)

Ask questions about your team's docs and get cited answers, or an honest "not found".

- Hybrid search (pgvector + Postgres full-text, merged with reciprocal rank fusion), then cross-encoder reranking
- Eval harness with retrieval metrics and a citation check: reranked hybrid search finds the right source 20% more often than vector search alone
- MCP server for GitHub Copilot, including a tool that maps a commit diff to the docs it affects

`Python` `FastAPI` `PostgreSQL/pgvector` `Docker` `MCP` `pytest`

**Next up:** a support-ticket agent that triages issues, searches docs and past tickets, drafts replies, and asks a human before anything customer-facing, with evals on real GitHub issues.

## Toolbox

Python · TypeScript · SQL · C++ · FastAPI · PostgreSQL/pgvector · Docker · Git · Linux · LLM APIs · MCP

## Background

- **Lead Controls Systems Engineer** in pharmaceutical robotics: control software, machine vision, verification and validation
- **Avionics Engineer (co-op)** at Cascade Aerospace
- **BASc Electrical & Computer Engineering**, University of British Columbia

## Let's talk

Building with RAG, evals or agents? I'd love to compare notes: [amir.gorgy@alumni.ubc.ca](mailto:amir.gorgy@alumni.ubc.ca)

When I'm away from the keyboard, I'm usually on the mats training Brazilian jiu-jitsu or under a barbell.
