# ox_lib (archived)

This repo is archived. `ox_lib` is no longer a separate resource: `kora_lib` now hosts it. Do not start or ensure `ox_lib` on a Kora server.

## What replaced it

`kora_lib` provides the `ox_lib` compatibility surface. Its boot patcher rewrites the `@ox_lib/...`, `@qb-core/shared/*.lua`, `@qb-core/config.lua` and `@PolyZone/*.lua` includes in other resources' manifests to `@kora_lib/compat/...`, so existing resources need no edits.

Details and the list of mapped includes: [kora_lib docs/legacy-compat.md](https://github.com/KoraFiveM/kora_lib/blob/main/docs/legacy-compat.md).

## server.cfg

The patcher edits manifests on disk, so kora_lib needs write permission on each resource it patches:

```cfg
add_filesystem_permission kora_lib write <resource>
```

Add one line per resource that includes `@ox_lib`, `@qb-core` or `@PolyZone` files, for example `add_filesystem_permission kora_lib write qb-doorlock`. Remove `ensure ox_lib` from server.cfg and ensure `kora_lib` before those resources.
