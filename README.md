# github-action-release-and-publish-npm-registry

Composite GitHub Action for npm packages using git-flow and release-drafter.
It creates the git-flow release, publishes to npm with provenance, increments
the patch version, and publishes the release draft. Run project-specific builds
in a separate job before calling this action.

## Usage

The calling repository must have a `package-lock.json`, git-flow-compatible
`main` and `develop` branches, and a release-drafter configuration. Configure
npm trusted publishing for the calling repository and its `release.yml`
workflow, allowing `npm publish`.

```yaml
name: Release and Publish

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: lts/*
          cache: npm
      - run: npm ci
      - run: npm test

  release-and-publish:
    needs: build
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: write
      pull-requests: read
    steps:
      - uses: brdgm/github-action-release-and-publish-npm-registry@v1
```
