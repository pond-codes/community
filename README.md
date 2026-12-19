# Pond Community

Community is the list of skills, characters, pipelines and plugins people share from [Pond](https://pond.codes).
It is a Claude Code plugin marketplace named `pond-community`, so Pond and Claude Code read the same file:
`.claude-plugin/marketplace.json`.

In Pond, open **Community** (Dock menu, menu bar, or ⌘K) to browse, install with one click, and share your own.

## What can be listed

| Category | What it is |
|---|---|
| `skill` | A Claude Code skill: instructions and files an agent loads when it needs them. |
| `character` | A role for an agent (lead, builder, reviewer…) with its skills. |
| `pipeline` | Steps that hand work from one character to the next. |
| `plugin` | A tool connection: an MCP server, remote (https) or local. No secrets, ever. |

## Listing something

A listing is one entry in `plugins`, added by a pull request. Each entry points at a public git repository and is
pinned to one full commit, so everyone who installs it gets exactly the files that were reviewed:

```json
{
  "name": "release-notes",
  "description": "Writes the release notes for each merge",
  "category": "character",
  "license": "MIT",
  "source": { "source": "url", "url": "https://github.com/you/release-notes.git", "sha": "<40-character commit>" },
  "version": "1.0.0",
  "author": { "name": "you" }
}
```

- One entry per pull request. A new version is a pull request that changes `sha` and `version`.
- `name` is lowercase letters, digits, `.`, `_` and `-`.
- `source` is a `url` source (the plugin is the whole repository) or a `git-subdir` source (the plugin is one folder, with a
  `path`), always with a `sha`. Entries that download an archive or come from a package registry
  are not listed. A plugin's MCP server command must come from the pinned repository.
- **Share yours** in Pond fills this in for you: it pushes to your repository and opens a pull request here that adds
  `requests/<name>.json`. A maintainer reviews it and folds it into `plugins`.

## Plugins: tool connections

A `plugin` listing is one MCP server. Its plugin folder has a `.mcp.json` at the top, in Claude Code's format, with that one
server under the listing's name. A listing whose plugin lives in a folder of a larger repository uses a `git-subdir` source
(`"path": "plugins/<name>"`), so installing it adds only its own server; Pond reads the same folder:

```json
{ "mcpServers": { "linear": { "type": "http", "url": "https://mcp.linear.app/mcp" } } }
```

- Remote servers use `https` and streamable HTTP (`"type": "http"`). Pond doesn't connect SSE servers.
- A key is never written in the file. Put `${SOME_NAME}` where it goes (`"Authorization": "Bearer ${SOME_NAME}"`); Pond asks
  for it and keeps it in the macOS Keychain.
- `metadata.pond.connect` tells Pond how sign-in works: `auth` is `oauth` (the person signs in on the vendor's own page) or
  `key`; `paid` says when a call spends money or credits; `docs` is the vendor's page; `providers` says, for `claude` and
  `codex`, whether the vendor confirms that client works (`yes`, `untested` or `no`).

## Official tools

Listings by `pond-codes` carry the Official badge. They connect to each vendor's own hosted server; the servers are in this
repository, one folder per listing (`plugins/<name>/.mcp.json`).

| Tool | Sign-in | Costs money |
|---|---|---|
| Kling, Higgsfield, Runway, ElevenLabs, fal, Ideogram | Vendor account | Yes, credits or a plan |
| Figma, Linear, Notion, Slack, Stripe, Supabase, Cloudflare, Sentry, PostHog | Vendor account | No (Stripe moves real money) |
| GitHub | Personal access token | No |

Slack won't sign in yet: it only lets registered Slack apps sign in, with no open registration for Claude Code or Codex. Replicate isn't listed: its hosted
server speaks SSE only.

## Pulled listings

`blocked.json` lists entries that were pulled, each with `name`, `url`, optional `shas`, a one-line `reason` and a
`date`. Pond switches installed copies off at its next check and leaves removing them to you.

## Reporting a listing

Open an issue titled `Report: <listing>` with the `report` label. Pond's Report button opens that page filled in;
nothing is sent until you press Submit.
