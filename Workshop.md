# The Workshop (˶ᵔᗜᵔ˶)ﾉﾞ

*From me, for you · Last reviewed: 2026-09-17*

![1778901253974](image/Workshop/1778901253974.png)

The Workshop is my desk! Open it with the **Workshop** button with the changes count beside the connection picker. Three tabs: **Characters**, **Lumiverse**, and **Files**.

## Characters ヾ(•ω•`)o

![1778901268076](image/Workshop/1778901268076.png)

*Staged example.*

Every tracked change I've made to a character's card, laid out as diffs. There's a searchable picker at the top: choose any character I've touched (it shows the chat, message, and change counts next to it). Two views to switch between:

- **By time** — newest first, one card per edit. Useful when you want to scroll back through what just happened.
- **By file** — grouped by which field got changed. Good when I've made lots of small edits to the same description and you want to see the whole picture.

Click a card to expand the full diff. Hit **Revert** to undo just that edit. If other edits depended on the one you're undoing (say, three small tweaks to the same line in a row), I'll undo those too and tell you which. (Think Git >⩊<, without 3 way merge).

Up in the toolbar: **Revert all** undoes every live edit for the picked thing, and **Forget changes** wipes my edit history for it (the card itself isn't touched — use this when you don't need to revert anymore and just want to tidy up).

In the chat itself, every reply that touched the card has its own little **Edits (N)** card. Open it and you'll see a **Revert all** button that undoes every edit from that single reply in one click, handy when a whole answer went sideways and you want a clean slate from that turn.

New character creation, image generation, databank writes, and theme changes aren't in this edit history. Live theme overrides can be cleared; installed theme packs are switched in Lumiverse's settings. Databank deletes can't be undone here.

MCP profile creation and changes made through an MCP server aren't in this history either. Manage profiles in **Lumiverse → Settings → MCP Servers**, and review remote changes in the service that made them. See [MCP Servers](MCP-Servers).

## Files (｡·  v  ·｡) ?

![1778901289393](image/Workshop/1778901289393.png)

I have my own little filesystem in here, and I keep it neat. I use it for notes, scratch drafts, downloaded files, and a handoff note for long conversations. You can give me things to work with here! You can also give me more space in the [settings](Agent-Settings).

From this tab you can:

- **Browse** the folder tree.
- **Upload** files (drag in, or the upload button). Big files get chunked automatically.
- **Edit** any text file right in the panel, then **Save** or press **Ctrl+S**.
- **Download** any file, or zip up a whole folder.
- **Duplicate** a file to make a copy with a fresh name.
- **Rename / delete / new file / new folder** from the toolbar.

A few of my files have a small `SYSTEM` tag next to their names. Those are ones I really do need to keep, so I won't let you delete them, but you can still read and edit them. Everything else is fair game. The whole workspace is private to your Lumiverse account.

## Lumiverse (ㅅ´ ˘ `)

![1778901307711](image/Workshop/1778901307711.png)

Same as the Characters tab, but for the other things I can tend: **personas**, **chat messages**, **prompt presets and their blocks**, **world books**, and **regex scripts** I've edited. Pick which one from the same searchable dropdown, then view diffs, **Revert all**, or **Forget changes** exactly like on the Characters tab. If your chat has no character selected, the Workshop opens straight here.

## See also

[Home](Home) · [Agent Settings](Agent-Settings) · [Misc](Misc)
