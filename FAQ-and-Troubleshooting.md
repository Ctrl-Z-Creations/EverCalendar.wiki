### I'm an officer in the guild but I don't see the Officer tab.
EverCalendar has its **own** officer setting; it doesn't use the game's "officer" flag. Until the Guild Master sets it, only the top two guild ranks count as officers. The Guild Master can tick your rank under **Officer → Ranks**. See [[For Officers]].

### My answer button is pulsing gold.
Your answer isn't on the game's guild calendar yet, usually because you signed up before the event was put there. Click your answer once more. See [[The Game Calendar]].

### Someone signed up in the game calendar, but they show a "?" for their role.
The game calendar doesn't store roles. EverCalendar uses their last roles from the addon, or their class if it only has one role. Otherwise an officer right-clicks their name and chooses **Move to Healers** (or DPS, Tanks). That picks their role, and the "?" goes away.

### The Publish button says there's nothing to publish, but a later event isn't on the game calendar.
Publish only covers the **next 14 days**. Open the event and use **Post to Calendar** on its page (works for events this month or next).

### "Close the game's calendar window first."
EverCalendar can't read or change the game calendar while its window is open. Close it and click again.

### Publishing doesn't work.
Your guild rank needs **calendar permission** in the game's guild settings, and you need to be an officer or Raid Leader rank in EverCalendar.

### I cancelled and restored a night. Why isn't it on the game calendar?
Restoring brings the night back in EverCalendar only. Post it again with **Post to Calendar** or **Publish**. Everyone's EverCalendar signups are still there. People who had signed up only in the game calendar need to sign up there again.

### I changed an event's time. What happens on the game calendar?
If you're the one who put it there, it moves to the new time and everyone stays signed up. If someone else did, only they can change it there: the Guild Master can remove it so it can be posted again, and anyone else is told who posted it. Edit Event shows what saving will do before you click Save. See [[The Game Calendar]].

### Saving says it will take the event off the game calendar.
You're not the one who posted it (or you changed a weekly event's day of the week), so EverCalendar can't move it there. Click Save again to go ahead, then put it back with **Post to Calendar**. Or close the window to change nothing.

### The time I entered is an hour off.
The event form uses **server time**, like the game calendar. The line next to it shows the same time on your own clock, so check that before saving.

### How do I delete one night of a weekly event?
Weekly nights come from the schedule, so you **cancel** them instead (Cancel Event on the night's page). Only one-time events can be deleted.

### The holidays aren't showing.
- Check **Filters** on the Calendar tab.
- EverCalendar can't read the game calendar during combat or while the game's calendar window is open; they'll fill in on the next redraw.
- `/evc holidays art on` if the paintings and banners were turned off.

### Times look an hour (or more) off.
Times are shown in **server time** by default so the whole guild agrees. Switch to your own time with the clock menu in the top right, or `/evc time local`.

### My alt in another guild sees a different calendar.
That's on purpose: each guild has its own calendar.

### I'm not seeing my guildmates' changes.
Changes arrive when you're online at the same time as a guildmate with the addon. `/evc sync` asks for the latest right away. `/evc status` shows how many guildmates with the addon you've heard from.

### Something's broken.
Please [open an issue](https://github.com/Ctrl-Z-Creations/EverCalendar/issues) with a screenshot and what you were doing. If you use BugSack, include its error text, and for game calendar problems the output of `/evc calstatus`.
