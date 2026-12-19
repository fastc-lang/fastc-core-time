# fastc-core-time

> **Status:** Available today in the fastC compiler's built-in prelude (`use time::*`). This repository will hold the standalone package once the vendor flow lands; it contains no code yet (`src/lib.fc` is comments only, and so is the `v0.1.0` release). Tracking: [fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65).
>
> Only `time::now` exists in the prelude today. `now_ms`, `format_iso8601`, `parse_iso8601` and `Duration` are **not implemented yet** ([fastc-lang/fastC#72](https://github.com/fastc-lang/fastC/issues/72)).
>
> *Correction (2026-12-19): earlier versions of this README presented the whole API below as available in the prelude. Only `now` is.*

Wall-clock time, epoch conversion, and ISO 8601 formatting for [fastC](https://github.com/fastc-lang/fastC).

## Available today (prelude)

```fc
use time::now;   // (c: ref(CapTimeRead)) -> i64: Unix epoch seconds
```

`time::now` wraps libc `time(NULL)` through the runtime's `fc_time_now`.
It requires a `ref(CapTimeRead)` token, which only `main` can mint via
`caps::init()` and pass down the call graph.

## Planned API (not implemented yet)

Tracked in [fastc-lang/fastC#72](https://github.com/fastc-lang/fastC/issues/72). None of the following exist in the prelude or in this
repository; signatures may change before they ship.

```fc
use time::now_ms;          // (cap: ref(CapTimeRead)) -> i64: epoch milliseconds

use time::format_iso8601;  // (epoch_secs: i64) -> Str: RFC 3339 / ISO 8601
use time::parse_iso8601;   // (s: Str) -> opt(i64): None on malformed input

use time::Duration;        // struct
use time::Duration::from_secs;    // (s: i64) -> Duration
use time::Duration::from_millis;  // (ms: i64) -> Duration
```

The plan: `now_ms` returns the same instant as `now` at millisecond
resolution. `format_iso8601` emits the RFC 3339 profile of ISO 8601
(`YYYY-MM-DDTHH:MM:SSZ`, always UTC). `parse_iso8601` accepts the same
shape plus the common `+HH:MM` / `-HH:MM` offset forms and returns `None`
rather than a default on any malformed byte.

## Example

This compiles today against the prelude:

```fc
use time::now;
use caps::init;
use io::print_i64;
use io::put_char;

fn main() -> i32 {
    let bundle: Caps = init();
    let t: i64 = now(addr(bundle.time_read));
    print_i64(t);
    put_char(10);
    return 0;
}
```

## Capability policy

`now` reads the system clock and requires a `ref(CapTimeRead)` token:
wall-clock reads are a side channel the compiler treats as observable
I/O. The planned `now_ms` will take the same token. The planned
`format_iso8601` / `parse_iso8601` and `Duration` constructors are pure
value conversions and will need no capability token.

## Status

Available in the fastC v1.0 built-in prelude (`use time::*`). This repository contains no code yet: the `v0.1.0` tag and release mark the documented `now` API, not a code release. It becomes an installable package via `fastc add` once the vendor-consumption flow lands ([fastc-lang/fastC#65](https://github.com/fastc-lang/fastC/issues/65)). The planned additions are tracked in [fastc-lang/fastC#72](https://github.com/fastc-lang/fastC/issues/72).

## License

MIT

## Part of fastC

[fastC](https://github.com/fastc-lang/fastC) is a systems language for verifiable AI-generated software: *specify once, generate freely, verify independently.* It compiles to portable C11. Contracts on public APIs are compiler obligations, and capabilities are typed arguments, so a signature shows what a function may do. See [www.fastc-lang.com](https://www.fastc-lang.com) and the [2.0 roadmap](https://github.com/fastc-lang/fastC/milestones).
