# farzad-marketplace

Personal Claude Code marketplace.

## Install

```
/plugin marketplace add ~/farzad-marketplace
/plugin install personal-toolkit@farzad-marketplace
```

## personal-toolkit

- `rules/core.md`: always-on rules, injected at every session start by `hooks/hooks.json`.
- `skills/design-writing`, `skills/slides`, `skills/cpp-style`: loaded on demand.

After editing, run `/plugin marketplace update farzad-marketplace` and start a new session.
