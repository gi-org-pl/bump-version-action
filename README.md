# bump-version-action

A GitHub Action that sets the version in `package.json` one step above the base branch and pushes the commit to the pull request branch, so that every pull request is ready to release when it merges. The step follows the pull request title, a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/), or is a patch by default.

The version lands in the squash commit, and the release workflow of each repository tags whatever `package.json` says once it reaches `main`.

## Requirements

- The pull request branch checked out with `ref: ${{ github.head_ref }}` and a token that can push to it.
- A GitHub App token for the checkout, from `actions/create-github-app-token` with `permission-contents: write`. A push made with `GITHUB_TOKEN` does not start new workflow runs, so the checks would not run on the bumped commit.
- The app credentials as Actions secrets, and also as Dependabot secrets, because workflows started by Dependabot cannot read Actions secrets.
- `jq`, `npm` and `gh` on the `PATH`, as on GitHub-hosted runners.
- With `update-branch`, the full history, from `fetch-depth: 0` on the checkout. A shallow checkout is deepened first.
- `package.json` and `package-lock.json` formatted the way `npm` writes them, as Prettier also does, so that setting the version changes only its lines.

## Usage

```yaml
- name: Merge main and bump the version by the title
  uses: gi-org-pl/bump-version-action@v1
  with:
    app-slug: ${{ steps.app-token.outputs.app-slug }}
    title: ${{ github.event.pull_request.title }}
    update-branch: true
```

Pin the action by commit SHA in your workflows, and let Dependabot keep the pin current.

## Inputs

| Input               | Description                                                                                  | Required | Default                   |
|---------------------|----------------------------------------------------------------------------------------------|----------|---------------------------|
| `app-slug`          | Slug of the GitHub App whose bot authors the commit                                          | No       | `github-actions`          |
| `base-ref`          | Branch whose version is bumped                                                               | No       | `${{ github.base_ref }}`  |
| `bump`              | Part of the version to increase: `major`, `minor` or `patch`. Ignored when `title` is set    | No       | `patch`                   |
| `title`             | Pull request title in the Conventional Commits form, which picks the part to increase        | No       | `''`                      |
| `update-branch`     | Merge the base branch into the pull request branch first when the branch is behind it        | No       | `false`                   |
| `working-directory` | Directory with the `package.json` file                                                       | No       | `.`                       |

## Outputs

| Output    | Description                                                                                                  |
|-----------|--------------------------------------------------------------------------------------------------------------|
| `version` | The version the pull request branch carries after the run, empty when the base branch did not merge cleanly |

## Example workflow

Two workflows use the action. `version.yaml` runs on every pull request into `main`: it checks the title and sets the version. Dependabot titles get the `chore(deps):` type first, and Dependabot branches are not merged into, because Dependabot rebases them itself.

```yaml
name: version

on:
  pull_request:
    types: [opened, edited, synchronize, reopened]

concurrency:
  group: version-${{ github.event.pull_request.number }}

jobs:
  version:
    if: github.base_ref == 'main'
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    permissions:
      contents: read
      pull-requests: write
    steps:
      - name: Give a Dependabot title its Conventional Commits type
        id: title
        env:
          AUTHOR: ${{ github.event.pull_request.user.login }}
          GH_TOKEN: ${{ github.token }}
          NUMBER: ${{ github.event.pull_request.number }}
          TITLE: ${{ github.event.pull_request.title }}
        run: |
          if [ "$AUTHOR" = 'dependabot[bot]' ] && [[ "$TITLE" != 'chore(deps): '* ]]; then
            TITLE="chore(deps): $TITLE"
            gh api --method PATCH "repos/$GITHUB_REPOSITORY/pulls/$NUMBER" -f title="$TITLE" > /dev/null
          fi
          echo "title=$TITLE" >> "$GITHUB_OUTPUT"
      - name: Create GitHub App token
        id: app-token
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ secrets.VERSION_BUMP_APP_CLIENT_ID }}
          private-key: ${{ secrets.VERSION_BUMP_APP_PRIVATE_KEY }}
          permission-contents: write
      - name: Checkout pull request branch
        uses: actions/checkout@v7
        with:
          ref: ${{ github.head_ref }}
          token: ${{ steps.app-token.outputs.token }}
          fetch-depth: 0
      - name: Merge main and bump the version by the title
        uses: gi-org-pl/bump-version-action@v1
        with:
          app-slug: ${{ steps.app-token.outputs.app-slug }}
          title: ${{ steps.title.outputs.title }}
          update-branch: ${{ github.event.pull_request.user.login != 'dependabot[bot]' }}
```

`update-pull-requests.yaml` runs after every push to `main` and brings every other open pull request up to date with it, so that none of them is left with a version that conflicts.

```yaml
name: update-pull-requests

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: update-pull-requests

jobs:
  list:
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions:
      contents: read
      pull-requests: read
    outputs:
      pull-requests: ${{ steps.list.outputs.pull-requests }}
    steps:
      - name: List the open pull requests into main
        id: list
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          pull_requests=$(gh pr list --repo "$GITHUB_REPOSITORY" --base main --state open --limit 100 \
            --json number,headRefName,title,author,isCrossRepository \
            --jq '[.[] | select((.isCrossRepository | not) and .author.login != "app/dependabot") | {number, branch: .headRefName, title}]')
          echo "pull-requests=$pull_requests" >> "$GITHUB_OUTPUT"
  update:
    needs: list
    if: needs.list.outputs.pull-requests != '[]'
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    permissions:
      contents: read
    strategy:
      fail-fast: false
      matrix:
        pull-request: ${{ fromJSON(needs.list.outputs.pull-requests) }}
    concurrency:
      group: version-${{ matrix.pull-request.number }}
    steps:
      - name: Create GitHub App token
        id: app-token
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ secrets.VERSION_BUMP_APP_CLIENT_ID }}
          private-key: ${{ secrets.VERSION_BUMP_APP_PRIVATE_KEY }}
          permission-contents: write
      - name: Checkout pull request branch
        uses: actions/checkout@v7
        with:
          ref: ${{ matrix.pull-request.branch }}
          token: ${{ steps.app-token.outputs.token }}
          fetch-depth: 0
      - name: Merge main and bump the version by the title
        uses: gi-org-pl/bump-version-action@v1
        with:
          app-slug: ${{ steps.app-token.outputs.app-slug }}
          base-ref: main
          title: ${{ matrix.pull-request.title }}
          update-branch: true
```

## How it works

The action reads the version from `package.json` on the base branch and increases one part of it. If the pull request branch already has that version, the action does nothing, so it can run on every push. Otherwise it sets the version with `npm version`, which also updates `package-lock.json`, and pushes a commit authored by the app's bot.

With `title`, the title picks the part:

| Title                                                                                  | Part  | `1.4.2` becomes |
|----------------------------------------------------------------------------------------|-------|-----------------|
| `feat: …` or `feat(scope): …`                                                          | minor | `1.5.0`         |
| any type with `!` before the colon, such as `feat!: …` or `fix(api)!: …`               | major | `2.0.0`         |
| `build`, `chore`, `ci`, `docs`, `fix`, `perf`, `refactor`, `revert`, `style` or `test` | patch | `1.4.3`         |

Any other title fails the action before it changes anything, with an error saying what a valid title looks like. The type is lowercase and followed by a colon and a space. The part is always counted from the base branch, so changing `feat` to `fix` moves the pull request from `1.5.0` back to `1.4.3`.

Without `title`, the action increases the part named in `bump`, the patch by default.

The commit messages end with `[dependabot skip]`, so Dependabot can still rebase and update its own pull requests.

### Updating the branch

Once a pull request carries a bumped version, every later change to the version on the base branch conflicts with it, so the branch can no longer be updated from the base. With `update-branch: true`, when the branch is behind the base branch, the action:

1. sets the version on the branch back to the one it was forked from, so the version line no longer differs from the fork point;
2. merges the base branch, which now brings in the base version without a conflict;
3. sets the version one step above the base branch, as usual;

and pushes once. If anything else conflicts, it aborts the merge, pushes nothing, leaves a warning and succeeds, so the author can merge by hand. The version follows on the next run.

Run it after every push to the base branch, for each open pull request, to keep them all mergeable. Leave it off for Dependabot pull requests: Dependabot rebases them itself, and stops doing so once someone else merges into its branch.

## Authors

Action author is [Oskar Barcz](https://github.com/oskarbarcz), CTO of **[Generacja Innowacja](https://gi.org.pl)** —
Poland's first technology-first NGO.

## License

MIT
