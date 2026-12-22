# fastc-core-time

[![CI](https://github.com/fastc-lang/fastc-core-time/actions/workflows/ci.yml/badge.svg)](https://github.com/fastc-lang/fastc-core-time/actions/workflows/ci.yml) [![Release](https://img.shields.io/github/v/release/fastc-lang/fastc-core-time?sort=semver)](https://github.com/fastc-lang/fastc-core-time/releases) [![License](https://img.shields.io/github/license/fastc-lang/fastc-core-time)](LICENSE)

> **Status: shipped in the fastC prelude; this package is a facade over it.** The implementation is `mod time` in the fastC compiler's built-in prelude (since fastC 1.1 (`now` since 1.0)), so every fastC program can already `use time::...;` with no dependency. `src/lib.fc` re-exports that surface (functions that take a capability are thin wrappers) so the package can be added with `fastc add`, pinned by commit and sha256, and imported under its own name. It has no implementation of its own; moving the code into this repository is tracked in [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65). CI builds and runs the example against the latest fastC release and against fastC main (built from source) on every push and weekly.
>
> *Correction (2026-12-20): up to and including the `v0.1.0` tag, `src/lib.fc` in this repository was comments only, and an earlier README described the package as not implemented or as shipping from this repository. 0.2.0 is the first version with code.*

Wall-clock and monotonic time, Duration, ISO 8601 for [fastC](https://github.com/fastc-lang/fastC).

## Two ways to use it

**From the prelude (no dependency).** Works in any fastC program:

```c
use time::<name>;
```

**As a package.** Pins the code you depend on and shows its capabilities at `fastc add` time:

```bash
fastc add https://github.com/fastc-lang/fastc-core-time --name fastc_core_time
```

```c
mod fastc_core_time;
use fastc_core_time::<name>;
```

Both run the same code: the package calls into the prelude module. `--name fastc_core_time` is needed on fastC 1.3, where the default dependency name `fastc-core-time` cannot appear in a `mod` line; from fastC 1.4 the default works and is imported as `mod fastc_core_time;`. Do not name the dependency `time`: that collides with the prelude module (`redefinition of 'time'`).

## API

```c
pub fn now(c: ref(CapTimeRead)) -> i64              // epoch seconds
pub fn now_ms(c: ref(CapTimeRead)) -> i64           // epoch milliseconds
pub fn monotonic_ns(c: ref(CapTimeRead)) -> u64     // monotonic clock
pub fn format_iso8601(epoch_secs: i64) -> Str       // "YYYY-MM-DDTHH:MM:SSZ", years 0000-9999
pub fn parse_iso8601(s: ref(Str)) -> opt(i64)       // RFC 3339; none on malformed input
// Duration { ms: i64 } is a prelude type.
pub fn from_secs(s: i64) -> Duration
pub fn from_millis(ms: i64) -> Duration
pub fn as_secs(d: Duration) -> i64
pub fn as_millis(d: Duration) -> i64
pub fn duration_add(a: Duration, b: Duration) -> Duration
pub fn duration_sub(a: Duration, b: Duration) -> Duration
pub fn between(start_ms: i64, end_ms: i64) -> Duration
```

## Notes

The three clock reads need `ref(CapTimeRead)`; everything else is pure
(calendar arithmetic is fastC, not `gmtime`). Not supported: named time
zones and local time, leap seconds, ISO 8601 basic format, week and
ordinal dates, and month or year arithmetic on `Duration`.

## Capabilities

The functions that need `CapTimeRead` take it as a `ref(...)` parameter; mint the token in `main` with `caps::init()` and pass it down. These functions are wrappers in `src/lib.fc` rather than re-exports, so `fastc add` finds `CapTimeRead` in the package source and reports it before you approve the dependency.

## Example

[`examples/smoke.fc`](examples/smoke.fc), run in a project that added this package (`fastc run`):

```c
// fastc-core-time smoke test. Prints the epoch in ISO 8601 and exits 0.

mod fastc_core_time;

use fastc_core_time::now;
use fastc_core_time::monotonic_ns;
use fastc_core_time::format_iso8601;
use fastc_core_time::parse_iso8601;
use fastc_core_time::from_secs;
use fastc_core_time::as_millis;

fn main() -> i32 {
    let bundle: Caps = caps::init();
    let t0: u64 = monotonic_ns(addr(bundle.time_read));
    let epoch: Str = format_iso8601(cast(i64, 0));
    str::write_line(addr(epoch));
    let s: Str = str::from_cstr(cstr("2000-02-29T05:30:00+05:30"));
    let parsed: i64 = unwrap_or(parse_iso8601(addr(s)), cast(i64, -1));
    let recent: bool = (now(addr(bundle.time_read)) > cast(i64, 1700000000));
    let forward: bool = (monotonic_ns(addr(bundle.time_read)) >= t0);
    if ((parsed == cast(i64, 951782400)) && (recent && (forward && (as_millis(from_secs(cast(i64, 2))) == cast(i64, 2000))))) {
        return 0;
    }
    return 1;
}
```

## CI

[`.github/workflows/ci.yml`](.github/workflows/ci.yml) fails if `src/lib.fc` has no code or no public items, installs fastC (the latest release, cosign-verified as in the fastC install docs, and in a second job fastC main built from source), type-checks and format-checks `src/lib.fc`, then creates a project with `fastc new`, adds this repository with `fastc add` at the commit under test, and runs `examples/smoke.fc`. It runs on Linux and macOS, on every push and pull request and weekly, so a change to the prelude surface breaks this build on fastC main before it ships in a release.

## Releasing

1. In [CHANGELOG.md](CHANGELOG.md), move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading, and set `version` in `fastc.toml` to `X.Y.Z`.
2. Tag and push: `git tag vX.Y.Z && git push origin vX.Y.Z`.

The [release workflow](.github/workflows/release.yml) then creates the GitHub Release with that changelog section as its notes. It fails if CHANGELOG.md has no section for the tag.

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
