# Engineering workflow

Public adaptation of the Orion Engineering Framework v1.1 design. This is a proposed process, not an installed orchestration engine or an authorization to execute commands.

## Start and scope

Record the operator's actual instruction, allowed paths, exclusions, base revision, acceptance criteria, checks, budget and stop conditions. Inspect existing changes and interrupted work before assigning a task. Missing or corrupt records block automatic initialization. Reserve one coordinator for the canonical repository across all worktrees.

## Task lifecycle

| Transition | Required evidence |
| --- | --- |
| Planned to ready | Explicit scope, dependencies satisfied, acceptance criteria and required checks |
| Ready to active | Unique assignment and actor identity; atomic, nonconflicting path reservation |
| Active to review | Frozen candidate manifest, implementation report and observed checks |
| Review to active | Recorded findings and rework assignment; invalidate affected approvals |
| Review to verified | Distinct reviewer, exact candidate approval and all required checks |
| Verified to done | Integrated commit, verified resulting tree, durable checkpoint and confirmed remote revision where required |
| Active, review or verified to interrupted | Last verified boundary, pending work and exact next action |
| Unfinished to blocked | Precise blocker; retain claims and evidence |
| Interrupted or blocked to active or review | Explicit reconciliation or transfer, preserved history and current scope |

A passing test is not deployment authority. A document design review does not establish a working installation. Reopen later defects through linked work rather than rewriting completed history.

## Durable state

Use a single versioned registry with an append-only event history and an explicit task projection. A future implementation should validate both under a repository-wide lock, write a complete temporary snapshot on the same filesystem, flush it, replace the registry atomically and flush its directory. Retain prior event prefixes and advance revisions exactly once. Write immutable evidence before committing a reference to it. A crash may leave an orphan receipt; it must not produce a completed task without evidence.

Reject overlapping canonical write paths, stale revisions, duplicate IDs, dependency cycles, invalid transitions and missing evidence. Retain failed checks and interrupted claims. Do not reclaim work solely because a timeout elapsed.

## Candidate verification

Use a sorted path-and-byte-digest manifest to identify the exact candidate, including source, tests, dependency locks, build scripts and relevant policies. Declare any exclusions. Bind every required check and reviewer report to that manifest. Verify the integrated tree against the candidate; do not treat a different revision as tested without a documented, reviewed scope mapping.

Required checks come from a versioned inventory, not the author's chosen subset. Record commands, start and end times, outcome, environment and redacted artifact references. A successful check requires an observed terminal result. A missing result is interrupted or blocked, not successful. A schema validates structure only; hashes detect changes but do not authenticate an actor or prove that a command ran.

## Recovery

Checkpoint at meaningful verified boundaries and before a planned interruption. Record scope, repository/ref, base and candidate digest, actor and assignment, changed paths, process identity, completed and pending checks, findings and next step. Preserve local changes if publishing is unavailable. Verify the remote revision before calling a checkpoint durable. Never overwrite divergent history or infer a completed command from a dead process.

On restart, reconcile actual source, durable state and process status. Preserve original actor identity; record a reviewed transfer if another actor resumes. Confirm external approvals are still valid. Do not automatically retry consequential external operations.

## Resource and runtime boundaries

Set finite execution, concurrency and cost budgets for the actual environment. A small machine may need one writer and one heavy job at a time. Use focused checks during development and retain full release verification. Keep operational services independent of development sessions. A development interruption never authorizes a restart, policy reset, credential renewal or deployment.

## Implementation acceptance checklist

A future registry implementation must test conflicting path claims, stale revisions, invalid evidence, self-review, changed candidates, interrupted commits, crash before and after replacement, corrupt event history, lost remote acknowledgments, divergent checkpoints and fresh-session recovery.
