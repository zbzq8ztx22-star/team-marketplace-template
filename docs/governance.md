# Governance: required, optional, forbidden

Plugin governance lives in two kinds of manifests:
- Managed manifests: configurable by organization/enterprise administrators in the Devin web app (Settings → Marketplace)
- Plugin manifests: every plugin's `.devin-plugin/plugin.json` can carry the same three lists, which is what makes the meta-plugin pattern work.

## Plugin manifest schema

- `requiredPlugins`: Auto-installed, recursively. A failure to resolve a required plugin fails the install.
- `optionalPlugins`: Endorsement / allow-list entry. Not auto-installed; carves exceptions out of same-level forbids.
- `forbiddenPlugins`: Deny-list: exact identities, glob patterns (`vendor/*`), or `"*"`. A blocked plugin soft-fails at session activation with a warning.

## Precedence

Higher tiers always win:

1. Enterprise / account manifest
2. Org manifest
3. Repo config (`.devin/config.json`)
4. User-level CLI plugins

A lower tier can never re-permit something a higher tier forbids, and can
never forbid something a higher tier requires.

## Recipes

### Require the baseline for everyone

```json
{
  "requiredPlugins": [
    {
      "source": "git-subdir",
      "url": "https://github.com/<your-org>/team-marketplace-template.git",
      "path": "plugins/team-starter-pack"
    }
  ]
}
```

### Full lockdown: only approved plugins

```json
{
  "forbiddenPlugins": ["*"],
  "requiredPlugins": [
    {
      "source": "git-subdir",
      "url": "https://github.com/<your-org>/team-marketplace-template.git",
      "path": "plugins/team-starter-pack"
    },
    {
      "source": "git-subdir",
      "url": "https://github.com/<your-org>/team-marketplace-template.git",
      "path": "plugins/engineering-baseline"
    },
    {
      "source": "git-subdir",
      "url": "https://github.com/<your-org>/team-marketplace-template.git",
      "path": "plugins/security-guardrails"
    }
  ],
  "optionalPlugins": [
    {
      "source": "git-subdir",
      "url": "https://github.com/<your-org>/team-marketplace-template.git",
      "path": "plugins/frontend-standards"
    }
  ]
}
```

`"*"` forbids everything; the `required` and `optional` entries at the same
level carve out the approved set. The carve-out covers only entries listed
directly in this manifest — a required plugin's transitive dependencies are
not exempt — so everything the meta-plugin pulls in (`engineering-baseline`,
`security-guardrails`) must be listed here too.

### Block a vendor or a deprecated plugin

```json
{
  "forbiddenPlugins": [
    "untrusted-vendor/*",
    "example-org/deprecated-legacy-tools"
  ]
}
```
