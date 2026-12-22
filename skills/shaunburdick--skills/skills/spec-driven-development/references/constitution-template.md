# Constitution Template

Copy this template to `.specify/memory/constitution.md`. Create it at project setup, **before** the first feature specs are written; do not block later spec work on an approval step. All technical decisions throughout the project must reference and align with it.

---

```markdown
# Project Constitution: <Project Name>

> Version: 1.0
> Last Updated: <date>

## Core Principles

Keep to 5–7 principles. More than that dilutes them.

1. **<Principle Name>**: <What it means and why it matters for this project>
2. **<Principle Name>**: <What it means and why it matters for this project>
3. **<Principle Name>**: <What it means and why it matters for this project>

## Technical Decisions

Document the stack with rationale. Future decisions must align with these or explicitly amend them.

| Concern | Decision | Rationale |
|---------|----------|-----------|
| Language | <e.g., TypeScript 5.x> | <why> |
| Runtime | <e.g., Node.js 22 LTS> | <why> |
| Framework | <e.g., Fastify> | <why> |
| Storage | <e.g., PostgreSQL 16> | <why> |
| Testing | <e.g., Vitest> | <why> |
| Deployment | <e.g., Docker + Fly.io> | <why> |

## Quality Standards

These are the minimum bars — not targets to aim for, but floors to never go below.

- **A test is a liability with a yield.** It earns its place only by failing when behaviour regresses and passing when only shape changes. A suite materially larger than the code it protects, or one that enumerates UI inventory (control counts, closed string sets, "byte-for-byte unchanged" lists), is a signal to delete — not an achievement.
- **Linting**: Zero errors, zero warnings — no suppression comments ever
- **Type safety**: Strict mode enabled, no `any` types without documented justification
- **Documentation**: Public APIs document the invariant they uphold. A comment
  covers only a constraint someone would break by "fixing" the line; the
  reasoning goes in the commit message. A comment that restates the code is
  deleted
- **Nothing is required per change.** No clause here demands an example, a
  test, a doc, or a schema for every change. Each is added when a reader or a
  check needs it, and the change says which
- **Commits**: Feature branches only (`001-feature-name`), conventional commit messages

## Anti-Patterns to Avoid

Be explicit. Vague rules get ignored.

- ❌ <Anti-pattern>: <Why it's harmful here, and what to do instead>
- ❌ <Anti-pattern>: <Why it's harmful here, and what to do instead>
- ❌ Disabling lint rules: Fix the code, not the linter
- ❌ `any` types: Define an interface or use a generic

## Success Metrics

### Product
- <Measurable outcome — e.g., "Users can complete X task in under 30 seconds">

### Technical
- <Measurable outcome — e.g., "p95 API latency < 200ms">
- <Measurable outcome — e.g., "Zero critical security vulnerabilities in dependency audit">

### Operational
- <Measurable outcome — e.g., "Deployment takes < 5 minutes with zero downtime">

## Amendment Process

This constitution can be amended when requirements evolve. To amend:
1. Propose the change with rationale
2. Document the impact on existing features
3. Update it in place — if the amendment itself is a material product decision the owner has not settled, ask the owner; routine amendments need no approval step
4. Note the amendment in a changelog at the bottom of this file

## Amendment Log

| Date | Change | Rationale |
|------|--------|-----------|
```
