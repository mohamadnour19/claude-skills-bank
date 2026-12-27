---
name: skills-bank-first
description: Use before starting any task, in any chat or agent, to check a skills bank for an existing skill that produces a better result, and to keep that bank growing with vetted new skills. Works with Claude first, and with any AI that can read Markdown instructions.
---

# Skills Bank First

A skills bank is one index file listing every skill you have, grouped by area of work, each with a one-line description and where its full instructions live. This skill is the rule for using that bank — and for keeping it alive.

## Before any work

1. Check the bank before the smallest task, whatever the chat or agent. Search it by area and keyword for the job at hand.
2. If a skill fits, read its `SKILL.md` in full before acting, and follow it. A skill you only skimmed is a skill you are not using.
3. If several fit, use the most specific one first and name the others in the handoff. When delegating to another agent, name the relevant skills so the receiving agent reads them before starting.
4. If nothing fits, say so in one line and work from first principles. Do not force a near-miss skill onto a task it does not cover.

## Keeping the bank alive

- Search for new skills on a standing schedule, year round, across every branch of your work: the web, code repositories, and social media. Searching is read-only — never post, send, or follow from the owner's accounts without approval.
- Compare every find against the bank first. Duplicates are not progress.
- Record real finds as candidates, each with: source, area of work, what it improves, price, licence, and risk (scripts it wants to run, keys or accounts it needs, paid services behind it).
- Install nothing without the owner's approval. Approved skills are installed as text instructions only, after review, then added to the bank index.
- Never republish another author's skill as your own. The skills you share publicly are the ones you wrote.
- Keep the index honest: when a skill is superseded or proven weak, mark it or remove it. A bank nobody trusts is a bank nobody checks.

## Writing skills that travel

Write every skill so it works across AI tools, Claude first:

- Plain Markdown with YAML frontmatter: a `name` and a `description` that says when to use it. That is the Claude Skills format, and other agents — ChatGPT/Codex, Gemini, and similar — can read the same file as instructions.
- No tool-specific commands, file paths, product names, or private context inside a public skill. Describe the method, not your machine.
- Rules plus a closing checklist beat long prose. An agent must be able to verify it followed the skill.
- One skill, one job. A skill that covers everything guides nothing.

## Checklist

- [ ] Bank checked before starting, by area and keyword
- [ ] Chosen skill read in full, or "no skill fits" stated
- [ ] Delegations name the skills to read first
- [ ] New finds recorded as candidates with licence and risk
- [ ] Nothing installed, bought, or published without approval
