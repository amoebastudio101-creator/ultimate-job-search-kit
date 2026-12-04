# Setup guide (no coding needed)

About 15 minutes, start to finish. Menu names in Claude and Google change from time to time; if a button has moved, look for the nearest match.

## What you need

- A **Claude account** (claude.ai or the Claude desktop app). Skills work on all plans; a paid plan gives you more room for long job searches.
- A **Google account** for Google Drive. Tip: use a separate email just for your job search, so replies don't get lost.
- Your **current CV**, ideally as a Word file (.docx). This exact file becomes your master; every tailored version keeps its design.

Optional extras:
- **Gmail** connected to Claude, so `status` can read replies and `followup` can save drafts.
- **Claude in Chrome** (the browser extension), so the kit can fill application forms, search LinkedIn and read careers pages.

---

## Step 1: Download the skill

1. On this GitHub page, click **Releases** in the right sidebar (or go straight to the [latest release](../../releases/latest)).
2. Under **Assets**, click **`ultimate-job-search-kit.zip`**. It downloads.
3. Keep the file zipped. Claude needs the .zip.

## Step 2: Turn on file creation in Claude

1. In Claude, click your name (bottom left) > **Settings** > **Capabilities**.
2. Turn on **Create and edit files** (older versions call it **Code execution and file creation**).

Skills need this to work. On Team or Enterprise plans, your workspace owner may need to switch on Skills for your organisation.

## Step 3: Upload the skill

1. In the left sidebar, click **Plugins**.
2. Click **Add** (top right) > **Upload plugin**.
3. Drop in `ultimate-job-search-kit.zip` (or click to browse), check the preview, and click **Upload**.
4. You'll see "Ultimate job search kit is added and ready to use".

Older Claude layouts have this under **Customize > Skills > + > Create skill > Upload a skill** instead.

## Step 4: Connect Google Drive and Google Sheets

1. In the left sidebar, click **Plugins**, then the **Connectors** tab.
2. Find **Google Drive** and click **Connect**.
3. Sign in with the Google account you'll use for your job search and allow access.
4. **Connect Google Sheets too (required).** The kit updates your tracker cell by cell, and Google Drive alone can create the Sheet but not edit it. The setup wizard checks this and won't start without it.
5. Optional: do the same for **Gmail**.

When you start a chat, check the connectors are switched on for that chat (the tools/connectors menu in the message box).

## Step 5 (strongly recommended): Install Claude in Chrome

Install the Claude in Chrome extension from the Chrome Web Store and sign in with your Claude account. Without it, LinkedIn, Naukri and most job portals block the kit from reading listings, so searches find far fewer roles, and `apply` can't fill forms. Make sure it's switched on for the chat you run the kit in. When the kit first visits a site such as LinkedIn or a careers page, Chrome may ask you to allow it for that site.

Sign in to LinkedIn and any job portals yourself in that Chrome. The kit never types passwords or OTPs.

## Step 6: Get your CV ready

- Use your **best current version**. The kit only rewords; it doesn't redesign.
- Word (.docx) is best. A PDF works, but the kit will offer to rebuild it as a matching Word file first, so edits don't shift the layout.
- Make sure dates, titles and numbers are correct. The kit treats your CV as the truth.

## Step 7: Run the setup wizard

1. Start a **new chat** in Claude.
2. Type: **`/ultimate-job-search-kit setup`** (or just "Set up my job search").
3. Upload your CV when asked.
4. Answer four short rounds of questions:
   - **About you:** mostly pre-filled from your CV, so just confirm.
   - **What you're looking for:** roles, cities, remote, experience, pay range.
   - **Your CV rules:** how much may change, sections to lock, your "never claim" list.
   - **People to avoid and accounts:** for example, keeping your current employer out of the search.
5. The kit creates in your Google Drive:

```
Ultimate Job Hunt/
├── Ultimate Job Tracker   (Summary, Profile, Tracker, Archive, Watchlist, Outreach)
├── Master CV
└── Applications/
```

## Step 8: Your first search

Type **`/ultimate-job-search-kit search`**.

You'll get a shortlist with fit scores and, for each good match, a folder in `Applications/` with your tailored CV and cover letter (Word + PDF). Everything is logged in the tracker.

## A simple weekly routine

| When | Say | Takes |
|---|---|---|
| Mon / Thu | `search` | 10 to 15 min |
| After a search | `apply`, then click Submit on each prepared form | 15 min |
| Wednesday | `outreach` or `network` | 15 min |
| Friday | `status`, then `followup` | 10 min |
| Weekend | `watchlist` | 10 min |

## Troubleshooting

| Problem | Fix |
|---|---|
| "Looks like we haven't set up yet" every time | Google Drive isn't connected in this chat, or the folder was renamed. Reconnect Drive, and keep the folder named "Ultimate Job Hunt". |
| The skill doesn't seem to run | Check it's listed under Plugins > Your plugins, and that Create and edit files is on. Try typing `/ultimate-job-search-kit` to call it directly. |
| A tailored CV runs onto an extra page | Tell the kit "keep it to one page" or lower the change level to Light (see CUSTOMISE-GUIDE.md). |
| LinkedIn or a careers page won't open | Install Claude in Chrome, sign in to the site yourself, and allow the extension on that site. |
| Gmail drafts aren't being saved | Your Gmail connection may be read-only. The kit will give you the text to paste instead. |
