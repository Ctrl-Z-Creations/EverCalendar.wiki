## Three looks

- **Tavern** (the default): a warm tavern wall with your guild's banner, colors and emblem, plus a few props around the edges. Characters without a guild get their faction's banner and colors.
- **Simple:** the same banner and tavern wall in a simple window, with no props or animations.
- **Classic:** a clean Blizzard-style window.

Pick one in **Settings**, or with `/evc skin tavern`, `simple` or `classic`. Switching needs a `/reload` (Settings has a **Reload Now** button).

![Simple look](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Simple.png)

![Classic look](https://raw.githubusercontent.com/Ctrl-Z-Creations/EverCalendar/main/media/EVC_Classic.png)

## Settings

Open them with the **gear button** in the window, in **Options → AddOns → EverCalendar**, or with `/evc settings`. Both places show the same settings.

- **Minimap button:** show or hide it.
- **Chat messages:** EverCalendar's notices in chat (for example when you're moved in a roster).
- **Clock:** 12-hour or 24-hour.
- **Window size:** 80%, 90% or 100%.
- **Reset to Center:** puts the window back in the middle of the screen.
- **Window look:** Tavern, Simple or Classic.
- **Animations:** the tavern props' animations on or off.

**Server time or your own:** use the clock menu in the top-right corner of the window, or `/evc time server` / `/evc time local`.

**Holiday art** on the Calendar tab: `/evc holidays art off` / `on`. See [[The Calendar Tab]].

## Where your data is stored

```
World of Warcraft\_forever_\WTF\Account\<YOUR ACCOUNT>\SavedVariables\EverCalendar.lua
```

- **Shared only with your guild**, using the game's hidden addon messages. Nothing goes to any website.
- **Each guild has its own calendar.** If you leave a guild, its calendar stays saved and comes back if you rejoin.
- **Cleans up after itself.** Signups and per-night changes are deleted 60 days after the night. One-time events are deleted 60 days after their date, ended weekly events 6 months after their last night. Schedules, presets and rank settings stay until someone deletes them.
- **Updating the addon keeps your data.**
