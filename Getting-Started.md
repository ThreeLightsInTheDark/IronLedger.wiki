Setting Iron Ledger up for a guild takes a few minutes, and most of it is done once by the Guild Master.

## 1. Everyone installs it

Every member who wants to sign up, keep a wishlist or answer for loot needs the addon. Members without it still show in the roster, but they can't sign up or respond.

## 2. The Guild Master enables it

1. The Guild Master types `/il`.
2. The window says Iron Ledger isn't enabled for the guild yet. Click **Enable Iron Ledger for This Guild**.

Members' addons start sharing data as soon as they receive the Guild Master's settings. Until then they show a note saying they're waiting.

> The Guild Master's rank always has every permission, so the Guild Master can't lock themselves out.

## 3. Give out permissions

Open **Admin > Permissions**. For each guild rank, tick what it may do:

| Permission | Lets the rank |
|---|---|
| Admin: Settings and Permissions | Change guild settings and these permissions |
| Create and Edit Raid Events | Schedule raids for any team |
| Edit Raid Teams | Create teams and choose their leaders |
| Build Raid Rosters (Confirm, Bench) | Confirm, bench and seat players on any raid |
| Confirm Alt Links | Confirm or remove alt links |
| Run Loot Council Sessions (Master Looter) | Host loot council sessions |
| Assign Council Seats and Roles | Set council seats, substitutes and loot council settings |
| Edit Loot Records, Answer Appeals | Fix loot records, answer questions about awards, see the council audit |
| Record Attendance | Have their addon record attendance |
| Configure Consumables | Build the consumables profiles raiders are checked against |
| Run the 50/50 | Open, close and draw 50/50 rounds |
| Moderate Crafting Orders | Cancel anyone's crafting order |
| Update the Bank Ledger | Record the guild bank's contents |
| See Recruitment and Trial Notes | See the Recruitment page |
| Post Announcements and Polls | Post on the Board |

A rank can also be marked **This Rank Is a Trial Rank**, which puts a Trial badge next to its members, or **This Rank Is for Alts**, which makes its members count as alts in the loot council.

Then give the **personal roles**, which belong to one character rather than a rank. Click a role and pick the character:

- **Addon Admin:** has every permission the Guild Master has in the addon, whatever the character's rank.
- **Final Authority** and **Deputy Final Authority:** decide loot when the council is deadlocked.
- **50/50 Runner:** the character members mail gold to for the raffle.
- **Bank Character:** characters that hold guild goods. Their bags and gold go into the bank ledger when they log in.

See [[Admin]] for the details.

## 4. Create raid teams

Open **Raids > Teams** and click **New Team**. Give it a name and raid size, then add members, set the Raid Leader, Assistants and Master Looter, and fill the council seats. See [[Raid Teams|Raid-Teams]].

## 5. Check the guild settings

Open `/il options` and look through **Guild Settings** (the **Guild Settings** button on Admin > Permissions opens it): when signups close, how long raiders have to answer for loot, how many votes win, the 50/50 ticket price and so on. The defaults are sensible, and every setting is listed on the [[Admin]] page.

Set **Start of the current raid tier** under Guild Settings > General when a new tier starts. Loot this tier and attendance percentages count from that date.

## 6. Set the raid's consumables

Open **Raids > Consumables** and click **Add Raid Template** for a starting set of profiles (Tank, Healer, Damage and Everyone), then adjust them. Raiders see what to bring on their Readiness page. See [[Consumables Profiles|Consumables-Profiles]].

## 7. Schedule the first raid

Open **Raids > Schedule**, click **New Event** (or a day on the calendar), and fill in the raid. Members see it on their Home page and can sign up. See [[Schedule and Signups|Schedule-and-Signups]].

## Try it first

You can try everything privately before the guild sees it: `/il sandbox <character>` starts a practice copy of the guild, and `/il lctest` runs a practice loot council by yourself. See [[Practice and Testing|Practice-and-Testing]].
