# AGENTS.md

Marketplace repository for Claude Code, Codex, and Antigravity plugins.

## Manifests

- Claude Code marketplace: `.claude-plugin/marketplace.json`
- Codex marketplace: `.agents/plugins/marketplace.json`
- Claude Code plugin: `plugins/<name>/.claude-plugin/plugin.json`
- Codex plugin: `plugins/<name>/.codex-plugin/plugin.json`
- Antigravity plugin: `plugins/<name>/plugin.json`

## CLI launchers

- Plugin launchers live in `plugins/<name>/bin/`.
- `installer/install-launcher.js` installs one requested launcher.
- Root `package.json` defines the transient installer package and files it ships.
- `TROUBLESHOOTING.md` contains the canonical launcher-install commands.

## Changes

When adding or renaming a plugin:

1. Use the same name for its directory and manifests.
2. Update both marketplace manifests.
3. Update the plugin list and installation commands in `README.md`.

When changing a plugin, update its version in the Claude Code, Codex, and Antigravity manifests.

When adding a CLI launcher, add it to the installer allowlist, root package files, troubleshooting guide, and its skill's command-not-found instructions.
Keep all related shopping CLIs in `israel-shopping`; a new data source does not require a separate plugin when it serves the same user intent.

## Validation

```bash
claude plugin validate .
agy plugin validate --strict plugins/<name>
node --check installer/install-launcher.js
npm pack --dry-run
```

Validate edited JSON files and run changed executables before committing.
