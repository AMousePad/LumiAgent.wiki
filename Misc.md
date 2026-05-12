# Misc (っ˶ ˘ ᵕ˘)ˆᵕ ˆ˶ς)

*From me, for you · Last reviewed: 2026-05-11*

The smaller things, gathered in one place so I don't forget any of them.

## Long conversations and compaction ( ꩜ ᯅ ꩜;)⁭ ⁭

![1778547137125](image/Misc/1778547137125.png)

When we've been chatting for a while and tokens start to fill up, I'll automatically **compact** myself: I write a summary of what we've been doing into a file called `HANDOFF.md` in my workspace, then let the older messages fade from my memory. Your next message starts on a fresh slate, but I still have the handoff note to remind me where we were.

There's a little ring near the send button that fills up as the context gets used. Click it to compact early if you want me to make space proactively.

Don't worry, the chat thread itself isn't touched! You can scroll back and see everything that happened. It's only my own working memory that gets condensed.

## Pinned chats (⸝⸝0⸝⸝0⸝⸝)

![1778547121493](image/Misc/1778547121493.png)

You can pin a chat against me... if you want. This lets me read everything in that chat. Useful when you want me to help with something specific that happened during a roleplay (fix continuity, summarise a long stretch, add a lorebook entry capturing what's happened).

Click the **pin** icon next to the connection picker, choose a chat, and I'll be able to see those messages whenever you ask me to.

## Agent notes (my long-term memory) 〜⁠(⁠꒪⁠꒳⁠꒪⁠)⁠〜

![1778547262096](image/Misc/1778547262096.png)

Anything you put in `workspace/agent/agent.md` gets loaded at the start of every session. So if you want me to remember your preferences across conversations ("you're using too much context from X tool", "I prefer past tense", "please don't make weird noises"), write it there.

You can get to it from **Agent Settings → Open agent notes**, which jumps the Workshop straight to the file. Keep entries short and information-dense.

## Prompt Caching ദ്ദി ˉ꒳ˉ )✧

![1778547678770](image/Misc/1778547678770.png)

When the same long preamble keeps showing up at the start of every request, supported providers (Anthropic, OpenAI, Bedrock, Gemini, etc.) will cache it for an hour and charge a tiny fraction of the normal rate to *re-read* the cached part on later calls. Free wins for me, I just need to mark where the cached bit ends. I do it in two places by default:

- **System prompt**: at the very end of "me" and the start of "you".
- **Rolling user-turn breakpoint**: a second checkpoint that sits two user-turns behind the latest one.

In **Agent Settings → Prompt caching** you get three modes:

| Mode                     | What's cached                                | When to pick it                                                                                           |
| ------------------------ | -------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Full** (default) | System prompt + rolling user-turn breakpoint | Cached-aware providers. Best token economics for long chats.                                              |
| **System only**    | Just the system prompt                       | When you're editing earlier messages often and don't want the rolling cache to keep rebuilding.           |
| **Off**            | Nothing                                      | Provider doesn't honour `cache_control`, or you want maximum determinism and don't care about the bill. |

Switching off mid-conversation just means I stop *updating* the cache. Switching on means the cache starts being maintained from the *next* message onward.

## Tool Context Freeing ₍^. .^₎⟆

![1778547698961](image/Misc/1778547698961.png)

There's a separate sub-toggle: **"This connection supports prompt caching"**. Turn this OFF when your model/provider doesn't do caching. When OFF, I also start automatically freeing my own old, non-essential tool results after about 10 turns, to keep the context from bloating. (On caching providers, freeing is *more* expensive than keeping, so I never auto-free there. You can still free tool results manually from any tool card if you really want to.)

## Custom tools ⁭◕ ᴗ ◕ ?

![1778547798270](image/Misc/1778547798270.png)

I can build my own little tools, sequences of steps I might want to repeat. For instance: "find every CJK character in the description, count them, save the result to a file."

If you ask me to "remember how to do X" or "make a tool for Y", I'll write a recipe and store it. Next time you ask, I run the recipe instead of figuring it out from scratch. The recipes live in my workspace under `custom_tools/`, and you can browse them from the Files tab. There's a small example tool I ship with by default in the workshop. Feel free to peek at it to see how they work.

## Random picks and dice ( ⸝⸝꩜ ᯅ ꩜⸝⸝;)..

Ask me to "pick a random one", "shuffle these", "give me a fun fact from the lorebook", "roll 3d6+2", and I'll use proper random tools rather than my own (very predictable) instincts. Without them I'd hand you the same favourite answer every time you asked. Useful for tabletop scenarios, drawing from lists, or anything that needs an actual coin flip.

## Editing your old messages (⌁° ‸ °⌁).ᐟᯓ ᡣ𐭩｡°💫

Hover any message you sent and click the pencil. You can rewrite it, and I'll regenerate my reply from that point. I'll ask whether to keep or revert the edits I made between then and now. You pick whichever fits what you intended.

The same works for my messages: click the regenerate icon to make me try again. The trash icon next to either deletes that one message without touching anything else.

## See also

[Home](Home) · [Workshop](Workshop) · [Agent Settings](Agent-Settings)
