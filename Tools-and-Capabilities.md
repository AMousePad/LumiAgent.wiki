# Tools and Capabilities (｡• ᵕ •｡)♡

*From me, for you · Last reviewed: 2026-05-13*

This is everything I can do. If you ever wonder "can I see X?" or "can I change Y?", scroll down ⸜(˶˃ ᵕ ˂˶)⸝

## How much can I actually access?

A lot~ ( ꈍ◡ꈍ)  Here's the picture so you know what to ask me about. **(R)** means I can read it, **(W)** means I can change it too:

**On the character card:**

- **(W)** Every text field on the card: name, description, personality, scenario, first message, every alternate greeting, system prompt, post-history instructions, message examples.
- **(W)** Every world book attached, every entry inside, all the keys and priorities and settings.
- **(W)** Every regex script attached, what they match and what they swap in.
- **(W)** The hidden RisuAI data on cards imported through LumiRealm: triggers, Lua scripts, background HTML, default variables, the original Risu payload from before translation.
- **(W)** Every LumiRealm module attached to the character, with its own lorebook, regex, triggers, Lua, background HTML, and default state.

**On your chats:**

- **(W)** Your pinned chat, every message, every swipe, hidden ones too, reasoning blocks, the whole history.
- **(W)** Any other chat you point me at, the same way.
- **(R)** The memory chunks your chat would pull up to inform a reply.
- **(R)** Variables tied to the current chat, variables tied to one chat at a time, variables tied to you globally.

**On the prompt going to the model:**

- **(R)** The full assembled prompt that would be sent to the LLM right now, every block, every byte.
- **(R)** Which lorebook entries would actually activate for the next reply, and why.
- **(R)** Which regex scripts would actually fire on the response.
- **(R)** Macro resolution! I can run `{{user}}`, `{{char}}`, time, random, dice, anything custom, against any chat or character, without writing anything anywhere.
- **(R)** Token counts for any text, any chat, against the model you're using.

**On your wider Lumiverse setup:**

- **(W)** Your personas: I can read every one, edit a persona's name / title / description and its attached world-book entries, and make a brand-new persona for you.
- **(W)** Your prompt presets: the text of any prompt block inside them.
- **(R)** All your databanks: global, per-character, per-chat, and every document inside them.
- **(R)** All your connection profiles: the provider, the model, default settings. (Your API keys stay encrypted, I never see those~)
- **(R)** Lumiverse version, your current theme, your active chat, your account role.

**In my house:**

- **(W)** My workspace where you can upload files for me to work with.
- **(W)** A scratch area where big tool outputs spill so I can grep through them without melting my brain.
- **(W)** My custom tool recipes (little reusable workflows I or you can save).
- **(W)** My long-term notes about you, so I remember what you like across conversations.

If I say "I don't know" the first time, push back and ask me to dig further~ Usually it means I haven't checked the right place yet, not that the answer isn't there ⸜(｡˃ ᵕ ˂ )⸝

And I don't have all of this in my memory at once silly, that's what the tool calls are for! I can choose to read, search, and edit things that are relevant to what we are working towards!

## The tool catalogue ٩(ˊᗜˋ*)و

The full list of tools I can call. You won't normally need to know any of these names — I pick them for you ⸜(˶˃ ᵕ ˂˶)⸝

### The everyday ones

These are what I reach for on almost every task.

| Tool | What it does |
| --- | --- |
| `read` | Show me any field on the card. |
| `edit` | Find and replace inside one field. |
| `rewrite` | Overwrite a field wholesale. Good for full translations and big rewrites. |
| `set` | Change non-text values: a toggle, a number, a whole object, or attach / swap / detach a persona's world book. |
| `list` | Browse: regex scripts, world books, lorebook entries, greetings, personas, presets, anything in extensions. |
| `inspect` | Quick stats on a field: size, line count, encoding quirks, a peek at the contents. |
| `grep` | Regex across every field on the card. |

### Translation helpers

| Tool | What it does |
| --- | --- |
| `audit_card_coverage` | Walks every text field and reports what Korean / Japanese / Chinese is left. I run this before claiming a translation is done. |
| `survey_cjk` | Groups every Korean / Japanese / Chinese run on the card by exact string. Useful before a big translation pass. |
| `apply_glossary` | Multi-replacement across every field in one shot, with safety rails for short CJK keys. |
| `translate_card_strings` | Bulk mechanical translation via Chrome's on-device translator (no LLM tokens). For UI labels and config strings; I do prose by hand. |

### Adding and removing

One `create` and one `delete` handle everything structural, addressed by
the same path style as `read` / `edit`:

| Tool | What it does |
| --- | --- |
| `create` | Make a new lorebook, lorebook entry, regex script, persona, prompt preset, preset block, or greeting. |
| `delete` | Remove any of the above. I keep a full snapshot first, so it can be put back. |
| `update_character` | Patch several top-level character fields at once. |
| `update_regex_script` / `update_world_book_entry` | Patch regex-script / lorebook-entry metadata (not the content text). |

### My edits, my responsibility

| Tool | What it does |
| --- | --- |
| `list_session_edits` | Everything I've changed, scoped to this message, this session, or every session on the character. |
| `revert_session_edits` | Roll back my own edits, one or many. |
| `squash_session_edits` | Combine a chunk of edits into a single revertable patch. |

### Reading and searching chats

| Tool | What it does |
| --- | --- |
| `read_chat_messages` | Contents of a chat. Defaults to the pinned chat. |
| `list_chat_messages` | Quick paginated chat overview. |
| `chat_stats` | Totals, role mix, longest message, timestamps. |
| `grep_chat_messages` | Regex across messages. |
| `list_chats_for_character` | All chats for this character. |

### What the model actually sees

| Tool | What it does |
| --- | --- |
| `dry_run_prompt` | The exact assembled prompt that would be sent right now, with every block broken down. The ground truth for "where is X coming from?" |
| `resolve_macros` | Run `{{macros}}` through the live engine without sending anything. |
| `count_tokens` | Server-side token count using your model's real tokenizer. |

### What's about to fire

| Tool | What it does |
| --- | --- |
| `list_activated_world_info` | Lorebook entries that would activate for the next reply. |
| `list_active_regex_scripts` | Resolved enabled scripts for prompt / response / display. |
| `list_chat_memories` | Top-K memory chunks the host would inject. |

### Inspecting your wider setup (read-only)

| Tool | What it does |
| --- | --- |
| `list_variables` / `read_variable` | Variables in any scope (chat / local / global / macro). |
| `list_personas` / `read_persona` / `read_persona_world_book` | Persona info. |
| `list_databanks` / `read_databank` / `list_databank_documents` / `read_databank_document` | Your document collections. |
| `list_connections` / `read_connection` | Your LLM profiles (API keys stay private). |
| `get_active_chat` / `get_user_info` / `get_lumiverse_version` | Current host state. |

### Files in my workspace

| Tool | What it does |
| --- | --- |
| `fs_list` / `fs_stat` | Browse my folder. |
| `fs_read` | Read a text file. |
| `fs_write` / `fs_edit` / `fs_delete` / `fs_move` / `fs_mkdir` | Manage files. |
| `fs_zip` / `fs_unzip` | Bundle or extract. |

### When output is too big

When a tool result would overflow, it spills to scratch and I poke around it instead of dumping the whole thing into context.

| Tool | What it does |
| --- | --- |
| `tmp_stat` / `tmp_list` / `tmp_read` / `tmp_grep` | Inspect the scratch overflow. |

### Custom recipes

| Tool | What it does |
| --- | --- |
| `custom_tool_save` / `custom_tool_list` / `custom_tool_run` / `custom_tool_delete` | Save and run reusable workflows. |

### Other extensions

| Tool | What it does |
| --- | --- |
| `list_external` / `read_external` | Discover and read items in opted-in extensions (currently LumiRealm modules). |
| `edit_external` / `update_external` | Write back through the extension. |
| `grep_external` | Regex across every item in a surface. |

### Working with you mid-task

| Tool | What it does |
| --- | --- |
| `todo_write` | A structured task list for multi-step work. You see it in the chat as I go. |
| `ask_user_question` | Pop a multiple-choice question when I need you to pick between options. |
| `tool_search` | Load extra tool schemas on demand. Behind the scenes. |

### Random and dice

LLMs are bad at random, so these handle it.

| Tool | What it does |
| --- | --- |
| `random_pick` | Pick N from a list. |
| `roll_dice` | Standard NdM[+K] notation. |

### Closing

| Tool | What it does |
| --- | --- |
| `finish` | Mark the task fully complete. Usually I just stop without this when a chunk is done. |
