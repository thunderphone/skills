# ThunderPhone

Build an AI phone agent without leaving your editor or chat.

- Answer your business's calls: questions, bookings, messages
- Call your customers, or make calls for you

Describe your business in a line. The assistant asks a few quick questions,
builds your agent as a draft, and lets you hear it: it calls your phone or
gives you a talk link for your browser. When it sounds right, get it a number
and it's live. Talking to your agent uses free test credit. The skills tell the
assistant to ask before anything costs money or goes live; deleting things and
starting a campaign always wait for your confirmation.

## Install

- **Grok Build (Cursor):** once it is listed, install ThunderPhone from the
  marketplace. On Teams and Enterprise plans, an admin can add
  `thunderphone/skills` as a team marketplace now.
- **GitHub Copilot CLI:** `copilot plugin install thunderphone/skills:plugins/thunderphone-agent-plugin`
- **VS Code:** run **Chat: Install Plugin from Source** and enter
  `https://github.com/thunderphone/skills`, or add `thunderphone/skills` to
  `chat.plugins.marketplaces` and install ThunderPhone.
- **Kiro:** in the Powers panel choose **Add Custom Power**, then **Import
  power from a repository URL**, and enter
  `https://github.com/thunderphone/skills/tree/main/plugins/thunderphone-agent-plugin`.

The first time the assistant uses a ThunderPhone tool, a browser opens. Sign in
with ThunderPhone (or create an account), pick your organization and approve.
Your client keeps the sign-in; you never paste a key.

## Try asking

- "Set up something to answer my business phone."
- "Build an agent that calls me, and let me hear it first."
- "Move my receptionist over from Vapi."

## What it connects to

ThunderPhone's MCP server only (https://api.thunderphone.com/v1/mcp), signed in
with OAuth. The assistant acts only in the organization you approved. Skills
are instructions only: no scripts, no hooks, no local servers, and nothing
reads a key from your machine. To disconnect, open **Settings → Security → Apps
you connected** in ThunderPhone and choose **Disconnect**.

Every phone call your agent makes or answers opens with a spoken notice that
the caller is talking to an AI, and that the call is recorded when it is.

## Troubleshooting

- No browser opened: run your client's MCP sign-in command (for example
  "Authenticate" on the ThunderPhone server) and try again.
- A number doesn't ring through: ask the assistant to check the number.
- Calls don't go out: a new number takes calls, but calling out needs
  ThunderPhone's approval first. The assistant gives you the link to ask.

Support: support@thunderphone.com · Privacy: https://thunderphone.com/privacy ·
Docs: https://thunderphone.com/docs/guides/use-in-other-ai-apps
