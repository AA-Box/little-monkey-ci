# little-monkey-ci

Runs the heavy checks of [Little Monkey](https://github.com/sarollahi/little-monkey)
on Linux, Windows and macOS.

There is no app code here. The CI of `sarollahi/little-monkey` starts
`checks.yml` with a commit id and a list of checks, and waits for the result. The
test steps are part of that commit, in its `.github/actions/` folder.

`macos.yml` runs a single macOS check. Commits from before `checks.yml` still
start it.

Issues and pull requests belong in
[sarollahi/little-monkey](https://github.com/sarollahi/little-monkey). How this
works: [docs/ci-helper.md](https://github.com/sarollahi/little-monkey/blob/develop/docs/ci-helper.md).

This repository holds no secrets, and should stay that way: it runs code from
branches that nobody has reviewed yet.

For the same reason only commits that are already on `develop` can save caches.
All other runs get a token that can only read them.
