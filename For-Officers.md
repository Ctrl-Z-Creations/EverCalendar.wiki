![Event Schedule](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Event_Schedule.png)

Everything officers need is on the **Officer** tab (Event Schedule, Event Presets, Ranks, Edit Log) and on each event's page.

## First: set up ranks (Guild Master)

![Ranks](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Ranks.png)

EverCalendar has its **own** officer setting. It doesn't use the game's "officer" flag.

- Until the Guild Master sets it, the top two guild ranks count as officers.
- **Officer → Ranks** (Guild Master only): tick which ranks are officers.
- Add a **Raid Leader** rank: they can run the schedule and nights without full officer rights.
- If someone says they can't see the Officer tab, check this page first.

| Who | Can do |
|---|---|
| **Guild Master** | Everything, including Ranks |
| **Officers** | Schedules, presets, every night's roster, cancel / restore, publish |
| **Raid Leader ranks** | Schedules and nights, publish; not presets or ranks |
| **A night's named leader** (any member) | That night's roster, slots, invites, length, notes, location, others' signups. Not: change the leader, cancel, or move the date / time |
| **Members** | Answer for themselves |

Every change is checked against these ranks on every guildmate's client.

## Weekly events

**Officer → Event Schedule → New Weekly Event.** Set it up once ("Barrow Deeps, Mondays at 8:00") and every week's night appears on its own.

- **Type** first (Raid, Dungeon, PvP, Social), then the **Event** preset.
- **Day, start time and length.** Times are **server time**; the form shows your own time next to it ("= 8:00 PM your time") so you can check.
- **Starts:** the first night it runs (can be in the future). Nights before it don't appear.
- **Show ahead:** how far ahead the nights are shown.
- **Leader** (optional): a member who manages every night of it.
- **Location / Dungeon** for social, world PvP and dungeon nights, and **Notes**.

**End Event** when the guild moves on: no more nights after it, and past nights keep their signups and history. **Resume Event** starts it again. **Delete** removes the weekly event and its past nights too.

## One-time events

**New One-Time Event** (or, on the Calendar tab, click an empty part of a day). For anything that isn't weekly. Save it as a **Draft** to prepare it quietly, then make it visible when you're ready.

## Event presets

![Event Presets](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Event_Presets.png)

**Officer → Event Presets.** Ready-made presets for common raids (Barrow Deeps 10, Hyjal Summit 20, Onyxia's Lair 40 and more), dungeons, battlegrounds and social events, each with role slots. Edit them or make your own.

- **Raid:** role slots and a bench. Size 10 / 20 / 40, or 0 / 0 / 0 role slots for "no preset counts".
- **Dungeon:** signups split into groups of 5 automatically, up to a maximum number of groups.
- **PvP:** battleground presets with team sizes, World PvP with no limit, and a Battlegrounds preset for queue nights.
- **Social:** Guild Meeting, Fishing Event, Roleplay Event or anything else, with or without role tracking. A social night can have its own name ("Guild Photo Day").

## The roster

![Dungeon groups](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Dungeon.png)

- **It fills itself:** signups are placed by role preference and signup order; the rest go to the bench.
- **Right-click a name** to move them: into the raid in a given role, to the bench, to a dungeon group, or back to automatic. Hand-placed players are marked with **\***.
- **Players with a "?"** signed up on the game calendar, which doesn't say what role they play. Right-click them and choose **Move to Healers** (or DPS, Tanks): that picks their role, and the "?" goes away.
- **+ / –** on a role column changes that night's slots. **Reset Slots** puts them back to the preset.
- **Invite Roster** invites everyone in the raid slots (not the bench), skips people who are offline, and invites their alt if they're on one. **Invite to Group** in the right-click menu invites one person.
- Dungeon groups open by headcount (one group per 5 Accepts). Leaders can move people into any group up to the preset's maximum.

## Changing one night

On the event page:

- **Edit Event:** move this night to another date or time, or change its length or location, without touching the weekly schedule. **Use Weekly Time and Place** puts it back. Times are server time, with your own time shown underneath. If the night is on the game calendar, the window says what saving will do there (see [[The Game Calendar]]).
- **Leader:** pick a leader for just this night (anyone in the guild).
- **Notes → Edit:** this night's notes.
- **Cancel Event:** for a holiday or a night off. Signups are kept, and **Restore Event** brings the night back. Cancelled nights more than a week away drop off the Upcoming list but stay on the Calendar tab marked "(off)".
- **Delete Event** (one-time events only): removes it and its signups for good. Click twice to confirm. Weekly nights can't be deleted, only cancelled.
- **Post to Calendar / Update Roster:** see [[The Game Calendar]].

## Edit Log

![Edit Log](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Edit_Log.png)

**Officer → Edit Log:** the last 200 changes, with who made them and when.

## How sync works

- Every change syncs on its own to guildmates who have the addon: events, signups, roster moves, cancels, notes.
- Everyone keeps a full copy and passes along anything new, so it doesn't depend on one officer being online.
- If you were offline, the next guildmate with the addon you're online with fills you in. `/evc sync` asks right away.
- Changes you make while nobody else is on go out the next time someone with the addon is online with you.
- Each guild has its own calendar. Alts in different guilds see their own guild's calendar.
