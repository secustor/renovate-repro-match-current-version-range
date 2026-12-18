# Reproduction: `matchCurrentVersion` range inverted under `semver-coerced` versioning

`renovate.json` extracts `cli/cli` at `v2.40.0` through a regex custom manager. The `github-releases` datasource uses the default `semver-coerced` versioning.

The package rule sets `matchCurrentVersion: "<2.41.0"` and adds the label `below-2.41.0`.

## Expected

The rule matches `v2.40.0`, so the update gets the `below-2.41.0` label.

## Actual

The rule does not match. `semver-coerced` coerces the range `<2.41.0` into the version `2.41.0`, so the matcher treats it as an exact version and matches only `2.41.0`.

## Run it

```sh
LOG_LEVEL=debug renovate --platform=local --dry-run=full
```

Look for `"labels"` on the `cli/cli` update in the debug output.
