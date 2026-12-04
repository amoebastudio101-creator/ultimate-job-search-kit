# Ultimate Job Search Kit

**An AI job-search assistant for Claude that tailors your own CV for every role, without changing how it looks.**

Your CV keeps its shape. Only the words shift to fit each job.

Works for any profession: finance, tech, data, marketing, sales, HR, operations, product, design, legal, healthcare, engineering, education and more, with ready-made presets for each. Tuned for India, adaptable to any country.

---

## What it does

| You say | It does |
|---|---|
| `setup` | Asks you ~15 quick questions, reads your current CV, and builds your job-hunt workspace in Google Drive |
| `search` | Finds fresh roles on job boards, scores your fit, and builds a tailored CV + cover letter for each good match |
| `apply` | Fills application forms up to the Submit button. **You** click Submit |
| `status` | Checks your inbox for replies and updates your tracker |
| `followup` | Drafts polite follow-ups for applications with no reply |
| `outreach` | Finds the recruiter and hiring manager behind each role and drafts a message to each |
| `network` | Finds people you already know who could refer you, and drafts the ask |
| `watchlist` | Checks your dream companies' careers pages for new openings |

Everything lands in one Google Sheet tracker with a live summary of your job search.

## What makes it different

- **Your CV, not a template.** It edits the wording of your own CV and keeps your fonts, layout, section order and page count. Recruiters see the CV you designed.
- **Truth first.** It only uses facts from your CV and your answers. You give it a "never claim" list (for example "no Tableau"), and it never writes those, even when a job asks for them.
- **You stay in control.** It never clicks Submit or Send. It prepares everything; you approve and click.
- **Sounds like you, not like AI.** Built-in rules ban AI buzzwords and template openers, and keep every message within sensible word limits.
- **No coding.** A setup wizard asks you questions. Change anything later by editing a Google Sheet or just asking in plain English.
- **More than job boards.** Recruiter and hiring-manager outreach, referrals from your network, and a watchlist of dream companies.

## Quick start (about 15 minutes)

1. Go to **[Releases](../../releases/latest)** (right sidebar) and download **`ultimate-job-search-kit.zip`** under Assets.
2. In Claude: turn on **Settings > Capabilities > Create and edit files**, then **Plugins > Add > Upload plugin** and upload the zip.
3. Connect **Google Drive** and **Google Sheets** in Claude's connectors, and install **Claude in Chrome** (needed for LinkedIn, most job portals and filling forms). Gmail is optional.
4. Start a new chat and say: **"Set up my job search"**. Upload your current CV when asked.

Step-by-step, with screenshots-level detail: **[SETUP-GUIDE.md](SETUP-GUIDE.md)**
Make it yours: **[CUSTOMISE-GUIDE.md](CUSTOMISE-GUIDE.md)**

## What's in this repo

```
ultimate-job-search-kit.zip          ← upload this to Claude
ultimate-job-search-kit/             ← the same skill, unzipped, so you can read it
  SKILL.md                      ← commands and ground rules
  references/                   ← detailed rules for each command
  assets/                       ← the tracker template setup uploads to your Drive
templates/
  Ultimate Job Tracker.xlsx   ← optional tracker template for Google Sheets
examples/                       ← a made-up CV to try the kit with
  Jane Doe-CV.docx
SETUP-GUIDE.md
CUSTOMISE-GUIDE.md
```

## Privacy and safety

- The skill itself contains **no personal data**. Your profile, CV and tracker live in **your** Google Drive, in a folder the setup creates.
- It never types passwords, OTPs or verification codes, never solves CAPTCHAs, and never posts publicly from your accounts.
- It never guesses email addresses.
- It keeps browser activity slow and within daily limits. Job sites and LinkedIn have their own terms on automated activity: use the browser features in moderation and at your own risk.
- Using Google Drive, Gmail or browser features means Claude reads those files and pages to do the work. Connect only what you're comfortable with.

## Licence

MIT. Use it, change it, share it. See [LICENSE](LICENSE).

Not affiliated with Anthropic, Google, LinkedIn or any job platform. This kit helps you apply; it can't promise interviews or offers.
