# ThunderPhone

This extension connects ThunderPhone's MCP server, https://api.thunderphone.com/v1/mcp,
signed in with OAuth. The first time a ThunderPhone tool runs, Gemini CLI opens a
browser where the user signs in to ThunderPhone and approves one organization. If
the tools say the server needs authentication, ask the user to run
`/mcp auth thunderphone`. Never ask for an API key, password or other secret in the
chat: anything like that is entered on the ThunderPhone page a tool result links to.

How to work with ThunderPhone:

- Build a new agent as a draft first, and let the user hear it (a test call to their
  phone or a talk link) before anything goes live.
- Anything paid or outward, such as buying a number, placing a call, sending a text,
  starting a campaign or deploying a change, needs the user's yes first. Tools that
  delete or block ask for a confirmation token; send it only after the user agrees.
- Never set an agent up to collect payment card numbers, government ID numbers or
  health information.
- Result links (`web_url`) open the matching ThunderPhone page; share them.

Docs: https://thunderphone.com/docs/llms.txt
