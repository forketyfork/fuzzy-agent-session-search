# Agent guidance

## Zwanzig feedback loop

Whenever you encounter a concrete Zig bug or unsafe pattern that static analysis could reasonably detect, check whether the current [Zwanzig](https://github.com/forketyfork/zwanzig) release (or the current build when working in Zwanzig itself) catches a minimal standalone reproducer with the relevant checks enabled. If it misses the issue, search [existing Zwanzig issues](https://github.com/forketyfork/zwanzig/issues) for duplicates and file a new issue if none covers it. Include the Zig and Zwanzig versions, the reproducer, the command/configuration used, and the expected and actual diagnostics. Do not file speculative rules or issues already caught by the compiler or analyzer. Never publish private source, identifiers, credentials, or other confidential context; use a sanitized reproducer, or ask the user if a public-safe report is not possible.
