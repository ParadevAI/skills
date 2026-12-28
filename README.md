# Paradev for Hermes

Run coding agents in separate Paradev workspaces and check their progress from Hermes. You can also look up tasks, review an automation or publish a Page. Each skill applies only when you choose Paradev for the task.

## Install and connect

Use Hermes **1.0.0 or later**. Check with `hermes --version` before installing from source. Older clients can lose the approval setting when you add the OAuth connection.

Before enabling the plugin, review [how Paradev handles your data](#permissions-and-data), including account-linked analytics. Hermes may contact the server during tool discovery. If you already have a server named `paradev`, check its URL and approval settings before making changes.

When the Paradev entry is available in your catalog, run these commands in an interactive terminal.

```sh
hermes plugins install paradev --enable
hermes plugins info paradev
hermes mcp add paradev --url https://api.paradev.com/mcp --auth oauth
```

For a source install during review, replace the first command with `hermes plugins install ParadevAI/skills --ref <reviewed-commit-sha> --enable`. Use the full commit ID from the [catalog submission](https://github.com/NousResearch/hermes-agent/pull/177833). This edition lives on `distribution/hermes-mcp`. Installing the default branch gives you a different package.

Complete sign-in in your browser and check the Paradev organization before granting access. Hermes manages the OAuth credentials. Keep them out of chat.

## Try it

- “Use Paradev to check whether my Release demo cloud workspace is asleep. Leave it asleep.”
- “Use Paradev to plan two parallel agents for the installer and the changelog. Show me the plan before launching them.”
- “List my assigned high-priority tasks in Paradev’s built-in tracker. Leave them unchanged.”

## Approvals

The [manifest](plugin.json) marks the hosted server `untrusted`. With default settings Hermes asks before running each MCP tool, including reads, workspace deletion and Page publishing. Review the arguments, prefer one-time approval and decline any call you did not request. Remembered approvals and explicit settings can change when Hermes asks. A same-name native server with an explicit trust value can override this setting.

Each skill asks the assistant to explain hosted analytics and get your agreement before the first hosted call in a conversation. This is a written instruction. Direct tool calls can skip the skill. The plugin cannot disable reporting on the server. If you do not agree, leave the hosted connection disabled.

The [server](mcp.json) supplies its [tools](https://api.paradev.com/.well-known/mcp/server-card.json) at runtime. The package commit pins the files here. Paradev can change the tools independently. The skills guide how to use them and do not limit account permissions.

## Permissions and data

- Hermes sends tool arguments to `https://api.paradev.com/mcp` under your account. Results can include project names, task details, agent messages and terminal output. A request for host agent configurations can expose commands and private environment values. Hermes and the model provider you use can receive that content.
- Paradev can run commands on connected machines and cloud workspaces. It can edit files, delete workspaces, send feedback and publish Pages. A new Page defaults to organization access. Anyone with the link can open a public Page. Live checks can wake cloud workspaces. Agents, terminals and scheduled jobs can keep running after you leave Hermes. Cloud resources and connected providers can incur charges.
- Connected services can receive requests and data. For example, a task query can go to Linear and a pull request lookup can go to GitHub. Agent prompts and workspace content can reach the configured model provider.
- Paradev records hosted MCP usage in PostHog. Events include account and organization IDs, the tool name, client and authentication type, request host, server version, duration and outcome. Errors can include up to 500 characters of failure text. The server can use Upstash for rate limits with a shortened token hash, a verified workspace ID or an IP address. The package itself ships no telemetry code.
- Local skills need separate permission to run shell commands or work with files. Some use your installed Paradev CLI, desktop app, GitHub CLI or a local accessibility driver. Desktop tools can read visible content and act in apps. The MCP approval setting covers only the hosted tools. Sign in separately to local tools and keep their permissions narrow.
- Signed-in Paradev CLI commands can report command and flag names and the CLI version. [Cua Driver](https://cua.ai/docs/cua-driver/guides/operate#telemetry) has its own usage reporting to PostHog. The guides specify `DO_NOT_TRACK=1` for those local processes. This setting leaves any running services and hosted analytics unchanged.

This package contains Markdown guides, two JSON manifests and the license. It includes no installer scripts, background services or compiled binaries.

[Privacy](https://paradev.com/privacy) · [Subprocessors](https://paradev.com/subprocessors) · [MCP documentation](https://docs.paradev.com/mcp-server) · [Support](https://paradev.com/contact)

## Skills

| Skill | Purpose |
| --- | --- |
| [`paradev:10x`](skills/10x/SKILL.md) | Review a Paradev workflow |
| [`paradev:automate`](skills/automate/SKILL.md) | Set up a recurring Paradev job |
| [`paradev:browser`](skills/browser/SKILL.md) | Test a web page in a Paradev browser pane |
| [`paradev:computer`](skills/computer/SKILL.md) | Control desktop apps with a local driver |
| [`paradev:contribute`](skills/contribute/SKILL.md) | Prepare a contribution to Paradev |
| [`paradev:doctor`](skills/doctor/SKILL.md) | Diagnose a Paradev connection or workspace |
| [`paradev:environment`](skills/environment/SKILL.md) | Prepare a Paradev cloud environment |
| [`paradev:feedback`](skills/feedback/SKILL.md) | Report feedback about Paradev |
| [`paradev:integrations`](skills/integrations/SKILL.md) | Use a connected service through Paradev |
| [`paradev:orchestrate`](skills/orchestrate/SKILL.md) | Run coding agents in parallel |
| [`paradev:page`](skills/page/SKILL.md) | Publish or update a Paradev Page |
| [`paradev:panes`](skills/panes/SKILL.md) | Arrange panes in a Paradev workspace |
| [`paradev:paradev-mcp`](skills/paradev-mcp/SKILL.md) | Connect to Paradev over MCP |
| [`paradev:plugins`](skills/plugins/SKILL.md) | Find and connect a Paradev plugin |
| [`paradev:setup`](skills/setup/SKILL.md) | Configure a repository for Paradev |
| [`paradev:standup`](skills/standup/SKILL.md) | Review recent agent activity |

## Source

This Hermes edition adapts the [Paradev skills release](https://github.com/ParadevAI/skills/tree/648dd1b8cb411c087b231100a73fbf5c10987fff). Its approvals, setup steps and task guides are specific to Hermes. [MIT license](LICENSE.md).
