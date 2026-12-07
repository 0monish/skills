# Repository agent instructions

- Read [README.md](README.md) and the [Agent Skills specification](https://agentskills.io/specification) before adding or changing a skill.
- Keep skills portable and focused. Use `skills/<name>/SKILL.md` with matching lowercase names, only `name` and `description` YAML frontmatter, and the collection's `agents/openai.yaml` interface. Do not introduce unnecessary files or repository-specific assumptions. Follow existing formatting and maintain the README skill index.
- Before publishing any new or changed skill, agents MUST run the official reference validator: `skills-ref validate ./skills/<name>`. Run it for every skill affected by shared changes. Obtain the reference CLI from the official [agentskills/agentskills repository](https://github.com/agentskills/agentskills/tree/main/skills-ref); use the pinned upstream revision in the CI workflow for reproducible validation. Do not substitute a custom check for this command.
- Agents MUST also run `npm ci --ignore-scripts` and `npm run check` and verify discovery with `npx skills add . --list` for additions or renames.
- Fix failures before publishing. If a validator or discovery tool cannot run locally, report the limitation and require equivalent successful CI validation before merging to the default branch. Never report a test as passed merely because it was scheduled.
- Preserve unrelated changes and keep modifications scoped. Do not publish a review, push a branch, or merge without the applicable user authorization.
