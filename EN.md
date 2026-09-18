# Wargame + Survival: how to play

[Languages and home page](Home)

## 1. About the pack

Cooperative survival with industry, firearms, vehicles and a dynamic war against robots. Players organise their own state, build bases, gather intelligence and command troops. KubeJS runs the enemy and records front conditions; it does not make your tactical decisions.

This is a beta. Future releases may not support existing saves. Everyone needs the same pack version. Builder tools are not required for ordinary play or GM access.

## 2. Starting a world and surviving

1. Choose a host and a GM. Both may also participate as ordinary players.
2. The host creates a world and opens it to LAN, or runs a dedicated server. Others join that world. Opening LAN alone does not provide internet connectivity; agree on a connection method for remote players.
3. Before active fighting, the GM marks the war area, safe base and invasion origin. Instructions are below.
4. Gather wood and stone, prepare food, build shelter and make a bed. Do not start by attacking the robot army.
5. Open FTB Quests. Use JEI/EMI for recipes and Create's Ponder for machinery. Resolve conflicting keybinds in Controls.

Cold Sweat, Survival Instinct, First Aid and PlayerRevive make temperature, injuries and helping teammates important. Carry food, dressings and medicine made using the pack's recipes. Check each mod's interface for treatment and revival instructions; one medical item does not solve every condition.

A safe zone prevents robot spawning under the front rules, but does not make players invulnerable. Falls, temperature, player weapons and other hazards remain. Robots can approach from outside: a spawn restriction is not an impassable border.

## 3. Industry, supplies and troops

Create and its addons support production, electricity, fuel and transport. Railways are player projects; a complete road network between every city is not guaranteed.

The Military Supply Crate supplies territorial defence. Its production uses Create mechanical crafting. Look up the exact pattern and ingredients in JEI/EMI; a normal crafting table does not replace that process.

TaCZ supplies firearms and ammunition; Superb Warfare and addons supply vehicles and heavy weapons. Equipment requires suitable ammunition and resources. Troops and army controls are associated with Simple Enemy Mod and Combined Arms, not Combat Arms. Players determine orders, routes and assault formations using those mods.

A profile title such as president or general is cosmetic RP. It does not grant GM permissions, automatically control soldiers or change server administration rights.

Do not use Peaceful difficulty as routine cleanup. It affects hostile modded entities and may remove soldiers you intended to keep. Use GM maintenance tools and world backups instead.

## 4. Understanding the front

War is confined to a selected territory, with an enemy origin and safe rectangles. Large sectors are subdivided into smaller tactical zones; garrison accounting and individual map zones may use different scales.

Robots expand control from their origin. The boundary forms the front. Robot deaths reduce control, while players and recorded allied defence can push the enemy back. Unprotected areas can be retaken. Enemy rear areas are not necessarily empty.

Rivers and mountain biomes hinder expansion in the current logic. This does not guarantee that every robot physically stops at a riverbank: individual movement depends on its AI.

The system uses loaded areas and player activity rather than simulating every distant firefight. The last defence census is a snapshot, not a promise that a garrison holds forever.

When a tactical zone is liberated, the director removes accounted robots in that zone. It does not remove your troops or every vehicle on the map. Players handle trenches, bridges, fortifications and reconnaissance; automatic fortification construction is not included.

## 5. Headquarters, maps and commands

Open headquarters with `/front hq` or its assigned key, H by default. Change the binding in Controls if it conflicts.

- Overview: current zone, control and territorial defence.
- State: state name; an active GM can rename the enemy.
- HQ+: mail, RP profile and operations.
- Co-op: war setup and GM access.
- GM and Cheats: require active GM mode.

| Command | Purpose |
| --- | --- |
| `/front hq` | Open headquarters |
| `/front status` | Check front status |
| `/front map` | Request nearby front waypoints for Xaero |
| `/front garrison` | Deploy defence when conditions are met |
| `/front garrison upgrade` | Upgrade defence |
| `/front garrison status` | Check defence |
| `/frontgm` | Toggle GM mode for an already authorised player |

Xaero messages let you add temporary waypoints. Gold marks supplied front zones, dark purple marks zones without supply, and red marks the enemy origin. Base and garrison references may appear when data is available. These are snapshots, not continuously moving borders. Refresh after changes and remove outdated TMP waypoints. If no active front is found yet, the command reports that.

Click once and wait for the response. Rapid identical requests are limited. “A free sector is required” or “no target nearby” may be a gameplay condition rather than a broken button.

## 6. Territorial defence and operations

Territorial defence (ТрО in Russian/Ukrainian interfaces) is a small local garrison, not your main army.

| Level | Cost of this step | Target strength |
| --- | --- | --- |
| 1 | 2 crates | 3 soldiers |
| 2 | 3 additional crates | 4 soldiers |
| 3 | 4 additional crates | 5 soldiers |

These are current settings and may be changed by the pack author. Deployment needs a free sector inside the war area, outside safe territory, and supplies in your inventory. It is not a way to buy a garrison inside enemy-controlled territory.

HQ+ offers missions against a mortar operator, supply unit or commander when a suitable live robot already exists nearby in the loaded war area. It does not spawn an enemy just to provide a mission. One mission can be active at a time; successful completion applies a cooldown.

The credited killer matters: another player or allied soldier killing the target may not complete your mission. Success temporarily weakens relevant support or delays expansion; it does not end the war. Objectives on another continent outside the war area are GM-organised events, not generated by this system.

## 7. Computers and MSOS

MSOS is a separate CC:Tweaked military-network program. Source and setup: [Military-system](https://github.com/ZonaCZO/Military-system).

Run this inside a CC:Tweaked computer terminal, not Minecraft chat:

```lua
wget run https://raw.githubusercontent.com/ZonaCZO/Military-system/main/install/install.lua
```

Follow the repository's current instructions. Downloading requires permitted HTTP access to the address; a wireless modem handles the in-game network and does not itself enable HTTP. Coordinate the program server, accounts and `.net_config` with the host. Do not invent a new state ID to bypass an access error or publish the network password.

The front map depends on the installed program version and server snapshot. It does not replace reconnaissance or guarantee every terrain symbol is accurate. FTB Quests language selection does not automatically change MSOS language.

## 8. Quests, resources and restrictions

FTB Quests is a mod guide, not a mandatory unlock system for every mechanic. With the translation package installed, Russian, Ukrainian and English follow each client's Minecraft language independently.

The current book's item tasks do not consume items. Practical objectives may use manual checkmarks: obtaining a block does not prove a machine works. The authored chapters do not provide standard automatic rewards.

The Nether and End are disabled. Search JEI/EMI for alternative resource-production recipes instead of planning around portals. Endermen, several ordinary hostile mobs and Cyberware mobs are disabled. Additional recipes cover medical resources and selected Cyberware components/implants.

A problematic Cyberware block previously caused crashes. A full in-game fix is not confirmed. If it remains available in your beta, do not experiment in the main world without a backup; report repeated crashes to the GM.

Automatic starter-bunker placement is postponed. `/starterbase` is not a required progression step. An NBT file being present does not mean the world automatically receives a starting base.

## 9. Host and GM: setting up a war

1. Back up the world. Build or place the starting base manually.
2. `/front hq` → Co-op → enable GM mode. The host can toggle it; the host/operator can appoint another online player using their name on Access.
3. In the Overworld, mark two war-area corners, two safe-area corners and the enemy origin. Stand at each location and click its corresponding button. Boundaries use X/Z, not elevation. You can also use the map from Panoptic; I recommend it.
4. Alternatively, use Generate around me, select size and invasion direction, then inspect Preview. This creates geometric boundaries; it does not search for cities or suitable land.
5. Keep the origin inside the war area and outside safe territory. Leave space between base and front. Coordinates from another map do not automatically suit your world.
6. Validate in Preview, then confirm within 10 seconds. Applying REPLACES existing boundaries rather than adding to them, and pauses the war.
7. Check the map and safe area, then resume from the GM tab.

GM mode turns off on logout, while an appointment may remain. Enable the mode again after reconnecting. The host/operator can revoke access. An RP title does not grant permissions.

Remove director robots preserves territorial control; Reset war clears control, territorial garrisons, missions and front-service data and restores the initial origin. Loaded robots and war-service entities are removed. This is not a rollback of buildings/inventories and does not guarantee cleanup of every unloaded chunk. Test reset on a world copy, never use it as a refresh button.

## 10. Reporting beta bugs

Include the beta version, host/guest role, button or command, reproduction steps and expected result. Attach a screenshot and fresh `logs/kubejs/server.log`, `client.log`, plus `startup.log` for loading problems; provide a crash-report for crashes. For lag, capture a spark profile while the problem is happening, not in an empty world.

Remove private addresses and network passwords before sharing. Do not delete saves, change difficulty at random or reset the entire war to treat an unknown error. Preserve a reproducible example and report it to the author.
