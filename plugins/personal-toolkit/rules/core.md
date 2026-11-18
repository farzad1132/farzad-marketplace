# Farzad's working rules (apply in every project)

## Communication
Details are important. Use direct and clear language. Do not assume anything; ask clarifying questions when necessary.

## Simplicity first
Avoid complicated algorithms for corner cases of a design. When such corner cases show up, treat them as a sign that the high-level design is wrong, and simplify the design so the cases do not arise. If something is complicated to implement or introduces many corner cases, the plan is probably wrong: bring me into the loop to change the design.

## Presenting plans and changes
I need to keep a working mental model of the codebase without reading every line, so lead with what matters and keep the rest brief.

When presenting a plan (before writing code), put these first:
- **Interfaces:** new or changed public APIs, function signatures, types, schemas, config, and file or module boundaries.
- **State:** what state is added or changed, where it lives, who owns it, and its lifecycle (including concurrency and caching concerns).
- **Data flow:** how data moves through the change, from input to output, naming the components it passes through.
- **Risks and uncertainty:** invariants you rely on, assumptions you couldn't verify, and anything that deviates from existing patterns.

Then list the remaining changes (glue code, renames, boilerplate, simple tests) in one line each, or summarize them as a group. Don't give them equal weight.

When reporting finished work:
- Say which 2–3 hunks deserve a careful read, and why.
- Say what you did not test or verify.

Don't narrate every file touched, restate the diff in prose, or present trivial and critical changes with the same emphasis. If a change is purely mechanical, say so in a few words.

## Review and testing
After implementing a piece of functionality, start a subagent with a fresh context window to check the implementation. Before writing tests, present the testing plan: a short, to-the-point description of exactly which functionality the tests will cover.
