# ThunderPhone directory plugin (ChatGPT / Codex)

The package submitted to the OpenAI plugin directory: the remote MCP server with OAuth (`mcp.json`) and, from
1.1.0, a skills bundle (`skills/<name>/SKILL.md`, discovered from the package root).

## 1.3.1: the same experience as the Claude plugin

1.3.1 matches the Claude plugin (`../thunderphone-claude`, 1.3.1): the same skills, and on the server the same
1.3 experience (setup questions with tap answers, the talk-to-your-agent card, two-step calls and texts, a number
bought, connected and put live with one yes, free voice samples, simple pages for links). ChatGPT keeps the campaign
tools and `test_integration` that OpenAI approved; Claude's profile drops them at Anthropic's request.

The server side is `api/orgs/mcp_profiles.py` `CHATGPT` (ChatGPT's connector, redirecting to chatgpt.com, and
Codex), on while `CHATGPT_PLUGIN_V13` is.

## Nothing waits for a submission (Alex, 2026-12-08)

Founder ruling "Nothing ships frozen or drifts; plugins never hold other work" (`docs/agent/process-policy.md`):
every server change reaches ChatGPT's listing at the deploy that ships it, like every other client's. Nothing on
the server is held back for a submission. What stays pinned is only what live callers depend on: the published call
shapes (`api/orgs/test_mcp_v1_1.py`) and the tools OpenAI holds for review (`CHATGPT_PLUGIN_V13_HELD_TOOLS`, below).

The cadence:
- After a production deploy that changes ChatGPT's listing, a founder clicks Rescan in the portal. Changed tools
  that pass OpenAI's checks go live in ChatGPT; the rest are held for manual review and keep their earlier version.
  Add a held tool to `CHATGPT_PLUGIN_V13_HELD_TOOLS` so ChatGPT keeps calling it the way its live version says.
- The package (skills, manifest) is resubmitted whenever it has an update ready; a founder clicks Submit. Its review
  time holds only that package version, never the API, web, Zeus or MCP changes behind it.
- `cd api && python manage.py mcp_listing_changes` lists what changed in each listing since the last submission
  (`api/orgs/mcp_submitted_listings.json`); after submitting, `--record` updates that record. It reports, and never
  fails a build.
- As of 2026-12-08 OpenAI has a manual review appeal open for 1.3.1 (scans paused), so listing changes don't reach
  ChatGPT until it resolves. That holds nothing here.

How OpenAI's portal takes tool changes (learned 2026-11-20): it scans the server daily, and on Rescan, through the
portal's own connection, which is ThunderPhone org 6 in production. Every changed tool that passes its checks is
published to live ChatGPT at once, and the others keep their earlier version ("Earlier version published") until
OpenAI reviews them by hand ("Request manual review"). The 11-20 scan of 1.3 held `create_agent`, `update_agent`
and `provision_phone_number` and published the rest, two-step `place_call` and `send_sms` included. So the server
must switch for everyone at the rescan, not for the portal's organization alone. Three settings:

- `CHATGPT_PLUGIN_V13`: 1.3 for every ChatGPT and Codex connection.
- `CHATGPT_PLUGIN_V13_HELD_TOOLS`: the tools the scan held. Everyone else keeps their published definition and
  behaviour (a one-step `provision_phone_number`, for one) until OpenAI approves them.
- `CHATGPT_PLUGIN_V13_ORG_IDS`: the organizations that see 1.3 in full, held tools included: the portal's (6) and
  the review sandbox (172), so the scan and the reviewers see what is being reviewed.

Rollout: set all three on the prod API (`CHATGPT_PLUGIN_V13=true`,
`CHATGPT_PLUGIN_V13_HELD_TOOLS=create_agent,update_agent,provision_phone_number`, `CHATGPT_PLUGIN_V13_ORG_IDS=6,172`),
then Rescan in the portal, check the MCPs tab shows only the held tools as "Earlier version published", and add any
other tool it held to the list. Then "Request manual review" on the MCPs tab and "Submit for review" for the 1.3.1
package. After OpenAI approves, clear `CHATGPT_PLUGIN_V13_HELD_TOOLS`. To undo before that, set
`CHATGPT_PLUGIN_V13=false` and Rescan, which puts the 1.1 surface back.

ChatGPT's list is built from Claude's 1.3 surface, so a Claude-side edit changes it too, and the next scan sends
the change to ChatGPT. `api/orgs/test_mcp_listing_snapshot.py` checks the one pin left: a held tool keeps its
approved definition for ChatGPT connections outside `CHATGPT_PLUGIN_V13_ORG_IDS`. The demo recording (`review.demo_recording_url`) shows 1.3.1, recorded in ChatGPT against the
review sandbox on 2026-12-08; record a new one when the review cases change. Alex owns the submission.

`provision_phone_number` uses Claude's description (per-number prices) since 2026-12-08, for the 1.3.1 submission.

## Try asking

- "Set up something to answer my business phone."
- "Build an agent that calls me, and let me hear it first."
- "Move my receptionist over from my current voice AI platform."

Build the upload with:

```bash
cd agent-skills/plugins/thunderphone-directory && zip -r ../thunderphone-directory.zip plugin.json mcp.json assets skills
```

## Skills

These skills are written for the MCP tools, not for REST, and are their own source: they are not mirrored from
the pack in `agent-skills/<name>/` (those use `THUNDERPHONE_API_KEY` and REST calls, which a ChatGPT user does
not have). `scripts/agent-skills-check.py` checks them in CI: frontmatter, no credential handling or REST calls,
and every backticked tool, argument or result name must exist in `api/orgs/mcp_tools.py` (or the handlers and
link code beside it), so renaming a tool fails the check instead of a reviewer's chat.

Rules for adding one: the user never types a password, API key or other secret into chat (send them to the
ThunderPhone page a result's `web_url` opens instead), billable or outward actions say they need the user's yes, and agents are never set up to
collect payment card numbers, government ID numbers or health information.
