# bglob_parent

A Blood library that returns the fixed directory at the start of a glob pattern. A tool can begin its search there and skip the rest of the tree: for `src/app/**/*.blood`, that is `src/app`.

## Install

```sh
blood pkg add github:ueberBrot/bglob_parent@v0.0.1
```

The library needs no capabilities and has no dependencies. It is tested with Blood 0.0.26 on macOS and Linux. Windows is untested.

## Example

This is [`examples/basic_tests.blood`](examples/basic_tests.blood). It walks the directory from `bglob_parent` and matches each file against the whole pattern. The walk and the matcher come from Blood's own `walk` package.

```blood
namespace examples.basic

/// The files that match `pattern`, without symlinks. By default, `walk` skips hidden and ignored files. A
/// directory that is missing or can't be read gives no files; its path is then in `entries.all_errors()`.
/// `next` also skips names that are not UTF-8, without an error.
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
        assert bglob_parent.dir("examples/*_tests.blood") == "examples"
        assert find("examples/*_tests.blood")? == ["examples/basic_tests.blood"]
        assert find("*/basic_tests.blood")? == ["examples/basic_tests.blood"]
        assert find("./*/basic_tests.blood")? == ["./examples/basic_tests.blood"]
    }
}
```

## Behavior

```blood
pub fn dir(pattern: str) -> str
```

The syntax is that of `walk.Glob.parse` in Blood 0.0.26. Paths are relative to the root of the search, and `.` is that root. Every path that the pattern matches lies in the returned directory, except:

- an absolute path, if the result is `.`. `{//src,lib}/*` also matches `/src/x`.
- a path with a `..` after the directory. `{src,../lib}/*` gives `.` and also matches `../lib/x`. `src/*/x` gives `src` and also matches `src/../x`.

| Pattern | Directory | Reason |
|---|---|---|
| `src/app/**/*.blood` | `src/app` | The directory ends before the first part with a `*`, `?`, `[` or `{`. |
| `{src,lib}/*` | `.` | The first part has a special character. |
| `src/main.blood` | `src` | The last part is never included. |
| `*.blood`, `main.blood`, `src/` | `.` | Without a `/` before the end, a pattern matches names at any depth. |
| `/src/*` | `src` | One leading `/` ties the pattern to the root of the search. |
| `//src/*` | `/src` | In `walk`, this is how a pattern matches absolute paths. |
| `//*` | `/` | The filesystem root. |
| `src//*` | `src` | The directory has no trailing `/`. |
| `src/../lib/*` | `src/../lib` | `.` and `..` stay as written, because `walk` compares them as text. |
| `a\*b/*` | `a*b` | Escaped characters lose their `\`. |
| `!src/*` | `src` | A leading `!` is ignored. |
| an empty text | `.` | It matches nothing. |

- `dir` can't fail, because `walk` accepts every text as a pattern. An unclosed `[` or `{` and an empty `{}` are ordinary text in `walk`, but the directory still ends before them. The result can then be a parent of the exact directory.
- The directory may not exist.
- Do not use the result with `walk.Glob.parse_case_insensitive`. There, `SRC/*` also matches paths in `src`.
- `\` is always an escape character and never a path separator.

## License

[ISC](LICENSE)
