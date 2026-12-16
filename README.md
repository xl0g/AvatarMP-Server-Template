# AvatarMP server template

Example resources for an AvatarMP server: the multiplayer mod for
Avatar: Frontiers of Pandora, built on the MafiaHub Framework.

The mod itself only provides building blocks. A server's gameplay (character creation, identities,
saving, roleplay rules) lives in JavaScript resources like these ones, in the same way FiveM servers work.

| Resource | What it does |
|---|---|
| `resources/roleplay` | Character creation on first join (an HTML creator), one character per account saved in SQLite, looks worn on every join, `/character` to edit it, custom eye, hair and skin colours, warpaint painted on a 3D model of the character or on the character itself, the game's HUD and popups hidden |
| `resources/inventory` | The server owns item counts (SQLite) and the game mirrors them: harvests checked at a human rate, other gains lenient or refused (`inventory.json` "mode"), F2 or `/inv` shows the page |
| `resources/enemies` | `/enemies [n]`: a squad of RDA soldiers around the player, shared by everyone nearby; `/spawn <name> [n]` for creatures and machines; `/clearenemies` |
| `resources/models` | Props of your own (`props/`) and game file replacements (`mods/`), sent to every player as asset paks |
| `resources/freeroam` | The smallest resource possible: a starting point; `/tpm` teleports to the map marker |

## Use

Copy `resources/` next to `AvatarMPServer` (or merge it with the one already there) and start the server.
The server packages each resource's client files and sends them to the players who join.

## Resource layout

```
resources/<name>/
  package.json        "mafiahub": { "server": ..., "client": ..., "files": [client files sent to players] }
  server/main.js      runs on the server (Node.js: node:sqlite and the other built-in modules are available)
  client/main.js      runs in each player's game
  client/*.html       pages, opened with Web.createView("fw://resources/<name>/client/<page>.html")
```

## Server API (what `roleplay/server/main.js` uses)

| | |
|---|---|
| `Events.on("playerConnect", player => …)` | a player's avatar was created |
| `Events.on("playerReady", player => …)` | the player is in the world (the roleplay example asks from its client instead: `rp:hello`, which also covers a reload) |
| `Events.on("playerDisconnect", player => …)` | |
| `Events.onClient(name, (player, data) => …)` | an event a client sent with `Events.emitServer(name, data)`; `data` is untrusted |
| `player.emit(name, jsonText)` | an event to that player's client (`Events.on(name, data)` there) |
| `player.accountId` | the account the player proved when they connected: the key for anything you save |
| `player.setNametagText(text)` | the name shown over the player (empty: the game's own) |
| `Chat.sendToPlayer(player, text)` / `Chat.sendToAll(text)` | |
| `Events.on("resourceStart", name => …)` | a resource started |
| `World.spawnNpc(config, [x, y, z], heading)` / `World.removeNpc(npc)` | an NPC of the game by its config name, shared by everyone nearby (the nearest player's game runs its AI) |
| `Events.on("npcDied", npc => …)` | an NPC spawned by a script died |

## Client API (what `roleplay/client/main.js` uses)

| | |
|---|---|
| `Character.isReady()` | in the world, and web views can be made |
| `Character.getCatalog()` | the Na'vi's customization groups: `[{slot, name, outfit, items: [{id, label}]}]` |
| `Character.getLook()` / `Character.setLook(look, share = true)` | `{male, face[18], chosen: {slot: item id}}`; `share = false` previews it on this client only |
| `Character.getItemColors(item)` / `Character.setItemColors(item, colors)` | an item's colour slots, and custom colours on it (`null`: the game's own) |
| `Human.getParts()` | the human body and clothing parts: `{skin, top, bottom, mask, hair}` |
| `Human.play(parts)` / `Human.stop()` / `Human.isPlaying()` | play as a human wearing these parts, or back to the Na'vi |
| `Camera.portrait(on, {distance, height, side, look, orbit})` | a camera facing the player, for creators and menus: `look` the height it aims at, `orbit` radians around them; call again to move it |
| `Hud.setVisible(on)` / `Hud.setPiece(name, enabled)` | the game's own HUD, whole or one piece (`"Tutorials"`, `"NearbyDiscoveries"`, `"Compass"`, `"QuestTracker"`…) |
| `Web.createView(url, opts)` / `Web.destroyView(id)` / `Web.focusView(id)` | HTML pages over the game |
| `Web.on(id, event, handler)` / `Web.emit(id, event, data)` | page → script: `callEvent(event, json)` in the page; script → page: a `CustomEvent` with `detail = data` |
| `Events.emitServer(name, data)` / `Events.on(name, handler)` | to and from the server |
| `Events.on("chatSend", text => false)` | a typed chat line; returning `false` keeps it from being sent |
| `Inventory.call("events" \| "stock" \| "sync", args)` | the character's item changes since the last call, its counts, or the counts the game must hold |
| `Inventory.captureHarvest(on)` / `Inventory.takeHarvests()` | harvests kept for the server to check |
| `Native.call("paint.set" \| "paint.model" \| "paint.bones" \| "paint.pose" \| "paint.freeze", json)` | warpaint: a painted mask on a worn item, the meshes and pose for the painting page |
| `Key.bind(key, handler)`, `setTimeout`, `setInterval` | |

## License

MIT
