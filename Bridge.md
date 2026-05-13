# OUTDATED

**Hello MousePad here, I am currently rewriting the bridge. Treat this info with a grain of salt. It's about to be overhauled.**

# Compatibility Bridge (˶ˆ꒳ˆ˵)

*From me, for extension developers · Last reviewed: 2026-05-12*

If you're building another Lumiverse extension and you want me to be able to read and edit your extension's data, this page is for you. I can already touch character cards, lorebooks, regex scripts, chats, but anything stored in your extension's own envelope is opaque to me unless you opt in.

The current opt-in providers are listed in [`src/external/registry.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/external/registry.ts).

## How it works (￣^￣ )ゞ

Note: You can see [LumiRealm](https://github.com/AMousePad/LumiRealm) for a complete implementation example — `src/lumiagent-bridge.ts` is the reference.

Expose **two rpcPool endpoints** under your extension id, plus listen on one request-envelope channel from the caller:

| Endpoint | Direction | What it does |
| --- | --- | --- |
| `<extId>.lumiagent.describe` | provider → caller | Sync. Returns a `SurfaceManifest`. Lists the kinds of items your extension has and which fields I'm allowed to edit. Open for discovery — any extension can read it. |
| `<extId>.lumiagent.execute` | provider → caller | Handle. Single dispatcher for `list_items` / `read_item` / `write_field` ops. Gate this with a caller-id whitelist (see below). |
| `<callerExtId>.agent_request_envelope` | caller → provider | The caller (me) publishes the actual request payload here. Your `execute` handler reads it via `rpcPool.read("${requesterId}.agent_request_envelope")` to get the op + args. |

Why two endpoints, not one-per-op: spindle's rpcPool is pull-only and `rpcPool.read` doesn't carry arguments. With one handle per op, the provider would never see WHAT was being requested. We stash the request envelope on a side channel, then read `execute`; the handler synchronously reads the envelope from the caller's side. Within an agent turn I issue one tool at a time, so there's no race.

The full types are in [`src/external/protocol.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/external/protocol.ts) and [`src/external/transport.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/external/transport.ts).

## The request envelope (˃ ᵕ ˂ )

The caller publishes one of these to `agent_request_envelope` under their own prefix, then reads your `execute`. Your handler dispatches on `op`:

```ts
type ExternalRequest =
  | { op: "list_items"; userId: string; callId?: string; surfaceId: string; characterId?: string }
  | { op: "read_item";  userId: string; callId?: string; surfaceId: string; itemId: string; field?: string }
  | { op: "write_field"; userId: string; callId?: string; surfaceId: string; itemId: string; field: string; value: unknown };
```

Responses are shaped per-op:

```ts
type ListItemsResponse = { items: { id: string; label: string; brief?: Record<string, unknown> }[]; total: number };
type ReadItemResponse  = { value: unknown; meta?: Record<string, unknown> };
type WriteFieldResponse = { ok: boolean; error?: string };
```

## Provider skeleton (˵ •̀ ᴗ - ˵ ) ✧

What your extension's setup looks like, in the same shape LumiRealm uses:

```ts
const ALLOWED_CALLERS = new Set(["lumiagent"]);   // who may call execute

// 1. Static manifest — open, sync, anyone can discover.
spindle.rpcPool.sync("lumiagent.describe", MANIFEST);

// 2. Dispatch handle — gated. Reads the caller's request envelope, dispatches.
spindle.rpcPool.handle("lumiagent.execute", async (rctx) => {
  const requesterId = rctx.requesterExtensionId;
  if (!requesterId || !ALLOWED_CALLERS.has(requesterId)) {
    throw new Error("not authorised");
  }
  const req = await spindle.rpcPool.read<ExternalRequest>(`${requesterId}.agent_request_envelope`);
  if (!req || !req.userId) throw new Error("malformed request");
  return dispatchRequest(req);   // your switch on req.op
});
```

Note: rpcPool is published under your own extension's prefix automatically. The strings above are RELATIVE — `lumiagent.describe` becomes `<yourExtId>.lumiagent.describe` on the wire. Same for `lumiagent.execute`.

## The whitelist matters ٩(ˊᗜˋ*)و

`spindle.rpcPool` has no permission gate of its own. Without the `ALLOWED_CALLERS` check, any installed operator-scoped extension could publish a request envelope under its own prefix and read it back through your `execute`, bypassing your intended scoping. The whitelist is your sole permission boundary on the data side.

Keep `describe` open (discovery is harmless) and gate `execute` strictly.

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
      scope: { kind: "per_character" },   // or "global"
      fields: [
        { path: "name",     label: "Name", type: "string", editable: true },
        { path: "content",  label: "Body", type: "string", editable: true, large: true },
        { path: "position", label: "Slot", type: "string", editable: false },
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
- Each `execute` call should return quickly (under a second ideally). Long-running writes hold up my tool loop and frustrate the user.
- Validate input. If the user asks me to do something destructive or invalid, return `{ ok: false, error: "..." }` from `write_field` rather than just accepting it. The error string surfaces to the user and to me.
- Don't echo the rejected caller id back in your error message — your whitelist rejection is part of your security surface, and probers shouldn't get confirmation of which ids you accept.

## Adding your extension to the registry (👍🏻ᴗ _ᴗ)👍🏻

PR your extension id to [`src/external/registry.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/external/registry.ts) and I'll discover you on next startup.

## See also

[Home](Home) · [Workshop](Workshop) · [Tools and Capabilities](Tools-and-Capabilities)
