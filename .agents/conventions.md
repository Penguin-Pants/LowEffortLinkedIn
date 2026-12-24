# Engineering conventions

Version 2.1. Apply only relevant sections; project-specific approved decisions take precedence over generic defaults, never over safety constraints.

- Prefer feature-based organization, clear interfaces and one canonical source for data. Avoid duplicate state and needless abstraction.
- Use strict typing where available, validate external inputs and handle loading, empty, error, offline and timeout states. Never swallow errors; redact logs.
- Separate server and client state. Choose persistence based on data sensitivity and lifecycle. Use least privilege, established authentication, authorization at each trust boundary and parameterized queries.
- For shared mutable data (database rows, files, caches or external state), first list every writer, the concurrent cases and the rules that must always hold. Check and change the data in one atomic step, such as a conditional update, a unique constraint or a lock held across both. Do not act on a value read before that step.
- A failed transaction rolls back every write inside it. Write a failure status or audit record outside that transaction when it must survive. Start external side effects, such as messages or payments, only after the commit, or make them safe to repeat.
- For user interfaces use semantic controls, keyboard access, visible focus, sufficient contrast and reduced-motion support. Test critical journeys manually. Target applicable WCAG AA.
- Pin runtime versions and commit lockfiles where appropriate. Add stack-specific lint, format, type checks, tests and build to CI. Prefer fast local checks and repeatable validation. Do not hardcode a stack or force telemetry.
- Assert exact values, counts and state changes, not only success. At each limit test the value on it, just below it and just above it. When one operation changes several fields, assert each field. A test is too weak if it still passes after `>` becomes `>=`.
- Measure performance before optimization. Set project-specific budgets. Document migrations, backup and recovery where relevant. No production changes without authorization.
- Keep README, architecture and decisions current. Comments explain why. Record deferred work with evidence and priority.
