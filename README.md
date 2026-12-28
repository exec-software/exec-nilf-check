# nilcheck

`nilcheck` checks Ny and Matrix source files for formatting issues and
possible secrets. It can apply mechanical fixes and emit CI diagnostics.
Give it a file or a directory. Directory scans select `.ny` and `.matrix`
files and skip build output and vendored trees.

## Check a project

Run these commands from the component root, mounted at `framework/nilcheck/`
in NIL Framework. The Bash build script uses the framework's `sdk/` by
default. For a standalone checkout, set `NIL_SDK` to an installed SDK root.

```sh
./scripts/build.sh
./build/nilcheck -- src/main.ny
./build/nilcheck -- --format=ci --profile=profiles/ci.nildata src/
./build/nilcheck -- --fix src/
```

The bundled interpreter consumes the first `--`. Review findings before
using `--fix`, which modifies matching files in place.

| Status | Meaning |
| --- | --- |
| 0 | clean, or only findings below the failing level |
| 1 | at least one finding at or above the failing level |
| 2 | the invocation or the profile was wrong |

An invalid profile reports the affected key and exits with status 2.

### Formatting rules, with `--fix`

`style.tab-indent`, `style.trailing-whitespace`, `style.final-newline`,
`style.carriage-return`, `style.byte-order-mark`, `style.line-length`.

These checks cover file bytes and whitespace. When expanding indentation,
`--fix` preserves tabs used for alignment inside a line or in a string.
The formatter tests check each rewritten file against the same profile.

### Secret scanning

`secret.github-token`, `secret.github-app-token`,
`secret.github-fine-grained-token`, `secret.aws-access-key`,
`secret.slack-token`, `secret.private-key`, `secret.json-web-token`,
`secret.url-credentials`, `secret.assigned-credential`.

The compiler checks the pattern declarations in
[secrets.ny](src/secrets.ny). Review potential matches, including explicit
placeholders such as `password = "<placeholder>"` and template values such as
`password = "{{ vault }}"`. A match alone cannot determine whether the value
is a credential.

To document a known false positive, name the rule on the affected line.

```ny
const password = "<placeholder>"  # nilcheck:allow secret.assigned-credential
```

A bare `nilcheck:allow` suppresses every rule on that line only. There is
no file-wide suppression.

## Profiles

A profile is NILData, with the same `schema is` discipline as
`nil.project.v1`. Absent keys fall back to the house defaults, so a profile
says only what it changes. A key that is present but the wrong shape is an
error rather than a fallback.

```
nildata 1
object
  schema is "nilcheck.profile.v1"
  name is "nil-ny"
  style is an object
    indentWidth is 4
    maxLineLength is 100
    allowTabIndent is false
    requireFinalNewline is true
    allowTrailingWhitespace is false
    allowCarriageReturn is false
  end object
  rules is an object
    disabled is an array
      item is "style.line-length"
    end array
  end object
end object
```

The [profiles](profiles/) directory contains `nil-ny`, `nil-matrix`,
`house-c`, `house-rust` and `ci`. The house profiles share the current
mechanical settings and can evolve independently.

## Scope

The following checks require additional analysis and have no active profile keys.

- Brace placement, including the house's modified K&R for C-family source.
- Naming rules, including snake_case for project-defined identifiers.
- Import ordering and unused-import removal.
- Package scanning for dependency advisories.
- Cross-file analytics and dead-code detection.

The formatter limits automatic edits to mechanical changes. Structural
changes would require a separate review step.

## Native compilation

An LLVM-enabled SDK can build a native executable with the standalone
compiler, assembler and linker. From this unit's root, run

```sh
./scripts/build.sh --native
./build/nilcheck src/main.ny
```

The native build replaces `build/nilcheck`. It receives arguments directly.
To switch back to the bundled interpreter, run `./scripts/build.sh` and use
`./build/nilcheck -- src/main.ny`. Both builds were checked on Linux x86-64
with the [framework at 7666887](https://github.com/exec-software/exec-nilf/tree/76668871ca2a4da85434397f6640cb777ea52cdb).
The native check exercised a vector of findings in the scanner's record
layout. See the [build script decision](docs/design/NIL-0200-executable-build-script.md)
for the checks and their scope.

The scanner keeps findings in typed records. A profile stores its disabled
rule IDs in one space-delimited string because IDs contain no spaces. Paths
can contain spaces, so the scanner reads each path from the original argument
list when needed.

## Source package

[NIL Framework](https://github.com/exec-software/exec-nilf) mounts this
unit at `framework/nilcheck`. The [Execute project](djinn.nilf-check.nildata) and
[version](version) identify the source archive independently of SDK releases.

With the [Execute starter kit](https://github.com/exec-software/exec) CMake
driver installed, set `DJINN` to its `.execute/djinn.an` launcher. Run these
commands from this repository to inspect the unit and package its sources.

```sh
"$DJINN" inspect --project .
"$DJINN" package --project .
```

Find the archive in `.execute/djinn-void/packages/`. For integration testing,
use a framework checkout that pins this revision. The framework build supplies the shared toolchain. This component has no dedicated CMake target.
Run the following from the framework root with its build prerequisites installed.

```sh
python3 scripts/nilf_units.py verify
cmake -S . -B build -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build --output-on-failure --no-tests=error
```

See the [source packaging decision](docs/design/NIL-0181-version-framework-source-units.md)
for provenance and compatibility checks. Submit source changes here and
update the framework pin in a separate review.

[Contributors](contributors.md) · [MIT license](LICENSE) · [Security](SECURITY.md) · [Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)
