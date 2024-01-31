## Pre-requisites

1. Changelog updated and merged into main
2. CI builds green

## Release

1. `git tag -a x.x.x -m "Release version x.x.x"
1. `git push x.x.x`
1. Wait for CI job to complete
1. On branch `main`:
    1. Add a new version to the changelog with (UNRELEASED) as its date
    1. package.json: Change version to next version
    1. package-lock.json: Change version to next version
    1. Commit with message "Start next dev iteration"
    1. Push to origin