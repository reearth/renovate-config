# renovate-config

A shareable config preset for Renovate used in Re:Earth

`renovate.json`:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>reearth/renovate-config"
  ]
}
```

## Validating the config

After editing `default.json`, check it with Renovate's config validator:

```sh
npx --package renovate renovate-config-validator default.json
```

It should end with `Config validated successfully`. Fix any errors, and apply any migrations it suggests.
