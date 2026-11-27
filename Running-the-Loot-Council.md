This page is for the **Master Looter**, the **council members** and the **Final Authority**. For the raider's side, see [[Loot Council|Loot-Council]].

## Before the raid

- **Master Looter:** the team's [[Master Looter|Raid-Teams]] hosts its sessions. Officers whose rank has **Run Loot Council Sessions** ([[Admin]] > Permissions) can host for any team. Neither needs a council seat.
- **Council seats:** each team's officer seats, raider rep seats and substitutes, set on the [[team page|Raid-Teams]].
- **Final Authority** and **Deputy Final Authority:** personal roles in [[Admin]] > Permissions.
- **Rules:** Guild Settings > Loot Council (see the table at the end).

Use master loot in the raid. Try a practice run first with `/il lctest`; see [[Practice and Testing|Practice-and-Testing]].

## Starting a session (Master Looter)

1. Open the boss's corpse.
2. Iron Ledger offers the items at or above the council's quality (Rare by default): click **Start Council**.

The prompt also asks which team the session is for: the current raid's team by default, and only teams you may host for. Raiders get the response window. Two copies of the same item are two separate decisions.

Only raid members present at the kill can be chosen, since those are the players the game lets the item go to.

**Drops are recorded either way.** Every boss kill's drops are recorded by the addons in the group, including items that don't go to the council and kills with no session. This builds each raid's **Known Drops** on the [[Wishlists]] page. See [[Wishlists]] for how.

`/il council` opens the council window at any time. The session's items are on the left, with each one's state: **Responses Open**, **Voting**, **Decided - Award It**, **Awarded**, **With the Final Authority**, **Held** or **Nobody Wanted It**.

## Stepping aside

A council member who answers anything but **Pass** for an item steps aside for that item. The substitute who has gone longest without serving takes the seat, for that item only. A council member who answers late steps aside at that moment, and any vote they already cast is dropped.

By default substitutes can vote from outside the raid if they're online. Guild Settings > Loot Council can require them to be in the raid.

## Voting (council members)

Select an item to see the candidate table. Only the item's seated voters, the Master Looter and the Final Authority receive it.

- **Click a candidate** to vote for them. Click another to change your vote; votes can change until the round closes.
- The header shows how many have voted and how many votes win.
- "You are recused for this item" means you stepped aside on it.

## Closing a round (Master Looter)

**Close Round** counts the votes.

- A candidate with enough votes (3 by default) wins, and the item shows **Decided - Award It**.
- With no winner, a new round starts. Earlier rounds are kept in the record.
- After 2 rounds without a winner, **Escalate** appears. It only appears when nobody has enough votes, so a valid majority can't be overridden.

## Escalation (Final Authority)

**Escalate** asks the Master Looter why the council is stuck, and sends that explanation, the candidates and the vote history to the Final Authority. If the Final Authority is offline or wants the item, it goes to the deputy.

The Final Authority picks the winner and gives a reason. They can do this from anywhere, as long as they're online.

**Nobody available?** If neither the Final Authority nor the deputy can decide, the item is **Held**. The Master Looter can retry escalation or use **Roll Fallback**, a `/roll` among the top candidates. Held items stay safe within the 2-hour trade window.

## Awarding (Master Looter)

When an item is decided, click **Award...** and pick a reason: **Largest Upgrade**, **Best in Slot**, **Progression Need**, **Fewer Recent Awards**, **Attendance and Reliability**, **Only Interested Candidate**, **Final Authority Decision**, or **Other Reason...** to type one.

Then:

- **Loot window still open:** the item goes straight to the winner.
- **Otherwise:** take the item into your bags. It's listed as waiting to be traded, with the time left in the 2-hour window. Open a trade with the winner and click **Put <item> in the trade**.

If the winner turns it down, **Winner Declined** reopens the item without them.

**End Session** finishes the session when every item is done.

## If something goes wrong

- **A `/reload` or disconnect:** the session is saved as it goes and picks up where it left off.
- **The Master Looter leaves:** anyone else in the raid who may host for the team (an officer with **Run Loot Council Sessions**, or the team's Master Looter) sees **Take Over the Session** and carries on.
- **Boss fights:** the session pauses while the game blocks addon messages, and resumes afterwards.
- **Too few voters:** by default the item is held and escalated. See the setting below.

## Loot council settings

Under Guild Settings > Loot Council, for officers with **Assign Council Seats and Roles**:

| Setting | Default |
|---|---|
| Seconds raiders have to respond | 60 |
| Votes needed to win | 3 |
| Vote rounds before escalation is possible | 2 |
| Lowest item quality that goes to council | Rare |
| Substitutes must be in the raid | Off |
| Accept late responses during voting | On |
| When fewer voters than needed are available | Hold the Item and Escalate (or Majority of Those Voting Wins, or Roll Among Top Candidates) |
| Who can see individual votes afterwards | Council Members and Officers (or Whole Guild, or Nobody (Not Recorded)) |
| Raider reps per team each week | 2 |
| Show readiness in the loot council table | Off |
