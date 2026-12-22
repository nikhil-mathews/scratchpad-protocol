# Scratchpad Protocol

Give one coding assistant a task and let others independently challenge its approach before anyone edits code. The primary weighs the feedback, explains its decisions and delivers the result. The assistants exchange files in one local checkout, so you don't have to copy responses between chats.

## Install in your project

Open the project you want to use in a coding assistant. Paste this prompt once per repository.

```text
Implement Scratchpad v3 in this repository from https://github.com/nikhil-mathews/scratchpad-protocol/blob/main/scratchpad-collaboration-plan_V3.md
```

If the assistant can't open GitHub, download the [specification](scratchpad-collaboration-plan_V3.md), attach it and say `Implement scratchpad-collaboration-plan_V3.md`.

The specification tells the assistant how to create the operating guide, activation rules, read-only Python helper, ignore rules and tests. Installation alone does not start a review.

### Upgrade from v2

Finish any open review first, then paste this prompt. Only the operating guide and the activation rule change.

```text
Upgrade Scratchpad in this repository from v2 to v3 using https://github.com/nikhil-mathews/scratchpad-protocol/blob/main/scratchpad-collaboration-plan_V3.md
```

See [what is new in v3](scratchpad-collaboration-plan_V3.md#upgrading-an-existing-installation). The [v2 specification](scratchpad-collaboration-plan.md) stays here for reference.

## Try your first review

Open **the same local project folder** in each app. Start a fresh chat in each and send the messages below in any order. The app that gets the request leads, and the others review.

| App | Message |
| --- | --- |
| The one that should lead | `Compare CSV and JSON for exporting our data. Reply in chat. Scratchpad protocol.` |
| Each of the others | `Scratchpad protocol.` |

Send the request to one app only. To lead on something you already discussed in a chat, send `Scratchpad primary` there.

The default team is Codex, Claude Code and Antigravity, and any of them can lead. You can change the team in your project's `Scratchpad/PROTOCOL.md`. Only have two apps? Name the sole reviewer in the request, for example `Claude is the only reviewer.`

Each reviewer records an independent assessment before reading the draft. The primary waits for every named reviewer and can revise the proposal for another round. You get the result in the primary chat, with a line on what each app added.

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
- Reviewers can't see your chat with the primary or anything attached to it. The primary passes on the decisions that matter and asks you about screenshots.
- Keep secrets and personal data out of shared files. Local coordination files can still be read by participating assistants.
- Run the [acceptance checks](scratchpad-collaboration-plan_V3.md#8-acceptance-before-relying-on-unattended-operation) in a disposable checkout. Verify that each app can wait and resume before leaving a review unattended.
