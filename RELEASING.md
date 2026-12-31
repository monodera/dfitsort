# Releasing

`cargo release` bumps the version, commits, tags and pushes. The tag starts
[`release.yml`](.github/workflows/release.yml), which does the rest: tests,
binaries, the GitHub release, and publishing `dfitsort-core` and `dfitsort` to
crates.io. No crates.io token is needed on your machine.

## Steps

1. Install [cargo-release](https://github.com/crate-ci/cargo-release) if you do
   not have it:

   ```sh
   cargo install --locked cargo-release
   ```

2. Update `main` and make sure its CI run passed:

   ```sh
   git switch main
   git pull
   gh run list --workflow ci.yml --branch main --limit 1
   ```

3. Preview the release. Use `minor` instead of `patch` for new features.

   ```sh
   cargo release patch
   ```

4. Release:

   ```sh
   cargo release patch --execute
   ```

   This pushes straight to `main`, so it needs an account that can bypass the
   branch's required checks. cargo-release prints "Publishing dfitsort-core,
   dfitsort", but `publish = false` in `release.toml` means it uploads nothing.

5. Watch the workflow, then check both crates on crates.io
   ([dfitsort](https://crates.io/crates/dfitsort),
   [dfitsort-core](https://crates.io/crates/dfitsort-core)):

   ```sh
   gh run list --workflow release.yml --limit 1
   gh run watch <run-id>
   ```

## If the workflow fails

Release tags cannot be moved or deleted, GitHub releases are immutable, and a
crates.io version cannot be uploaded twice.

- **Temporary error, or crates.io rejected the login, and neither crate was
  published:** fix the cause and run `gh run rerun <run-id> --failed`.
- **The code or the workflow needs a fix, or only one crate was published:** fix
  it on `main` and release the next patch version.

## crates.io setup

Publishing uses [Trusted Publishing](https://crates.io/docs/trusted-publishing):
crates.io gives the workflow a short-lived token. Both crates need the same
GitHub publisher under Settings > Trusted Publishing:

| Field | Value |
|---|---|
| Repository owner | `monodera` |
| Repository name | `dfitsort` |
| Workflow filename | `release.yml` |
| Environment | (empty) |

Update these if the repository or the workflow file is renamed. A new crate must
be published once with an API token before it can use Trusted Publishing.
