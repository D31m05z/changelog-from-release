Automate changelog updates with [GitHub Actions][gh-actions]
============================================================
![Release version][release-badge]

This directory is an action for [GitHub Actions][gh-actions] to automate changelog updates.
It updates the changelog file, makes a commit and pushes it to the remote.

```yaml
name: On release published
on:
  release:
    types: [published]

jobs:
  changelog:
    name: Update changelog
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
        with:
          ref: main
      - uses: rhysd/changelog-from-release/action@v3
        with:
          file: CHANGELOG.md
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

`file` is a file path for changelog and `github_token` is a GitHub API token to retrieve releases.
Some other inputs are offered for customizing the behavior. Please read [action.yml](./action.yml)
for more details.

Note that `actions/checkout@v3` does not fetch branches by default. In above example, `ref: main`
is specified as input to fetch `main` branch. The generated changelog will be pushed to the branch.

If you enable [protected-branch][], this action cannot push a commit directly to the branch. Instead,
use `pull_request` input to create a pull request to update the changelog.

```yaml
- uses: rhysd/changelog-from-release/action@v3
  with:
    file: CHANGELOG.md
    github_token: ${{ secrets.GITHUB_TOKEN }}
    pull_request: true
```

## Bypassing Repository Rulesets with GitHub App

For repositories with strict rulesets that prevent direct pushes, you can use a GitHub App to bypass these restrictions. This requires:

1. Creating a GitHub App with appropriate permissions
2. Installing the app to your repository
3. Adding the app as a bypass actor in your repository's rulesets
4. Using the app's credentials in the workflow

### Step-by-Step Setup

#### 1. Create and Configure GitHub App

1. Go to your GitHub organization/account settings
2. Navigate to "Developer settings" > "GitHub Apps"
3. Click "New GitHub App"
4. Configure the app with:
   - **Repository permissions:**
     - Contents: Write
     - Metadata: Read
     - Pull requests: Write (if using pull_request mode)
   - **Subscribe to events:** (optional)
     - Release

#### 2. Install App and Configure Bypass

1. Install the GitHub App to your repository
2. Go to repository "Settings" > "Rules" > "Rulesets"
3. Edit your ruleset and add the GitHub App as a "Bypass actor"
4. Save the ruleset changes

#### 3. Store App Credentials

Add these secrets to your repository:
- `GITHUB_APP_ID`: Your GitHub App ID
- `GITHUB_APP_PRIVATE_KEY`: Your GitHub App's private key

#### 4. Complete Workflow Example

```yaml
name: Update Changelog with Ruleset Bypass
on:
  release:
    types: [published]

jobs:
  changelog:
    name: Update changelog
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          ref: main

      # Generate GitHub App token
      - uses: actions/create-github-app-token@v1
        id: app-token
        with:
          app-id: ${{ vars.GITHUB_APP_ID }}
          private-key: ${{ secrets.GITHUB_APP_PRIVATE_KEY }}

      # Get the GitHub App user ID for proper email format
      - name: Get GitHub App User ID
        id: get-user-id
        run: echo "user-id=$(gh api "/users/${{ steps.app-token.outputs.app-slug }}[bot]" --jq .id)" >> "$GITHUB_OUTPUT"
        env:
          GH_TOKEN: ${{ steps.app-token.outputs.token }}

      # Update changelog with bypass credentials
      - uses: rhysd/changelog-from-release/action@v3
        with:
          file: CHANGELOG.md
          github_token: ${{ steps.app-token.outputs.token }}
          committer_username: ${{ steps.app-token.outputs.app-slug }}[bot]
          committer_email: ${{ steps.get-user-id.outputs.user-id }}+${{ steps.app-token.outputs.app-slug }}[bot]@users.noreply.github.com
          commit: true
          push: true
          pull_request: false
```

### Input Parameters for Bypass

- `committer_username`: The GitHub App bot username (format: `{app-slug}[bot]`)
- `committer_email`: The GitHub App bot email (format: `{user-id}+{app-slug}[bot]@users.noreply.github.com`)

When these parameters are provided, the action will:
- Use the specified committer identity for git commits
- Use token-based authentication instead of username/password
- Allow the GitHub App to bypass repository rulesets if configured properly

Real-world usage example of this action is ['Post release' job of this repository](../.github/workflows/post-release.yml).
Please see [the workflow logs][ci-logs] to know how it runs.

[gh-actions]: https://github.com/features/actions
[release-badge]: https://img.shields.io/github/v/release/rhysd/changelog-from-release.svg
[ci-logs]: https://github.com/rhysd/changelog-from-release/actions/workflows/post-release.yml
[protected-branch]: https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/defining-the-mergeability-of-pull-requests/about-protected-branches
