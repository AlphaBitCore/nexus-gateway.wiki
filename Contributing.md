# Contributing

Contributions are welcome. The canonical guide is [`CONTRIBUTING.md`](https://github.com/AlphaBitCore/nexus-gateway/blob/main/CONTRIBUTING.md) in the repository root; this page summarizes it.

## Read these first

Three documents orient you before you write code:

- [`CLAUDE.md`](https://github.com/AlphaBitCore/nexus-gateway/blob/main/CLAUDE.md) — the binding rules (plan and todo discipline, English-only artifacts, IAM impact review, and more).
- [Documentation index](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/README.md) — onboarding and the developer doc map.
- [Architecture documentation index](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/architecture/README.md) — what to read before editing a given area.

## How to make a change

1. **Plan** — write the approach, scope, risks, and file touch list, even for one-line fixes.
2. **Todo list** — capture the plan as discrete, verifiable tasks.
3. **Architecture** — find your edit area in the architecture index and read the listed doc first; if your area isn't covered, raise it.
4. **Requirements / SDD / OpenAPI** — for new features.
5. **Implement** — match the spec; no placeholder code.
6. **Test** — `go test -race -count=1` and the UI tests, per scope.
7. **Verify** — green tests plus the completion checklist in `CLAUDE.md`.
8. **Ask before committing** — never auto-commit; wait for explicit instruction.

Style and conventions are documented in [`conventions.md`](https://github.com/AlphaBitCore/nexus-gateway/blob/main/docs/developers/workflow/conventions.md), the soft-guidance companion to the binding rules.

## Pre-commit checks

Run the lint suite before pushing; CI runs the same checks:

```bash
npm run check:all
```

It covers i18n parity, design tokens, terminology, duplicate JSON keys, timezones, architecture-doc triggers, and migration timestamps.

## High-blast-radius surfaces

Some surfaces are safety-critical — read the linked architecture doc and treat the change with extra care before touching them: the macOS network-extension intercept path, any admin endpoint or route (IAM impact), Prisma migrations, AI Gateway token-field stamping, hook match actions, and provider credential handling. `CONTRIBUTING.md` lists each with its doc.

## Getting help

Search the documentation, then ask in chat. If you found a gap, a tiny PR that adds a paragraph compounds over time.

## See also

- [Development Setup](Development-Setup) — build, test, and lint a working tree.
- [Code of Conduct](Code-of-Conduct) — community standards.
- [Architecture Internals](Architecture-Internals) — the design documentation.
