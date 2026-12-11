# Loot Council and Trading

Open TitanTools with `/tt` or `/titan`, then select **Raid Tools → Loot Council**. The raid leader queues items, collects responses, and awards the loot. Council members can vote, and the host uses WoW’s trade window to hand over awarded items.

Live hosting requires a raid leader with verified Titan OCE membership. Raiders need verified Titan OCE membership and a compatible TitanTools client to respond. [Installation](Installation)

## Respond to loot

1. When the host starts a session, **Loot Responses** shows the items you can respond to and the time remaining.
2. Hover an item to inspect it. If you want to explain your choice to the council, click **Add note** and enter your note before choosing a response.
3. Click a response to send it. Choose **BIS**, **Upgrade**, **Offspec**, **PVP** or **Pass**. Each answered item leaves the response window.

While the session is active, reopen **Raid Tools → Loot Council → Loot Responses**.

## Why an item may be missing from your loot prompt

TitanTools uses your class and the item information available from WoW Forever to decide which gear appears in your response window. In Loot Council, hover over the eligibility icon next to an item to see how TitanTools classified it and which classes qualify.

- **Class and proficiency.** TitanTools checks the classes printed on the item and its weapon, armour, shield or relic type. The weapon table follows Forever rules, so rogues qualify for one-handed axes, including Iceblade Hacker, when the item has no other class restriction.
- **Relevant stats.** For weapons and armour with recognised stats, TitanTools checks whether at least one of the item's physical, spell or healing stat groups fits the class. If the game supplies too little information to decide, the item stays eligible unless a known restriction applies.
- **Trinkets and other items.** Trinkets can have useful effects that do not appear as standard stats. TitanTools keeps them eligible unless the item lists a class restriction. Class restrictions also apply to other items that list them.
- **Specialisation guidance.** Any spec suitability shown in the tooltip is advice. It does not affect which raiders receive the item in their response prompt.

## Start a session

1. In **Raid Tools → Loot Council → Session Setup**, use **Scan Bags** to find raid loot with an active trade timer. The equivalent command is `/tt add all`.
2. To add ordinary items or unbound bind-on-equip gear, focus the item field and Shift-click each item to add it to the queue. You can also paste links or item IDs and click **Queue Items**. The slash command accepts links and IDs too. [Commands](Commands)
3. Review the **Session queue**. Use an item’s **×** to remove it or **Clear Items** to empty the setup queue. **Handle Later** closes the separate setup window and keeps its queued items.
4. With the items ready and no other session active, the raid leader clicks **Start Session**. TitanTools captures the raid roster at the start and sends the session to compatible clients. Players who join later can participate in the next session. **LOOT SESSION IN PROGRESS** appears while a live session is running.

## Vote and award

In **Loot Council**, choose an item from the item strip. The sortable table shows character, rank, response, average item level, current gear, votes, vote actions, notes, rolls and the time since each raider's last award. Hover gear or note icons for details and a vote count to see who voted. Guild ranks 1–4 and the raid leader can select **Vote** beside an eligible candidate. Your vote updates in the table as it is sent. The item strip and the winner’s row highlight awarded items.

Council members can hover over a raider's **Last Item** in Loot Council to see up to five recent awards, including loot assigned earlier in the current session. The age uses whole days since the award. Older imported entries may have only a trade date or no date. The column includes awards this client recorded, received through guild sync, or imported from a history code.

The host can right-click a raider to **Award** the item using their response, or choose **Award For** to give a configured reason. Use **Re-award** to correct a pending award before delivery. An active trade locks the affected award until the trade has resolved. The host can also change a response or use **Mark as Pass**. To reopen responses for a raider, choose **Reannounce → This item to this player** or **All items to this player**. The selected responses open with a fresh timer.

To request a roll, right-click the raider and choose **Roll for item → Just this player** or **All matching responses**. The timed item prompt opens above other TitanTools windows and plays one sound when it appears. Click **ROLL** in that prompt or in **Loot Responses** to make a game roll from 1 to 100. The prompt shows your result for about three seconds, then fades. The result also appears in the council's **Roll** column.

## Trade the item

1. Check the recipient and item in **Trade Queue**. Click a green recipient name to open a native trade in range. The recipient can also open the trade with the host. TitanTools tries to offer awarded items in the host’s empty trade slots.
2. TitanTools offers one eligible copy per award. It keeps identifiable copies reserved for their awards and favours the shortest remaining timer among eligible copies. The queue shows the selected copy's countdown when it can read it. An ordinary item or bind-on-equip item can auto-fill when the game confirms it is unbound in a stack of one.
3. If a slot stays empty, check the recipient and whether the item is still tradeable. Place the item manually if WoW allows it. Stacks, unclear binding, and unavailable or expired timers can require a manual check.
4. Review the offer and click **Trade** in the WoW window. A verified completion clears the delivered item from **Trade Queue** and records it in **Loot History**. A cancelled trade leaves the delivery pending.

Use `/tt trade` to reopen the Trade Queue popout. To remove a pending award from your queue, double-click its remove control in **Trade Queue** or its popout. Use `/tt clear trade` or `/titan clear trade` to remove unlocked pending entries together. Entries locked in an active trade stay queued. **Loot History** records deliveries verified through the trade window.

**End Session** sends a raid warning reminding loot recipients to trade the host.

## Session defaults and Loot History

New sessions give raiders three minutes to respond. The raid leader and guild ranks 1–4 have council access. The fixed award reasons are **Disenchant**, **Guild Bank** and **Free Roll**. Session starts appear in Raid Warning and awards appear in raid chat.

**Loot History** shows completed deliveries and full character names. TitanTools shares completed deliveries automatically between Titan OCE raids on dev.62.13 or later. Recent deliveries can catch up when you log in or use **Refresh Guild Data**. Use the date, recipient and reason filters to find a delivery. The remove button deletes the entry from your own history.

Choose **Export History** in the **Loot History** tab to copy an export that includes local deliveries and deliveries received from other raids. Choose **Import History**, paste a history code, then click **Merge History** to add any missing deliveries. [Troubleshooting](Troubleshooting)

## Practise with a simulation

Type `/tt lc test` outside combat and when no live loot session is active. Use the sample items to practise responses, voting and awards. To practise a delivery, choose **Open Trade**, **Accept Trade**, then **Simulate Completed Trade**. Sample awards and trades stay in the simulation. Click **End Simulation** to return to the live views.

## Common questions

**Why is Start Session disabled?** Check that you are the raid leader in a raid and there is no active session or simulation. Queue at least one item before starting.

**Why hasn’t my response window opened?** Check that you had a compatible TitanTools build and were in the host’s raid when the session started. Try reopening **Loot Responses** out of combat. The host can reannounce an item if you still have a response to make. [Installation](Installation)

**Why didn’t an item appear in Scan Bags?** Scan Bags looks for raid-loot trade timers. Add ordinary items and unbound gear through the item field or `/tt add`.

**Why didn’t TitanTools place an awarded item?** Check the recipient, empty trade slots, your cursor, and the item’s current trade eligibility. Verify the item in your bags and place it through WoW’s trade window if eligible. Check each copy when there are several with the same name.

**Why is an award missing from history?** An award waits in **Trade Queue** until verified delivery. If a completed delivery is missing, give guild sync time to catch up or use **Import History** with a code from someone who recorded it. [Troubleshooting](Troubleshooting)
