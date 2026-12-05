The **Admin** pages are for officers. You see them if your rank has at least one permission.

## Permissions

**Admin > Permissions**, for the Guild Master and ranks with **Admin: Settings and Permissions**.

### Rank permissions

Pick a rank from the drop-down and tick what it may do. [[Getting Started|Getting-Started]] explains each one. The Guild Master rank and Addon Admins always have every permission.

The **Guild Settings** button at the top right opens the options at the guild's settings.

A rank can also be marked:
- **This Rank Is a Trial Rank:** its members show a Trial badge next to their name, in the loot council too.
- **This Rank Is for Alts:** its members count as alts in the loot council, even without an alt link.

**Ranks are matched by name.** Moving, adding or deleting ranks in game keeps each rank's permissions. Renaming a rank starts it with none. Its old name is listed under **Saved for Ranks That No Longer Exist** until you clear it with **Clear Old Rank**.

Changes take effect for a demoted or promoted member as soon as the guild roster updates.

### Personal roles

Roles belong to one character, on top of their rank. Click a role and pick a character; right-click a holder to remove them.

| Role | What it does |
|---|---|
| Addon Admin | Has every permission the Guild Master has in the addon, whatever the character's rank. Given and removed by the Guild Master, a rank with **Admin: Settings and Permissions**, or another Addon Admin. |
| Final Authority | Decides loot when the council is deadlocked |
| Deputy Final Authority | Decides when the Final Authority is offline or wants the item |
| 50/50 Runner | The character members mail gold to for the 50/50 |
| Bank Character | Its bags and gold go into the bank ledger |

Council seats and each team's Master Looter are set per team, on the [[team page|Raid-Teams]].

## Guild settings

Open `/il options` > **Guild Settings**, or click **Guild Settings** on Admin > Permissions. Settings are shared with every member. Each needs a permission to change, and settings you can't change are grayed out.

What raiders should use and bring isn't a setting: officers build it under **Raids > Consumables**. See [[Consumables Profiles|Consumables-Profiles]].

| Page | Setting | Default |
|---|---|---|
| General | Start of the current raid tier (loot and attendance count from here) | Not set |
| General | Days to keep finished events, orders and posts | 120 |
| Schedule | Signups close this many hours before start | 2 |
| Schedule | Tanks, Healers and Damage wanted in a 10-player raid | 2, 2 and 6 |
| Schedule | Tanks, Healers and Damage wanted in a 20-player raid | 2, 4 and 14 |
| Schedule | Tanks, Healers and Damage wanted in a 40-player raid | 4, 10 and 26 |
| Attendance | Minutes between attendance snapshots | 30 |
| Attendance | Bench and standby online in the guild count as attended | On |
| Loot Council | See [[Running the Loot Council|Running-the-Loot-Council]] | |
| Wishlists | Items per raid on a wishlist (0 = no limit) | 10 |
| 50/50 | See [[Running the 50/50|Running-the-50-50]] | |
| Alts | Confirm same-account alt claims automatically | Off |
| Guild | Days without logging in before a member counts as inactive | 21 |
| Sync | Seconds between sync checks | 300 |

## Export

**Admin > Export** copies data out for spreadsheets or a Discord bot. Choose what to export (roster, signups, attendance, loot, 50/50 and bank) and the format, CSV or JSON. Click in the box, press Ctrl+A, then Ctrl+C.

## Debug

**Admin > Debug** helps when something isn't syncing:

- **Addon Users Online:** who has the addon, their version, and when their addon was last heard from.
- **In-Game Checks:** tests of things the addon relies on, such as master loot, trading, mail, `/roll`, reading buffs and bags, and **drops** (run it inside a dungeon or raid after a boss kill to see what drop recording saw). Click a check to run it; most need you somewhere specific, like at a mailbox or with a boss corpse open.
- **Log:** the addon's recent messages.
- **Self-Test:** asks online members' addons to answer, to check yours can reach them.
- **Toggle Message Log:** logs every addon message, for tracking down a problem.

A warning about a "forged record" means a member's addon received data claiming to be from someone who didn't send it. The details are in the log.
