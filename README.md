> **Moved.** This guard is now `holdfast` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# holdfast

**Tar archives extracted with the `data` filter — tar-slip path traversal proven blocked both ways in CI.**

`TarFile.extractall(dest)` **trusts the archive**: a member named `../escape` or
`/etc/cron.d/x` is written outside the destination, and symlink/device members
can do worse (tar-slip). Python 3.12+ ships extraction **filters**;
`filter="data"` refuses members that would land outside the destination and
strips dangerous metadata. `holdfast` extracts a malicious tar both ways against
the real `tarfile` module, proving the escape and its prevention on every push.

```
member name: "../escape.txt"
extract_unsafe(tar, dest)   ─► writes ../escape.txt OUTSIDE dest   → TAR-SLIP (the risk)
extract_safe(  tar, dest)   ─► tarfile.FilterError, nothing escapes → BLOCKED
extract_safe(  normal tar)  ─► sub/file.txt written inside dest     → OK
```

(Bare `extractall` is deprecated and becomes safe-by-default only in Python 3.14;
until then you must pass the filter. `extract_unsafe` here uses
`filter="fully_trusted"` to model the trusting path without the deprecation
noise — it is exactly as vulnerable.)

## How it works

[`holdfast.py`](holdfast.py):

- **`extract_safe(tar, dest)`** — `tar.extractall(dest, filter="data")`. The
  `data` filter blocks absolute paths and `..` escapes (raising
  `tarfile.FilterError` / `OutsideDestinationError`), and neutralizes unsafe
  symlink/device/setuid members.
- **`extract_unsafe(tar, dest)`** — `extractall` with `fully_trusted`, included
  only to demonstrate the traversal.

## Run it

Requires Docker.

```bash
bash tests/run_tar.sh
```

Expected tail:

```
 holdfast tar extraction: 6 passed, 0 failed
```

## Layout

```
holdfast.py            extract_safe (filter='data') + extract_unsafe (the demo)
tests/test_holdfast.py the two-way proof (a '../' member escapes under bare extractall, then refused; normal member extracts)
tests/run_tar.sh       runs it in a pinned Python image against real tarfile
.github/workflows/     CI: the tar-extraction proof + shellcheck
```

## Limits (what this does and does not prove)

- **Pass the filter explicitly until 3.14.** On 3.9–3.13 the default is the old
  trusting behaviour (with a warning on 3.12+); don't rely on the version default,
  set `filter="data"`.
- **`data` is the strict choice for untrusted input.** It drops/relocates
  symlinks, device nodes, and setuid bits; use `tar` (looser) only for archives
  you trust, and write a custom filter if you need something in between.
- **Cap size and count too.** A safe path doesn't stop a decompression bomb or a
  million tiny files; pair with ratio/size/count limits (companion `ration` and
  `brim` repos). This is the sibling of the zip repo (`corral`) for tar archives.
- **`extract_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
