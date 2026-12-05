Two ways to try Iron Ledger without touching the guild's real data.

## Practice loot council

`/il lctest`, or **Try Test Mode** on the Loot Council page, runs a whole loot council session by yourself, with simulated raiders and council members. It uses the items you're wearing, so put some gear on first. A test session always includes a ring and a trinket, so you can see how the council is shown both of the items you wear in those slots.

You see both sides: the response window a raider gets, and the council window with its candidate table, votes, escalation and awards. Nothing is recorded.

## The sandbox

The sandbox is a private practice copy of the guild. Officers can set up teams, schedule raids, try permissions and run the 50/50 in it, and nobody outside it sees anything.

1. Everyone testing types `/il sandbox <character>`, using the **same** character name: the full name, first name and surname, in any case. That guild member acts as Guild Master in the sandbox.
2. That character enables Iron Ledger in the sandbox, as in [[Getting Started|Getting-Started]].
3. Testers now share the sandbox's data with each other only.

`/il sandbox rank <rank>` shows the addon as another rank would see it, to check your permissions. `/il sandbox rank` on its own goes back to your own rank.

`/il sandbox off`, then `/reload`, returns to the real guild.

### Made-up members

To try the screens with a full guild, or for screenshots, the sandbox can add made-up members:

- `/il sandbox fake 25` adds 25 members with made-up names, a mix of your faction's classes, ranks below Guild Master, and some online. They show everywhere real members do: the roster, team pickers, the roster builder and Activity. Add them to teams with **Pick Members...**.
- `/il sandbox fake fill` signs every made-up member up for the next open raid, with a mix of statuses and roles that fit their class, gives each a wishlist for that raid, and puts up two Looking for Group posts.
- `/il sandbox fake clear` removes them. Leaving the sandbox removes them too.

They exist only on your client. Other testers in the same sandbox don't see them or their signups.

**In the sandbox:**
- Nothing is posted to guild chat. Reminders and announcements are shown to you only, marked as sandbox.
- Public notes aren't changed.
- The real guild's data is left alone.
