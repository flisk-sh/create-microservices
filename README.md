# create-microservices

Interactive project scaffolder for local-first microservice stacks. It uses the [Flisk CLI](https://github.com/flisk-sh/flisk-cli) to generate the project configuration and service files.

This is a project creator, not a replacement for the Flisk runtime. It creates a project and the selected service skeletons; it does not start Docker containers automatically.

## Requirements

- Node.js 22.12 or newer
- Docker Engine 25+ with Compose 2.20.2+
- Tilt
- Bun 1.2+

Flisk checks machine readiness while initializing a project. See the [Flisk CLI setup guide](https://github.com/flisk-sh/flisk-cli/blob/main/docs/quickstart.md) for platform details.

## Create a project

```bash
npm init microservices storefront
```

The interactive prompts ask how many services to create and their names and types (`backend`, `frontend`, `worker`, or `mcp`). Then start the generated stack:

```bash
cd storefront
flisk up main
```

The scaffolder ships the Flisk CLI as a dependency, so the CLI is always available while scaffolding. Install it globally as well if you want `flisk` on your PATH:

```bash
npm install --global @flisk-sh/flisk@1.4.79
```

## Non-interactive usage

Create the default API and web services:

```bash
npm init microservices storefront -- --yes
```

Choose services explicitly:

```bash
npm init microservices storefront -- \
  --stack commerce \
  --service catalog:backend \
  --service storefront:frontend \
  --service email-worker:worker
```

The target directory must be empty or new. Existing files are never overwritten.

## Open a project created by 0.1.6

The published 0.1.6 package creates `.tdk/project.json`. Flisk 1.4.79
looks for `.flisk/project.json`. For a fresh 0.1.6 scaffold that has never
been started, open its directory in a POSIX shell and run:

```bash
test -f .tdk/project.json &&
  mkdir .flisk &&
  cp .tdk/project.json .flisk/project.json &&
  flisk project --yes &&
  flisk config regenerate &&
  flisk config verify
```

This keeps the old manifest and service files. Flisk enables the discovered
stack in the copied manifest, updates the ignore rules, and regenerates the
current runtime files. The commands stop at `mkdir` if `.flisk` already exists.

## Publish and install

This project publishes the same versioned package to npm and GitHub Packages when a matching GitHub Release is published. The npm package is `create-microservices`; the executable is `create-microservices`.

Install directly with npm:

```bash
npm install --global create-microservices
create-microservices storefront
```

GitHub Packages serves scoped npm packages only, so the GitHub Packages copy is published as `@flisk-sh/create-microservices`. Install it by mapping the organization scope in `~/.npmrc` and authenticating with a GitHub personal access token (classic) that has `read:packages` access:

```ini
@flisk-sh:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=YOUR_GITHUB_TOKEN
```

Then run:

```bash
npm install --global @flisk-sh/create-microservices
create-microservices storefront
```

## Maintainer release

The release workflow requires a GitHub Release tag that matches `package.json` (for example, `v0.1.0` for version `0.1.0`). It builds no generated bundle; it validates the CLI package archive and publishes that same archive to both registries. The npm name is unscoped, so npm publication uses trusted publishing instead of a stored token: claim `create-microservices` on npm, then add a trusted publisher for repository `flisk-sh/create-microservices` and workflow `publish-package.yml`. GitHub Packages publication uses the repository's GitHub Actions token with `packages: write` permission.

If npm publication succeeds but GitHub Packages fails, use the retained workflow artifact to publish the same package version to GitHub Packages. If the registry already contains that version and rejects a retry, increment the package version and publish a new release.
