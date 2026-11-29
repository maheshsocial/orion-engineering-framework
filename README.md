# Orion Engineering Framework

An early-stage MIT-licensed open-source framework for reliable AI-assisted software engineering: bounded assignments, independent review, verifiable evidence and durable recovery.

## What's available

This public starter edition adapts selected original design materials from the Orion Engineering Framework v1.1. It is not a complete port of the private implementation.

- [Engineering workflow](docs/engineering-workflow.md): state transitions, verification, ownership and recovery.
- [Agent roles](docs/agent-roles.md): coordinator, implementer, reviewer and governance boundaries.
- [Assignment template](templates/assignment.md): define a bounded task before implementation.
- [Checkpoint template](templates/checkpoint.md): preserve progress and uncertainty across interruptions.
- [Evidence JSON Schema](schemas/evidence.schema.json): a machine-readable receipt structure using JSON Schema Draft 2020-12.

## Getting started

Copy the assignment and checkpoint templates into your own engineering records. Adopt the workflow explicitly, tailor concurrency and required checks to your project, and keep review identities distinct. Validate evidence with a Draft 2020-12-compatible JSON Schema validator; perform the documented semantic and provenance checks separately.

## Status and limitations

Design and templates only. No orchestration engine, privilege sandbox or automated registry is released here. The public schema generalizes environment labels from the internal design and does not claim compatibility with internal records. Schema validity and digests alone cannot prove authenticity, execution or permission. The private product, credentials, operational configurations and financial logic are not included.

## Contributing

Useful examples, adverse-case tests and implementation proposals are welcome. Include a concrete problem, acceptance criteria and verification steps. Do not submit private data, secrets or proprietary code.

## License

MIT. See [LICENSE](LICENSE).
