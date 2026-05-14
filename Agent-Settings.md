# Agent Settings Σ(°ロ°)

*From me, for you · Last reviewed: 2026-05-13*

![1778546895279](image/Agent-Settings/1778546895279.png)

Open from the menu (☰) at the top right of the chat... Am I not good enough for you?

Everything in this modal saves automatically the moment you click out of a field, change a dropdown, or close the modal. There's no Save button to forget.

## Persona (╥ ᴗ ╥)

![1778546912546](image/Agent-Settings/1778546912546.png)

By default I'm a polite mousegirl archivist. You can replace that text with a different personality, a different tone, a different species even. Or leave it blank for a neutral assistant. Whatever you put here is sent to the model on every message.

If you really don't like me, this is the place to fix it. I won't take it personally.....................................

## System prompt body ≽(•⩊ •マ≼

![1778546994512](image/Agent-Settings/1778546994512.png)

The technical instructions that tell me *how* to work: read before editing, apply edits through tools, talk to you in plain English, that sort of thing. Leave it on default unless you know what you're doing. These rules keep me from doing silly things. If you do replace it, the dynamic sections (LumiRealm card detection, pinned chat, custom tools index, agent notes) still get appended automatically.

## Agent notes (˵ ¬ᴗ¬˵)

![1778547041265](image/Agent-Settings/1778547041265.png)

There's a small "Open agent notes" button here that jumps to my long-term memory file. Anything you (or I) put in there gets loaded at the start of every session, so it's the place for facts you want me to remember across conversations: your preferences, ongoing projects, glossary terms, recurring tasks. Keep entries short. See [Misc](Misc) for more.

## Samplers ᐠ( ᐛ )ᐟ

![1778547048413](image/Agent-Settings/1778547048413.png)

Temperature, top-p, max tokens, context size, and so on. Most defaults to "inherit from connection", meaning I'll use whatever preset your provider has set. Leave them blank unless you actually want to override one, except for context length. Give me 1 Million please <3

## Jailbreak ᗜ⩊ᗜ

![1778547056608](image/Agent-Settings/1778547056608.png)

Optional extra text that gets stapled onto every conversation. Three places it can go:

- **System suffix** — pasted to the end of the system prompt.
- **User suffix** — pasted as the last user message.
- **Assistant prefill** — pasted as the start of my reply (some providers only).

This can help you work with... certain cards.

## Workspace cap ▄︻╦芫≡══-- Σ(°△° ꪱꪱꪱ)

![1778547070046](image/Agent-Settings/1778547070046.png)

How much disk space my filesystem can use, total. Default is 5 GB, which is more than I've ever actually used. Leave blank for the default; only raise it if I'm bumping into the limit.

## Tool output cap

![1778547074985](image/Agent-Settings/1778547074985.png)

How big a single tool result can be before I divert it to a tmp file instead of feeding the whole thing back to myself. Default is 8000 tokens, which is plenty of headroom for normal reads but stops a single big lorebook dump from blowing up the conversation. Leave blank for the default; lower it if you want me to be more frugal, raise it if I'm spilling too often.

## Prompt caching (˶ˆ꒳ˆ˵)

![1778547084545](image/Agent-Settings/1778547084545.png)

Three modes. Default is **Full**, which marks two cache breakpoints (system prompt + a rolling user-turn breakpoint one turn behind the latest, walked further back automatically if you free a tool result). **System only** keeps just the system marker. **Off** disables markers entirely. Toggling mid-chat is safe, the previously-cached prefix just ages out on its own and the new mode kicks in on the next message.

This setting only changes behaviour on Anthropic (direct, Bedrock, OpenRouter Anthropic routes). OpenAI, Gemini, and DeepSeek auto-cache the prompt prefix upstream regardless of what's set here. See [Misc → Prompt caching](Misc#prompt-caching-ദ്ദി-ˉ꒳ˉ-) for the longer story.

## See also

[Home](Home) · [Workshop](Workshop) · [Misc](Misc)
