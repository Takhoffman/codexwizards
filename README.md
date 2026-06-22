# Codex Wizards

Codex Wizards is a Codex plugin for working more deliberately.

Its first skill, `wizard-mode`, nudges Codex to pause, understand what you probably mean, make a lightweight plan, and use forked Codex threads when a second opinion would help. Thread forks are useful because they reuse the completed conversation context, so reviewers and QA passes can start with the same story instead of rebuilding it from scratch.

## Why

Codex is often most useful when it can decide how to work, not just what to type next. Wizard mode teaches it a few preferences:

- Think before acting when the work is fuzzy, risky, or multi-step.
- Infer intent when you are being loose; follow closely when you are being precise.
- Keep related work in the same checkout by default.
- Use forked Codex threads when shared context matters: review, QA, simplification, or scoped fixes.
- Have forks report back naturally, then clean themselves up when they are done.

## Install Locally

From the repository root:

```bash
codex plugin marketplace add .
codex plugin add codexwizards@codexwizards
```

After publishing, use the GitHub repository URL in place of `.`.

Start a fresh Codex thread after installing so the skill metadata is available.

## Try It

```text
Use $wizard-mode to plan this.
```

```text
Use $wizard-mode to run a same-workspace thread review.
```

```text
Use $wizard-mode to QA this with callback thread forks.
```

Wizard mode should still stay out of the way for direct requests that clearly do not need orchestration. It is for the moments where context reuse, caution, or adversarial thinking is worth it.

## Layout

```text
.agents/plugins/marketplace.json
plugins/codexwizards/.codex-plugin/plugin.json
plugins/codexwizards/skills/wizard-mode/SKILL.md
plugins/codexwizards/skills/wizard-mode/agents/openai.yaml
```

## License

MIT
