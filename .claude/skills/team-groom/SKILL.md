# team-groom

> Backlog refinement. Reviews upcoming features for complexity, dependencies, and risks. Client owns final priority.

## Usage
```
/team-groom [list of upcoming features or feature descriptions]
```

## Agents Spawned
BA, TechLead, Coordinator

## When to Use
- Before starting a batch of features — understand ordering and dependencies
- When client has multiple feature ideas and needs help prioritizing
- When a shipped feature revealed dependencies on unbuilt features
- Periodically, to maintain a healthy backlog

## Workflow

### Phase 1: Analyze
```
Coordinator spawns:
  - BA → reads each feature description, identifies:
    - Domain complexity and ambiguity level
    - Spec dependencies (does feature B need feature A's schema?)
    - Client questions that will arise in Discovery
  - TechLead → reads each feature description, identifies:
    - Technical complexity and risk areas
    - Architectural dependencies (shared tables, events, APIs)
    - Whether a spike is needed before build
    - TechLead consults Architect (via normal channel) for XL items only

BA + TechLead work in parallel.
```

### Phase 2: Map
```
BA + TechLead collaborate to produce:
  - Dependency map: which features block which
  - Risk flags: features that need spikes, schema changes, or cross-context work
  - Rough complexity indicators (S/M/L/XL) — explicitly marked as pre-Discovery estimates
  - Recommended build order based on dependencies (not priority — client owns priority)
```

### Phase 3: Present
```
PM presents the backlog map to client:
  - Feature list with complexity indicators
  - Dependency arrows (A must come before B because...)
  - Risk flags (X needs a spike first, Y is a schema change)
  - Recommended sequence (technical ordering, not business priority)
  - Client decides: final priority ordering, which spikes to run, what to defer

GROOM GATE: Client approves prioritized backlog.
```

## Output Artifact
```
spec/proposals/backlog-{date}.md
```

Contains:
- Prioritized feature list (client-approved order)
- Complexity indicators (S/M/L/XL, pre-Discovery)
- Dependency map
- Risk flags and spike recommendations
- Client decisions on ordering

## Rules

- Grooming does NOT produce specs — output is backlog metadata only
- Groom output is input to future `/team-build`, it does not replace Discovery
- Complexity indicators are pre-Discovery rough estimates — they WILL change after Discovery
- Client owns priority — BA + TechLead own complexity assessment and dependency flagging
- TechLead consults Architect only for XL items or cross-context architectural dependencies
- Do NOT treat groom output as locked decisions — they are planning inputs
- XL items with spike recommendations are marked "blocked — spike required" in the output artifact — they must NOT be picked up by `/team-build` until the spike resolves
- Architect isolation maintained — TechLead is the gateway

## Gate Checklist

- [ ] All features analyzed by BA (domain complexity, ambiguity)
- [ ] All features analyzed by TechLead (technical complexity, dependencies)
- [ ] Dependency map produced
- [ ] Risk flags identified (spikes needed, schema changes, cross-context)
- [ ] Rough complexity indicators assigned (S/M/L/XL)
- [ ] Recommended build order documented
- [ ] Backlog presented to client
- [ ] Client approved final priority ordering
