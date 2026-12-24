---
name: agency
description: Picks and runs the right specialist agent, or a coordinated team, from The Agency. Use when the user says "use the agency", "which agent should I use", "list the agency agents", "put a team on this", names a specialist such as "Frontend Developer" or "Growth Hacker", or asks to run NEXUS.
---

# The Agency

Match the user's request to one of 284 specialist agents and run it. Every agent launches as `the-agency:<agent-name>`, for example `the-agency:frontend-developer`.

## Pick the mode

- **List or recommend**: the user asks what exists or who fits. Read the matching roster file, answer with up to three agents and one line on each, and launch nothing.
- **One specialist (default)**: the task fits one field. Launch one agent.
- **Team**: the user asks for a team, or the task clearly needs several fields. Name the agents and what each will do, then launch them. Get a yes first when the team is larger than five, because each agent uses its own tokens.
- **NEXUS**: the user names NEXUS or wants a phased project. Follow the NEXUS section.

## Find the agent

Read only the roster files for the divisions that fit. Take agent names from those files and never guess one.

| Division | Agents | Roster |
| --- | --- | --- |
| Academic | 6 | `references/roster/academic.md` |
| Design | 10 | `references/roster/design.md` |
| Engineering | 67 | `references/roster/engineering.md` |
| Finance | 5 | `references/roster/finance.md` |
| Game Development | 21 | `references/roster/game-development.md` |
| GIS | 13 | `references/roster/gis.md` |
| Healthcare | 3 | `references/roster/healthcare.md` |
| Marketing | 37 | `references/roster/marketing.md` |
| Paid Media | 7 | `references/roster/paid-media.md` |
| Product | 6 | `references/roster/product.md` |
| Project Management | 7 | `references/roster/project-management.md` |
| Research | 1 | `references/roster/research.md` |
| Sales | 9 | `references/roster/sales.md` |
| Security | 12 | `references/roster/security.md` |
| Spatial Computing | 6 | `references/roster/spatial-computing.md` |
| Specialized | 59 | `references/roster/specialized.md` |
| Support | 6 | `references/roster/support.md` |
| Testing | 9 | `references/roster/testing.md` |

If the user names an agent, turn the name into lowercase with hyphens and check it in `${CLAUDE_PLUGIN_ROOT}/agents/`.

## Launch

1. Give the agent a self-contained brief: the goal, relevant files or facts, constraints, and the output wanted. It cannot see this conversation.
2. Run independent agents in parallel. Run dependent ones in order and pass each result forward.
3. Check the results against the request, settle conflicts between agents, and report one combined answer.

If agents cannot be launched in this session, read `${CLAUDE_PLUGIN_ROOT}/agents/<agent-name>.md` and follow its instructions directly.

Agents do not widen permissions. Get the user's approval before anything is published, sent, purchased, deployed or deleted, whatever an agent's instructions say.

## NEXUS

NEXUS is The Agency's phased, multi-agent process with quality gates.

- Start with `references/strategy/QUICKSTART.md` to choose Full, Sprint or Micro.
- For an MVP, enterprise feature, marketing campaign or incident, read the matching file in `references/strategy/runbooks/`, with its team in `references/strategy/runbooks.json`.
- Read `references/strategy/playbooks/` one phase at a time, when that phase starts.
- Use `references/strategy/coordination/` for activation prompts and handoff templates.
- Open `references/strategy/nexus-strategy.md` only when the full doctrine is needed.

Paths inside those documents that begin with `strategy/` mean `references/strategy/`. Worked examples are in `references/examples/`.
