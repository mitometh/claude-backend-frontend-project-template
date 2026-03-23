# team-spike

> Timeboxed research workflow. Produces a decision document, not code. Use before `/team-build` when requirements have high uncertainty.

## Usage
```
/team-spike [research question or topic]
```

## Agents Spawned
BA, TechLead, Architect (via TechLead), Coordinator

## When to Use
- Technical uncertainty: "Can our stack handle X?"
- Domain uncertainty: "How should we model X?"
- Integration uncertainty: "How does third-party X work?"
- Architecture uncertainty: "Should we use pattern X or Y?"

## Workflow

### Phase 1: Define
```
Coordinator spawns:
  - TechLead (with Architect) → defines the research question precisely
  - BA → defines the business context and success criteria
  - Output: clear research question + scope + timebox

QUESTION GATE: Research question is specific and answerable.
```

### Phase 2: Research
```
BA + TechLead research in parallel tracks:
  - BA → domain research (business patterns, comparable solutions, domain constraints)
  - TechLead → technical research (feasibility, proof-of-concept, architecture patterns)
  - TechLead consults Architect on structural/pattern decisions

No code is shipped. Throwaway prototypes are acceptable for feasibility testing.
```

### Phase 3: Document Findings
```
  - BA + TechLead → compile findings into a structured decision document
  - Save to: spec/proposals/NNN-{topic}-spike.md
  - Document must include:
    - Research question
    - Findings (domain + technical)
    - Options with trade-offs (minimum 2 options)
    - Recommendation with rationale
    - Risk assessment
    - Estimated complexity if built (S/M/L/XL)
```

### Phase 4: Decision
```
  - PM presents findings + options to client as multi-choice:
    - A) Build (proceed to /team-build)
    - B) Defer (park for later, document why)
    - C) Reject (not viable, document why)
    - D) Spike deeper (specific aspect needs more research)

SPIKE GATE: Client decides. PM relays decision.
```

## Output Artifact
```
spec/proposals/NNN-{topic}-spike.md
```

## Rules

- Spike output feeds Discovery — it does NOT replace Discovery
- If client chooses "Build", standard `/team-build` runs from Phase 0 (Discovery)
- Spike findings are proposals, NOT locked specs
- Architect isolation maintained — only TechLead communicates with Architect
- No shipped code — throwaway prototypes only
- Findings must NOT update `architecture.md` directly (only a shipped build can do that)

## Gate Checklist

- [ ] Research question defined and scoped (TechLead + BA)
- [ ] Domain research completed (BA)
- [ ] Technical research completed (TechLead + Architect)
- [ ] Decision document saved to `spec/proposals/`
- [ ] Options presented to client with trade-offs
- [ ] Client decision recorded (build/defer/reject/spike deeper)
