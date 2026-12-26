# GitHub Language Rankings

The purpose of this project is to generate a “most used languages” breakdown for a GitHub user by aggregating the languages reported across their public repositories and rendering the result as a chart PNG file (`visualization.png`).

This repository is intentionally self-contained: the code avoids requiring external links or relying on self-hosted servers.

## What it does

- Fetches a user’s repositories from the GitHub API
- For each repo, fetches its language byte counts (`languages_url`)
- Sums language usage across all repos
- Produces a “top languages + Other” chart and saves it to `visualization.png`

## Requirements

The GitHub `workflow.yml` file manages the necessary requirements. If run outside GitHub, this project requires: 
- Python 3
- Python packages:
    - `requests`
    - `matplotlib`

## Configuration

1. Fork the repository
2. Add a raw content URL pointed at the visualization.png file to any GitHub README.md, e.g., `![Alt Text](https://raw.githubusercontent.com/<username>/<repository>/<branch>/visualization.png)`

That's it!

## How it stays up to date

A push only triggers workflows in the repository that was pushed to, so pushing to a different project cannot trigger this repository's workflow. To still pick up changes in other repositories, the workflow also runs:

- on an hourly schedule (it regenerates the chart and only commits `visualization.png` if it changed), and
- immediately when another repository sends it a `repository_dispatch` event with the type `update-visualization` (optional, for instant updates instead of waiting for the next hour).

It can also be run manually (`workflow_dispatch`), and still runs on pushes to this repository. To run it manually: open the repository's **Actions** tab, select **Update Visualization for Language Rankings**, click **Run workflow**, choose the branch (the workflow file must exist on that branch), and click **Run workflow** again. With the GitHub CLI installed: `gh workflow run workflow.yml --ref main` from the repository.

Note: GitHub disables scheduled workflows by default in forks, and automatically disables them in public repositories after 60 days without repository activity. If updates stop, re-enable the workflow in the fork/repo's Actions tab.

### Optional: instant updates from other repositories

Create a fine-grained personal access token with **Contents: Read and write** permission on this repository (a classic token with the `repo` scope works too), store it as the `LANGUAGE_RANKINGS_DISPATCH_TOKEN` secret in the other repository, and add this workflow there (replace `<username>`/`<repository>` with this repository):

```yaml
name: Update language rankings

on:
  push:
    branches:
      - main

jobs:
  notify:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger language rankings update
        env:
          GH_TOKEN: ${{ secrets.LANGUAGE_RANKINGS_DISPATCH_TOKEN }}
        run: |
          curl -fsSL -X POST \
            -H "Accept: application/vnd.github+json" \
            -H "Authorization: Bearer $GH_TOKEN" \
            https://api.github.com/repos/<username>/<repository>/dispatches \
            -d '{"event_type":"update-visualization"}'
```

Note: The script reads configuration information from the following environment variables:

- `GITHUB_USER` - the GitHub username to analyze
- `GITHUB_TOKEN` - the GitHub API token required to make requests