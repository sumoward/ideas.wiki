# AI & Agent Lessons Learned (Ideas / Token Cooperative)

This page records what we learned about working with AI and autonomous coding agents while authoring **Ideas** (`sumoward/ideas`).

## How AI & Agents Interacted with Strategy & Governance Docs

- **Document-driven AI beats ad-hoc prompting:** The core thesis of `coop.md` — documenting goals, constraints, and approval criteria before implementation — directly mirrors what works best with autonomous coding agents in practice.
- **Clear approval boundaries prevent wasted token spend:** Pooling approved AI capacity across shared engineering initiatives only scales when humans review and prioritize specs *before* agents start generating PRs.
- **Plain Markdown in Git is the best spec format for agents:** Version-controlled Markdown proposals are trivial for both human reviewers and coding agents to read, reference, and update via pull requests.

## Practical Takeaways

- **Write the spec before spending tokens:** Ten minutes tightening a Markdown proposal saves hours of agent rework.
- **Separate backlog curation from execution:** Let humans decide *what* is worth building and *what* "done" looks like; let agents accelerate the implementation once approved.
- **Keep governance lightweight:** A single well-structured Markdown doc (`coop.md`) with clear sections beats heavy process tooling.
