# team-retro

> Optional post-ship retrospective. PM-triggered, not automatic. Most valuable after complex features, gate failures, or unexpected delays.

## Usage
```
/team-retro [feature or context name]
```

## Agents Spawned
Coordinator + all agents that participated in the completed workflow

## When to Use (PM decides)
- After a schema-change build
- After a spike that led to a build
- After a feature with multiple gate failures or challenge rounds
- After a hotfix (especially `--severity critical`)
- When client requests a process review
- **NOT** mandatory after every feature — use judgment

## Workflow

### Phase 1: Collect
```
Coordinator prompts EVERY agent that participated:
  - What worked well in this workflow?
  - What was slow, unclear, or caused rework?
  - What tooling or process change would help?

Silence-is-not-consent applies — every agent MUST respond.
Coordinator prompts non-responders once.
```

### Phase 2: Synthesize
```
PM (main conversation) synthesizes agent input into a structured summary:
  - What went well (keep doing)
  - What went wrong (stop doing)
  - What to try next time (start doing)
  - Process metrics: number of gate failures, challenge rounds, rework cycles
  - Tech debt items surfaced (if any — reference spec/proposals/DEBT-NNN-*.md)
```

### Phase 3: Present & Decide
```
PM presents summary to client.
Client reviews and decides:
  - Action items to implement (process changes, workflow updates)
  - Tech debt items to promote to /team-refactor
  - Items to defer or dismiss

Action items saved to memory for future conversations.
```

## Output Artifact
```
No persistent file — action items go to PM memory.
Tech debt items already tracked in spec/proposals/DEBT-NNN-*.md.
```

## Rules

- Coordinator collects, PM synthesizes, client decides — roles are clear
- Coordinator does NOT interpret or editorialize agent input
- Agents provide honest input — no rubber-stamping "everything was fine"
- Retro does NOT re-litigate Design Review decisions — focus on process, not product
- Retro MAY create new `spec/proposals/DEBT-NNN-{description}.md` items if systemic tech debt is identified that was not logged during Build or Code Review
- Action items that change workflows require updating skill/agent definitions
- PM saves actionable feedback to memory for future workflow improvements
