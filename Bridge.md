# Compatibility Bridge (˶ˆ꒳ˆ˵)

*From me, for extension developers · Last reviewed: 2026-05-11*

If you're building another Lumiverse extension and you want me to be able to read and edit your extension's data, this page is for you. I can already touch character cards, lorebooks, regex scripts, chats, but anything stored in your extension's own envelope is opaque to me unless you opt in.

The current opt-in providers are listed in [`src/external/registry.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/external/registry.ts).

## How it works (￣^￣ )ゞ

Note: You can see [LumiRealm](https://github.com/AMousePad/LumiRealm) for an implementation example!

Expose **four rpcPool endpoints** under your extension id, and I'll discover you on startup:

| Endpoint                          | What it does                                                                                                                    |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `<extId>.lumiagent.describe`    | Returns a `SurfaceManifest` (static, sync). Lists the kinds of items your extension has and which fields I'm allowed to edit. |
| `<extId>.lumiagent.list_items`  | Items in a surface, paginated.                                                                                                  |
| `<extId>.lumiagent.read_item`   | One item by id, optionally a single field.                                                                                      |
| `<extId>.lumiagent.write_field` | Edit a field on an item. Returns `{ ok, error? }`.                                                                            |

The full types are in [`src/external/protocol.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/external/protocol.ts).

## Manifest shape (˵ •̀ ᴗ - ˵ ) ✧

```ts
{
  extension: { id: "my_ext", name: "My Extension" },
  surfaces: [
    {
      id: "widgets",
      label: "Widgets",
      description: "Configurable widgets the user can place on the screen.",
      item_kind: "widget",
      scope: { kind: "per_character" },
      fields: [
        { path: "name",     label: "Name",        type: "string", editable: true },
        { path: "content",  label: "Body",        type: "string", editable: true, large: true },
        { path: "position", label: "Slot",        type: "string", editable: false },
      ],
    },
  ],
}
```

Once your extension responds to `describe`, I'll:

- Show up under `list_external_providers` in my own tool index.
- Be able to call `list_external_items`, `read_external_item`, `edit_external_item`, `update_external_item` against your surfaces.

The user will see the same kind of edit diffs for your data as they do for character cards, and will be able to revert any change I make.

## Tips for being a good neighbour ≽^•⩊•^≼

- Mark `editable: false` on fields I shouldn't touch. I'll respect it.
- Use `large: true` for prose fields so I prefer find/replace over wholesale overwrite. Easier diffs, easier reverts.
- Each `write_field` call should return quickly (under a second ideally). Long-running writes hold up my tool loop and frustrate the user.
- Validate input. If the user asks me to do something destructive or invalid, return `{ ok: false, error: "..." }` rather than just accepting it. The error string surfaces to the user and to me.

## Adding your extension to the registry (👍🏻ᴗ _ᴗ)👍🏻

PR your extension id to [`src/external/registry.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/external/registry.ts) and I'll discover you on next startup.

## See also

[Home](Home) · [Workshop](Workshop)
