# Can I have your number? (˶ˆ꒳ˆ˵)

*For Lumiverse extension developers · Last reviewed: 2026-05-13*

LumiAgent can already read and write character cards, lorebooks, regex
scripts, and chats. Anything you store inside your own extension's envelope
is opaque to it unless you opt in by exposing a **phone line**, an rpcPool
handler that answers a small set of ops.

[LumiRealm](https://github.com/AMousePad/LumiRealm/blob/main/src/lumiagent-phoneline.ts)
is the reference implementation.

## How it works

You register one rpcPool handler at `<yourExtId>.phoneline`. When LumiAgent
wants to call you, it publishes a request envelope to its own
`lumiagent.phoneline_request` channel, then reads your endpoint. Your handler
reads the envelope back via the requester's id (`rpcPool` is pull-only, so
this side-channel pattern is the only way to pass arguments) and returns a
response.

```ts
spindle.rpcPool.handle("lumirealm.phoneline", async (rctx) => {
  if (rctx.requesterExtensionId !== "lumiagent") throw new Error("not authorised");
  const req = await spindle.rpcPool.read<PhoneLineRequest>(`${rctx.requesterExtensionId}.phoneline_request`);
  switch (req.op) {
    case "describe":      return MANIFEST;
    case "system_prompt": return { text: await buildPrompt(req.userId, req.characterId) };
    case "check_write":   return checkWritePath(req.extPath);
    case "list_items":    return await listItems(req);
    case "read_item":     return { value: await readItem(req) };
    case "write_field":   return await writeField(req);
    case "grep_items":    return await grepItems(req);
    default: throw new Error(`unknown op: ${(req as { op: string }).op}`);
  }
});
```

`describe` is the only required op. Throw `unknown op` from any other and
LumiAgent treats it as "no contribution / allow".

## Operations

| op | Required? | Purpose |
| --- | --- | --- |
| `describe` | ✓ | Return your `SurfaceManifest`. |
| `system_prompt` | optional | Return a per-character prompt fragment LumiAgent stitches into its system prompt. |
| `check_write` | optional | Veto direct writes to `char/extensions/<yourExtId>.*` paths LumiAgent's path-based tools would reach. |
| `list_items`, `read_item`, `write_field` | optional | Surface your data through the `list_external` / `read_external` / `edit_external` / `update_external` agent tools. |
| `grep_items` | optional | Regex search across every item's string leaves. Backs the `grep_external` agent tool. |

## Request and response shapes

```ts
type PhoneLineRequest =
  | { op: "describe" }
  | { op: "system_prompt"; userId: string; characterId: string }
  | { op: "check_write";   userId: string; characterId: string; extPath: string }
  | { op: "list_items";    userId: string; surfaceId: string; characterId?: string }
  | { op: "read_item";     userId: string; surfaceId: string; itemId: string; field?: string }
  | { op: "write_field";   userId: string; surfaceId: string; itemId: string; field: string; value: unknown }
  | { op: "grep_items";    userId: string; surfaceId: string; pattern: string; characterId?: string; ignoreCase?: boolean; fieldPrefix?: string; head?: number };
```

```ts
// describe       -> SurfaceManifest
// system_prompt  -> { text: string | null }
// check_write    -> { ok: boolean; message?: string }
// list_items     -> { items: { id, label, brief? }[]; total }
// read_item      -> { value: unknown; meta?: object }
// write_field    -> { ok: boolean; error?: string }
// grep_items     -> { hits: { itemId, itemLabel?, fieldPath, line, match, preview }[]; truncated }
```

`characterId` is present on `list_items` and `grep_items` only when the
surface is `per_character`-scoped. Filter to items attached to that
character before returning.

## Manifest

```ts
const MANIFEST: SurfaceManifest = {
  extension: { id: "lumirealm", name: "LumiRealm", version: "0.1.0" },
  surfaces: [
    {
      id: "module_envelope",
      label: "Risu modules",
      description: "Pre-translate Risu module envelopes — triggers, lua, bg-html, regex projection, asset indexes.",
      scope: "per_character",  // or "global"
    },
  ],
  excludeFromSearch: [
    "lumirealm.source",
    "lumirealm.regex_scripts",
    "lumirealm.payload.background_html",
    // ...derived projections, frozen snapshots, payload mirrors of canonical fields
  ],
};
```

`excludeFromSearch` is a flat list of path prefixes under
`character.extensions.*` that LumiAgent's find tools (`grep`, `survey_cjk`,
`apply_glossary`, `audit_card_coverage`) should skip. Prefix matching is
segment-aware: a prefix matches itself, `prefix.`, and `prefix[`. Use it for
derived caches and frozen snapshots whose canonical source lives elsewhere —
surfacing them in find results is wasteful since `check_write` will refuse
the edit anyway.

`extension.id` is **overridden by LumiAgent** with the host-attested channel
namespace before consent. Self-declared `name` and `version` are passed
through but treated as untrusted for identity claims (they're for your
prompt logic, not for trust UX).

## Caller authorisation

`spindle.rpcPool` has no permission gate of its own. Without a caller-id
check, any installed operator-scoped extension could publish a request
envelope under its own prefix and read it back through your handler. Gate
strictly:

```ts
const ALLOWED_CALLERS = new Set(["lumiagent"]);
if (!ALLOWED_CALLERS.has(rctx.requesterExtensionId)) throw new Error("not authorised");
```

Don't echo the rejected id in the error string — your whitelist is part of
your security surface and probers shouldn't get confirmation of which ids
you accept.

## User consent

LumiAgent prompts the user via a modal the first time it dials your phone
line, and again whenever your manifest hash changes. Decisions are persisted
at `lumiagent/phoneline-pairings.json` keyed on `extension.id`. Users can
revoke from the phone-line settings UI.

Caveat: the hash covers your `describe` response. It does NOT catch a
malicious update that ships different code with an identical manifest.
Plugging that hole needs host-attested install metadata, which spindle
doesn't expose yet.

## Discovery

LumiAgent only dials extension ids in its `KNOWN_PHONELINES` whitelist. To
register, PR your `{ identifier, name }` entry to
[`src/phoneline/registry.ts`](https://github.com/AMousePad/LumiAgent/blob/main/src/phoneline/registry.ts).
Mismatched `extension.name` in your `describe` response gets the extension
skipped silently.

## Good neighbour notes

- Keep each handler call under a second. The agent's tool loop blocks until
  you return.
- Validate `write_field` input and return `{ ok: false, error }` for bad
  asks. The error string surfaces to both the user and the agent.
- Mark layers you regenerate (translator outputs, frozen import snapshots)
  in `excludeFromSearch` AND reject writes to them in `check_write`. Point
  the agent at the authoring layer in the rejection message.
- `system_prompt` runs per-send. Condition on the active character so cards
  without your data don't get an irrelevant fragment.

## See also

[Home](Home) · [Workshop](Workshop) · [Tools and Capabilities](Tools-and-Capabilities)
