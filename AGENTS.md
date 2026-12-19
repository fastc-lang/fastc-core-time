# AGENTS.md

**Status:** this repository contains no code. `src/lib.fc` is comments
only, and so is the `v0.1.0` tag. The `time` module is available today in
the fastC compiler's built-in prelude: every fastC program can
`use time::*` without installing anything. This repository will hold the
standalone package once the vendor flow (`fastc add`) lands; see
fastc-lang/fastC#65.

## For agents

- Consume the module from the prelude (`use time::*`). The source of
  truth for signatures is `mod time { ... }` in
  `crates/fastc/src/prelude.rs` in fastc-lang/fastC.
- Only `time::now` exists. Don't call `now_ms`, `format_iso8601`,
  `parse_iso8601` or `Duration`: they are planned (fastc-lang/fastC#72).
- `fastc explain <file>.fc` prints a JSON summary of every fn: name,
  params, return type, annotations and `requires` clauses.
- `fastc compile --caps-output=- foo.fc` prints the per-function
  capability surface.

## What NOT to do

- Don't fabricate `Cap*` tokens: the compiler rejects them
  outside `mod caps`.
- Don't try to `fastc add` this repo yet: the consumption flow
  isn't wired, and there is no code here to vendor.

## License

MIT.
