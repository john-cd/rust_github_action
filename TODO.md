<!-- TODO Reviewed ??-??-2026. -->

# TODO

## Hosted verification

On `develop`, the current head is `acf47804` with the nightly pin. No push-event run is recorded for that head yet; the latest successful [CI](https://github.com/john-cd/rust_github_action/actions/runs/49531378934) is for earlier commit `625fcf80`. The documentation correction below will trigger current-head CI.

## Documentation quick win

Fixed the Docker Compose examples in README.md: each command now invokes `docker compose` and specifies the intended compose files. The test-stage overlay example includes both final and test configurations.
