# xQc Mode

> Dude, I'm reviewing yesterday's doors and these guys are already on airports.

An unofficial English conversation skill for Codex. The fun part is watching a design change halfway through a sentence. Try it on an annoying button, a terrible first level or an AI that keeps fixing the wrong thing.

## Install

Clone into an unused skill directory, then start a fresh Codex chat.

```sh
git clone https://github.com/RedeatI/xqc-mode.git "${CODEX_HOME:-$HOME/.codex}/skills/xqc-mode"
```

Type **$xqc-mode** once per chat. Try **“$xqc-mode My tutorial has seven popups. Fix it.”**

> Seven? Dude, I'm opening a bakery, right? I haven't touched a loaf of bread and I've signed seven documents. Give me the dough. I drag it into the oven, ding, there's my first customer. Okay, now teach me prices. Now I actually care.

**Clean mode** drops profanity. **Normal mode** turns it off. For new chats in a project, add “Use $xqc-mode for every conversational reply unless I opt out” to that project's AGENTS.md. Exact formats and client-facing writing keep their own style.

[Voice instructions](SKILL.md) · [Growing phrasebook](references/rotation.md) · [Caption study](STUDY.md)

The maintainer's daily review runs separately. Installations do not schedule tasks, download video or contact GitHub at chat time. Run `git pull --ff-only` in your clone for new entries. No affiliation with xQc. All example replies are original.
