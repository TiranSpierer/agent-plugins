# agent-plugins

A plugin marketplace for Claude Code, Codex, and Antigravity.

## Setup

<details>
<summary>Claude Code</summary>

Add the marketplace once:

```bash
claude plugin marketplace add https://github.com/TiranSpierer/agent-plugins.git
```

</details>

<details>
<summary>Codex</summary>

Add the marketplace once:

```bash
codex plugin marketplace add https://github.com/TiranSpierer/agent-plugins.git
```

</details>

<details>
<summary>Antigravity</summary>

Antigravity doesn't support adding custom third-party marketplaces. Install each plugin directly using the command shown under the plugin you want below.

</details>

## Plugins

<details>
<summary><strong>israel-shopping</strong> — Israeli product and price research</summary>

Search KSP's live catalog and inspect product pricing, availability, variations, specifications, recommendations, and images. Search Zap's cross-store catalog, compare regular and Eilat offers, and inspect delivered prices, reviews, and price history. Search current baby products from Shilav, Baby Star, Motsesim, Agalease, and My Baby, including prices, sales, availability, variants, barcodes, descriptions, and collections. Read-only and requires no authentication.

**Claude Code**

```bash
claude plugin install israel-shopping@tirsi --scope user
```

**Codex**

```bash
codex plugin add israel-shopping@tirsi
```

**Antigravity**

```bash
agy plugin install https://github.com/TiranSpierer/agent-plugins/tree/main/plugins/israel-shopping
```

</details>

<details>
<summary><strong>web-platforms</strong> — Reddit and YouTube</summary>

Search Reddit and individual subreddits, browse feeds, and save complete discussion threads for local analysis. Search YouTube, inspect video and channel metadata, browse channel and playlist videos, and save transcripts or comments. Read-only and works without authentication.

**Claude Code**

```bash
claude plugin install web-platforms@tirsi --scope user
```

**Codex**

```bash
codex plugin add web-platforms@tirsi
```

**Antigravity**

```bash
agy plugin install https://github.com/TiranSpierer/agent-plugins/tree/main/plugins/web-platforms
```

</details>

## Troubleshooting

If a plugin command is unavailable, see [CLI troubleshooting](TROUBLESHOOTING.md).
