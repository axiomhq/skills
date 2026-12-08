# Axiom Skills

Agent skills for working with [Axiom](https://axiom.co). Skills are folders of instructions, scripts, and resources that coding agents load dynamically to improve performance on specialized tasks.

## Available Skills

| Skill                                          | Description                                    |
| ---------------------------------------------- | ---------------------------------------------- |
| [axiom-sre](skills/axiom-sre/)                       | Hypothesis-driven SRE investigation with Axiom |
| [axiom-spl-to-apl](skills/axiom-spl-to-apl/)               | Translate Splunk SPL queries to Axiom APL      |
| [axiom-build-dashboard](skills/axiom-build-dashboard/) | Design, create, edit, and migrate Axiom dashboards with connected MCP tools |
| [axiom-alerting](skills/axiom-alerting/) | Manage Axiom monitors and notifiers with the Axiom MCP server |
| [axiom-control-costs](skills/axiom-control-costs/) | Analyze ingest and query usage to identify candidates for cost reduction |
| [axiom-ingest](skills/axiom-ingest/) | Send non-OpenTelemetry logs and events to Axiom |
| [axiom-create-org](skills/axiom-create-org/) | Create a temporary Axiom organization through the CLI and hand off its claim link |
| [otel-semantic-conventions](skills/otel-semantic-conventions/) | Select OpenTelemetry attributes and convention versions for Axiom |
| [otel-instrumentation](skills/otel-instrumentation/) | Implement OpenTelemetry traces, metrics and logs for Axiom |

## Script requirements

Install only the tools needed by the selected phase.
Follow each skill's README for its prerequisites.

- **jq** - JSON processor (`brew install jq` or `apt install jq`)
- **curl** - HTTP client (usually pre-installed)
- **timeout** or **gtimeout** - Required by SRE scripts (`brew install coreutils` on macOS)

## MCP Server

`.mcp.json` configures the hosted [Axiom MCP Server](https://github.com/axiomhq/mcp) at `https://mcp.axiom.co/mcp` for agent clients that install plugins from a manifest. APL queries use `queryDataset`; metrics queries use `queryMetrics` with MPL. See the [MCP setup docs](https://axiom.co/docs/console/intelligence/mcp-server).

## Installation

### Codex

Register Axiom's marketplace so Codex can find its plugins:

```bash
codex plugin marketplace add axiomhq/skills
```

Install the Axiom plugin, which includes all skills in this repository and the hosted MCP server connection:

```bash
codex plugin add axiom@axiom
```

In `axiom@axiom`, the first name is the plugin and the second is the marketplace.

Authorize Axiom in your browser when prompted. If you already added Axiom MCP manually, keep one connection to avoid duplicate tools.

To update, run `codex plugin marketplace upgrade axiom`, then `codex plugin add axiom@axiom`. Start a new session to use the update.

### Claude Code

```bash
claude plugin marketplace add axiomhq/skills
claude plugin install axiom@axiom
```

Restart Claude Code, then use `/mcp` to authorize Axiom.

To update, run `claude plugin marketplace update axiom`, then `claude plugin update axiom@axiom`. Restart Claude Code to load it.

### Cursor

On Enterprise, ask an admin to enable **Allow Local Plugin Imports**.

Clone into Cursor's local plugin directory:

```bash
git clone https://github.com/axiomhq/skills.git ~/.cursor/plugins/local/axiom
```

Reload Cursor and authorize Axiom when prompted. To update an existing install, run `git -C ~/.cursor/plugins/local/axiom pull --ff-only`, then reload Cursor.

Teams and Enterprise admins can also import `axiomhq/skills` through **Plugins & MCPs → Add Marketplace → Import from Repo** in the Cursor dashboard. See [Cursor's plugin guide](https://cursor.com/docs/plugins).

### Amp

Clone into Amp's system plugin directory. The directory name becomes the plugin name, so the skills appear as `axiom:axiom-sre`, `axiom:axiom-build-dashboard`, and so on:

```bash
git clone https://github.com/axiomhq/skills.git ~/.config/amp/plugins/axiom
```

Amp plugins can't declare MCP servers, so add the Axiom MCP server separately:

```bash
amp mcp add axiom https://mcp.axiom.co/mcp
```

Restart Amp and authorize Axiom when prompted. To update, run `git -C ~/.config/amp/plugins/axiom pull --ff-only`, then run `plugins: reload` from the command palette. See [Amp's plugin guide](https://ampcode.com/docs/customize/plugins).

### Gemini CLI

```bash
gemini extensions install https://github.com/axiomhq/skills
```

Restart Gemini CLI, then use `/mcp auth axiom` to authorize Axiom.

To update, run `gemini extensions update axiom`, then restart Gemini CLI. See the [Gemini extension reference](https://geminicli.com/docs/extensions/reference/).

### Private package

Axiom applications can install `@axiomhq/skills` from GitHub Packages.
The package contains the existing skill directories and their resources. It adds no runtime dependencies or installation scripts.

Use a token with package read access. GitHub Actions consumers also need access to this package from their repository.
Keep credentials in the local environment or CI secrets.

Flue imports a skill and bundles its supporting files:

```ts
import instrumentation from '@axiomhq/skills/skills/otel-instrumentation/SKILL.md';
```

The package version follows the plugin releases. Existing plugin installations remain available from the public repository.

### Skills installer

```bash
npx skills add axiomhq/skills
```

This installs all skills. Skills have dependencies on each other (e.g., `axiom-control-costs` uses `axiom-alerting` and `axiom-build-dashboard`), so installing all is recommended.

For SRE, run `scripts/init` from the installed skill directory; its location depends on your agent or plugin installer. From a checkout of this repository:

```bash
./skills/axiom-sre/scripts/init
```

This initializes SRE configuration and memory under `~/.config/axiom-sre/`. Edit the generated `config.toml` to add your deployments, then run the initializer again. See [SRE setup](skills/axiom-sre/README.md#setup) for configuration and migration from `~/.axiom.toml`.

## Configuration

Skills use your configured credentials to query Axiom and optional Grafana, Pyroscope, Sentry, Slack, and Kubernetes connections. They can update dashboards and alerts. SRE stores investigation memory locally and can sync it to a Git repository you configure.

Dashboard and alerting workflows use the connected Axiom MCP server.

SRE uses `~/.config/axiom-sre/config.toml` with `[axiom.deployments.<name>]` sections. See [SRE setup](skills/axiom-sre/README.md#setup) for configuration.

Cost-control uses MCP for Axiom operations. Local helpers analyze exported results.
Follow [Cost-control prerequisites](skills/axiom-control-costs/README.md#prerequisites)
for the selected phases.

## Releases

Use conventional commit titles: `feat:`, `fix:`, or `docs:`. Release Please opens a PR to update `version.txt`, all five client manifests, and `CHANGELOG.md`. The daily run also picks up SRE sync commits.

SRE syncs and eval baseline updates also open PRs. On bot PRs, click **Approve workflows to run** if GitHub requests it, then review and merge once CI passes. SRE changes still come from Gilfoyle; update their source there.

Merging the release PR automatically creates a GitHub release and attaches `axiom-openai-plugin.zip` from that commit. Download the ZIP and submit it to OpenAI using the docs below.

### Marketplace docs

- [OpenAI / Codex](https://developers.openai.com/plugins/deploy/submission)
- [Claude plugins](https://claude.com/docs/plugins/submit)
- [Cursor](https://cursor.com/docs/plugins)
- [Gemini CLI](https://geminicli.com/docs/extensions/releasing/)
- [Grok Build](https://github.com/xai-org/plugin-marketplace/blob/main/CONTRIBUTING.md)

## License

MIT License - see [LICENSE](LICENSE)

## Private package publishing

Run the `Publish skills package` workflow on `main` to publish `@axiomhq/skills` to GitHub Packages.
The workflow uses `GITHUB_TOKEN` with package write permission and publishes with restricted access, like ctrl's UI and query-results packages.
Release Please keeps `package.json` aligned with `version.txt`.

After the first publication, grant consuming repositories package read access in GitHub Packages.
Inspect the package with `npm pack --dry-run` before publishing. Each version can be published once.
