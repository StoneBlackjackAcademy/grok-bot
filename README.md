# grok-bot

Custom skills and plugins for my Grok Bots.

This repository stores reusable skills (following the Agent Skills format) that can be loaded by Grok Bots for specialized workflows.

## Structure

- `skills/` — One folder per skill, each containing a `SKILL.md` (required) plus optional supporting files.

## Adding a skill

1. Create a new directory under `skills/` with a lowercase-hyphen name.
2. Add `SKILL.md` with YAML frontmatter (`name`, `description`) and instructions.
3. Optionally add `CHANGELOG.md`, `evals/`, `scripts/`, `references/`, etc.

Skills are designed for progressive disclosure: the description triggers loading, and the body provides the workflow.

## License

MIT — feel free to reuse or adapt.