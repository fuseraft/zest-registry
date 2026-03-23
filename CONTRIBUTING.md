# Contributing to the Zest Registry

The Zest registry is a community-maintained index of Kiwi packages. All packages are hosted on GitHub — there is no central server. The registry is a single `packages.json` file.

## Registering a Package

### Requirements

Before submitting, make sure your package meets these requirements:

- Hosted in a **public GitHub repository**
- Contains a valid **`kiwi.json`** at the repository root
- Has at least one **tagged release** (e.g. `v1.0.0`) following [semver](https://semver.org)

### How to Submit

1. **Fork** this repository.
2. **Edit `packages.json`** — add a single entry for your package:

```json
{
  "your-username/your-repo": {
    "description": "A short description of what your package does.",
    "tags": ["relevant", "tags"]
  }
}
```

3. **Open a Pull Request** using the provided template.
4. The CI workflow will automatically validate your entry.
5. A maintainer will review and merge.

### Entry Format

| Field | Required | Description |
|-------|----------|-------------|
| `description` | Yes | What the package does. 10–120 characters. |
| `tags` | Yes | 1–8 lowercase tags for discoverability. |
| `kiwi` | No | Minimum Kiwi version required (e.g. `>=1.2.0`). |

### Example Entry

```json
{
  "fuseraft/kiwi-colors": {
    "description": "Terminal color and style utilities for Kiwi scripts.",
    "tags": ["console", "cli", "colors"],
    "kiwi": ">=1.0.0"
  }
}
```

## Removing or Updating a Package

Open a PR with the change and a brief explanation. If you are not the package author, please open an issue instead.

## Code of Conduct

Be respectful. Packages that are malicious, deceptive, or violate GitHub's Terms of Service will be removed without notice.
