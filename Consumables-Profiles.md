This page is for officers with **Configure Consumables**. It covers **Raids > Consumables**, where you set what raiders should use and bring. Raiders see the result on [[Readiness]].

## How it works

- A **profile** is a set of consumables for some raiders: a class, a role, a talent tree, or everyone.
- A profile is made of **slots**. A slot is one need, such as Flask or Food, and any one of its **accepted items** fills it. Put every flask you'd accept in the Flask slot and a raider needs just one of them.
- Each raider gets the one profile that fits them most closely (talent tree first, then class, then role), **plus** the slots of every profile with no class or role, which is for everyone.

## The quick start

Click **Add Raid Template**. It creates four profiles with the usual raid consumables: **Raid: Everyone**, **Raid: Tank**, **Raid: Healer** and **Raid: Damage**. Edit or delete them to suit the guild.

## Building a profile

1. Click **New Profile** and name it.
2. Under **For**, choose who it's for: classes, roles, and optionally a talent tree. A tree needs exactly one class picked first, and it appears once a raider of that class has reported. Leave everything unset for a profile that applies to everyone.
3. Click **Add Slot**, or drop an item from your bags on the row of boxes to start one.

For each slot:

| Field | What it sets |
|---|---|
| **Type** | Flask, Elixir, Food, Weapon Buff, Potion, Scroll or Other. This decides the slot's column in the readiness table. |
| **What Counts** | **Buff Active** (the buff must be on the raider), **Carried** (enough in their bags), or **Buff and Carried** |
| **Carry at Least** | How many to bring, for the two Carried choices |
| **Expiring Under (Minutes)** | A buff with less time left than this shows as Expiring |
| **Required** | Only required slots lower the readiness score. The others are recommended. |

**Move Up** and **Move Down** set the slots' order, and **Remove Slot** deletes one.

## Accepted items

Add an item to the selected slot in any of three ways:

- type its name, its ID, or shift-click a link into the box;
- drop it from your bags onto one of the item boxes;
- click **From My Bags** and tick the consumables you're carrying.

### Linking an item to its buff

A slot that counts a buff has to know which buff each item gives. Iron Ledger guesses it from the item's use spell, and the link is shared by every profile in the guild, so it's done once.

Food and a few other items guess wrong and show **no buff link**. To fix one, click the item:

- **Link to Its Use Spell** if that is the buff; or
- use the item yourself, click it again, and pick the buff under **Capture from My Buffs**.

**Clear Buff Link** removes a wrong link. An item with no buff link can still be counted as carried.

## Checking your work

- **Test on Me** checks the selected profile against your own character and shows each slot's result.
- **Who Gets This** lists the members the profile matches.

## Giving someone a profile by hand

On [[Readiness]], right-click a raider and choose a profile to assign it to them, whatever their class or role. **Automatic** in the same menu puts them back on matching.

## Sharing profiles

**Export** gives a text you can copy, and **Import** takes one. **Duplicate** copies a profile to start a variation.

## Roles

A raider's role for matching comes from their signup for the raid, or their main role on the team. The Buff Check also uses the role set in the raid group itself.
