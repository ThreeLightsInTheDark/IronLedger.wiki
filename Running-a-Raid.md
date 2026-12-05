This page is for raid leaders, their assistants and officers with **Build Raid Rosters**.

## Building the roster

Open a raid on the Schedule and click **Open Raid: Roster and Groups**.

### The Roster tab

Players are sorted into columns: **Signups**, **Confirmed**, **Standby** and **Bench**, with mains above alts.

- **Drag** a player from one column to another to set their status.
- **Right-click** a player for the status menu, including **Clear Officer Status**.
- A player with no role yet has to be dropped onto **Tank**, **Healer** or **Damage** first.
- **Swaps** show as "Swap?". Right-click the player for **Approve Swap** or **Decline Swap**.

The counts at the top show who's going by role against what the raid wants, **Going by Class**, and how many swaps are waiting.

**History:** hover a player to see their last changes with dates and times: their own signups, changes of role or character, and withdrawals, plus the leaders' confirms, benches, cleared statuses and swap decisions, each with who made it. Raid group moves aren't listed. Each side keeps its last 10 changes, and the history goes when the raid's records expire.

### The Groups tab

Drag confirmed players from **Not Seated** into **Group 1** to **Group 8**. Dropping onto a full group swaps with the player you drop on.

### Getting everyone in

1. **Invite Roster** invites every confirmed player who is online and turns the party into a raid. If nobody is confirmed yet, it invites everyone signed up or late who isn't benched.
2. **Arrange Raid Groups** moves everyone in the raid into the groups you planned. It works out of combat, and only for the raid leader or an assistant.

**Post Reminder to Guild** posts a signup reminder in guild chat, naming who hasn't answered. Iron Ledger never posts to chat on its own; it's always your click.

## Attendance

Attendance is recorded on its own during a scheduled raid. One addon records it: the raid leader's if they have **Record Attendance**, otherwise one other member with it.

- A snapshot is taken at the start, every 30 minutes and at the end.
- Each player is recorded as on time, late or left early.
- Players on bench or standby who are online in the guild count as attended.

**Raids > Attendance** shows each main's attendance this tier: raids, late, left early, **Absences** (marked Absent ahead of time) and **No-Shows**, and their last raid. Filter by team.

Attendance counts from the tier start set in Guild Settings > General. The snapshot interval and bench credit are under Guild Settings > Attendance.

## Readiness and the Buff Check

**Raids > Readiness** shows whether the raid is ready. [[Readiness]] explains what each raider sees; this is the leader's side. What raiders are asked to bring is set by officers under [[Consumables Profiles|Consumables-Profiles]].

The buttons below are for the group's leader and assistants, and for raid team leaders.

### Before the pull

1. **Buff Check** reads everyone in the group, out of combat. It covers members without the addon, since it reads their buffs directly.
2. **Post Missing to Raid** posts who lacks what to raid chat: missing buffs from the Raid Buffs tab, missing consumables from the Gear and Consumables tab. Hover it to see what will be posted.
3. **Ask the Raid to Report** asks every raider's addon to check itself and report. A ready check does the same.

The **Ready Check** quick button does the ready check and the Buff Check in one click. See [[Quick Buttons|Quick-Buttons]].

### The Gear and Consumables tab

A row per raider, with a column per kind of consumable (Flask, Elixir, Food and so on), then **Durability**, **Enchants** and **Score**. The line above the table totals each column.

- **Problems Only** hides raiders with nothing missing.
- Hover a raider for their profile, each slot, and which gear slots are and aren't enchanted.
- With **Configure Consumables**, right-click a raider to assign them a profile by hand.

What a raider carries in their bags can only come from their own addon. A raider without the addon shows their buffs only, after a Buff Check.

### The Raid Buffs tab

One column per class buff: Fortitude, Mark of the Wild, Intellect, Spirit, Shadow Protection, Thorns and Blessings.

- A buff is expected only when a class that casts it is in the group.
- Intellect, Spirit and Blessing of Wisdom are skipped for warriors and rogues.
- Thorns is expected on tanks only. A raider is a tank if the raid group has them as Tank or Main Tank, or failing that from their signup or team role.
- Blessings are counted against the number of paladins, up to three.
- Spirit and Shadow Protection are expected only once someone in the raid has them.

Buffs can't be read in combat or during a boss fight.

Readiness can also be shown in the loot council table (Guild Settings > Loot Council).

## Boss assignments

**Raids > Assignments** holds tank, healer and other assignments per team and boss.

1. Choose the team and click **New Boss**.
2. Write the assignments. Placeholders are filled from the team's roles when posted:
   - `{mt}` `{ot}` `{healer}` `{dps}`: everyone in that role
   - `{tank}`: main tanks, then off tanks
   - `{mt1}` `{healer2}` and so on: one player in that role
   - `{leader}` `{assist}`: the team's Raid Leader and Assistants
3. Hover **Post to Raid** to see the text with the names filled in, and click it to send it to raid chat.

In a group, only team members who are actually there are used.

## Attunements

**Raids > Attunements** shows who is attuned to each raid. Every character reports its own attunements when it logs in with the addon, so characters that haven't logged in since show "not reported". Tick **Mains Only** to hide alts.
