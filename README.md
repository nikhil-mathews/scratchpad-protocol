# Scratchpad Protocol

Give one coding assistant a task and let others independently challenge its approach before anyone edits code. The primary weighs the feedback, explains its decisions and delivers the result. The assistants exchange files in one local checkout, so you don't have to copy responses between chats.

## Install in your project

Open the project you want to use in a coding assistant. Paste this prompt once per repository.

```text
Implement Scratchpad v2 in this repository from https://github.com/nikhil-mathews/scratchpad-protocol/blob/main/scratchpad-collaboration-plan.md
```

If the assistant can't open GitHub, download the [specification](scratchpad-collaboration-plan.md), attach it and say `Implement scratchpad-collaboration-plan.md`.

The specification tells the assistant how to create the operating guide, activation rules, read-only Python helper, ignore rules and tests. Installation alone does not start a review.

## Try your first review

Open **the same local project folder** in each app. Start a fresh chat in each and send the messages below in any order.

| App | Default role | Message |
| --- | --- | --- |
| Codex | Primary | `Compare CSV and JSON for exporting our data. Reply in chat. Scratchpad protocol.` |
| Claude Code | Reviewer | `Scratchpad protocol.` |
| Antigravity | Reviewer | `Scratchpad protocol.` |

Only have two apps? Name the sole reviewer in the primary's request, for example `Claude is the only reviewer.` You can change the default team in your project's `Scratchpad/PROTOCOL.md`.

Each reviewer records an independent assessment before reading the draft. The primary waits for every named reviewer and can revise the proposal for another round. You get the result in the primary chat.

## Choose the outcome

| Ask the primary | What happens |
| --- | --- |
| `Plan a CSV export. Scratchpad protocol.` | Saves a reviewed plan under `docs/plans/` and stops. |
| `Compare export formats. Reply in chat. Scratchpad protocol.` | Answers in chat without creating a final document. |
| `Implement CSV export and test it. Scratchpad protocol.` | Reviews the approach, then the primary makes the changes and verifies them. |

Reviewers assess the proposed approach. The primary checks the finished work. Send `Scratchpad resume` to an interrupted participant or `Scratchpad cancel` to the primary to stop an open review.

## Before relying on it

- Each app needs Python 3 and access to the same local coordination files, including ignored files. Use one task at a time.
- Coordination needs no separate API key or server. Each assistant still uses its own context and usage allowance.
- Keep secrets and personal data out of shared files. Local coordination files can still be read by participating assistants.
- Run the [acceptance checks](scratchpad-collaboration-plan.md#8-acceptance-before-relying-on-unattended-operation) in a disposable checkout. Verify that each app can wait and resume before leaving a review unattended.
