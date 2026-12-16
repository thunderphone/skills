# ThunderPhone Agent Skills

Procedures and plugin packaging for building, connecting, testing, and operating
ThunderPhone voice agents. The skills work with Claude Code, Codex, Cursor, VS
Code, and other clients that implement the [Agent Skills specification](https://agentskills.io).

## Install

Install the portable skills:

```bash
npx skills add thunderphone/skills
```

Install the Claude Code plugin:

```text
/plugin marketplace add thunderphone/skills
/plugin install thunderphone@thunderphone-skills
```

Install the Codex plugin:

```bash
codex plugin marketplace add thunderphone/skills
codex plugin add thunderphone@thunderphone-skills
```

The other clients install the OAuth-only plugin in
[`plugins/thunderphone-agent-plugin/`](./plugins/thunderphone-agent-plugin/)
(Agent Plugins 1.0: the MCP server and the MCP skills, no REST skills and no key):

```bash
# GitHub Copilot CLI
copilot plugin install thunderphone/skills:plugins/thunderphone-agent-plugin

# Gemini CLI (the extension at this repository's root: the MCP server and GEMINI.md)
gemini extensions install https://github.com/thunderphone/skills
```

- **Grok Build (Cursor):** once it is listed, install ThunderPhone from the
  marketplace. On Teams and Enterprise plans, an admin can add this repository
  now under **Dashboard → Plugins & MCPs → New marketplace → Import from a
  repository** (`.cursor-plugin/marketplace.json`).
- **VS Code:** run **Chat: Install Plugin from Source** and enter
  `https://github.com/thunderphone/skills` (VS Code reads
  `.github/plugin/marketplace.json`).
- **Kiro:** in the Powers panel choose **Add Custom Power → Import power from a
  repository URL** and enter
  `https://github.com/thunderphone/skills/tree/main/plugins/thunderphone-agent-plugin`.

Each client opens a ThunderPhone sign-in in the browser the first time it
connects. Chat apps such as Gemini, Grok, Perplexity, Mistral, Manus and Notion
take the server URL as a custom connector:
[Use ThunderPhone in other AI apps](https://thunderphone.com/docs/guides/use-in-other-ai-apps).

To use only the REST skills in another client, clone the repository and copy
the skill directories at its root into the agent-skills directory your client
supports. Do not copy `plugins/`, which holds the generated packages.

## Connect the MCP server

The plugin connects to ThunderPhone's MCP server,
`https://api.thunderphone.com/v1/mcp`, and signs in with OAuth: the first tool
call opens a browser where you approve one ThunderPhone organization, and the
client keeps the token. No config in this repository carries a credential, and
the plugin never reads one from your machine.

```bash
# Claude Code (the plugin adds this for you)
claude mcp add --transport http --scope project thunderphone https://api.thunderphone.com/v1/mcp

# Codex
codex mcp add thunderphone --url https://api.thunderphone.com/v1/mcp
codex mcp login thunderphone

# Cursor: copy the project-scoped config from this repository.
mkdir -p /path/to/your-project/.cursor
cp .cursor/mcp.json /path/to/your-project/.cursor/mcp.json
```

VS Code can use `.vscode/mcp.json`. See the
[`thunderphone-mcp-setup`](./thunderphone-mcp-setup/SKILL.md) skill for all
supported clients.

## What the plugin runs and sends

- **MCP server:** the plugin's only server is the remote ThunderPhone MCP
  server above. Tool calls go to ThunderPhone with your OAuth token and act only
  in the organization you approved. Deletes always ask for your confirmation
  first; in Claude, so does every call and text.
- **Skills:** Markdown procedures. Their REST examples are code for your own
  application, which authenticates to ThunderPhone's API with your own
  organization key; the plugin itself never reads or sends that key.
- No hooks, no local servers, no package installs.

Your MCP client stores the OAuth token; ThunderPhone keeps only a hashed copy
to check it. To disconnect, open **Settings → Security → Apps you connected**
in ThunderPhone and choose **Disconnect**
([OAuth guide](https://thunderphone.com/docs/guides/oauth.md)). What ThunderPhone
collects and how it is used is in the [privacy policy](https://thunderphone.com/privacy).

The server is listed in the official MCP Registry as
`io.github.thunderphone/thunderphone` (`server.json` in this repo). Its remote declares no
header, so registry clients sign in with OAuth instead of asking for a key. After changing that
file, raise its `version` and have an owner of the `thunderphone` GitHub organization republish
it from this directory. `mcp-publisher login github`'s browser flow can't see organization roles,
so log in with a token that can read them (the GitHub CLI's token has `read:org`):

```bash
mcp-publisher login github --token "$(gh auth token)" && mcp-publisher publish
```

## Skills

- `setup-api-key` — create, store, verify, and troubleshoot an organization API key.
- `create-agent` — choose a model tier and create, edit, deploy, or discard an agent draft.
- `thunderphone-prompt-builder` — write and validate a production voice-agent prompt.
- `get-phone-number` — provision a ThunderPhone number or connect a carrier through SIP.
- `handle-inbound-calls` — attach an inbound agent and pass dynamic call context safely.
- `place-outbound-calls` — clear the consent gate, place calls, and retrieve results.
- `build-tool-integration` — connect HTTP functions, API connections, and remote MCP tools.
- `setup-webhooks` — subscribe to events and verify signed webhook deliveries.
- `add-knowledge` — import documents and URLs, search them, and attach knowledge to agents.
- `test-agent` — generate scenarios, run simulations, inspect evidence, and iterate.
- `iterate-on-agent` — review and edit a prompt, replay real and simulated conversations on the draft, compare configurations, listen, and deploy with approval.
- `thunderphone-cli` — keep an agent as files in git: pull, diff, push, sync knowledge, test in CI and deploy with the CLI.
- `run-campaign` — create compliant outbound campaigns, load contacts, and monitor stats.
- `embed-web-widget` — ship the React, headless, or CDN web-call widget.
- `use-with-pipecat` — use ThunderPhone Realtime as a Pipecat model service.
- `use-with-livekit` — use the current ThunderPhone LiveKit plugin fork.
- `use-with-openai-realtime` — point an OpenAI Realtime client at ThunderPhone.
- `migrate-from-vapi` — import Vapi agents and close manual migration gaps.
- `migrate-from-retell` — import Retell agents and close manual migration gaps.
- `migrate-from-bland` — import Bland agents and close manual migration gaps.
- `migrate-from-elevenlabs` — import ElevenLabs agents and close manual migration gaps.
- `migrate-off-thunderphone` — export an agent and rebuild it on LiveKit Agents, Pipecat, Vapi, or Retell.
- `thunderphone-mcp-setup` — configure the MCP server for six coding-agent clients.

## Contributing

Treat the production OpenAPI document and the raw Markdown documentation as the
source of truth. Keep procedures concise, use real methods and fields, and do
not include credentials or fabricated resource identifiers.

After editing a canonical skill, refresh and validate the generated Codex tree
(the sync script lives in the ThunderPhone monorepo, outside this pack, as
`scripts/agent-skills-sync-plugin-tree.sh`).

Keep each root skill and its copy under `plugins/thunderphone/skills/`
byte-identical. Pull requests should include both sides of that generated tree.

The Claude plugin directory lists `plugins/thunderphone-claude/`, not this root
pack: OAuth MCP tools only, with the skills from
`plugins/thunderphone-directory/skills/` that Claude's tool profile can run. The
same sync script refreshes it.

Its README is the directory's long description, so it holds only user-facing
text. Its skills are copies of `plugins/thunderphone-directory/skills/`, without
`run-campaign` (Claude's MCP tool profile has no campaign tools). Edit the
directory copy, then run `scripts/agent-skills-sync-plugin-tree.sh`;
`scripts/agent-skills-check.py` fails when the two drift, when a skill there
names a tool Claude's profile hides, or when anything there handles a
credential. The REST skill pack at this root, which uses an API key, is not part
of the Claude plugin.

A Claude plugin version is released by bumping its `plugin.json` version. The
release goes out only after production's API is running every server change
up to that commit (`scripts/ci/claude_plugin_release_ready.py`), and only if
the package names nothing but tools production lists to Claude, none of which
takes personal details, documents or secrets
(`scripts/claude-plugin-surface-check.py`, which reads production's switch
settings and also runs on every pull request that touches the plugin).

`plugins/thunderphone-agent-plugin/` is the package for Grok Build, GitHub
Copilot, VS Code and Kiro: an Agent Plugins 1.0 `plugin.json` and `mcp.json`, a
`.cursor-plugin/plugin.json` for Grok Build, a `.mcp.json` for the Grok Build
terminal (`grok` reads neither `mcp.json` nor `.cursor-plugin/plugin.json`), and every skill in
`plugins/thunderphone-directory/skills/` (the same sync script copies them;
those clients get the full MCP tool list, campaigns included). The catalogs that
point at it are `.cursor-plugin/marketplace.json` and
`.github/plugin/marketplace.json`; `gemini-extension.json` and `GEMINI.md` are
the Gemini CLI extension, which must sit at the repository root.
`scripts/agent-skills-check.py` fails if any of them declares a header, env or
command for the MCP server, if the skills drift, or if `server.json`'s remote
asks for a header. Raise the version in both of that package's manifests when
its skills change, then resubmit it where it is listed.

## Maintainers

This repository is a generated public mirror of ThunderPhone's canonical skill
pack. Maintainers publish reviewed upstream changes; direct edits here may be
overwritten by the next mirror update.

## Sources

- Documentation index: https://thunderphone.com/docs/llms.txt
- API introduction: https://thunderphone.com/docs/api-reference/introduction.md
- MCP guide: https://thunderphone.com/docs/guides/thunderphone-mcp-server.md

## License

[MIT](./LICENSE) © Autophonix, LLC.
