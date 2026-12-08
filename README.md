# CDash Status

A GitHub Action that sets CDash status for your commits including Pull Requests.

<img width="781" height="44" alt="cdash_status" src="https://github.com/user-attachments/assets/3f798637-3db7-45d8-af13-88e2d715fd4f" />

[![Release](https://img.shields.io/github/v/release/Kitware/cdash-status)](https://github.com/Kitware/cdash-status/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Usage

```yaml
- uses: Kitware/cdash-status@v3
  with:
    project: "MyProject"
```

## Inputs

| Input        | Description                                  | Required | Default                | Allowed characters                                  |
|--------------|----------------------------------------------|----------|------------------------|-----------------------------------------------------|
| project      | CDash project name                           | Yes      | -                      | letters, digits, space, `.` `_` `-`                 |
| github_token | GitHub token for API access                  | No       | `github.token`         | any (never parsed as code)                          |
| base_url     | CDash site base URL                          | No       | `https://open.cdash.org` | `http(s)://host[:port][/path]`, path: letters, digits, `.` `_` `~` `/` `-` |
| status_name  | GitHub status check name                     | No       | `cdash`                | letters, digits, space, `.` `_` `:` `/` `-`         |

The status is always posted to the repository the workflow runs in
(`github.repository`). Values outside the allowed characters make the action
fail before any request is sent.

The commit SHA is automatically detected based on the event type:
- For pull requests: `github.event.pull_request.head.sha` is used
- For other events: `github.sha` is used

## Example workflow

Put the workflow in its own file, `.github/workflows/cdash-status.yml`. Do not add this job to a workflow that does other work. The job runs with a `statuses: write` token under `pull_request_target`, so keeping it isolated in a dedicated workflow ensures no other job or step shares that trigger or token, which is what keeps this setup secure.

```yaml
name: cdash-status
on:
  push:
  pull_request_target:

permissions:
  contents: read

jobs:
  create_cdash_status:
    runs-on: ubuntu-latest
    permissions:
      statuses: write
    steps:
      - uses: Kitware/cdash-status@v3
        with:
          project: "Your CDASH project"
```

The action does not need the repository contents, so do not add `actions/checkout`
to this job. Checking out the pull request head under `pull_request_target`
while holding a write token is insecure. The action only requires the
`statuses: write` permission, which covers both listing and posting statuses.
Declaring `permissions:` explicitly matters because some
repositories default the token to write access for all scopes, and the block
restricts it to just this one.

### Default policy for `pull_request_target`

GitHub blocks workflows triggered by `pull_request_target` in public repositories that have no applicable Actions event policy (the [default policy](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target)). It does not apply to private or internal repositories, and it does not override a policy you have already configured. GitHub enforces it from December 2, 2026 for repositories that were using the default. In a public repository, the `pull_request_target` trigger in the example above then needs an Actions event policy that explicitly allows it, otherwise the status is not posted for pull requests. Allowing the event is safe here because the workflow never checks out or runs pull request code.

Since the action runs with a write token, consider pinning it to a full commit
SHA (`Kitware/cdash-status@<full-sha>`) instead of a tag such as `@v3`.

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b my-new-feature`
3. Commit your changes using [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat`: add a new feature (MINOR release)
   - `fix`: fix a bug (PATCH release)
   - `docs`: documentation changes only
   - `style`: changes that don't affect code meaning (formatting, whitespace)
   - `refactor`: code change that neither fixes a bug nor adds a feature
   - `perf`: performance improvements
   - `test`: adding or updating tests
   - `build`: changes to build system or dependencies
   - `ci`: changes to CI configuration
   - `chore`: other changes that don't modify src or test files
   - Adding `BREAKING CHANGE:` to the footer triggers a MAJOR release
4. Push to the branch: `git push origin my-new-feature`
5. Submit a pull request

## Semantic Versioning

This project follows [Semantic Versioning](https://semver.org/).
Releases are automatically created when commits are merged to the `release` branch.

- `fix:` commits trigger a PATCH release (1.0.x)
- `feat:` commits trigger a MINOR release (1.x.0)
- Any commit with `BREAKING CHANGE:` in the footer triggers a MAJOR release (x.0.0)

## Authors

- Vicente Bolea <vicente.bolea@kitware.com>

## License

MIT
