# Social & PVP and Officer Hub

Open TitanTools with `/tt` or `/titan`, then select **Social & PVP**. The social lists and Officer Hub are available within the supported pilot guild. [Installation](Installation)

## Guild lists and personal alerts

| List | What it does |
| --- | --- |
| **Players & Guilds to Avoid** | Flags listed players or members of listed guilds when you spot them or they join your group. It can also label their incoming whispers. |
| **Trusted Players & Guilds** | Shows people and guilds that members have recommended for future runs. |
| **Kill on Sight** | Flags listed players or members of listed guilds when you spot them. |

In **Social** or **PvP**, select **View List** to see entries, reasons and the recorded submitter, approver and publisher. Search the list, use **Filter** to choose **Player** or **Guild**, or click a column heading to sort. Names match regardless of capitalisation. **Date added** shows the publication date when recorded. A dash marks an unknown date.

When an addition is published, online guildmates using a compatible TitanTools build see a helmet notice in chat with the list, player or guild name, reason and submitter. The labels are gold. The notice applies to new additions published while you are online.

The guild shares the lists. TitanTools keeps your alert preferences on your client. Use the row’s cog menu and choose **Mute alerts** to silence an individual Avoid or Kill on Sight entry. Use **List Alert Settings** to set alert timing and size or move the header. The controls on the header change the stack direction, lock its position or hide it. Right-click an alert to dismiss it. Left-click to target the spotted player when WoW allows it.

Avoid starts with chat alerts and whisper labels enabled. Kill on Sight starts with both chat and on-screen alerts enabled. **Alert Sound** selects the sound played with on-screen alerts. Use **Test alert** to preview it.

Popup reasons are on by default for players who haven’t set a preference. Open **Social & PVP → List Alert Settings** and turn off **Show reason on alert popups** to hide the reason on Avoid and Kill on Sight popups.

**Disable warnings in Battlegrounds** is enabled by default for Avoid and KoS. Untick it to allow one warning from that list per match.

Sight alerts use characters WoW exposes through targeting, mouseover and visible nameplates. A guild match needs readable guild information. An Avoid whisper can match the sender’s listed name or guild information TitanTools has observed for that sender.

## Submit or remove an entry

Right-click a player’s unit frame and open **TitanTools** for player and guild submissions. Your faction gets Avoid and Trusted. Opposing players get KoS outside battlegrounds. A guild choice needs a readable guild name.

The Titan helmet beside an opposing player’s target frame also works in battlegrounds. Left-click to choose **Add Player to KoS List** or **Add Guild to KoS List**. TitanTools fills in the name when WoW makes it available. Right-click to move the button, then click the padlock to lock it. Middle-click hides it. Re-enable it under **Social & PVP → PVP**. [Commands](Commands)

To enter a name manually:

1. Select **New Submission** under the appropriate list or inside **View List**.
2. Choose **Player** or **Guild**. Enter the character’s first name and last name if applicable, or the exact guild name. Add a short reason and select **Send for review**.
3. To request a removal, open **View List**, click the cog on the row, then select **Request removal**. Enter the reason and submit it for review.

Additions and removals take effect on the shared list after an officer approves them and an authorised publisher publishes the approved changes. TitanTools queues your submission locally while all authorised publishers are offline and sends it when one comes online. Your client can still show its last verified list. It can also show a guildmate’s newer saved copy as read-only until a publisher verifies it. The read-only copy does not drive alerts.

If your lists are out of date, use **Settings → Performance and Data → Data → Refresh Guild Data**. Manual refresh has a five-minute cooldown.

## Review and publish

Open **Officer Hub → Pending Approvals**. Review the list, subject, reason and submitter, then select **Approve for Submission** or **Reject**. Approval is required for every submission, including the Guild Master’s. TitanTools can queue decisions while all authorised publishers are offline.

Publishers use **Pending Submissions** to **Publish** or **Reject** each approved change separately. The section opens automatically when an approved entry is ready. Feedback clears when you collapse the section or leave the hub. Guild clients receive each published update. An authorised publisher can coordinate the queue while the Guild Master is offline once that publisher has received the current permissions.

**Character Claims and Links**, **Legacy**, and **Pending Submissions** are in the left column. **Legacy** starts collapsed and contains **Profession Export** for ranks with export access. The **Officer Hub** shortcut in the minimap menu appears for the Guild Master and permitted ranks. **Pending Approvals**, **Permission Controls** and **Games** are in the right. Submission reviewers can use **Pending Approvals** and publishers can see **Pending Submissions**. The official Guild Master alone manages **Permission Controls** and can reset all Games leaderboards after confirming in **Games**. Each permission setting includes the selected guild rank and higher ranks. [Raid Games](Raid-Games)

| Setting | What it grants |
| --- | --- |
| **Officer Hub access** | Open the hub, review submissions and character claims, manage the guild’s Gold Roll lock, and skip sign-ups or cancel Gold Rolls in your current group. |
| **Publish access** | Publish approved social-list changes. Select from ranks with Officer Hub access. |
| **Profession export access** | Export profession data for the website. Select from ranks with Officer Hub access. |

Publishing defaults to the official Guild Master.

## Claim and review character links

From **Guild → Members**, use **My Characters → Link this character** on an alt and choose its main, or right-click your alt in the roster from your main and choose **Link**.

1. Start the request from one of the characters.
2. Log in on the other character and select **Confirm link** when the request appears. Across accounts, use **Copy code** on the request and **My Characters → Import claim code** on the other character.
3. Once both characters have confirmed, an authorised officer opens **Officer Hub → Character Claims and Links → Pending Claims** and chooses **Approve link** or **Reject**. The members list shows an approved link with a chain icon. Hover over it to see the main.

In **Character Claims and Links → Linked Characters**, officers can see each main with their linked alts. Select **Unlink** and confirm beside the alt to remove that individual link.

Confirm a link only for characters you control. The two confirmations can arrive on different days. If a claim is waiting, check whether an authorised publisher is online and try **Refresh Guild Data**. An officer needs an online publisher to receive a claim decision. [Guild and Professions](Guild-and-Professions) · [Troubleshooting](Troubleshooting)
