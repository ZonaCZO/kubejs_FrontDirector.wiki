# Using Front Director

[Getting started](Game-EN) · [Русский](Front-Director-RU) · [Українська](Front-Director-UK)

Front Director runs the campaign against the robots and tracks territorial control. Players command their own units through SEM and Combined Arms.

## HQ and the map

Press **Home** in-game to open HQ. If the key conflicts with another mod, find **Open Front Director HQ** in the Controls menu and rebind it. You can also open HQ with `/front hq`.

| Tab | What you can do |
|---|---|
| **Front** | Check your sector, enemy control, and garrison status. Deploy or upgrade a garrison and open the map. |
| **State** | Set your state name, callsign, role, and emblem. The active GM can rename the enemy. |
| **Operations** | Accept or cancel a special operation and read front mail. |
| **GM** | Set boundaries, pause or resume the war, adjust the pace, and trigger scripted breakthroughs. |
| **Cheats** | Adjust control in your current sector, remove Front Director robots, or reset the campaign. |

On the **Front map**, choose a war area. Green marks the player side, yellow the front line, and red the enemy rear. Click a cell to see the sector or range of sectors it covers. Use **Xaero markers** or `/front map` for Xaero waypoints.

## Start a campaign

1. The single-player host or a server operator opens **GM** and enables **GM mode**. To appoint someone else, open **GM access**, enter the name of an online player, and press **Appoint**. The appointed player then enables GM mode on their own screen.
2. In the Overworld, open **GM → War boundaries**. Stand at one corner of the combat area and press **Corner 1** on the **War zone** row. Walk to the opposite corner and press **Corner 2**. Repeat on the **Safe zone** row for the area around your base. Each button records your current X and Z.
3. Stand where you want the invasion to begin and press **Set origin here**. Pick a sector inside the war zone with some room between it and the safe zone.
4. Press **Review**, then **Apply** within 10 seconds. This replaces the previous boundaries. The war stays paused until you press **Resume war**.

If HQ will not open, an authorized player can use `/frontgm`, then `/front setup view` for clickable setup controls in chat.

## Run the campaign

- **Pause war** stops automatic advances. **Offensive pace** sets how fast the campaign progresses. **Advance one step** runs a strategic update immediately while the war is running.
- **Capture** sets starting occupation or changes control during play. Click the first cell on the map, select **Second corner**, and click the second cell. Open **Capture**, check the range, select **To players** or **To enemy**, and confirm. Use **Entire war area** to transfer the whole selected area.
- **Remove robots** clears loaded Front Director robots and preserves control. **Reset the war** clears control, garrisons, and missions and takes the campaign back to its configured origins. Back up the world before resetting.

| Command | What it does |
|---|---|
| `/front status` | Shows front status in chat |
| `/front garrison status` | Shows garrison status where you are standing |
| `/front mail` | Opens front mail in chat |
| `/front gm pause` / `/front gm resume` | Pauses or resumes the war in GM mode |
| `/front gm pace 100` | Sets offensive pace to 100% |
| `/front claim enemy 3` / `/front claim player 3` | Transfers sectors within three zones of your current position. Radius is measured in zones and accepts 1–32. Requires GM mode. |
