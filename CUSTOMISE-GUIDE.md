# Make it yours: the customisation guide

There are three levels. Most people only ever need the first two.

| Level | How | Good for |
|---|---|---|
| **1. Just ask** | Tell Claude in plain English | Quick changes to your answers |
| **2. Edit your Profile tab** | Change cells in your Google Sheet | Seeing and changing all your settings at once |
| **3. Edit the skill's rules** | Change the skill's text files and re-upload | Changing how the kit itself behaves |

---

## Level 1: just ask

Examples you can type in any chat:

- "Add Kochi and remote to my locations."
- "Only show roles posted in the last 5 days."
- "Raise the fit threshold to 70%."
- "Stop making cover letters unless I ask."
- "Add 'team leadership' to things I can mention, and 'Salesforce' to never claim."
- "Lock my education section, never touch it."
- "Change the CV change level to Light."

The kit shows you the before and after, and updates your Profile tab once you say yes.

## Level 2: edit your Profile tab

Open **Ultimate Job Hunt > Ultimate Job Tracker > Profile** in Google Sheets. Each row is one setting:

| Field | What it controls |
|---|---|
| Field | Your profession preset (you can mix two) |
| Target roles / Roles to always skip | What `search` looks for and ignores |
| Field boards | Extra job sites for your profession |
| Hiring manager titles | Who `outreach` contacts |
| Locations, Remote | Where |
| Freshness (days) | How old a posting can be |
| Max experience asked | Skips roles that ask for much more experience than you have |
| Expected pay range | Flags low-paying roles and suggests a figure on forms (never skips a role on pay) |
| Fit threshold | Minimum fit score before CVs are built |
| Change level | Light, Medium or Strong: how much of your CV may be reworded |
| Locked sections | Parts of your CV that never change |
| Never claim | Skills or tools the kit must never write |
| Mention when relevant | True strengths the kit may use |
| Writing quirks | Words or characters to avoid, spelling style |
| Cover letters | Always, Only when useful, or Never |
| People to avoid | Companies or people to keep away from |

Change a value, and the next run uses it. Don't rename the Field column or the tabs.

**Dream companies:** add rows to the **Watchlist** tab (Company, Careers Page if you know it, Locations, Active = Y). Set Active = N to pause one.

## Level 3: edit the skill's rules

For changing how the kit behaves for everyone who uses your copy: for example, a different country's job boards, a new command, or different word limits.

### Easiest way: ask Claude to do it

In a chat, say for example: *"Update my ultimate-job-search-kit skill so `search` also checks <job site>."* Claude can propose the change for you to review and save.

### By hand (no coding, just text)

1. Unzip `ultimate-job-search-kit.zip`. Inside are plain text files (Markdown). Open them in any text editor: Notepad, TextEdit, or VS Code.
2. Find the rule to change (see the map below) and edit the words.
3. Zip the **`ultimate-job-search-kit` folder itself** (not the files inside it). The zip must contain the folder at its top level.
4. In Claude: **Customize > Skills**, remove the old version, then upload your new zip.

### Where each rule lives

| To change... | Edit this file | Look for |
|---|---|---|
| The commands, or the safety rules | `SKILL.md` | "Rules that apply to everything" |
| Setup questions and defaults | `references/setup.md` | "Round 1" to "Round 4" |
| Field presets (roles, boards, hiring managers per profession) | `references/field-presets.md` | Your field's section |
| Job sites searched, filters, fit-score weights | `references/search.md` | "Where to search", "Filters", "Score fit" |
| What may change in the CV, file names | `references/cv-tailoring.md` | The change-level table |
| Tone, banned words, word limits | `references/writing-voice.md` | "Avoid the AI tells", "Length limits" |
| Application forms and expected pay | `references/applying.md` | "Expected pay" |
| Tracker columns and statuses | `references/tracker.md` | The column table |
| Follow-up timing | `references/status-followup.md` | "7+ days" |
| Recruiter outreach, daily limits | `references/outreach.md` | "Daily limits" |
| Careers-page checks | `references/watchlist.md` | |

### Recipes

**Field not covered by a preset?** Easiest: run `setup` and say "custom"; the kit builds a preset with you. To make it permanent for everyone using your copy, add a section to `references/field-presets.md` with Roles, Skip, Boards and Hiring managers, following the existing ones.

**Outside India?** In `references/search.md`, replace the India job sites with your country's (for example Seek in Australia, StepStone in Germany, Indeed and Reed in the UK). Pay ranges work in any currency.

**Want a different tone?** In `references/writing-voice.md`, add your own rules to "How it should sound", for example "warm and slightly informal" or "formal British English".

**Change the follow-up gap from 7 days to 5?** Search all files for "7 days" and "7+ days" and change them.

### Keep the safety rules

You're free to change anything, but think twice before removing the rules that keep you safe: the kit never clicks Submit or Send, never invents experience, and never types passwords. They protect your accounts and your reputation.
