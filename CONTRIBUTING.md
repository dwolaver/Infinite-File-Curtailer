## Contribution Guidelines
-----------------------

*Modified by dwolaver. See the git history for changes.*

If you would like to contribute code to this project you can do so through GitHub by forking the repository and sending a pull request.

Contributions are accepted under the [Apache License 2.0](LICENSE), as section 5 of the license describes. No separate agreement is needed.

Report bugs on the [issues page](https://github.com/dwolaver/Infinite-File-Curtailer/issues). Planned work is listed in the [roadmap](ROADMAP.md).

### Change workflow

Changes to this project use [OpenSpec](https://github.com/Fission-AI/OpenSpec). Each change goes through these steps on its own branch:

1. Propose the change in `openspec/changes/<name>/`, and have the proposal reviewed before writing code.
2. Implement it and open a pull request against `master`.
3. After the pull request is reviewed, archive the change on the same branch.
4. Squash merge, so that the code, spec and archive land as one commit.

The `archive-check` check must pass before a pull request can be merged. It fails while the pull request adds or modifies files in a change that isn't archived, so expect it to fail during review.

If a change has work that can only happen after merge, add the `merge-before-archive` label to its pull request. The label passes `archive-check` only. Archive the change in a later pull request.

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

