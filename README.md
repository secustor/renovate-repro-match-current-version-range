# Reproduction: `matchCurrentVersion` range inverted under `semver-coerced` versioning

`renovate.json` extracts `cli/cli` at `v2.40.0` through a regex custom manager. The `github-releases` datasource uses the default `semver-coerced` versioning.

The package rule sets `matchCurrentVersion: "<2.41.0"` and `groupName: "below-2.41.0"`, which changes the branch name when the rule matches.

## Expected

The rule matches `v2.40.0`, so the update branch is `renovate/below-2.41.0`.

## Actual

The rule does not match, so the branch is `renovate/cli-cli-2.x`. `semver-coerced` coerces the range `<2.41.0` into the version `2.41.0`, so the matcher treats it as an exact version and matches only `2.41.0`.

## Run it

```sh
LOG_LEVEL=debug renovate --platform=local --dry-run=lookup
```

Look for `"branchName"` on the `cli/cli` update in the debug output.
