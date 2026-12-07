---
name: chief-of-staff
description: Set up, review or retune your chief of staff — three scheduled weekday briefings (morning triage, midday catch-up, shutdown) that read your MakeTimeFlow day, your email and calendar, and the people you're keeping up with, and never send or change anything on their own.
disable-model-invocation: true
---

# Chief of staff — set up the scheduled briefings

Run the chief-of-staff playbook. Read these first, then follow the playbook's numbered steps in order:

1. `../flow/SKILL.md` (paths are relative to this skill's own directory) — the way, and the draft-confirm-write posture
2. `../flow/references/chief-of-staff.md` — the playbook itself
3. `../flow/references/mcp-tools.md` — tool usage and the gotchas that bite

Six things that go wrong most often, so hold them in mind from the start:

- **A briefing surfaces; it never acts.** A scheduled run has nobody to say yes, so it reads, summarises and proposes. It never creates, moves or completes a task, never sends, drafts, archives or labels mail, and never writes to a tracker. The one exception is the shutdown handoff note, and only where the person gave it a folder.
- **Check what's connected before promising anything.** Name the connectors each briefing will use, call one cheap read on each, and say plainly which ones are missing. A brief built on a mailbox nobody connected comes back empty and looks like "all clear".
- **Every personal detail is a setting, not prompt text.** Mailboxes, the people who count as VIPs, a relationship tracker, alert sources, times: collect them into the settings block and fill the templates from it. A detail written straight into one prompt drifts away from the other two.
- **Three briefings, not more.** Morning says whether anything should interrupt deep work, midday is the full catch-up, shutdown closes the day. Anything else the person wants goes into one of those three, or waits until they've run for a week.
- **Install draft-first.** Show each finished prompt and the schedule, get a yes, then create the scheduled task. Turn on whatever notification the person wants for each briefing.
- **Keep the filled settings somewhere the person owns.** Their settings, and a copy of each prompt as installed, are the only record of what their chief of staff was told. Without that, a later change can't be compared against what was there before.

If the MakeTimeFlow tools aren't available, run `/flow:setup` first.
