# Tracker Board Spec

A space (web artifact) with its own database. Simple, small, clickable design. Neutral factual copy only: no agreeable, congratulatory, or motivational verbiage. Hyperlinks on every role. Closed items collapsed.

## Tabs

1. **Applications**: pipeline, summary counts, application accounting, retro conversion.
2. **Interview Prep**: in-process roles, upcoming interviews, daily prep tasks phased to the next interview date.
3. **Professional Growth**: conference proposals and degree applications tracked like job applications, open sorted by due date, closed collapsed. [Optional tab]

## Role record fields

Company, title, URL, location, pay, company type / segment (values generated from the user's discovered taxonomy, current version; template examples are illustrative only), channel (LinkedIn Easy Apply / LinkedIn other / direct), status (opportunity / packet_ready / lead / applied / interviewing / closed), email status (submitted / viewed / recruiter_screen / interview / offer / rejected / no_response), appliedAt, trackedAt (add date), firstResponseAt, stageAt, interviewAt, interview stage, blocker, next step, notes, referral contacts (top-3 with affinity).

## Summary counts

- **Total tracked**: queued (opportunity + packet_ready + lead + on_hold) plus applications; closed excluded.
- **Applied**: roles with an application on record (applied/interviewing status, email status present, or appliedAt set).
- **Interviews**: roles in recruiter_screen or interview stage, or interviewing status. Recruiter screens count. Exclude offers from the interview count if offers get their own card.
- **Heard back / responses**, rejections, offers as separate counts.

## DoD / WoW definitions (do not mirror)

- **Applied DoD**: applications dated today minus applications dated yesterday, by appliedAt. **Applied WoW**: applications in last 7 days minus prior 7 days, by appliedAt.
- **Total tracked DoD/WoW**: same windows, but by trackedAt (the date the role was added to the tracker), over the same queued-plus-applications population as the Total tracked value.
- These series must not share a date field. They diverge whenever roles are tracked without applying, or queued roles are submitted later.
- Stamp trackedAt on every role-insert path (manual adds, pipeline adds, seeds, sync inserts), in the owner's timezone. Day boundaries align to that timezone on client and server.
- Legacy rows without trackedAt: exclude from tracked deltas and footnote the date add-date recording started. Never fabricate add dates from updatedAt or row id.

## Application accounting

- List applied roles sorted by application date descending, most recent first.
- Within the same date: most recently added first (tracker id descending or applied timestamp descending). No A-to-Z ordering.
- Roles without an application date appear after dated roles.
- One-line submitted status per role; submitted roles hidden from the main pipeline view unless a company reaches back.

## Retro conversion

Conversion by company type and channel: applied -> response -> recruiter screen -> interview -> offer, with the same interview predicate as the headline count (recruiter_screen included).

## Board metadata

Show last updated/refreshed time, next pipeline run, applications in the past 24 hours.

## Sharing note

A public share link publishes a copy that starts with the board's data, then keeps its own; data never syncs and counts on the copy can be stale. Label it as such wherever the link is shown.
