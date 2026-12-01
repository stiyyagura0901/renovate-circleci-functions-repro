# 48253

Reproduction for [Renovate discussion 48253](https://github.com/renovatebot/renovate/discussions/48253).

## Current behavior

The `circleci` manager does not extract [CircleCI functions](https://circleci.com/docs/functions/functions-intro/) from the top-level `functions:` block.

In [`.circleci/config.yml`](.circleci/config.yml), Renovate finds the `circleci/node` orb and the `cimg/base` Docker image, but not the `setup-go` function:

```yaml
functions:
  setup-go: github.com/circleci-functions/setup-go@v0.6.0
```

## Expected behavior

Renovate extracts `setup-go` as a `function` dependency, looks it up with the `github-releases` datasource as `circleci-functions/setup-go`, and proposes updating it to the latest release (`v0.7.0` at the time of writing).

## Run with renovatebot/renovate#48258

Renovate built from the PR branch (commit `e2bca5d6f`) was run against this repository with `config:best-practices`:

- [#5](../../pull/5) updates `setup-go` from `v0.6.0` to `v0.7.0`, with release notes. No digest is added.
- The `cimg/base` image is digest-pinned as usual ([#1](../../pull/1)).
- Debug logs: https://gist.github.com/stiyyagura0901/68aabdc82e5096bbde8b93638a878169. The second run sets `prHourlyLimit` and `prConcurrentLimit` to `0` so every PR is created.

## Link to the Renovate issue or Discussion

- Discussion: https://github.com/renovatebot/renovate/discussions/48253
- Pull request: https://github.com/renovatebot/renovate/pull/48258
