<!-- TODO Reviewed ??-??-2026. -->

# TODO

## Hosted verification

On `develop`, `2a1f5d5` landed the README Docker Compose fixes on top of `acf4780` (nightly pin). Earlier commit `625fcf80` passed [CI](https://github.com/john-cd/rust_github_action/actions/runs/49531378934).

## Documentation quick win

Fixed the Docker Compose examples in README.md: each command now invokes `docker compose` and specifies the intended compose files. The test-stage overlay example includes both final and test configurations.
