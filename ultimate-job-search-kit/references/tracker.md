# The tracker

One Google Sheet, **"Ultimate Job Tracker"**, in the user's "Ultimate Job Hunt" folder. It is the single source of truth. Never create a second tracker file or send the tracker as an attachment.

## Tabs (in this order)

### Summary
Live formulas only, built at setup. Do not overwrite. Shows:
- Count of rows by Status (Tracker + Archive), one row per status value below.
- Funnel: Found or Resume ready → Applied → Replied (Acknowledged, Screening, Interview, Offer or Rejected) → Interview → Offer.
- Response rate (replied / applied) and interview rate (interview / applied).
- Outreach: messages sent, replies, referrals.

If a new Status value is ever added, add a matching row to the Summary's status table.

### Profile
Two columns, Field and Value. Written by `setup`; read at the start of every run.

### Tracker
One row per role. Columns A to U:

| Col | Field | Col | Field |
|---|---|---|---|
| A | Date Found | L | Status |
| B | Company | M | Date Applied |
| C | Role | N | Response Date |
| D | Job ID | O | Outcome |
| E | Platform | P | Interview Stage |
| F | Location | Q | Notes |
| G | Posted Date | R | Follow-up Date |
| H | Job URL | S | Next Action |
| I | Fit Score | T | Folder |
| J | CV File | U | Why / Gaps |
| K | Cover Letter File | | |

- J and K hold the file name and folder, e.g. "Jane Doe-CV.pdf (AcmeFoods_Chennai)". T holds the folder link.
- **Status values:** Found, Resume ready, Ready to Apply, Applied, Acknowledged, Screening, Interview, Offer, Rejected, Listing removed, On Hold.
- Append new rows; update only the cells that changed. Never delete, reorder or overwrite rows.

### Archive
Same columns as Tracker. Old rows move here **only when the user asks** (for example, "Resume ready" roles never applied to after 30 days, or removed listings). Archived rows still count for the duplicate check.

### Watchlist
The user's dream companies, for `watchlist`. Columns: Company, Category, Careers Page, Locations, Active (Y/N), Last Checked, Notes. The user can edit it directly: a new row adds a company, Active = N pauses one.

### Outreach
One row per person contacted, for `outreach` and `network`. Columns: Date, Name, Title, Company, Type (Recruiter, Hiring manager, Network), Channel, Profile URL, Email, Email Source, Related Role, Message Summary, Status, Sent Date, Follow-up Date, Notes.
- **Status values:** Drafted, Approved, Sent, Accepted, Replied, Referred, No reply, Skipped.
- Before adding anyone, skip people contacted in the last 60 days.
