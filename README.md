# little-monkey-ci

Runs the macOS checks of [Little Monkey](https://github.com/sarollahi/little-monkey).

There is no app code here. The CI of `sarollahi/little-monkey` starts the one
workflow in this repository with a commit id, and waits for the result. The test
steps are part of that commit, in its `.github/actions/` folder.

Issues and pull requests belong in
[sarollahi/little-monkey](https://github.com/sarollahi/little-monkey). How this
works: [docs/macos-ci-helper.md](https://github.com/sarollahi/little-monkey/blob/develop/docs/macos-ci-helper.md).

This repository holds no secrets, and should stay that way: it runs code from
branches that nobody has reviewed yet.
