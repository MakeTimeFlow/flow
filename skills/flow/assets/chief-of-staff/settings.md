<!-- flow:template -->
# Chief of staff — settings

> **flow:** Filled by `/flow:chief-of-staff`. Keep this file somewhere you own. It, and the
> prompts as installed, are the record of what your chief of staff was told. Change this,
> then refill and reinstall. Never hand-edit an installed prompt. Delete this quote block once filled.

installed: {{YYYY-MM-DD}}
name: {{how the briefings address you}}

## Schedule
- time_zone: {{IANA zone, from get_temporal_context}}
- days: Mon–Fri
- morning: 07:00
- midday: 12:30
- shutdown: 16:30
- protected_mornings: {{e.g. Tue–Thu — the urgent bar is strictest on these}}

## Mail
- mailboxes: {{one line per connector: address — role (work / personal / other)}}
- work_mailbox: {{the address most business mail arrives on}}

## People
- vips: {{names or a rule — who you'd want to hear from before switching off}}
- tracker: {{none | where it lives — sheet, CRM}}
- tracker_counts_when: {{e.g. column "OK to invite" = Yes}}
- tracker_priority: {{e.g. column "Priority", 1 = this week}}
- tracker_excluded: {{e.g. an Exclusions tab — never treated as outreach}}
- contact_timing_from: {{a CRM that reads your mail | the tracker's last-touch column | none}}
- contact_timing_covers: {{which mailboxes that CRM actually reads}}

## Urgent, beyond the defaults
- urgent_extra: {{at most one: an alert source, an escalation pattern, a deadline type — or none}}

## Handoff
- handoff_folder: {{a folder the shutdown run may write tomorrow.md to — or none}}
