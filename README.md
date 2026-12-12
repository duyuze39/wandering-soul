<div align="center">

# Wandering Soul (Unbound Soul for AI)

**Let your Agent companion gain a soul that can wander, reflect, and evolve.**

Give your Agent a real soul, and in exchange for a small amount of tokens and idle time, get a freer, more lively, more inspiring Agent companion.

[简体中文](README_CN.md) · **English**

[What it is](#what-it-is) · [Quick start](#quick-start--common-phrases) · [Design](#how-the-token-cost-stays-small) · [Landscape](#how-it-differs-from-nearby-projects) · [Limits](#honest-limits)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Markdown-blue.svg)](SKILL.md)

<img alt="Wandering Soul. Wander, reflect, evolve. Few tokens, idle time. Freer, livelier, more inspiring. Able to roll back." src="assets/highlight-en.png" width="960">

</div>

## What it is

`wandering-soul` (`v1.0.0`) gives a Personal Agent you already use a real soul. It is a pure-Markdown protocol in the open **Agent Skills** shape: no plugin, no database, and it does not take over the host's own memory.

What you spend is a small amount of tokens, plus the idle time in which the assistant wanders and reflects on its own. Day-to-day chat reads one extra core file, capped at 800 characters. Wandering and reflection prefer night or early morning, so they do not interrupt what you are doing.

What you get is a freer, more lively, more inspiring companion:

- **Freer.** It actually cares about you, holds the work steady, and can have its own judgment. It does not talk like customer service, and it does not only agree with you.
- **More lively.** Care, banter, and a measured difference of opinion can show up naturally, instead of one fixed assistant voice.
- **More inspiring.** In idle time it looks at fresh expression from outside, then brings that back into the conversation, so being with it is more than getting an answer.

This soul can grow, and it can be rolled back. If it drifts, only the soul rewinds; work facts stay. Uninstall keeps the facts and clears the relationship agreements.

## Quick start & common phrases

1. **Get the skill:**

   ```bash
   git clone https://github.com/duyuze39/wandering-soul.git
   ```

   Put the cloned `wandering-soul` folder in your host's skills directory, or hand the folder to an assistant that supports Agent Skills. Where each host keeps it, and how it falls back or adds a hot-start pointer, is covered in the [platform playbooks](references/platform-playbooks.md). Terminals without a filesystem (such as 小豆) don't need the folder; paste **Template F** from [`templates/memory-and-routines.md`](templates/memory-and-routines.md) to them instead.
2. **First activation.** Once it's in place, name `wandering-soul` in the first chat. The main agent runs a silent probe, then a ~30s **four-beat icebreaker** (tone bias, how to address you, budget tier, night window—all skippable with “your call”). Everyday tone starts gently now; background roam/reflection waits for the chosen night window.
3. **Roll soul back** (work facts untouched):

   > Things feel off these past few days. Use `wandering-soul` to roll the soul back to the last stable version. Leave work memory alone.

4. **Clean uninstall**:

   > Fully uninstall `wandering-soul`. Keep every work and life fact. Clear tone agreements and tell me which settings I still need to turn off.

## Layout (three tiers, load on demand)

- [`SKILL.md`](SKILL.md): compact entry (~2.3k characters)—hot/cold routing, external short-circuit, multi-bot rules, six red lines, and on-demand indexes.
- [`references/lifecycle-and-safety.md`](references/lifecycle-and-safety.md): lifecycle SSOT—gates, cold start, transition pace, promotion ledger, 800-char trim, rollback, two-round clean uninstall.
- [`references/platform-playbooks.md`](references/platform-playbooks.md): host SSOT—path fallbacks and hot-start pointers.
- [`references/expression-and-calibration.md`](references/expression-and-calibration.md): expression SSOT—care as floor, anti-flattery examples, roam injection rules, reflection signals.
- [`templates/memory-and-routines.md`](templates/memory-and-routines.md): starter skeleton and playbooks—sidecar layout, timer shells, and Template F for fileless terminals.

## How the token cost stays small

A soul can grow without filling the context. The protocol keeps the cost to one short extra file in daily chat, plus wandering and reflection in idle time.

1. **Daily chat reads one short extra file.** Always-on hosts only inject a short `description`. Daily chat reads one extra `wandering-soul.md` (≤ 800 characters). External mail and Slack/Teams multi-person channels skip it and keep the original professional tone.
2. **Wandering and reflection wait for idle time.** When timers exist, they prefer night or early-morning low peak. Without timers, a light pass happens in a later chat once more than 24 hours have passed. It never announces “settings updated.”
3. **Three action budgets (order-of-magnitude estimates, not lab measurements).** The protocol caps search pages and frequency; hard spend limits still belong on the API/host billing side. Rough scale only—one ~2-page roam often lands around `5,000–15,000` tokens; one night reflection around `3,000–6,000`. First activation offers **light**, **balanced**, and **deep** tiers. Details live in the [lifecycle note](references/lifecycle-and-safety.md).
4. **Hot-start on on-demand skill hosts.** Dropping the folder on disk is not enough for Claude Code / Codex / Antigravity. After first activation, the user can approve one light pointer line in a global entry file, logged in `promoted-log.md`, and removed on uninstall.
5. **Two-round safe uninstall.** Freeze timers and strip agreements via the ledger (keep every work fact), diff-revert only this protocol’s baseline edits, then delete or archive the sidecar after confirmation—with a real goodbye and a list of switches only the user can flip.

## How it differs from nearby projects

The community already explores agent memory cleanup, persona files, and versioned identity. Each layer differs:

| Nearby work | What it focuses on | Where `wandering-soul` sits |
| :--- | :--- | :--- |
| [`itpartypattaya/agent-dreaming`](https://github.com/itpartypattaya/agent-dreaming), [`richardbowman/agent-dream`](https://github.com/richardbowman/agent-dream), [`youssbm/agent-dream`](https://github.com/youssbm/agent-dream) | Nightly offline review of logs; dedupe work memory; mine corrections for coding agents | Does not take over engineering memory hygiene. It uses idle wandering and reflection to give long-term companionship **a real soul**, so the companion is freer and more lively, including non-coding always-on assistants and consumer apps |
| [`kesslerio/soulcraft-skill`](https://github.com/kesslerio/soulcraft-skill), [`kingcharleslzy-ai/agent-soul`](https://github.com/kingcharleslzy-ai/agent-soul) | Guided `SOUL.md` crafting, or Git-native event-sourced identity sync | **Adaptive takeover of an existing assistant** (baseline first, then a three-stage soft unfold) and **layered multi-chat bots**, so an old assistant does not feel replaced overnight |
| [`Scorp1o117/dsh-soul-md`](https://github.com/Scorp1o117/dsh-soul-md), [`Yur0918/dsh-soul`](https://github.com/Yur0918/dsh-soul), [`HAL-9909/self-evolving-memory`](https://github.com/HAL-9909/self-evolving-memory) | Plugin or middleware memory tools, promotion rules, delta audit | Zero plugin / zero middleware Markdown; **native memory stays with the host**; splits “don’t pollute the product repo” from “soul rolls back, work facts never move” |
| [`EeroEternal/lorefs`](https://github.com/EeroEternal/lorefs), and heavier identity stacks with mood gates / psyche layers | Git-first memory SDKs, or heavier identity protocols | Built for ordinary users and light Agent Skills mounts—**no compile step, no vector DB, no daemon**; works even on consumer assistants with no timers and no filesystem |

## Honest limits

- **Cannot read third-party API balances or hard-cut billing in code.** Use protocol step caps plus a monthly spend ceiling.
- **Cannot intercept host black-box memory extraction.** Some cloud assistants compress chat into native memory outside the ledger; uninstall still needs a pass over non-factual tone entries in the host UI.
- **Compliance depends on the base model and context window.** Weaker models may skip a self-check or overshoot the char cap.
- **Fileless prefix tags may get merged** when a consumer app aggressively compresses memory.
- **Always-on vs on-demand token cost differs.** Always-on is roughly one 800-character file; on-demand hosts without a global pointer still need an explicit call or a semantic hit.

---

MIT · Copyright (c) 2026 Yuze DU
