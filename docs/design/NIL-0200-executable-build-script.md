# NIL-0200: Preserve the nilcheck build script's executable mode

- **Status:** Implemented
- **Scope:** `exec-nilf-check` at `framework/nilcheck`

## Context

The framework stored `scripts/build.sh` with mode 100755. The split kept
the file contents but lost the executable bit. A fresh POSIX clone could
no longer run the documented build command. The guide also described a
native vector layout failure that the current compiler accepts.

## Decision

Track the executable mode in this unit. Keep the Bash interpreter and the
bundled build as the default. Document the LLVM route and the difference
in how applications receive command-line arguments.

## Tradeoffs

This preserves direct invocation on file systems that support Unix modes.
Other environments can still pass the script to Bash explicitly. A successful
scan covers this program's record layout on the tested host. Other native
layouts and hosts require their own checks.

## Verification

Set `NIL_SDK` to an LLVM-enabled SDK. Run from the unit root.

```sh
test -x scripts/build.sh
./scripts/build.sh
./build/nilcheck -- src/main.ny
./scripts/build.sh --native
./build/nilcheck src/main.ny
```

The Linux x86-64 development SDK built from framework revision `7666887`
scanned the file with zero findings through both routes. Rebuild the
default executable after this test if the bundle is needed.
