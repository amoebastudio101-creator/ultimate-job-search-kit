# Setup wizard

Goal: in about 10 minutes, turn the user's answers and their current CV into a ready workspace in their Google Drive. Ask questions in a few friendly rounds, not one long form. Offer choices with a sensible default wherever possible, and accept "skip" for anything optional.

Re-running `setup` on an existing workspace shows the current answers and changes only what the user wants to change.

## Before the questions

1. Check **Google Drive** is connected (SKILL.md Step 0). If it isn't, offer chat-only mode.
2. Check **Google Sheets** editing is available (a Google Sheets connector, or Drive with cell-editing tools). The tracker is updated cell by cell, so without it every search ends with rows the user has to type in. If it's missing, stop and ask the user to connect it now: *Plugins (or Settings) → Connectors → Google Sheets → Connect*, then switch it on for this chat. Continue only once it's connected, or if the user explicitly chooses to update the tracker by hand.
3. Check **Claude in Chrome** is available in this chat. It isn't needed for setup, but say in one line that `search` and `apply` work far better with it (LinkedIn, Naukri and most portals block automated reading without a browser), and how to switch it on.
4. Ask the user to **upload their current CV** (Word .docx preferred; PDF works but is harder to edit without changing the look). Explain in one line: "This exact CV becomes your master. Every tailored version keeps its design and only changes wording."
5. Read the CV and pre-fill every answer you can (name, email, phone, city, current role, experience, skills). In each round, show what you pre-filled and ask the user to confirm or correct it, so they only type what's missing.

## Round 1: about you (confirm from the CV)

| Field | Notes |
|---|---|
| Full name | As it should appear on files and forms. |
| Application email | The inbox replies should go to. Suggest a separate job-search email if they don't have one. |
| Phone | Only if they want it on forms. |
| Current city | |
| Current role and employer | Used for scoring and writing only. |
| Total experience | Computed from CV dates; confirm. |
| Qualifications | Degrees, certifications, licences, memberships. |
| Current pay | Optional. Only used to fill forms that ask. |
| Notice period | And whether it's negotiable. |

## Round 2: what you're looking for

| Field | Default / example |
|---|---|
| Field | Offer the closest preset from `field-presets.md` (finance, tech, data, marketing, sales, HR, operations, product, design, legal, healthcare, engineering, education, customer success, freshers, career switchers), or build a custom one. Mixing two is fine. |
| Target roles | 3 to 8 titles, starting from the preset's list. |
| Roles to always skip | Starting from the preset's suggestions; the user decides. |
| Field boards | Job sites people in their field use, starting from the preset. Ask if they use any others. |
| Hiring manager titles | Who usually hires for these roles, starting from the preset. Used by `outreach`. |
| Industries | Preferred, and any to avoid. "Open to all" is fine. |
| Locations, in order of preference | Cities, plus "remote" and "open to relocate" yes/no. |
| Remote roles from abroad | Include fully remote roles open to their country? Default yes. |
| Experience band | Skip roles whose minimum ask is above N years. Default: their experience + 2. |
| Expected pay range | In their currency (LPA in India). Used to flag low-paying roles and suggest a figure on forms. Pay is never a reason to skip a role, only to flag it. |
| Freshness | Only roles posted in the last N days. Default 10. |
| Build CVs above fit | Default 60%. |

## Round 3: your CV rules

1. **How much may change** (pick one, default Medium):
   - **Light:** reword the summary and skills only.
   - **Medium:** reword the summary and skills, and reorder or reword bullets in the most recent role.
   - **Strong:** also reword bullets in older roles.
2. **Sections to keep exactly as they are** (for example education or an early job). Default: education and anything older than the two most recent roles.
3. **Never claim:** tools, skills or experience they don't have, even if a job asks for them. Ask: "Is there anything people often assume you know that you don't?" Example answers: "no Tableau", "never managed a team".
4. **Things you'd like mentioned when relevant:** true strengths or results they're proud of that may not be on the CV yet (with numbers if they have them).
5. **Writing quirks:** for example "no em dashes", "British spelling", "never use the word passionate". Default: no em dashes, no AI buzzwords (see `writing-voice.md`).
6. **Cover letters:** always, only when useful (default), or never.

## Round 4: people to avoid and accounts

1. **People to avoid:** companies or people this search must stay away from, such as a current employer, its sister companies or clients, if the search is confidential. Default: their current employer.
2. **Accounts in use** (optional): LinkedIn (and whether it's Premium, which allows InMail), Gmail, any job portals they're signed in to. Never ask for passwords.

## Build the workspace

Once the answers are confirmed, create in the user's Drive:

```
Ultimate Job Hunt/
├── Ultimate Job Tracker        (Google Sheet, tabs below)
├── Master CV                     (their uploaded CV, unchanged)
└── Applications/                 (one subfolder per company, created as roles are found)
```

**The tracker:** upload `assets/Ultimate Job Tracker.xlsx` from this skill's folder into the user's "Ultimate Job Hunt" folder **with conversion to Google Sheets turned on**, named "Ultimate Job Tracker". It already has every tab (Summary, Profile, Tracker, Archive, Watchlist, Outreach), the columns, dropdowns and the Summary formulas described in `references/tracker.md`. Then fill the Profile tab's Value column. Only if the upload fails, build the tabs by hand from `references/tracker.md`.

**Can you write to the Sheet?** Right after creating it, write the setup date into the Profile tab and read it back. If writing cells fails (some Google connections can create files but not edit cells), tell the user in one line to also connect the **Google Sheets** connector (or Google Drive with edit access), and carry on in chat-only mode for tracker updates until they do: list the rows to add so they can paste them.

**Profile tab:** two columns, Field and Value, one row per answer above, plus:
- Master CV: the Drive link
- Applications folder: the Drive link
- Setup date and Last updated date
- Change level, Locked sections, Never claim, Mention when relevant, Writing quirks, Cover letters, People to avoid

**Watchlist tab:** offer to add 5 to 15 dream companies now, or later.

Upload the master CV with conversion to Google Docs turned **off**, so the original file is kept byte-for-byte.

## Finish

Show:
1. Links to the folder and the tracker.
2. A one-screen summary of their profile.
3. "Try it now: say `search`."

## Changing settings later

The user can either edit the Profile tab directly in Google Sheets or ask in plain English ("add Kochi to my cities", "stop building cover letters"). For plain-English requests: read the Profile tab, show the change as before and after, update the cell once they confirm, and set Last updated.
