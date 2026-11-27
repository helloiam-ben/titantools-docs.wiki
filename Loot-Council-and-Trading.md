# Loot Council and Trading

Open TitanTools with `/tt` or `/titan`, then select **Raid Loot**. The raid leader queues items, collects responses, and awards the loot. Council members can vote, and the host uses WoW’s trade window to hand over awarded items.

This guide covers TitanTools dev.44.1. Live hosting requires a verified member of the supported pilot guild to lead the raid. Raiders outside the guild can respond as guests with a compatible TitanTools client. [Installation](Installation)

## Respond to loot

1. When the host starts a session, **Loot Responses** shows the items you can respond to and the time remaining.
2. Hover an item to inspect it. If you want to explain your choice to the council, click **Add note** and enter your note before choosing a response.
3. Click a response to send it. The host sets the response labels and colours. **Pass** is always available. Each answered item leaves the response window.

While the session is active, guild members can reopen **Raid Loot → Loot Responses**. Guests can use `/tt` or `/titan` to reopen the response window.

## Start a session

1. In **Raid Loot → Session Setup**, use **Scan Bags** to find raid loot with an active trade timer. The equivalent command is `/tt add all`.
2. To add ordinary items or unbound bind-on-equip gear, focus the item field and Shift-click each item. You can also paste links or item IDs and click **Queue Items**. The slash command accepts links and IDs too. [Commands](Commands)
3. Review the **Session queue**. Use an item’s **×** to remove it or **Clear Items** to empty the setup queue. **Handle Later** closes the separate setup window and keeps its queued items.
4. With the items ready and no other session active, the raid leader clicks **Start Session**. TitanTools sends the session to compatible clients in the raid.

## Vote and award

In **Loot Council**, choose an item from the item strip. The table shows raider responses, notes, vote counts, item level, and gear where available. Click a column heading to sort. Council members within the host’s **Dashboard access** cutoff can click **Vote** beside an eligible candidate.

The host can right-click a raider to **Award** the item using their response, or choose **Award For** to give a configured reason. Use **Re-award** to correct a pending award before delivery. An active trade locks the affected award until the trade has resolved. The host can also change a response, use **Mark as Pass**, or **Reannounce** an item or all items to a specific player.

## Trade the item

1. Check the recipient and item in **Trade Queue**. When the recipient opens a WoW trade with the host, TitanTools tries to place matching awarded items in the host’s empty trade slots.
2. For timed raid loot, the game must still allow the recipient to receive it. For ordinary items and bind-on-equip gear, TitanTools needs to identify the awarded copy and confirm that it is unbound in a stack of one.
3. If a slot stays empty, check the item and recipient. Drag the item into the trade window yourself if WoW allows it. Matching copies, stacked items, unknown binding, and unavailable or expired timers can require a manual check.
4. Review the offer and click **Trade** in the WoW window. A verified completion clears the delivered item from **Trade Queue** and records it in **Loot History**. A cancelled trade leaves the delivery pending.

## History and settings

**Loot History** can be filtered by date, recipient, and reason. It stores verified deliveries on the local client. The host sends completed deliveries to raid clients that saw the award. Items awarded to the host are recorded when the session ends.

Use **Raid Loot → Settings** to choose the response timer, council rank cutoff, button labels and colours, award reasons, and announcements. Click **Save Settings**. A live session uses the host’s saved configuration from when it started.

| To share | Export | Import |
| --- | --- | --- |
| Settings | Choose **Export → Settings** and copy the code. | Choose **Import → Settings**, paste the code, and click **Load Settings**. Review the draft, then click **Save Settings** to apply it. |
| History | Choose **Export → History** and copy the code. | Choose **Import → History**, paste the code, and click **Merge History**. TitanTools reports how many records were added or skipped. |

History codes add records to the local history view and skip duplicate awards. Complete pending deliveries through the native trade window. [Troubleshooting](Troubleshooting)

## Practise with a simulation

Choose **Raid Loot → Settings → Simulate Session** to practise responses, voting, and awards with sample items. To practise a delivery, choose **Open Trade**, **Accept Trade**, then **Simulate Completed Trade**. Starting a simulation saves the current Raid Loot settings. Sample awards and trades stay in the simulation. **End Simulation** in **Loot Council** returns to the live views.

## Common questions

**Why is Start Session disabled?** Check that you are the raid leader in a raid and there is no active session or simulation. Queue at least one item before starting.

**Why hasn’t my response window opened?** Check that you have a compatible TitanTools build and are in the host’s raid. Try reopening **Loot Responses** out of combat. The host can reannounce an item if you still have a response to make. [Installation](Installation)

**Why didn’t an item appear in Scan Bags?** Scan Bags looks for raid-loot trade timers. Add ordinary items and unbound gear through the item field or `/tt add`.

**Why didn’t TitanTools place an awarded item?** Check the recipient, empty trade slots, your cursor, and the item’s current trade eligibility. **Matching copies · check manually** means TitanTools could not identify a single copy. **Trade timer unavailable** means it could not read a timer or confirm an eligible unbound item. Review the item and use WoW’s trade window to place it if eligible.

**Why is an award missing from history?** An award waits in **Trade Queue** until verified delivery. If you missed a completed delivery, someone who recorded it can share a **History** code. [Troubleshooting](Troubleshooting)
