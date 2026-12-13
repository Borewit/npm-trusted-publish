# npm-trusted-publish

[![GitHub Marketplace](https://img.shields.io/badge/GitHub_Marketplace-npm_trusted_publish-blue?logo=github)](https://github.com/marketplace/actions/npm-trusted-publish)

GitHub actions to release an npm package from a workflow with [trusted publishing](https://docs.npmjs.com/trusted-publishers), so without an npm token.
They bump the version, stage or publish the package, push the release commit and tag, and explain in the job summary how to continue when a step fails.

This project uses trusted publishing to release; it does not configure the trusted publisher on npm for you.

There are two actions, and your own install, build and test steps run between them:

1. `Borewit/npm-trusted-publish/prepare` checks the release branch, bumps the version, and creates the release commit and tag locally.
2. `Borewit/npm-trusted-publish` checks that nothing changed in the meantime, sends the package to npm, and pushes the release commit and tag.

## Modes

| `mode` | Command | Order | Package is public |
|---|---|---|---|
| `stage` (default) | `npm stage publish` | stage, then push | after a maintainer approves it on npm |
| `publish` | `npm publish` | push, then publish | at once |

When staging fails, nothing is left behind on GitHub; when the push fails, the staged package can still be rejected.
A published version cannot be replaced, so in `publish` mode the push comes first: if publishing fails, it can be retried from the pushed tag.

## Usage

Configure the [trusted publisher](https://docs.npmjs.com/trusted-publishers) of the package on npm with your repository, the file name of this workflow and the environment `npm`, and allow the command of the mode you use.

```yaml
name: Release to npm

on:
  workflow_dispatch:
    inputs:
      version:
        description: Version increment
        required: true
        default: patch
        type: choice
        options:
          - patch
          - minor
          - major
          - retry

permissions:
  contents: read

concurrency:
  group: npm-publish
  cancel-in-progress: false

jobs:
  release:
    if: github.ref == 'refs/heads/master'
    runs-on: ubuntu-latest
    environment: npm
    permissions:
      contents: write # push the release commit and tag
      id-token: write # trusted publishing
    steps:
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v7
        with:
          node-version: 24.x

      - uses: Borewit/npm-trusted-publish/prepare@v0.1.1
        with:
          increment: ${{ inputs.version }}

      - run: npm ci
      - run: npm run build
      - run: npm test

      - uses: Borewit/npm-trusted-publish@v0.1.1
        with:
          mode: stage
          npm-user: <your npm user>
```

Preferably replace `v0.1.1` by the full commit SHA of that release, the same for both actions, as they run with the right to publish your package; Dependabot can keep it up to date.

Run `prepare` directly after the checkout and Node.js setup, before installing dependencies: `retry` checks out an earlier commit.

## Retry

Choose `retry` to release the version which is already in `package.json` and tagged, without a new version bump.
Use it when the release commit and tag are on GitHub, but the package did not reach npm.
Start a new workflow run for it; re-running the failed run is refused, because the branch has moved since.

In `publish` mode a retry does nothing when the version is already on npm.

## Inputs of `npm-trusted-publish/prepare`

| Input | Default | Description |
|---|---|---|
| `increment` | required | `patch`, `minor`, `major` or `retry` |
| `branch` | default branch | Release branch |
| `git-user-name` | `github-actions[bot]` | Author of the release commit and tag |
| `git-user-email` | address of `github-actions[bot]` | Email address of that author |
| `npm-version` | `^11.15.0` | npm version to install globally; empty keeps the installed version |

Outputs: `version`, `tag` and `commit`.

## Inputs of `npm-trusted-publish`

| Input | Default | Description |
|---|---|---|
| `mode` | `stage` | `stage` or `publish` |
| `branch` | default branch | Release branch, the same as for `prepare` |
| `npm-user` | | npm user or organization whose staged packages page the job summary links to |

Outputs: `version`, `tag`, `commit`, and

- `npm-outcome`: `staged`, `published`, `already-published`, `failed` or `skipped`;
- `push-outcome`: `pushed`, `already-pushed`, `failed`, `unknown` or `skipped`.

## Good to know

- Staging needs npm 11.15.0 or later and Node.js 22.14.0 or later.
- The package must be in the root of the repository; monorepos and prereleases are not supported.
- Packages are published with public access and provenance, to `registry.npmjs.org`.
- npm scripts such as `version` and `prepublishOnly` are not run: build and test in your own steps.
- The provenance names the commit the workflow was started on, not the release commit.
  For a `retry` that can be a later commit than the one which is published, when the branch has moved on since.
- The workflow must be allowed to push to the release branch; keep branch protection in mind.

## Development

`test/run.sh` tests the scripts against local repositories, with a stub for npm; it needs Bash, Git, Node.js and npm.

## License

[MIT](LICENSE.txt)
