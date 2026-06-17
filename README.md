# model-checking

An [Agent Skill](https://docs.claude.com) for **formal model checking** — a
reusable instruction package that teaches Claude (and other compatible agents)
an expert workflow for verifying concurrent, reactive, and distributed systems.

The skill walks through the full loop: extracting a finite **state machine** from
a system, formalizing **safety and liveness properties**, choosing a checker,
encoding the model, and interpreting **counterexamples** — with reference guides
on temporal logic, the major tools, and taming state-space explosion.

The skill format is an open standard and works with Claude (claude.ai, Claude
Code, the API) as well as other agents that support it (Codex, Cursor, Gemini
CLI, and more).

> This skill contains **only Markdown instructions — no executable code**, so it
> cannot run anything in your environment. It is safe to read and use as guidance.

## What it covers

- **Extracting the state machine** — state variables, initial states, transitions,
  and getting atomicity right (the #1 modeling mistake), plus modeling an
  adversarial environment.
- **Properties** — safety vs. liveness, invariants, LTL/CTL, and fairness.
- **Tools** — a selection guide and encoding idioms for TLA+/TLC/Apalache, SPIN,
  NuSMV, Alloy, and code-level concurrency checkers (Concuerror, Java Pathfinder,
  Loom…).
- **Counterexamples** — reading safety traces and liveness lassos, telling a
  real bug from a modeling bug, and the state-space-explosion toolkit.

## Layout

```
model-checking/
├── SKILL.md
└── references/
    ├── state-machines.md
    ├── temporal-logic.md
    ├── tools.md
    └── counterexamples.md
```

## Installing

**Claude.ai / Claude apps:** package this folder into a `.skill` file and upload
it in your skill settings.

**Claude Code:** clone the repo straight into your skills directory so the folder
*is* the skill:

```bash
git clone https://github.com/roquess/model-checking-skills ~/.claude/skills/model-checking
```

The agent discovers the skill by its `name` + `description` (frontmatter in
`SKILL.md`) and loads the full instructions only when a task matches.

## Contributing

Issues and pull requests welcome — corrections, new tool idioms, and worked
examples especially.

## License

Released under the [MIT License](./LICENSE).
