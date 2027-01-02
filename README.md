# Agent Skills

Practical skills for AI agents, learned from real client work, live products, and video production. Each skill is a single `SKILL.md` file: plain instructions an agent reads before doing a specific kind of work, so the result holds up when a real customer, viewer, or user touches it.

These are not prompt tricks. They are quality gates: what to check, what counts as proof, and when to stop instead of reporting "done".

## Skills

| Skill | Use it when |
|---|---|
| [skills-bank-first](skills/skills-bank-first/SKILL.md) | Before any task: check a skills bank for an existing skill that gives a better result, and keep the bank growing with vetted finds |
| [business-idea-validation](skills/business-idea-validation/SKILL.md) | Researching a new business idea before pitching it: competitors, market size, whole-job buildability, honest verdict |
| [client-website-demo-qa](skills/client-website-demo-qa/SKILL.md) | Building or checking a client website demo, redesign, or designed email that must render on a phone and from an inbox |

## How to use a skill

1. Pick the skill that matches the task.
2. Read its `SKILL.md` in full before starting work — not just the headings.
3. Follow its rules while working, and run its closing checklist before reporting the work done.
4. If a checklist item cannot be verified, say so plainly instead of claiming it passed.

## Compatibility

Every skill is plain Markdown with YAML frontmatter (`name` + `description`) — the Claude Skills format, written Claude-first:

- **Claude** — copy a skill folder into your Claude skills directory and it is picked up by its description. Or paste the `SKILL.md` content into a project or conversation as instructions.
- **ChatGPT / Codex** — paste a `SKILL.md` as instructions, or keep the folder in your repo and point the agent at it before the task.
- **Gemini and other agents** — the same file works as standing instructions; no tool-specific commands or paths are used inside the skills.

They assume the human approves anything external: publishing, sending, or spending.

## Principles behind every skill

- **Proof over claims.** A merged pull request, a green deploy, or code that "looks right" never proves the result works. Test it the way the user will use it.
- **The whole job, or say where it stops.** Never sell or promise a half-solution as complete.
- **Honest numbers.** Coverage, prices, and limits are stated as measured, never guessed.
- **The user is never the tester.** Defects are found by the agent before delivery, not by the customer after it.

## License

MIT — see [LICENSE](LICENSE). Use them, adapt them, ship better work.
