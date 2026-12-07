Not everyone in your guild will install an addon. EverCalendar works with the game's own **guild calendar** so they don't have to.

- **EverCalendar** keeps the real roster: roles, preference order, the bench, leader moves and notes.
- **The game calendar** is for guildmates without the addon. They see your events in the normal calendar and sign up there, and their answers show up in EverCalendar's roster.

## Game rules to know

These come from the game itself:

- Addons can only **change** the game calendar straight from a click, and only **one new event per click**.
- Putting events on the game calendar needs a guild rank with **calendar permission** in the game's guild settings (and officer or Raid Leader rank in EverCalendar).
- Game calendar signups have **no roles**. EverCalendar uses the player's last roles from the addon, or their class if it only has one role; otherwise they get a "?". An officer picks their role by right-clicking them and choosing **Move to Healers** (or DPS, Tanks).
- The game signs up only **the character you're logged in on**.
- **Only the officer who put an event on the game calendar can change it there.** The Guild Master can remove someone else's event, but not change it. Other officers can do neither.
- Keep the game's calendar window **closed** while EverCalendar reads or writes. If it's open, EverCalendar waits and asks you to click again.

## Putting events on the game calendar

**Publish (Upcoming tab, top right):** lists every event in the **next 14 days** that isn't on the game calendar yet, soonest first. Each click publishes the next one: "Publish BG Mon Dec 14 (3 left)". The title ("Barrow Deeps (BD)"), time and notes are filled in for you.

**Post to Calendar (on an event's page):** puts **just that event** on the game calendar, so you don't have to publish the ones before it. Works for events this month or next.

## The event page button

| Button | Means | Click does |
|---|---|---|
| **Post to Calendar** | Not on the game calendar yet | Puts this event there |
| **Update Roster** | On it, but the game calendar doesn't match the roster yet | Marks the raid as **Confirmed** and the bench as **Standby** there |
| **Roster Posted** (dimmed) | The game calendar matches the roster | Pushes it again if you want |

**Update Roster** lets guildmates without the addon see in the game calendar whether they're in. Click it again whenever the roster changes. People who answered Tentative or Declined in the game calendar are left as they are.

Hover the button to see how many changes are left, and who in the roster **isn't on the game event** (next section). Those people don't stop it from reaching Roster Posted, because the button can't add them.

## Why someone can be in the roster but not on the game event

When you answer in EverCalendar, your answer is also written to the game event, **but only if the game event already exists at that moment**.

Example:
1. Monday: Brenna clicks Accept in EverCalendar. The raid isn't on the game calendar yet.
2. Tuesday: an officer posts the raid to the game calendar.
3. Brenna is in EverCalendar's roster, but not on the game event.

**The fix:** Brenna clicks her answer once more after the raid is posted. EverCalendar helps: her answer button **pulses gold** and her status says "not on the game calendar yet". The same pulse shows if the game calendar has a different answer than EverCalendar. Officers who post an event also get it once, because the game adds them to their own event without an answer.

## Changing an event's time

Change the time in EverCalendar, not in the game calendar: if only one side changes, the two no longer match and the game calendar signups drop out of the roster.

- **If you put the event on the game calendar,** EverCalendar moves the game event to the new time too. Everyone who signed up there stays signed up.
- **If someone else put it there,** EverCalendar can't move it (the game only lets the person who posted it). The Guild Master's save removes it from the game calendar so it can be posted again; anyone else is told who posted it, so they can move it in the game calendar or ask the Guild Master.
- **Edit Event** shows what will happen before you save: a green line when it can move the game event, an orange one when it can't.
- **Officer → Event Schedule:** a time change on the same day (or a new date for a one-time event) works the same way. Changing a weekly event's **day of the week** removes its nights from the game calendar after a second click on Save; post them again.

## Cancelling, moving, restoring and deleting

| You do | EverCalendar | Game calendar |
|---|---|---|
| **Cancel Event** | Night cancelled; **all signups kept**, including people who signed up only in the game calendar | Event removed |
| **Edit Event** to a new date / time | Night moved; all signups kept | **Moved too, signups kept**, if you posted it. Otherwise removed (post it again) or left for whoever posted it |
| **Restore Event** | Night back with **all** its signups | **Not** put back; post it again |
| **Delete Event** (one-time only) | Gone, with its signups | Gone |

After a restore, or a move that removed the game event, the new game event starts empty:

- Guildmates **with** the addon get the gold pulse and fix it with one click.
- Guildmates who had signed up **only in the game calendar** keep their place in EverCalendar's roster, but need to **sign up in the game calendar again**. The Post to Calendar / Update Roster hover lists them in gold, so you know who to remind.

## Good to know

- Anything on the game calendar can be seen any time, even when nobody with the addon is online: it lives on Blizzard's servers.
- EverCalendar checks the game calendar every 5 minutes, and every 30 seconds while its window is open.
- `/evc calstatus` shows how the open event matches the game calendar, including whether you can move it there (useful when reporting a bug).
