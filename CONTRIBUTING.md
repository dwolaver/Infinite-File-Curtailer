## Contribution Guidelines
-----------------------

If you would like to contribute code to this project you can do so through GitHub by forking the repository and sending a pull request.

Before Comcast merges your code into the project you must sign the [Comcast Contributor License Agreement (CLA)](https://gist.github.com/ComcastOSS/a7b8933dd8e368535378cda25c92d19a).

If you haven't previously signed a Comcast CLA, you'll automatically be asked to when you open a pull request. Alternatively, we can e-mail you a PDF that you can sign and scan back to us. Please send us an e-mail or create a new GitHub issue to request a PDF version of the CLA.

### Change workflow

Changes to this project use [OpenSpec](https://github.com/Fission-AI/OpenSpec). Each change goes through these steps on its own branch:

1. Propose the change in `openspec/changes/<name>/`, and have the proposal reviewed before writing code.
2. Implement it and open a pull request against `master`.
3. After the pull request is reviewed, archive the change on the same branch.
4. Squash merge, so that the code, spec and archive land as one commit.

The `archive-check` check must pass before a pull request can be merged. It fails while the pull request adds or modifies files in a change that isn't archived, so expect it to fail during review.

If a change has work that can only happen after merge, add the `merge-before-archive` label to its pull request. The label passes `archive-check` only. Archive the change in a later pull request.

For more details about contributing to GitHub projects see
http://gun.io/blog/how-to-github-fork-branch-and-pull-request/

