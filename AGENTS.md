# Working on bglob_parent

This is a Blood package (`package.blood` and `.blood` files). Read `.agents/skills/blood/SKILL.md` before you change Blood code. `blood guide list` shows the topics of the built-in guide.

Before you finish, run:

```sh
blood check --all-errors
blood lint
blood test
```

A Stop hook runs the same commands when `.blood` files, `package.lock` or `blood-lint.json` have uncommitted changes. Blood 0.0.26 has no formatter, so match the code around your change.

- Do not commit symlinks. Blood refuses to install a package from a Git repository that contains one. That is why `CLAUDE.md` and `.claude/skills/blood/SKILL.md` are small files that point to the real ones.
- Write examples as tests in `examples/*_tests.blood`, each with its own namespace. A `main` that prints needs the `Stdio` capability, and then everyone who installs the library must grant it.
- The pattern syntax is that of `walk.Glob.parse` in Blood's `walk` package. Read `glob.blood` and `glob/` there before you change how a pattern is read. `blood pkg info walk` shows the version.
- Check each expected directory against the real matcher, as `check_dir` in the tests does.
- Keep `walk` and `verify` in `test_deps`. The library itself has no dependencies and `caps: []`.
- If you change the behavior, update the doc comment of `dir` and the README.
- If you change `toolchain` in `package.blood`, add the new checksums to `.github/blood-checksums.txt`. Then run `blood pkg update`, because `walk` and `verify` follow the compiler version, and read the changes in the glob syntax of `walk`.
- After a change in `.github/`, run `actionlint` and `zizmor .github`.
- Do not push, tag or publish without approval from the maintainer.
