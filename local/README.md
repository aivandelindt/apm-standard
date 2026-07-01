# Local Playground

This folder mirrors the local-iteration pattern from `INTRODUCTION.md`.

## Why this exists

Installing in the repository root can expose both source primitives (`.apm/`) and deployed primitives (`.claude/`, `.cursor/`, `.github/`) in one workspace, which can create duplicate context during testing.

Using this `local/` workspace keeps source and deployed artifacts separate:

- Source package stays in the repository root.
- Deployed output is generated under `local/`.

## Usage

```bash
cd ..
apm install --target copilot,claude,cursor --root ./local
```

Then open `local/` as the active workspace (or include it in a multi-root workspace) when validating skill and instruction behavior.

## Monorepo extension pattern

In a monorepo where `local/` lives beside package directories, add relative path dependencies like this:

```yaml
dependencies:
  apm:
    - path: ./packages/department/standards-security
    - path: ./packages/team/frontend-react
```

Note: APM blocks local-path dependencies that escape the current project root, so `../` parent references are rejected.
