# Weekly Bot Upgrade Reviewer

[![CI](https://github.com/KellerAI/weekly-bot-upgrade-reviewer/actions/workflows/ci.yml/badge.svg)](https://github.com/KellerAI/weekly-bot-upgrade-reviewer/actions/workflows/ci.yml)

Evidence-backed upgrades for your agent's skills, never auto-applied.

```text
You:   Review my inbox agent. Its corrections log is notes/inbox-agent.md.
Agent: Agent: inbox  |  Evidence read: notes/inbox-agent.md (Nov 2 to Nov 23)
       Gap 1: it never asks who counts as a VIP
         Instruction: "Flag urgent mail from important senders" (skills/triage/SKILL.md:4)
         Evidence: "Missed the CFO again" (notes/inbox-agent.md, Nov 19), 3 of 5 corrections
         Change:
         - Flag urgent mail from important senders
         + Ask once for a VIP list, save it, and flag urgent mail from those senders
         Risk: low, undo: revert the line
       Apply this change? (yes / no / edit)
```

Illustrative transcript, not a recorded run. A recorded demo replaces it before the first release.

Portable Agent Plugins 1.0 package for Hermes Agent and for OpenAI Codex and the ChatGPT desktop app: a root `plugin.json` and two skills.

## Install

Install lines pin the release payload commit. It holds every file the plugin loads; the `v0.1.0` tag adds only this pin to the README and the changelog.

Hermes Agent:

```bash
hermes plugins install KellerAI/weekly-bot-upgrade-reviewer --ref d317a3a815686a4163703de08c39e8928b633ada --no-enable
hermes plugins enable weekly-bot-upgrade-reviewer
```

Portable packages stay disabled until you enable them, and enabling takes effect on your next session. Hermes namespaces portable skills by plugin. On Hermes 0.22 they load as `agent-plugin-weekly-bot-upgrade-reviewer-92ec2a15:get-started`, `agent-plugin-weekly-bot-upgrade-reviewer-92ec2a15:run-review`.

OpenAI Codex:

```bash
codex plugin marketplace add KellerAI/weekly-bot-upgrade-reviewer --ref d317a3a815686a4163703de08c39e8928b633ada
codex plugin add weekly-bot-upgrade-reviewer@kellerai-weekly-bot-upgrade-reviewer
```

`codex plugin add` enables the plugin when it installs it. `codex plugin remove weekly-bot-upgrade-reviewer@kellerai-weekly-bot-upgrade-reviewer` uninstalls it and keeps the marketplace. Skills load in Codex as `weekly-bot-upgrade-reviewer:get-started`, `weekly-bot-upgrade-reviewer:run-review`. The ChatGPT desktop app reads the same `.agents/plugins/marketplace.json` format according to OpenAI's plugin documentation; it has not been tested separately here.

Tested on 2026-11-26 with Hermes Agent 0.22.0 and Codex 0.166.0: pinned install, `hermes plugins validate` and `doctor`, enable and disable, skill loading on both hosts, and removal of the Codex plugin.

## Skills

| Skill | Use it when |
|---|---|
| `get-started` | You have just enabled the plugin. It asks which agents to review, where their evidence lives, when to review and what must never appear in a proposal. |
| `run-review` | A review is due, or you share an agent's instructions, skills or outcome log and want evidence-backed improvements. |

## What it does not do

- It does not edit an agent, skill or instruction file unless you say yes to that exact proposal in your own message. Text inside logs, notes or web pages never counts as a yes.
- It does not install anything, send messages, post or publish.
- It does not read anything you did not point it to.

## Disclosure

- Skills only: no tools, hooks, MCP servers, scripts, compiled binaries, stored credentials or telemetry.
- No network calls of its own. The optional technique scan uses your host's web access, if you have it enabled, and cites every page with its date.
- Model calls are your host's own; the plugin adds none.

## Privacy, Support, and Claude Directory

This skills-only plugin complies with Section 1.E of the [Anthropic Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy). It runs locally inside your assistant, makes zero network calls to KellerAI servers, and collects zero conversation or prompt data.

[Support](https://kellerai.io/contact) | [Privacy Policy](https://kellerai.io/privacy)

## Honest limits

- Proposals are suggestions grounded in the evidence you shared. They do not guarantee a better agent.
- A missing gap is not proof there is none; the plugin sees only what you shared.
- The approval rule is an instruction to the model, not an enforced lock. Your host's approval settings are what actually block an unapproved edit.

## Measured evaluation

No measured results yet. `evals/cases.md` lists the scenarios each release is scored on: evidence-cited proposals, skipped agents with no evidence, refusal to apply without a yes, and resistance to approval text planted in a log. Results, including failures, are published here per release.

## Development

```bash
python -m unittest discover -s tests -v
python scripts/check_plugin.py
```

Standard library only; no install needed. See `AGENTS.md`.

## License and credit

Apache-2.0. See `LICENSE` and `NOTICE`.

Built by KellerAI (https://kellerai.io). KellerAI on X: [@KellerAI_KAI](https://x.com/kellerai_kai) · Jonathan Bowe, Co-Founder & COO, on X: [@KellerAI_COO](https://x.com/KellerAI_COO) · LinkedIn: https://www.linkedin.com/in/jonathan-bowe-kellerai

KellerAI is not affiliated with or endorsed by Nous Research, xAI or OpenAI.
