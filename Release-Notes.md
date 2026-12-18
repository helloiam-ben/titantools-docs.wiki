# Release Notes

**Current release** `0.1.0-dev.62.45` for WoW Forever 1.60.1. [CurseForge download](https://www.curseforge.com/wow/addons/titantools/files/10424158) · [Installation](Installation)

## 0.1.0-dev.62.45

### Major Changes since dev.62.21

**Interface**

- TitanTools has a more compact, tabbed layout with consistent controls across pages. The main window remembers its size and position, minimises to a small badge, and uses a top-left menu when the window is narrow.
- Set a class theme or enable **Reduce motion** under **Settings → Interface → Appearance**. **Menu Icons** defaults to **WoW Icons**, with **Custom Icons** also available.
- **Settings → Modules** lets you choose which guild features to use. Turning off Professions hides other crafters and refresh reminders for you. Your recipes still sync to guildmates.
- **About** now has **Add-on Version** and **Performance** tabs. Performance shows estimated storage, CPU and memory readings, and a 60-second sample of normal TitanTools network traffic.

**Guild**

- **Members** has a simpler **Online Only** filter, click-to-sort headers, and public guild notes. Hover a class icon to see the character’s specs. An offline main appears blue when a linked alt is online.
- **My Characters** is a tab under **Members**. Use the row menu or right-click to manage your main and linked alts.
- **Watchlists** brings Players to Avoid, Trusted Players, Kill on Sight and alert settings together. **Officer Hub** now has an approvals badge and a searchable **Claimed Characters** tab.
- **Scoreboard** adds **Fish Caught**, **Flight Paths Taken** and **Duels Won**.

**Professions**

- Shift-click a recipe in **Guild Directory** with WoW chat open to insert its link. With the Auction House open and Auctionator enabled, click **Auctionator** to open **Shopping** with a list for the recipe’s materials.
- Directory filters, crafter tooltips and refresh reminders are in **Professions → Settings**.

**Raiding**

- Officers can import one roster at a time from Raid Tracker or Discord under **Raid Group → Groups**. Rosters are saved by team, size and date. Drag stand-ins into empty slots or onto absent players, then use **Save Groups** or **Revert Groups**. Leaders and assistants can use **Fix Groups** to apply the layout to the current raid.
- **Raid Group → Roles** lets raid leaders save character names for automatic main-tank and raid-assistant assignments. Invite and combat logging options are together in **Raid Group → Settings**. Keyword invites work through the transition from party to raid and in an existing raid.
- **Raid Audit on Ready Check** is under **Raid Group → Settings**. Raid leaders and assistants see ready responses, class buffs that match the raid’s makeup, food, flasks, elixirs and repair percentages. The optional popup is on by default and closes on combat or 15 seconds after the check ends.
- **Shared Notes** has dedicated **Notes** and **Settings** tabs. Overlay visibility and **Show Notes** are in Settings.

**Loot Council**

- Tier tokens compare against equipped gear in the reward slot. Druids can respond to polearms, and disenchant awards stay out of recent gear.
- Live responses, awards and trade confirmations take priority during busy sessions. Gear reports that have already started get a chance to finish before they expire.

**Retired features**

- Removed Games, the standalone Quests and Tier 0.5 pages, Dungeon Unlocks, the guild profession cooldown directory, Raid Assignments, and right-click whisper from Members. Character profiles still show raid attunements, and Loot Council still supports loot rolls.

**Performance Improvements**

- Reuses guild roster data during profession sync and last-online readings during Members redraws. Storage estimates run in short background slices so you can keep using the window while they calculate.
- **Refresh measurements** updates CPU and memory readings and addon rankings in place, with five seconds between manual samples.

## 0.1.0-dev.62.21

### Major Changes since dev.62.14

**Interface**

- Choose **Compact** or **Relaxed** under **Settings → Interface → Layout density**. Compact is the default and fits more on screen at the same text size. Narrow windows put navigation in a top-left menu and keep pages grouped under their section names.

**Raid Tools**

- **Ready Check** opens a standalone popup when a raid leader or assistant starts a WoW ready check. Raiders see their own checks, while leaders and assistants see the raid’s responses, class buffs, consumables and repair status. Buff checks adapt to the classes in the raid. A `?` means TitanTools was not found.
- **Rosters** pins your current team at the top in green. Raid leaders and assistants can drag a stand-in onto an absent player or open slot, then use **Fix Groups** for their current raid without moving someone manually first. Officers can also drag players between slots in the shared roster. Raid sizes with no populated teams show **No rosters**.
- **Raid Notes** saves notes pushed by the raid leader to each raider’s library. Pushing a note with the same title updates it. A different title adds a separate note.
- **Other** fixes keyword invites after a party converts to a raid. Raid leaders and assistants can keep inviting by whisper.

**Loot Council**

- Retries missing **Current Gear** reports and keeps the response popup open through brief roster interruptions. Loot response items use WoW’s normal equipped-item comparison, and authorised users can open **Addon Versions** during a session.
- Confirmed handoffs clear the **Trade Queue** and enter **Loot History**, including when the recipient starts the trade or the host adds the item manually. Matching Loot Council handoffs suppress the appearance-removal warning.

**Guild**

- Right-clicking a name in **Members** opens a whisper composer addressed to that player and preserves any draft in WoW chat.

**Performance Improvements**

- Gives live loot responses, awards and delivery confirmations priority over bulk gear reports. Reduces duplicate award traffic within the raid.

## 0.1.0-dev.62.14

### Major Changes since dev.61.12

#### Raid Tools

- **Raid Notes** now has a searchable library. Saved notes open in read-only mode. Click **Edit** to make changes, use **Undo** or Ctrl+Z (Cmd+Z on Mac), then **Save** or **Cancel**.
- **Notes overlay** starts hidden on a fresh install. The **Settings** menu has separate options to show notes automatically in raids or when solo. Notes pushed by the raid leader appear automatically and stay visible until cleared or you leave the raid. Adjust background opacity from the header. Once locked, hover over the bottom-left corner to reveal **Unlock Notes**. A tip in Notes Settings explains how to move or resize the overlay.
- **Other** adds custom invite keywords, starting with `inv`, for character and Battle.net whispers. A guild-only filter is available. You can also auto-accept party invites from guildmates, convert a full party to a raid on the next keyword invite, and automatically start Advanced Combat Logging when entering a raid instance.
- **Loot Council** shares completed loot deliveries across Titan OCE raids automatically. Recent awards catch up in the background and appear in the same Loot History export. New sessions use the guild’s standard council settings. Import and export are on the Loot History tab.

#### Professions

- **Profession Directory** groups recipes under the same categories as WoW, shows the required skill to learn each recipe, and displays how many crafts your bag materials cover. Open it with `/ttp`.
- **Guild crafter tooltips** show who can make an item and their online status. Enable **Show guild crafters on item tooltips** in **Settings → Interface**. When several guildmates can make it, hold **Alt** to see their names.

#### Guild and Interface

- **Guild report quarantine** lets the guild leader clear and block profession, specialisation and scoreboard reports across a character’s approved links. Quarantined characters have a red marker in **Members**. Use `/tt quarantine <character>` to apply it and `/tt unquarantine <character>` to allow fresh reports. TitanTools also rejects out-of-range skill and scoreboard values.
- **Guild access** now requires verified Titan OCE membership throughout TitanTools.
- **Members** opens whispers addressed to the selected character. **Officer Hub** keeps review sections open while there’s still work in the queue.
- **Text fields** keep the caret in place when you tap Backspace repeatedly. Raid Notes also supports drag selection across lines.

#### Performance Improvements

- Builds the guild crafter index in small batches, so showing an item tooltip doesn’t scan the guild’s recipe reports on hover.
- Gives live loot responses, votes and rolls priority over background loot history.

## 0.1.0-dev.61.12

### Major Changes since dev.56

#### Raid Tools

- **Raid Notes** lets you create, search, import and export formatted notes with spell icons and raid markers. Raid leaders can publish a note to the current raid or clear it from raiders’ screens. Clearing preserves saved notes.
- Open **Raid Notes** with `/ttn`. Use **Show Notes / Hide Notes** to control your own overlay. Under **Settings**, you can adjust its opacity, hide its header or lock it in place. Unlock it to move or resize it.
- **Loot Council** gives responses, votes and rolls priority during busy sessions. Catch-up transfers start their timeout when sending begins, and failed responses or votes can be retried.
- **Loot History** filter menus scroll so you can reach every recipient. The Raid Tools sidebar now labels its roster and assignment pages **Rosters** and **Assignments**.

#### Interface

- **Keybindings** are available in **WoW Options → Keybindings → TitanTools**. Press the same shortcut again to close its panel, or use another shortcut to switch panels.
- **Stealth Mode** in **Settings → Interface** hides TitanTools’ shortcuts on WoW panels and unit menus while keeping the minimap button available. It’s off by default.
- The sidebar fits its visible labels and supports mouse-wheel scrolling.

#### Guild and Professions

- **Members** remembers your filters across reloads. The **Zone** column shows where online characters are or how long offline characters have been away. **My Characters** hides declined claims.
- **Dungeon Unlocks** shows online and total counts for each boss summon. The roster lists guildmates who have the required item in their bags or bank, or can re-obtain the Banner of Provocation.
- **Profession Directory** opens from the TitanTools helmet below the last tab in WoW’s Professions window.
- **Officer Hub** collapses **Pending Submissions** after the Guild Master publishes a submission.

#### Social & PvP

- **Watch Lists** show full character names in Kill on Sight and Avoid alerts, both on screen and in chat. Each list’s **Alert Settings** explains when its alerts trigger.
- **Show reason on alert popups** is now on by default for players who haven’t set a preference. You can change it under **List Alert Notifications**.

#### Chat

- TitanTools suppresses stray “No player named…” errors when it can trace them to an addon whisper sent as a guildmate went offline.
- Update reminders appear once per newer release per UI session, including across loading screens.

#### Performance Improvements

- Members, the Profession Directory, Guild Cooldowns, Loot History and Raid Rosters draw entries near the visible area as you scroll.
- Profession refreshes combine duplicate scans. Trade Queue items for the same recipient share range checks.
- Watch lists skip background checks when there are no applicable alerts or whisper labels.

## 0.1.0-dev.56

### Major Changes since dev.54.12

#### Games

**Titan Coin Games**

- Play Free Play Roulette, Blackjack and Gilded Forge Pokies. **Disabled by default.** Enable **Titan Coin Games** in **Settings → Modules**, then run `/reload`.
- Roulette and Blackjack run automatically when players sit down and start betting. The lobby shows table status and available seats. If you browse away while seated, a banner takes you back to your table.
- All three games share one Titan Coin wallet. You start with **1,000 coins**. At zero, you can claim **250 coins from Wallet once every 24 hours**.
- Gilded Forge highlights winning paylines and shows the payout. Hover to see the net change, or check your stake, payout and net change together in Wallet history. Four Forge Sigils unlock a choice of free spins or forge chests.

**Other Games**

- Gold Roll and WoW Trivia now live under **Games → Other Games**. Raid leaders, raid assistants and officers with Officer Hub access can manage the raid games lock.

#### Raid Tools

**Raid Rosters**

- Officers can import all 10-, 20- and 40-man teams from Titan Raid Tracker in one go. Guild members can browse the shared rosters, and the latest import stays after `/reload`. Officers can replace it with a fresh import or clear it for the guild.
- **Fix Groups** matches your current raid to its imported team and puts listed players into their planned groups with one click. If multiple teams could match, TitanTools asks you to choose. Unlisted players keep their groups.

**Loot Council**

- **Loot Management** is now **Loot Council**. The host can retry missed session invites for raiders who are in a battleground and still in the raid.

#### Guild

**Dungeon Unlocks**

- **Dungeon Keys** is now **Dungeon Unlocks**. It also shows who has **Blood of Innocents**, **Banner of Provocation** and **Brazier of Invocation**, using bag data and the last bank scan.
- If someone has completed **The Challenge** and their banner is missing, they can appear as **Can re-obtain** once their bags and bank have been checked.

#### Professions

- Tracked cooldowns now alert when they finish while you’re online, as well as at login.
- The profession refresh reminder closes once you’ve refreshed all the professions it asked you to check.

#### Social & PvP

- **Players & Guilds to Avoid** and **Kill on Sight** now tuck their controls under **Alert Settings**, collapsed by default.
- Enable **Show reason on alert popups** to see why the person or guild was listed.

#### Officer Hub

- **Character Claims and Links** collapses after your approval takes effect. Reopen it to review any remaining claims.

#### Performance Improvements

- Watch-list checks process nearby nameplates in smaller batches and skip unnecessary player and guild lookups in crowded areas. Mouseover alerts still check immediately.
- Queued addon messages skip recently disconnected guildmates, reducing stray “No player named…” messages.

## 0.1.0-dev.54.12

### Major Changes since dev.53.6

#### Guild

**Character Profiles**

- Click a name in Members to open a profile beside the roster. See the character’s raid readiness, professions, linked characters, and Armory and Warcraft Logs links. Players can edit their own Discord handle, and anyone with Officer Hub access can edit it for them.

**Scoreboard**

- See the guild’s top five for Honorable Kills, Boss Kills, Battlegrounds Won, Quests Completed, Deaths from Falling, and Critters Killed.

#### Professions

**Recipe Directory and Refresh**

- Recipe names, crafted items and materials now come from WoW. Previously shared recipe lists still work.
- Open or switch professions from the login reminder. Use the same button to close the profession window after it loads. Completed refreshes are marked as you go.

**Cooldowns**

- Dropping a profession clears its cooldowns and personal reminders. Guildmates stop seeing the old timers after the profession update syncs.

#### Quests

- Open a quest to see who’s complete, in progress or yet to start. Sort the roster and filter by status, guild rank and minimum level.
- Tier 0.5 opens as one entry with four parts and a class gear preview. Unconfirmed tracks start hidden, and TitanTools remembers your filter choices.

#### Raid Tools

**Gold Roll**

- The dashboard ranks rolls highest first, highlights your character in green, and counts down to the roll reminder. The Roll button stays visible during rolling. Eligible players can retry if their roll doesn’t register.

**Loot History**

- Full character names appear as recipients in Loot History and its exports.

#### Social & PVP

**Watch Lists and Officer Hub**

- The Trusted list opens correctly. New list announcements and Officer Hub submissions show the player or guild, the reason, and who submitted it.
- Kill on Sight now uses entries published by your guild. The built-in entry has been removed.

#### Interface

- Open TitanTools in combat with a warning in the window and chat. Set your interface scale with the slider or enter a percentage, then click Apply.
- Login and cooldown popups are smaller and sit higher on the screen. Addon Versions shows a scrollbar when its results need one.
- Links and export codes open preselected for Ctrl+C or Cmd+C. Use Select All if you need to reselect the text.

#### Performance Improvements

- Replaced the bundled recipe catalogue with on-demand lookups in WoW, reducing the amount of recipe data shipped with the addon.

## 0.1.0-dev.53.6

### Major Changes since dev.51.2

#### Professions

**Cooldowns**

- Choose which of your cooldowns remind you on login. Use **Tracked Cooldowns** to see the timers you follow for yourself and your guildmates.

**Recipe Refresh Reminders**

- Get a reminder when your recipe data is more than a week old. Use the buttons in the reminder to open and close each profession window and sync your recipes with the guild.

#### Social & PVP

**Watch Lists**

- Guildmates can share their saved copies of the watch lists while authorised publishers are offline. Publishing changes still requires permission.
- Search, filter and sort the lists. Player and guild names stay on one line and match regardless of capitalisation.
- Use **Mute alerts** in the Avoid or Kill on Sight row menu to silence alerts for a specific player or guild.
- Right-click an alert to dismiss it. Left-click to target the spotted player when available.

#### Settings

**Interface**

- Turn off profession sync reminders and update changelog pop-ups independently.

**Performance and Data**

- Refresh guild data and check network activity in one place. Hover over CPU and memory to compare TitanTools with your other addons, or over **Estimated saved data** to see what takes up the most space.

#### Performance Improvements

- Removed Camp features and Campfire kits from cooldown tracking, reducing the items and spells TitanTools checks and shares with the guild.
- Watch List search reuses previously prepared text for unchanged entries, reducing work as you type.

## 0.1.0-dev.51.2

- **Loot Council and trading.** Use **Last Item** to see when each raider last received loot. Hover it for their five most recent awards, including this session. Awards are matched to the raid roster across supported name formats, with one tooltip line per item. Check class eligibility and spec guidance beside the item. Forever rogues qualify for one-handed axes. Reopen the Trade Queue with `/tt trade`, clear completed trades automatically, reopen recent sessions, and reassign loot or delegate trade to the person holding it. [Loot Council and Trading](Loot-Council-and-Trading)
- **Professions.** Track your own or another crafter's cooldown, check local ready times and get login reminders. Expand nested materials and export top-level or selected quantities to Auctionator. The Materials toolbar fits its labels, and the shopping review sizes itself to its items with compact quantity fields. If a skill rank comes through without recipes, the directory explains how the crafter can send them.
- **Members and Officer Hub.** Use right-click actions, favourites and private notes. Choose whether offline alts show as blue. Officers can review pending character claims, approve chained links and search collapsible character groups. My Characters supports choosing a main and preparing claims for known characters on the same account.
- **List alerts.** Scale the movable list alert stack, choose its direction and tune repeat delays and alert spacing. Mute individual players or guilds. Kill on Sight alerts identify the matched player or guild, and alert chats use colour for TitanTools and the alert type.
- **Games.** Play WoW Trivia solo or with a party or raid. The 64-question bank awards half credit for recognised partial answers and full credit for complete answers. Players can whisper answers to the host. Raid games start locked until the raid leader or an authorised officer unlocks them.
- **Settings and chat.** Check guild and group versions separately, including your own version. Search boxes have a small red clear button. TitanTools slash commands wait for WoW to finish handling chat input. CurseForge releases send automatic update notices while private test builds stay quiet.

## 0.1.0-dev.48.8

- **Social & PVP** adds a TitanTools submenu to player unit menus. Choose a player or guild for Avoid or Trusted on your faction, or KoS on the opposing faction outside battlegrounds. The movable target helmet opens player and guild KoS submissions, including in battlegrounds. Forms prefill when WoW exposes the name. Avoid and KoS warnings start off in battlegrounds. You can enable one warning per list per match. [Social and Officer Hub](Social-and-Officer-Hub)
- **Slash commands** `/tt kos`, `/tt avoid` and `/tt trust` open a blank submission. Add `p` for the targeted player or `g` for their guild. The `/titan` alias works too. [Commands](Commands)
- **Guild & Communities** adds a Titan helmet tab to open TitanTools. **Members** combines search with level, class, rank and character-link filters. Members, the Profession Directory, Cooldowns and Dungeon Keys can filter by **Online on Main**, **Online on Alt**, **Offline** or **No filter**. [Guild and Professions](Guild-and-Professions)
- **Officer Hub** groups pending claims and approved character links under **Character Claims and Links**. Officers can unlink individual alts. **Profession Export** is under the collapsed **Legacy** section for permitted ranks. The minimap shortcut appears for users with Officer Hub access. [Social and Officer Hub](Social-and-Officer-Hub)
- **Loot Management** fixes Shift-clicking items into the Session Setup queue when WoW skips its normal link insertion. [Loot Council and Trading](Loot-Council-and-Trading)
- **Settings** lists modules in sidebar order and keeps Loot Management locked on. If WoW rejects **Check Versions** in a battleground, TitanTools retries after you leave. [Settings](Settings)

## 0.1.0-dev.46

- **Loot Management** displays item-roll requests above other TitanTools windows and plays a sound when each request appears. After you roll, the prompt shows your result for about three seconds and fades. Council reannouncements reopen the selected responses, votes give immediate feedback, and awarded items stand out in the council. [Loot Council and Trading](Loot-Council-and-Trading)
- **Trade Queue** shows the selected bag copy’s timer when available. Click a green recipient to open a trade, or double-click a row’s remove control to clear a pending entry. Auto-fill offers one eligible item per award and prioritises the earliest expiry among eligible copies. Review the native offer before accepting. [Loot Council and Trading](Loot-Council-and-Trading)
- **Gold Roll** starts locked until an officer unlocks it. Hosts and officers can shorten sign-ups, the host can cancel their session, and the official Guild Master can confirm a leaderboard reset in Officer Hub. **Raid Games** is an optional view in Settings. [Raid Games](Raid-Games)
- **Social & PVP** posts a TitanTools chat notice for a newly published addition. The list shows the addition date when recorded and keeps attribution names and removal controls aligned. [Social and Officer Hub](Social-and-Officer-Hub)
- **Members** fits names and rank labels using the current game font, and character labels use consistent spacing across guild and loot views. **Dungeon Keys** places optional Blackrock Depths immediately after Dalaran. Queued addon whispers check that the recipient is online before sending. [Guild and Professions](Guild-and-Professions) · [Quests and Dungeon Keys](Quests-and-Dungeon-Keys)

## 0.1.0-dev.45

- **Raid Tools** groups **Loot Management** and **Games**. Gold Roll opens from Games or with `/ttgr`. Start a wager in party or raid chat, follow sign-ups and rolls live, and share leaderboard records with a score code. [Raid Games](Raid-Games)
- **Loot Council** shows gear, notes, votes, and rolls. Request a roll from an individual or group by response. Session eligibility uses the roster at the start of each round. Pending trades can be cleared by row or all at once. [Loot Council and Trading](Loot-Council-and-Trading)
- **Guild → Members** keeps character and rank names readable, adapts profession displays to the window, and indicates when an offline character has a linked character online. Character claims and submissions have dedicated Officer Hub queues. [Guild and Professions](Guild-and-Professions) · [Social and Officer Hub](Social-and-Officer-Hub)
- **Quests** adds a direct Table View or Tile View switch and collapsible progress groups. **Dungeon Keys** updates its default filters to Scholomance, Stratholme, Dire Maul North/West and UBRS. [Quests and Dungeon Keys](Quests-and-Dungeon-Keys)
- **Settings** arranges tools in two columns and adds an estimate of saved data by category. The sidebar and minimap shortcuts use the updated page names. [Settings](Settings)

## 0.1.0-dev.44.1

- Raid Loot can auto-fill an awarded single item that the game confirms is unbound, including a bind-on-equip item without a raid-loot trade timer.
- Quest detail and Tier 0.5 gear previews are available from Quests. [Quests and Dungeon Keys](Quests-and-Dungeon-Keys)

## 0.1.0-dev.44

- Members gained live search and more room for character names and profession bars.
- **Addon Versions** moved to Settings. Verified guild members can run the check against compatible clients.
- Quests added filterable tiles and a saved **Compact Mode** table view, with the same guild progress counts in both.
- Sidebar icons and collapsible settings sections were updated. Guild sync, recipe browsing, cooldowns and Raid Loot do less repeated work.

## 0.1.0-dev.43

- Members shows primary profession bars and a responsive secondary profession list.
- Raid Loot added copyable settings and delivered loot-history codes. Settings can be reviewed before saving, and history imports skip duplicates.
- The minimap button fits the Titan helmet inside the gold rim and shows press feedback.
