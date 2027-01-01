# Underpass AI plugins

The plugin marketplace for [Underpass AI](https://underpassai.com), with
native catalogs for Claude Code and Codex.

```text
/plugin marketplace add underpass-ai/plugins
/plugin install kmp@underpass
/plugin install made@underpass
/plugin install social-publishing@underpass
```

```bash
codex plugin marketplace add underpass-ai/plugins
codex plugin add kmp@underpass
codex plugin add social-publishing@underpass
```

In Codex, MADE comes from its own repository:

```bash
codex plugin marketplace add underpass-ai/made --ref marketplace
codex plugin add made@made
```

## What is here

Claude Code reads `.claude-plugin/marketplace.json`, whose entries point at
plugins in their owning repository or inside this marketplace. Codex reads
`.agents/plugins/marketplace.json`; its local plugin sources are packaged under
`plugins/` because Codex marketplace entries resolve inside the marketplace
snapshot.

| Plugin | Claude source | Codex source | What it gives your agent |
|---|---|---|---|
| `kmp` | [underpass-ai/kmp](https://github.com/underpass-ai/kmp/tree/main/plugins/kmp) | [`plugins/kmp`](./plugins/kmp) | Local-first agent memory over sixteen MCP tools: thirteen memory moves plus three shared ChronoLoom view tools, with routing and setup diagnostics. |
| `made` | [underpass-ai/made](https://github.com/underpass-ai/made/tree/main/plugins/made) | Its own repository, as shown above | The MADE deliberation engine in process: design a ceremony from intent, publish it, and run it step by step. |
| `social-publishing` | [`plugins/social-publishing`](./plugins/social-publishing) | [`plugins/social-publishing`](./plugins/social-publishing) | Evidence-based social publishing: create, audit, respond, analyze, plan and publish with approval. |

KMP and MADE run their engines **in process**. Neither needs a service, a
database or an API key to start. Social Publishing is a skill-only plugin
with no bundled server, scripts, credentials or runtime dependencies.

## Social Publishing

Install `social-publishing@underpass` in either supported host and use the
[Underpass Social Publishing skill](./plugins/social-publishing/skills/underpass-social-publishing/SKILL.md)
to create, audit, respond to, analyze and plan technical posts.

In Claude Code, invoke the plugin skill with
`/social-publishing:underpass-social-publishing`. In Codex, ask it to use
`$underpass-social-publishing`.

Example: *Audit this technical post for X, verify the claims against the
repository, and suggest three improvements and a measurable experiment.*

Publishing requires an available authorized connector and explicit approval
of the final content. Without an integration, the skill returns a draft.
Metrics and editorial scores are descriptive, not predictions of an
algorithm's ranking.

The editorial framework was inspired by
[@vladsvitanko's original guide](https://x.com/vladsvitanko/status/2137172933818876190);
it is an independent adaptation, not an endorsement or a reproduction of
the original visual assets.

## Binaries

A plugin launcher runs the binary bundled in a release package when there is
one, and otherwise falls back to the one on your `PATH`:

```bash
cargo install kmp-mcp     # for the kmp plugin
cargo install made-mcp    # for the made plugin
```

Release packages with a pinned binary are attached to each product repository's
GitHub Releases.

## Adding a plugin here

For a product-owned Claude Code plugin, add a `git-subdir` entry that points
at its owning repository. For a marketplace-owned plugin, use a local
source such as `./plugins/social-publishing`. For Codex, place the validated
plugin under `plugins/<name>` and append a local entry to
`.agents/plugins/marketplace.json` with installation, authentication and
category policy. A skill-only plugin can use one shared `skills/` directory
with a manifest for each host.

## Legal

Copyright © 2026 Tirso García Ibáñez. Apache-2.0, matching the repositories
this manifest points at.
