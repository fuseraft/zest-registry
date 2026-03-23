# zest-registry

Community package index for [Zest](https://github.com/fuseraft/zest) — the package manager for the [Kiwi programming language](https://github.com/fuseraft/kiwi).

## Usage

Install a package by its `owner/repo` identifier:

```bash
zest install owner/repo
zest install owner/repo@^1.0.0
```

Search the registry:

```bash
zest search <query>
```

The registry is fetched directly from this repository. No account or API key required.

## Registry Format

All packages are listed in [`packages.json`](packages.json):

```json
{
  "owner/repo": {
    "description": "What the package does.",
    "tags": ["tag1", "tag2"],
    "kiwi": ">=1.0.0"
  }
}
```

## Registering a Package

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full submission guide.

The short version:

1. Fork this repo
2. Add your entry to `packages.json`
3. Open a pull request

CI will validate your entry automatically.

## License

[MIT](LICENSE)
