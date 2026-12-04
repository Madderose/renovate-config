# Shared Renovate configuration

Shared Renovate preset for [Madderose](https://github.com/Madderose) repositories.

## Behavior

- Pins Docker base images and GitHub Actions references to immutable digests.
- Groups routine minor and patch updates once per week (Monday before 07:00 `Europe/Paris`).
- Opens security vulnerability pull requests immediately when advisories appear.
- Keeps `automerge` disabled so every pull request goes through CI checks and manual review.

## Usage

Add a `renovate.json` file at the root of a repository:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>Madderose/renovate-config"
  ]
}
```

## License

MIT License. Copyright (c) 2026 Madderose (`https://github.com/Madderose`). Both the preset and documentation are open source with attribution required.
