# Raid Games

Open **Raid Tools → Games → Gold Roll** to run a Gold Roll or see its leaderboards. **WoW Trivia** is also available from Games. Gold Roll hosting is available within the supported pilot guild.

Games start locked in a raid. The raid leader or a guild member with **Officer Hub access** can choose **Unlock Games** on the Games page and **Lock Games** to lock the tiles again. To hide the Games view, change **Settings → Modules → Raid Games** and reload the UI. [Settings](Settings)

## Start or join a Gold Roll

1. Select **New Gold Roll** or type `/ttgr` or `/titangr` in WoW chat.
2. Choose your current **Party** or **Raid** and enter a wager in whole gold. The setup starts at **200g**, a **90-second** sign-up window, and a **20-second** roll reminder. You can change all three. Select **Start** when your group is ready.
3. In the announced chat channel, type `1` to join or `-1` to withdraw before sign-ups close. The host can follow the joined list in the addon. At least two players must join. Group members can participate through chat even without the addon.
4. At the end of sign-ups, roll the announced amount. In a 200g round, type `/roll 200` in WoW chat or click **Roll** when eligible. The dashboard highlights your character, sorts current rolls highest first, and shows who’s still waiting. If your roll doesn’t register, the button becomes available again.

For a 200g round with default sign-ups, the party or raid sees these messages.

> A TitanTools Gold Roll is starting! Wager: 200g. You have 90 seconds to type 1 to join or -1 to exit.
>
> Time's up! Everyone type /roll 200 now!

The dashboard counts down to the reminder. If anyone is still waiting when that countdown ends, the host announces **These players still need to roll:** followed by their names.

During sign-ups, TitanTools sends a halfway warning and a final 10-second warning when the join window allows. After at least two players join, the host or an officer can choose **Skip Timer and Start Rolling**. The group receives the updated roll instruction in chat.

## Result and tiebreakers

The highest roller wins the difference between the highest and lowest original rolls. The lowest roller owes that gold to the winner. If the high and low rolls are 173 and 58, the payout is **115g**.

Players tied for highest reroll to find the winner. If more than one player remains tied for lowest, those players reroll to find who owes the gold. Follow the new chat instructions when a tie is announced. The prize stays at the original difference. For a 1g wager, ties use `/roll 100` to break the tie.

A round can end without a payout if fewer than two players join or a participant leaves during rolling.

The group sees **Congratulations to [winner]! [loser] owes you [amount] gold.** Players handle the gold trade themselves.

The host can use **Cancel Session**. A player with **Officer Hub access** can use **Cancel all Gold Rolls in progress** for their current group. The party or raid sees **An Officer has overridden the Gold Roll session and cancelled it.** [Social and Officer Hub](Social-and-Officer-Hub)

## Leaderboards and score codes

Open **Leaderboards** from Gold Roll to see **Most Gold Won** and **Most Gold Lost**. These boards total completed results stored by your copy of TitanTools. They track the announced result, independently of the manual gold trade.

Choose **Export Scores** to copy a versioned code containing saved game results. To merge a code from another player, open **Import Scores**, paste it, and select **Import Scores**. TitanTools reports records added and already saved. Gold Roll is the game currently contributing scores. [Commands](Commands)

The official Guild Master can open **Officer Hub → Games → Reset Games Leaderboards** and select **Confirm Leaderboard Reset**. This clears all saved game results as guild clients receive the reset. Share freshly exported codes after a reset. [Social and Officer Hub](Social-and-Officer-Hub)
