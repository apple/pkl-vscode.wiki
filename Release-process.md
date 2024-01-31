1. On branch `main`
    1. run `git merge --ff-only dev`
    1. Push to origin
1. Wait for CI job to complete
1. On branch `dev`:
    1. Add a new version to the changelog with (UNRELEASED) as its date
    1. package.json: Change version to next version
    1. package-lock.json: Change version to next version
    1. Commit with message "Start next dev iteration"
    1. Push to origin