![Calendar](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Calendar.png)

The Calendar tab shows the whole month: your guild's events, plus the holidays from the game's own calendar.

## Guild events

- Each day lists its events with their start time and event code ("9pm BD").
- The color shows your answer: **Going**, **Tentative**, **Bench**, **Declined** or **Not Signed Up** (the legend is at the top right).
- Click an event to open its page. Hover it for a quick summary.
- If a day has more events than fit, the last line says "+N more".
- The day number is in the bottom-right corner. Today says **Today**.
- **Officers:** hovering an empty part of a day lights it up in gold; click to add a one-time event on that day.

## Game holidays

EverCalendar reads the holidays from the game's calendar and shows them with the game's own art:

- **A painting** on the first and last day of a holiday, like the Winter Veil tree or the Darkmoon Faire tent. When the day has no guild events, a label says "Winter Veil Begins" or "Darkmoon Faire Ends".
- **A banner** along the top of the days in between, like the Winter Veil lights or the Darkmoon Faire bunting.
- **Small icons in the bottom-left corner** for the weekly holidays:
  - the **Stranglethorn Fishing Extravaganza** every Sunday
  - **Battleground Call to Arms** on the day each battleground's week begins (Warsong Gulch, Arathi Basin or Darkspear Islands)

**Hover a day** to see everything on it: each holiday's name, when it starts and ends, **where** it is (the Darkmoon Faire alternates between Thunder Bluff and Elwynn Forest), and the game's description.

A few notes:

- Holidays show even if you've switched them off in the game calendar's own filters.
- They work without a guild and in demo mode.
- EverCalendar can't read the game calendar during combat or while the game's calendar window is open. Holidays fill in the next time the Calendar tab redraws.
- Raid resets and raid lockouts have their own filters, but they aren't drawn yet. That's coming.

## Filters

Click **Filters** (next to Today) to choose what the calendar shows. It has the same options as the game's calendar, plus your guild's events:

- Guild Events
- Holidays
- Darkmoon Faire
- Active Raid Lockouts
- Raid Resets
- Weekly Holidays
- Battleground Call to Arms

Tick as many as you like. The button reads "Filters (5/7)" when some are hidden. Your choice is saved.

## Holiday art settings

If the art is too busy for you:

- `/evc holidays art off` turns the paintings and banners off (icons and the day hover stay). `/evc holidays art on` brings them back.
- `/evc holidays art 40` makes the paintings fainter (10 to 100).
