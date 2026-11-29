# Orion Engineering Framework

A community-oriented starting point for reliable AI-assisted software engineering.

## Status

Early-stage public project. This repository starts with an engineering workflow and a reusable review checklist. Executable tooling is planned, not yet released.

## Goals

- Define an explicit scope and acceptance criteria before implementation.
- Separate implementation from independent review.
- Make test evidence traceable to a precise revision.
- Preserve checkpoints and recover safely after interrupted work.
- Keep credentials and privileged execution outside routine agent access.
- Use focused development checks and reserve expensive verification for release candidates.

## Starter workflow

1. Record the objective, allowed changes, exclusions, and acceptance criteria.
2. Implement the smallest coherent change on an isolated branch.
3. Run focused tests and record the exact revision and results.
4. Ask an independent reviewer to inspect the diff, failure cases, and evidence.
5. Resolve findings before release verification.
6. Require explicit approval for privileged or irreversible operations.
7. Record the final result and remaining limitations in a durable handoff.

## Reusable review checklist

- [ ] Scope and exclusions are clear.
- [ ] Tests cover normal and adverse behavior.
- [ ] Evidence identifies the exact tested revision.
- [ ] Interrupted work has a documented recovery path.
- [ ] Credentials and private data are excluded from commits and logs.
- [ ] Release and deployment approvals are distinct.
- [ ] Independent findings and unresolved risks are recorded.

## Contributing

Genuine issues, documentation improvements, and practical examples are welcome. Please explain the problem, expected behavior, and how a proposed change can be verified. Do not submit credentials, proprietary code, or private infrastructure details.

## License

MIT. See [LICENSE](LICENSE).
