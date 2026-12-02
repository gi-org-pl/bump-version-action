# bump-version-action

A GitHub Action that sets the version in `package.json` one step above the base branch and pushes the commit to the pull request branch, so that every pull request is ready to release when it merges. The step is a patch by default, or follows the pull request title when it is a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/).

## Requirements

- The pull request branch checked out with `ref: ${{ github.head_ref }}` and a token that can push to it.
- A GitHub App token for the checkout, from `actions/create-github-app-token` with `permission-contents: write`. A push made with `GITHUB_TOKEN` does not start new workflow runs, so the checks would not run on the bumped commit.
- On Dependabot pull requests, the app credentials stored as Dependabot secrets, because workflows started by Dependabot cannot read Actions secrets.
- `jq`, `npm` and `gh` on the `PATH`, as on GitHub-hosted runners.
- With `update-branch`, the full history, from `fetch-depth: 0` on the checkout. A shallow checkout is deepened first.
- `package.json` and `package-lock.json` formatted the way `npm` writes them, as Prettier also does, so that setting the version changes only its lines.

## Usage

```yaml
- name: Bump the patch version
  uses: gi-org-pl/bump-version-action@v1
  with:
    app-slug: ${{ steps.app-token.outputs.app-slug }}
```

To take the step from the pull request title, and merge the base branch first when the pull request is behind it:

```yaml
- name: Bump the version by the title
  uses: gi-org-pl/bump-version-action@v1
  with:
    app-slug: ${{ steps.app-token.outputs.app-slug }}
    title: ${{ github.event.pull_request.title }}
    update-branch: true
```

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

| Output    | Description                                                                                     |
|-----------|-------------------------------------------------------------------------------------------------|
| `version` | The version the pull request branch carries after the run, empty when the base branch did not merge cleanly |

## Example workflow

```yaml
name: bump-version

on:
  pull_request:

concurrency:
  group: bump-version-${{ github.event.pull_request.number }}
  cancel-in-progress: true

jobs:
  bump:
    if: github.actor == 'dependabot[bot]'
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions:
      contents: read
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
          ref: ${{ github.head_ref }}
          token: ${{ steps.app-token.outputs.token }}

      - name: Bump the patch version
        uses: gi-org-pl/bump-version-action@v1
        with:
          app-slug: ${{ steps.app-token.outputs.app-slug }}
```

## How it works

The action reads the version from `package.json` on the base branch and increases one part of it: by default the patch number, so `1.4.2` becomes `1.4.3`. If the pull request branch already has this version, the action does nothing, so it can run on every push. Otherwise it sets the version with `npm version`, which also updates `package-lock.json`, and pushes a commit authored by the app's bot.

With `title`, the title picks the part:

| Title                                                                    | Part    | `1.4.2` becomes |
|--------------------------------------------------------------------------|---------|-----------------|
| `feat: …` or `feat(scope): …`                                            | minor   | `1.5.0`         |
| any type with `!` before the colon, such as `feat!: …` or `fix(api)!: …` | major   | `2.0.0`         |
| `build`, `chore`, `ci`, `docs`, `fix`, `perf`, `refactor`, `revert`, `style` or `test` | patch | `1.4.3` |

Any other title fails the action before it changes anything, with a message saying what a valid title looks like. The type is lowercase and followed by a colon and a space. The part is always counted from the base branch, so changing `feat` to `fix` moves the pull request from `1.5.0` back to `1.4.3`.

When the base branch moves on, the next run bumps the pull request again, one step above the new base version. The commit message ends with `[dependabot skip]`, so Dependabot can still rebase and update the pull request.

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
