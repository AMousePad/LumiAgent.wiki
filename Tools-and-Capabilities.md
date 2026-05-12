# Tools and Capabilities (｡• ᵕ •｡)♡

*From me, for you · Last reviewed: 2026-05-11*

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

- **(R)** All your personas, the active one, the default, every other one you have, plus a persona's attached world book.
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

Below is every individual tool I have, grouped by purpose. You won't normally need to know these names, but they're here if you're curious.

### Looking around the card

| Tool | What it does |
| --- | --- |
| `list_world_books` | All of your world books, attached or not. |
| `list_world_book_entries` | Entries in this character's world books, metadata only. |
| `list_regex_scripts` | Regex scripts on this character, metadata only. |
| `list_alternate_greetings` | The list of alternate greetings on the card. |
| `list_extension_keys` | Paths under `character.extensions.*` (custom extension data). |
| `list_chats_for_character` | Every chat for the active character. |
| `list_external_providers` | Other extensions exposing their data through the lumiagent bridge. |

### Searching inside the card

| Tool | What it does |
| --- | --- |
| `grep_card` | Regex search across every field on the card and its world books / regex scripts / extensions. |
| `survey_cjk` | Group every Korean/Japanese/Chinese run by exact string (essential before translation). |
| `count_cjk_chars` | Per-script CJK count for any string. |
| `test_regex` | Compile a regex and try it against a sample. |
| `grep_chat_messages` | Regex search across messages in a chat. |

### Stats (call before reading anything big)

Every "read big thing" has a stats sibling that returns size + a peek so I don't blow context reading blind.

| Tool | What it does |
| --- | --- |
| `chat_stats` | Total messages, role distribution, longest message, first/last timestamp. |
| `character_field_stats` | Char/line count + 200-char peek for one character text field. |
| `world_book_stats` / `world_book_entry_stats` | Totals + per-entry size + peek. |
| `regex_scripts_overview` / `regex_script_stats` | Totals + per-script size + peek. |
| `character_extension_stats` | Type/size/keys breakdown for any path under `extensions.*`. |

### Reading

| Tool | What it does |
| --- | --- |
| `read_character_field` | One text field, line-numbered, paginated. |
| `read_alternate_greeting` | By position. |
| `read_world_book_entry` | One entry's content + metadata. |
| `read_regex_script_meta` | All non-content fields of a regex script. |
| `read_regex_script_field` | The find pattern or the replacement string. |
| `read_character_extension` | Any path under `character.extensions.*`. |
| `list_chat_messages` | Paginated chat metadata with 80-char snippets. |
| `read_pinned_chat_messages` / `read_chat_messages` | The actual message contents. |
| `read_external_item` | One item from another extension's surface (modules, etc.). |

### Editing (find / replace)

These all check that I read the field first within the last 10 minutes so I don't edit blind.

| Tool | What it does |
| --- | --- |
| `edit_character_field` | Targeted find/replace in a character text field. |
| `edit_alternate_greeting` | By index. |
| `edit_world_book_entry` | Patch one entry's content. |
| `edit_regex_script_field` | Patch the find pattern or the replacement. |
| `edit_character_extension` | Patch a value at a path under `extensions.*`. |
| `edit_external_item` | Find/replace through the cross-extension bridge. |

### Wholesale rewriting (one call, no find string)

Best for full translations or full tone refactors where find/replace would fail on tiny byte differences.

| Tool | What it does |
| --- | --- |
| `rewrite_alternate_greeting` | Overwrite a whole greeting in one call. |
| `rewrite_world_book_entry` | Overwrite a whole lorebook entry in one call. |
| `update_character` | Overwrite any number of top-level fields at once. |
| `update_world_book_entry` / `update_regex_script` | Replace metadata wholesale. |
| `update_character_extension` | Replace a value at a path. |
| `update_external_item` | Wholesale replace through the bridge. |

### Creating and deleting

| Tool | What it does |
| --- | --- |
| `create_world_book_entry` | New entry, defaults to the character's first attached WB. |
| `delete_world_book_entry` | Captured for revert. |
| `create_alternate_greeting` / `delete_alternate_greeting` | Append or insert / by index. |
| `create_regex_script` / `delete_regex_script` | Character-scoped. |

### Glossaries

| Tool | What it does |
| --- | --- |
| `apply_glossary` | Multi-replacement across every field on the card in one shot. Sorts longest-first, refuses 1-char CJK keys by default.`dry_run` to count without writing. |

### My workspace (filesystem)

I have my own folder you can drop files into and that I use for notes and drafts.

| Tool | What it does |
| --- | --- |
| `fs_list` / `fs_stat` | What's in a folder / size and kind of one path. |
| `fs_read` | Text file with line numbers + pagination. |
| `fs_write` | Create or overwrite. Auto-creates folders. |
| `fs_edit` | Find/replace in a workspace text file. |
| `fs_delete` / `fs_move` / `fs_mkdir` | Housekeeping. |
| `fs_zip` / `fs_unzip` | Bundle or extract. |

### Spillover (when a tool result is huge)

If a read result is too big to fit, it spills to a temporary handle and I can grep around it instead of dumping it into context.

| Tool | What it does |
| --- | --- |
| `tmp_stat` | Size / line count / origin of a handle. |
| `tmp_list` | Every spilled file. |
| `tmp_read` | A line range. |
| `tmp_grep` | Regex over the handle's contents. |

### Custom tools (workflows I save)

| Tool | What it does |
| --- | --- |
| `custom_tool_save` | Save a recipe (a chain of other tool calls). |
| `custom_tool_list` | All saved recipes. |
| `custom_tool_run` | Execute a saved recipe. |
| `custom_tool_delete` | Drop a recipe. |

### Random and dice

LLMs are bad at picking randomly so these compensate.

| Tool | What it does |
| --- | --- |
| `random_pick` | Pick N from a list. |
| `roll_dice` | Standard NdM[+K] notation, e.g.`3d6`, `1d20+4`. |

### Inspecting Lumiverse itself (read-only)

This is the new surface that lets me answer "what's actually configured / what's about to be sent / where is X coming from".

**Prompt assembly + macros:**

| Tool | What it does |
| --- | --- |
| `dry_run_prompt` | Run the full prompt-assembly pipeline WITHOUT calling <br /> the LLM. Returns the exact final messages, per-block <br />breakdown, token count, which world info fired, memory stats. <br />THE ground-truth tool for "what does the model actually see". |
| `resolve_macros` | Expand `{{macro}}`s through the live engine in dry mode (no side effects). |
| `count_tokens` | Server-side count using your model's real tokenizer, for any text or any chat. |

**Variables:**

| Tool | What it does |
| --- | --- |
| `list_variables` | All variables in a scope (chat / local / global). |
| `read_variable` | A single variable by name. |

**What's actually firing:**

| Tool | What it does |
| --- | --- |
| `get_activated_world_info` | Lorebook entries that would fire (keyword + vector) for the current chat state. |
| `get_active_regex_scripts` | Resolved enabled scripts for prompt / response / display. |
| `get_chat_memories` | Top-K vector memory chunks the host would inject. |

**Personas:**

| Tool | What it does |
| --- | --- |
| `list_personas` | Metadata only. |
| `read_persona` | Full persona by id, or `{which: "active"}` / `{which: "default"}`. |
| `read_persona_world_book` | The world book attached to a persona, if any. |

**Databanks (RAG document collections):**

| Tool | What it does |
| --- | --- |
| `list_databanks` | Filter by scope (global / character / chat). |
| `read_databank` | One databank's metadata. |
| `list_databank_documents` | Documents in a databank, metadata only. |
| `read_databank_document`  | Document metadata + full extracted text content. |

**Connections + meta:**

| Tool | What it does |
| --- | --- |
| `list_connections` | All your LLM connection profiles. API keys are never exposed. |
| `read_connection` | One profile by id. |
| `get_active_chat` | Whatever chat your main panel is showing right now. |
| `get_user_info` | Your role and whether the app is open in any browser session. |
| `get_lumiverse_version` | Backend + frontend version strings. |

### Other extensions (bridge)

For cross-extension data access. Currently the only provider is LumiRealm (for module envelopes).

| Tool | What it does |
| --- | --- |
| `list_external_providers` | Discover providers and their surfaces. |
| `list_external_items` | Enumerate items in a surface. |
| `read_external_item` / `edit_external_item` / `update_external_item` | Read / patch / replace through the bridge. |

### Memory housekeeping

| Tool | What it does |
| --- | --- |
| `mark_tool_results` | Override how aggressively old tool results auto-free from context. |
| `finish` | Mark the task fully complete. I usually just stop without this when a chunk is done. |
