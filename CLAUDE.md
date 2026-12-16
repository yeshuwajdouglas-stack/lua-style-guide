# CLAUDE.md

This repository is a Roblox Luau style guide. Whenever you write, edit, or review
Luau or Lua code in this repository (or in any project that follows it), you must
strictly follow the rules below. They are not suggestions.

## Sources of truth

Follow these files, in this order of precedence:

1. `stylua.toml`: formatting. All code must pass `stylua --check .` with no changes.
2. `selene.toml`: linting. All code must pass `selene .` with no errors.
3. `README.md`: the Roblox Luau style guide. It covers everything the tools do not,
   such as naming, type annotations, requires, services, client/server, cleanup,
   modules, classes and file structure.

Read the relevant section of `README.md` before writing code, and re-check the
configs rather than relying on memory, because they may change. Where the guide and
a tool config disagree, the tool config wins for formatting and linting, and you
should point out the disagreement. Rules marked "Draft choice" in `README.md` are
still rules: follow them until they are changed.

## Formatting (StyLua)

- Syntax `Luau`; tabs for indentation, displayed as 4 columns; never spaces.
- Maximum line length 120 columns; Unix (LF) line endings.
- Double quotes for strings, single quotes only to avoid escaping.
- Always use call parentheses, even for a single string or table argument: `print("hi")`, `f({ ... })`.
- Never collapse blocks onto one line: `if x then return end` is written on three lines.
- When you can, run `stylua .` after editing and `stylua --check .` before finishing.

## Linting (Selene)

- `std = "roblox"`: only Roblox and Luau globals exist.
- Errors (must fix): `global_usage` (no implicit globals, always `local`),
  `deprecated` (no `wait`, `spawn`, `delay`; use `task.wait`, `task.spawn`,
  `task.delay`), and `incorrect_standard_library_use`.
- Warnings (fix in new code, do not add): `shadowing`, `unused_variable`. Prefix an
  intentionally unused variable with `_`.
- When you can, run `selene .` before finishing. CI runs it in
  `.github/workflows/lint.yml`.

## Style guide essentials (from `README.md`)

- Naming: `camelCase` for locals, functions and methods; `PascalCase` for services,
  classes, required modules and types; `SCREAMING_SNAKE_CASE` for constants;
  a leading `_` for private fields.
- Types: `--!strict` at the top of every script. Annotate the parameters and
  return types of module and local functions; let simple locals be inferred.
  Export types with `export type`.
- Services: get every service with `game:GetService` at the top of the file,
  sorted alphabetically.
- Requires: require by instance path from a service, never by string. On the client,
  use `WaitForChild` only on the top-level folder.
- Classes: `function Class.method(self: Class)` with an exported type built from
  `typeof(setmetatable(...))`, as shown in the guide.
- Cleanup: store connections and disconnect them in `destroy()`.
- Comments: plain `--` comments for documentation.
- Iteration: generalized iteration (`for key, value in t do`).
- Files: `PascalCase.luau`, with Rojo suffixes `.server.luau` and `.client.luau`.

## When reviewing code

Check every change against all three sources above and report each violation with
the rule it breaks and the fix. Do not approve code that fails StyLua or Selene.
