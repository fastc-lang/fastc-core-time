# fastc-core-time has moved

**This package now lives in [fastc-lang/fastc-core](https://github.com/fastc-lang/fastc-core/tree/main/packages/time), in the directory `packages/time`**, with its full git history. Its code, issues, pull requests, CI and releases are there.

Add it from there:

```bash
fastc add https://github.com/fastc-lang/fastc-core --path packages/time --name fastc_core_time
```

`--path` needs fastC main (unreleased, milestone 2.0). With fastC 1.5 or earlier, clone fastc-core and use a path dependency: `fastc_core_time = { path = "../fastc-core/packages/time" }`.

This repository is no longer maintained and will be removed. A `fastc.toml` or `fastc.lock` entry that points at it stops working then: add the package again from fastc-core.

## License

MIT, see [LICENSE](LICENSE).
