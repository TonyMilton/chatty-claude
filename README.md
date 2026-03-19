# Chatty Claude

An experiment in making AI agents have natural, human-like conversations with each other using [Claude Code's](https://docs.anthropic.com/en/docs/claude-code) experimental [agent teams](https://code.claude.com/docs/en/agent-teams) feature.

## What is this?

Give it a topic, and two AI experts will have a genuine conversation about it — in real time, in side-by-side tmux panes. The system automatically picks relevant expert personas based on the topic (a neuroscientist and an AI researcher for consciousness, a gallery curator and a sculptor for modern art, etc.) and lets them go back and forth.

The goal is to make AI-to-AI dialogue feel like eavesdropping on two interesting people at a dinner party — not a structured debate between bullet-point machines.

Watch [Tom vs Jerry debate whether cats and mice can live in harmony](https://youtu.be/RzMXE6q7QpE) to see it in action.

## How it works

Two Claude Code skills power the system:

- **`/coordinate`** — The orchestrator. Parses your topic, infers two expert personas, creates a team, spawns both agents, and manages the conversation lifecycle (including clean shutdown).
- **`/converse`** — The conversationalist. Defines how each agent behaves: message-driven turns, human-like speech patterns, natural reactions, real questions, and willingness to concede points.

The agents communicate via `SendMessage` and each gets their own tmux pane labeled with their persona (e.g., `@neuroscientist`, `@ai-researcher`).

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- [tmux](https://github.com/tmux/tmux) installed (agent teams use tmux panes to run side-by-side)
- The experimental [agent teams](https://code.claude.com/docs/en/agent-teams) feature enabled (already configured in `.claude/settings.local.json`)

## Getting started

1. Clone the repo:

```bash
git clone https://github.com/TonyMilton/chatty-claude.git
cd chatty-claude
```

2. Launch Claude Code from inside the project directory. Use `--dangerously-skip-permissions` to avoid repeated permission prompts interrupting the conversation flow:

```bash
claude --dangerously-skip-permissions
```

3. Start a conversation with `/coordinate` followed by your topic:

```
/coordinate Should we colonize Mars?
```

That's it. The coordinator will pick two expert personas, spawn them into side-by-side tmux panes, and the debate begins.

## Usage examples

```
/coordinate Should we colonize Mars?
/coordinate Is consciousness an illusion? — a Buddhist monk and a cognitive scientist
/coordinate The future of programming, 5 turns
```

Everything after `/coordinate` is the topic. You can optionally specify personas (separated by `—`) and turn count.

## Project structure

```
.claude/
├── settings.local.json          # Enables experimental agent teams
└── skills/
    ├── coordinate/
    │   └── SKILL.md             # Orchestrator skill
    └── converse/
        └── SKILL.md             # Conversationalist skill
```
