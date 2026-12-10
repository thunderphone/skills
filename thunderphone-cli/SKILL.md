---
name: thunderphone-cli
description: Keep a ThunderPhone voice agent as files in a repository and change it with the thunderphone CLI. Pull the agent to agent.json, prompt.md and knowledge.json, diff local edits against the live draft, push them, sync knowledge files, run test scenarios that fail CI, and deploy. Use when someone wants to edit an agent from the terminal or a coding agent, version an agent in git, review agent changes in pull requests, or deploy agents from GitHub Actions or other CI.
license: MIT
compatibility: Requires Node.js 18.18 or later and either `thunderphone login` or THUNDERPHONE_API_KEY. Test runs, calls and number provisioning are billable.
metadata:
  author: thunderphone
  version: "1.0"
---

# Keep an agent as code with the thunderphone CLI

The `thunderphone` CLI (npm package `thunderphone`, run it with `npx thunderphone`)
turns an agent into files you can edit, diff, review and deploy. Every command
takes `--json` and exits nonzero on errors, so a coding agent or CI job can read
the result.

## Set up

1. Authenticate: `npx thunderphone login` opens a browser device-code flow. In
   CI, or when the person prefers an API key, export `THUNDERPHONE_API_KEY`
   (it takes precedence over a stored login). Use the `setup-api-key` skill to
   create one.
2. Find the agent: `npx thunderphone agents list --json`.
3. Pull it: `npx thunderphone agents pull <agent_id> <dir>`. This writes:
   - `agent.json`: every setting of the draft, by the name the API takes.
   - `prompt.md`: the instructions.
   - `knowledge.json`: attached knowledge documents (ids and names).
   - `.thunderphone/state.json`: the agent, the API, and the draft version
     that was pulled. Commit it. Never edit it by hand.
   - `AGENTS.md` and `CLAUDE.md` describing this loop, when absent.

For a new agent, write `agent.json` with a `prompt` (see `create-agent`), then
`npx thunderphone agents create --file agent.json --pull .`.

## The loop

1. Edit `prompt.md` or `agent.json`. Follow `thunderphone-prompt-builder` for
   prompt content.
2. `npx thunderphone agents diff` shows each changed field; prompts show as a
   line diff. `--exit-code` exits 1 when anything differs.
3. `npx thunderphone agents push` writes only the changed fields to the draft.
   Callers keep the deployed version. Push sends the draft version from the
   last pull, and refuses (`draft_changed`) if anyone changed the draft since:
   run `diff`, then `pull` and reapply the edit. Use `--force` only when the
   person asks to overwrite the other change. `--dry-run` previews. A field
   that is not an agent setting is refused.
4. Test the draft:
   - `npx thunderphone test run --consent-to-charge` runs the agent's saved
     scenarios, waits for grades, and exits 0 when all pass, 1 when any fail,
     2 when grading did not finish before `--timeout`. It is billable: get the
     person's OK first. Use `test-agent` to create scenarios.
   - `npx thunderphone test talk` prints a single-use link for the person to
     talk to the draft in a browser.
5. `npx thunderphone agents deploy -m "<why>"` puts the draft live. It refuses
   when local files differ from the live draft or the draft changed after your
   push. The message is appended to `.thunderphone/deploys.jsonl`. Deploying
   needs an organization admin or owner; ask the person before deploying.

## Knowledge

Keep source files in a folder such as `knowledge/` (.txt, .md, .csv, .pdf,
.docx; names must be unique). `npx thunderphone kb sync knowledge --dry-run`
shows the plan; without `--dry-run` it uploads new files, replaces changed ones
(by SHA-256), detaches files you deleted, and leaves documents attached in the
dashboard alone. Changed files become new documents on the draft; nothing is
deleted from the library. The changes are on the draft: deploy afterwards.

## Watch calls

`npx thunderphone calls tail --agent <agent_id> --timeout 300` prints calls as
they start and end (`--json` prints one object per line).
`npx thunderphone calls transcript <call_id>` reads one.

## CI

Store an API key as a CI secret named `THUNDERPHONE_API_KEY`. On pull requests,
run `npx thunderphone agents diff` to show the change. On merge, run
`npx thunderphone agents push --force` (git is the source of truth there),
`npx thunderphone test run --consent-to-charge`, then
`npx thunderphone agents deploy -m` with the commit message. A failing test
exits 1 and stops the deploy.
The [CLI guide](https://thunderphone.com/docs/guides/cli.md) has a complete
GitHub Actions workflow.

## Common errors

| Error | Meaning | Fix |
| --- | --- | --- |
| `draft_changed` | Someone changed the draft after your pull or push. | `agents diff`, then `agents pull` and reapply, or `push --force` with the person's OK. |
| `agent.json has fields that are not agent settings` | A typo or a read-only field. | Compare with `agents get <agent_id> --json`. |
| `Your files differ from the live draft` | Deploy found unpushed edits. | `agents push` first. |
| `This project belongs to ...` | The CLI points at a different API than the pull did. | Set `THUNDERPHONE_API_BASE_URL` to match, or pull again. |
| `price_change_needs_confirmation` | The deploy raises the per-minute price. | Tell the person the new price; with their OK, `agents deploy --confirm-price-change`. |
