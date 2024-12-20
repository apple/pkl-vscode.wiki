## Pre-requisites

1. CI build is green.

## Release

1. Bump the version on `docs/modules/antora.yml` and `package.json`.
1. Run `npm install --package-lock-only` to update the version on `package-lock.json`.
1. Create the changelog for the new version on `changelog.adoc`.
1. Create a "Prepare release x.x.x" commit with the above changes and open a PR to `main`.
1. Get the PR approved and merged.
1. For a new minor version, create a new branch (for a patch release, switch to branch) `release/x.x` based on `main` (for a patch release, merge/cherry-pick) and push it upstream.
1. `git tag -a x.x.x -m "Release version x.x.x"`
1. `git push upstream refs/tags/x.x.x`
1. Wait for CI job to complete
1. Make sure the `pkl-lang.org` CI built these changes and they are showing in the website.