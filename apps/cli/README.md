# @amaltheya/guardian

Local, deterministic dependency-upgrade impact analysis for Node.js/TypeScript projects. It is a
free CLI with no AI, and nothing leaves your machine except public npm registry lookups for the
commands that need them.

## Install

```bash
npm install -g @amaltheya/guardian
# or run without installing
npx @amaltheya/guardian scan ./my-project
```

Requires Node.js 20 or newer.

## Usage

```bash
guardian scan ./my-project
guardian inspect ./my-project axios
guardian target ./my-project axios latest
guardian impact ./my-project axios 1.6.0
```

`scan` and `inspect` are fully offline. `target` and `impact` contact only the public npm
registry. Installed-version resolution currently supports pnpm lockfile v9.

See the [project repository](https://github.com/helloamaltheya/Guardian) for full documentation,
the safety model, and current limitations.

## License

See [LICENSE](./LICENSE).
