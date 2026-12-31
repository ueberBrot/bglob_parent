# bglob_parent

[![BloodPkg](https://bloodpkg.org/badge/ueberbrot/bglob_parent.svg)](https://bloodpkg.org/pkg/ueberbrot/bglob_parent/)

A Blood library that returns the fixed directory at the start of a glob pattern, such as `src/app` for `src/app/**/*.blood`. Start your search there and skip the rest of the tree.

> [!WARNING]
> **Do not use `bglob_parent` in production.**
>
> It is written in [Blood](https://github.com/anomalyco/blood), a new language that is not stable yet. The API can change without notice. Nobody has reviewed the security of Blood or `bglob_parent`.

## Install

```sh
blood pkg add github:ueberBrot/bglob_parent@v0.0.1
```

You need Blood 0.0.28. The library has no dependencies and needs no capabilities. It is tested on macOS and Linux, but not on Windows.

The example also needs Blood's `walk` package.

## Example

```blood
namespace examples.basic

/// The files that match `pattern`. Below the directory where the search starts, it leaves out symlinks and,
/// by default, hidden and ignored files. A directory that is missing or can't be read gives no files; its
/// path is then in `entries.all_errors()`. `next` also skips names that are not UTF-8, without an error.
priv fn find(pattern: str) -> Vec<str> needs { std.sys.Fs } fails { std.Malformed } {
    let glob = walk.Glob.parse(pattern)
    let dir = bglob_parent.dir(pattern)
    let entries = walk.Walk.new(walk.Options.from_strs([dir.clone()]))
    let found: Vec<str> = []
    while entries.next() is .Some(entry) {
        // In the root, `path` starts with `./` and `rel` does not. `walk` compares them as text.
        // Other spellings, such as `src//*` or `{./a,b}/x`, can miss files here.
        let path = if dir == "." && !pattern.starts_with("./") { entry.rel.to_str()? } else { entry.path.to_str()? }
        if entry.kind == .File && glob.matches(path, .File) { found.push(path) }
    }
    found
}

test "search only the directory that the pattern names" {
    provide { std.sys.Host } {
        assert bglob_parent.dir("src/examples/*_tests.blood") == "src/examples"
        assert find("src/examples/*_tests.blood")? == ["src/examples/basic_tests.blood"]
        assert find("*/examples/basic_tests.blood")? == ["src/examples/basic_tests.blood"]
        assert find("./*/examples/basic_tests.blood")? == ["./src/examples/basic_tests.blood"]
    }
}
```

## Directory of a pattern

```blood
pub fn dir(pattern: str) -> str
```

The pattern has the syntax of `walk.Glob.parse`. The result is relative to the root of the search, and `.` is that root. Only a pattern for absolute paths, such as `//src/*`, gives an absolute directory.

| Pattern | Directory | Reason |
|---|---|---|
| `src/app/**/*.blood` | `src/app` | The directory ends before the first part with a `*`, `?`, `[` or `{`. |
| `{src,lib}/*` | `.` | The first part has a special character. |
| `src/main.blood` | `src` | The last part is never included. |
| `*.blood`, `main.blood`, `src/` | `.` | Without a `/` before the end, a pattern matches names at any depth. |
| `/src/*` | `src` | One leading `/` ties the pattern to the root of the search. |
| `//src/*` | `/src` | In `walk`, this is how a pattern matches absolute paths. |
| `src/../lib/*` | `src/../lib` | `.` and `..` stay as written. |
| `a\*b/*` | `a*b` | Escaped characters lose their `\`. |
| `!src/*` | `src` | A leading `!` is ignored. |

`dir` never fails. The directory may not exist.

## Limits

- Two kinds of matches can lie outside of the directory: absolute paths if the result is `.`, as for `{//src,lib}/*`, and paths with a `..` after the directory, as for `{src,../lib}/*`.
- Do not use the result with `walk.Glob.parse_case_insensitive`. There, `SRC/*` also matches paths in `src`.
- `\` is always an escape character, never a path separator.

## License

[ISC](LICENSE)
