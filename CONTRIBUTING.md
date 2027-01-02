## Contribution Guidelines
-----------------------

*Modified by dwolaver. See the git history for changes.*

If you would like to contribute code to this project you can do so through GitHub by forking the repository and sending a pull request.

Contributions are accepted under the [Apache License 2.0](LICENSE), as section 5 of the license describes. No separate agreement is needed.

Report bugs on the [issues page](https://github.com/dwolaver/Infinite-File-Curtailer/issues). Planned work is listed in the [roadmap](ROADMAP.md).

### Change workflow

Changes to this project use [OpenSpec](https://github.com/Fission-AI/OpenSpec). Each change goes through these steps on its own branch:

1. Propose the change in `openspec/changes/<name>/`, and open a pull request against `master` with the proposal alone.
2. After the proposal is approved, implement it on the same pull request.
3. After the implementation is reviewed, archive the change on the same branch.
4. Squash merge, so that the code, spec and archive land as one commit.

The `archive-check` check must pass before a pull request can be merged. It fails while the pull request adds or modifies files in a change that isn't archived, so expect it to fail until the change is archived.

If a change has work that can only happen after merge, add the `merge-before-archive` label to its pull request. The label passes `archive-check` only. Archive the change in a later pull request.

The `build` check must pass too. It builds curtail on Ubuntu 22.04 and 24.04, installs it, and runs the installed program. Compiler warnings fail this check, although they don't fail a normal build. To see them as errors on your machine, build with:

```
cmake -B build -DCMAKE_C_FLAGS=-Werror
cmake --build build
```

### Source layout

| Directory | Contents |
|---|---|
| `include/` | The public header, which is installed |
| `src/common/` | Code that the program and the library each compile, and its private header |
| `src/lib/` | The library |
| `src/cli/` | The command line program, which doesn't use the library |

Use `git log --follow` to see a file's history from before it was moved here.

### Secrets

Never commit a password, key or token. The `secret-scan` check runs [Gitleaks](https://github.com/gitleaks/gitleaks) on every pull request, and must pass before it can be merged. It covers every commit, including ones whose content was removed later.

To catch a secret before it leaves your machine, install the optional hook. It needs [pre-commit](https://pre-commit.com), and its first run takes a little longer:

```
pre-commit install
```

If the check or the hook finds a real secret:

1. If it was pushed, revoke it first. Removing it from the repository doesn't undo the exposure.
2. Remove it from the commit that added it, by amending or rebasing. Removing it in a later commit isn't enough.

If the finding isn't a secret, allow it in one of these ways:

- Add a `gitleaks:allow` comment to the line, in the commit that adds the line.
- If the line can't hold a comment, or is already on `master`, add a `file:rule:line` entry to `.gitleaksignore`, such as `src/example.c:generic-api-key:12`. Leave out the commit hash that Gitleaks shows at the start of the fingerprint, because a squash merge changes it.

### License

This project is a modified version of an Apache-2.0 work. Every change must keep to the license:

- Keep `LICENSE`, `NOTICE` and every existing copyright header as they are. You can add your own attribution alongside them, but not in place of them.
- Add a change notice to each original file you modify, unless it already has one. A moved file keeps its header, and needs the notice only if its content changes too.

An original file is one that existed at commit `1d7b1b9`. The notice is always this text:

```
Modified by dwolaver. See the git history for changes.
```

| File | Where the notice goes |
|---|---|
| C source and headers | In its own `/* ... */` comment, directly after the copyright header |
| Build files | In a `#` comment, directly after the copyright header |
| Markdown | In italics, directly under the title |

To list the original files that have been modified, moved or removed:

```
git diff -M --name-status --diff-filter=MRD 1d7b1b9
```

- `M`, or `R` with a number below 100: the file was modified, so it needs the notice.
- `R100`: the file was only moved, so it needs no notice.
- `D`: the file was removed, or it was moved and changed too much for git to match it. If any of its content is now in another file, that file needs both the original header and the notice.

### More information

For more details about contributing to GitHub projects see
http://gun.io/blog/how-to-github-fork-branch-and-pull-request/

