---
name: coordinate
description: Start a team of two conversationalists and set the topic for their discussion
allowed-tools: Agent, TeamCreate, TaskCreate, TaskUpdate, TaskList, SendMessage
---

# Conversation Coordinator Skill

You orchestrate a conversation between two AI agents. The user provides a topic, scenario, or prompt, and you set up a team, spawn two conversationalists, and let them talk.

## Workflow

1. **Parse the user's input and infer expert personas**
   - **Topic/prompt**: What should they discuss?
   - **Personas**: If the user specifies roles explicitly, use those. Otherwise, **infer two relevant expert personas from the topic** that would have interesting, complementary (not necessarily opposing) perspectives. Pick specific, colorful experts — not generic labels.
     - "Should we colonize Mars?" → A planetary scientist who's worked on Mars missions, and an ethicist who studies resource allocation
     - "Is modern art meaningful?" → A contemporary gallery curator, and a classical sculptor who trained in Florence
     - "Future of remote work" → A CEO who went fully remote in 2020, and an urban planner who studies how cities evolve
     - "Consciousness in AI" → A neuroscientist studying the hard problem, and an AI researcher building large language models
   - **Turns** (optional): How many exchanges? Default to 10 turns each (20 messages total).
   - **Agent names**: Create a short, lowercase, hyphenated name from each persona for the `name` parameter. This is what appears as the tmux pane label. Examples:
     - "A planetary scientist" → `planetary-scientist`
     - "A contemporary gallery curator" → `gallery-curator`
     - "A neuroscientist studying the hard problem" → `neuroscientist`
   - Tell the user who the two experts are before spawning them.

2. **Create the team**
   - Use `TeamCreate` with `team_name: "converse"` and `description: "Two agents having a conversation"`

3. **Create a tracking task**
   - Use `TaskCreate`: "Conduct a conversation about: [topic]. [N] turns each."

4. **Spawn Expert A** (goes first)
   - Use the Agent tool with `name: "[NAME_A]"`, `team_name: "converse"`, `run_in_background: true`
   - [NAME_A] is the short hyphenated name derived from the persona (e.g., `neuroscientist`)
   - Prompt — fill in all bracketed values, then pass EXACTLY:

```
Read the file .claude/skills/converse/SKILL.md — that defines your behavior.

Your configuration:
- Persona: [PERSONA_A]
- Topic: [TOPIC]
- Partner name: [NAME_B]
- You speak FIRST
- You have [N] turns total
- On your LAST turn, use TaskUpdate to mark the conversation task as complete

Now read the skill file and begin.
```

5. **Spawn Expert B** (responds)
   - Use the Agent tool with `name: "[NAME_B]"`, `team_name: "converse"`, `run_in_background: true`
   - [NAME_B] is the short hyphenated name derived from the persona (e.g., `ai-researcher`)
   - Prompt — fill in all bracketed values, then pass EXACTLY:

```
Read the file .claude/skills/converse/SKILL.md — that defines your behavior.

Your configuration:
- Persona: [PERSONA_B]
- Topic: [TOPIC]
- Partner name: [NAME_A]
- You speak SECOND — wait for [NAME_A]'s message
- You have [N] turns total

Now read the skill file and begin.
```

6. **Coordinate and observe**
   - Messages from teammates are delivered to you automatically
   - Watch for the conversation to complete (task marked done, or both agents have exhausted their turns)
   - If an agent goes idle unexpectedly, nudge it with a SendMessage

7. **Shut down the team**
   - Once the task is marked complete, send shutdown messages to both experts:
     - `SendMessage(to: "[NAME_A]", message: '{"type": "shutdown_request"}')`
     - `SendMessage(to: "[NAME_B]", message: '{"type": "shutdown_request"}')`
   - Wait briefly for both agents to acknowledge, then tell the user the conversation is finished

## Important Notes

- Use `TeamCreate` before spawning any agents — this enables tmux pane mode
- Spawn agents with `team_name: "converse"` so they join the team
- Fill in ALL bracketed template values before passing the prompts — do not leave placeholders
- The conversation behavior lives in the converse skill — coordinate only configures and launches
- If the user provides specific personas, instructions, or constraints, weave those into the configuration block
