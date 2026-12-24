---
name: writing-build-plans
description: "Writes a decision-complete build plan that a fresh session on a smaller model can execute without exploring the code base. Use after analysis or discovery when the owner asks for a build plan, a handoff plan or a copy-paste prompt for another session. Use to author a plan, not to execute one (executing-build-plans), reconcile planning documents (preparing-implementation) or review production risk (reviewing-build-plan-risk). Analyze by default: no application code edits."
---

# Write a build plan

Follow AGENTS.md authorization modes and decision checkpoints. This skill writes a plan. It does not implement the plan.

Target reader: a fresh session on a smaller model (for example Sonnet). The reader has no access to this conversation. The reader must finish without reading a file the plan does not name, without making a product decision and without verifying evidence again.

## 1. Gather evidence

1. Reproduce the problem or confirm the current behavior. If edits are not authorized, put a scratch test in the session scratchpad and run it from the project directory.
2. Find every caller of the code that changes. Record the search command and its full result.
3. Record each fact as `path:line` and one sentence. Verify each fact against source in this session.
4. Check the environment: runtime versions, the install command and the tools each check needs. Record each gap (for example: a missing PDF toolchain makes a print-drift test fail).
5. Identify the test helpers, fixtures and existing tests the executor will reuse or change.

## 2. Close decisions

1. Resolve each product or rules decision with the owner before you write the plan (`DECISION CHECKPOINT`).
2. Write each decision as a row for the project's decision log, ready to paste. Use the log and ID format that AGENTS.md or `docs/project-context.md` names.
3. If a decision stays open, mark the plan `Draft`, list the open decisions and stop. A plan with an open decision is not ready.

## 3. Write the plan

Use these section groups in this order. If a section has no content, write "None" under its heading.

**Context**

1. **Goal:** the required behavior as 3 to 5 numbered rules. Name the decision IDs. State "All decisions are made."
2. **Setup:** environment commands and known tool gaps.
3. **Verified evidence (do not re-verify):** the `path:line` facts, the current wrong behavior and the root cause.
4. **Read budget:** the files and line ranges the executor may read. State "Do not explore beyond these."
5. **Boundary contracts:** required when the plan changes data or calls that cross a layer (for example: UI to API, API to database, service to service). For a boundary the plan uses but does not change, cite its `path:line` only. For each changed boundary give:
   - the operation or symbol;
   - each input and output field with its type and whether it is optional;
   - each error and what the caller does with it;
   - the side that owns the data;
   - the behavior on timeout or partial failure, when either can occur.

**Work**

1. **Phase 1, failing tests:** name the test file, the describe block, the helpers, the fixture setup, the input and the expected result. The executor confirms each test fails before Phase 2.
2. **One phase per layer** (for example: engine, server, bots, UI, docs). For each step give:
   - the file and the line or symbol;
   - the ordered logic in plain words;
   - exact literals: error codes, user-facing strings, decision-log rows and comments that cite a rule;
   - the old code to delete when a new pattern replaces it, with a search command that proves it is gone.
3. **Regenerate and validate:** the exact targets in order. For each check the environment cannot run, state what fails, why and the text to report. State "Do not work around it."

**Guardrails**

1. **Stop and ask:** conditions that stop work. Examples: a golden replay changes, a cited line no longer matches, a test needs a rules change.
2. **Never:** prohibitions for this task. Name the generated files, aliases and wrappers that the executor must not keep or edit.

**Finish**

1. **Commits and PR:** commit order, conventional commit messages, the phases each commit covers and the PR body contents.
2. **Done when:** mechanical checks only: test names that pass, search commands that return nothing and UI behavior to observe.

## 4. Recommend a model and effort

1. `medium`: one layer, few files, no UI test changes and no regenerated files.
2. `high`: several layers, asynchronous UI tests, regenerated files or expected check failures.
3. `xhigh`: a known gap stays in the plan. Prefer to close the gap.
4. State the model, the effort and one reason.

## 5. Review and deliver

1. Run the analysis `TWO-PASS REVIEW`. In pass 2, for each step ask: "Can the executor finish this step without reading an unnamed file or choosing a value?" Fix each "no".
2. A plan to keep goes in the plan folder and file pattern that AGENTS.md or `docs/project-context.md` names. Reuse only the section layout of the newest build plan in that folder. Do not copy its values. Set Status to `Draft` or `Ready`, write Source for the current task and number its requirement and acceptance IDs from `R1` and `AC1`.
3. A handoff for a fresh session goes in one fenced `markdown` block. It must stand alone: no reference to "this conversation" or to "above".
4. End with the model and effort recommendation and one next step.

## Quality gate

A plan is ready only when all of these are true:

- No decision is open.
- Every edited file is in the read budget, and every edit names a `path:line` or a symbol.
- Every changed boundary has a contract with typed fields, errors and a data owner.
- Every new string, code, message and commit message is given exactly.
- Every expected check failure is declared with its report text.
- Every deletion has a search command that proves it.
