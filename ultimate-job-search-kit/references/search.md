# search

Find every new role that fits the user's Profile, score it, and build tailored documents for the good ones.

## 1. Before searching

- **Browser check.** If Claude in Chrome is not available in this chat, say so in the first line of your reply, before searching: LinkedIn, Naukri, iimjobs and most portals block automated reading, so results will be thinner. Tell the user how to switch it on (install the extension, sign in, and allow it for the chat), and offer to continue now with the sources that work without it.
- **Tracker check.** If the tracker's cells can't be written, say so up front and ask the user to connect Google Sheets before you start, so the results get logged.
- Read the Profile tab (targets, locations, skip list, freshness, experience band, pay range, fit threshold).
- Read the **Tracker** and **Archive** tabs. A role is a duplicate if the same company and role, or the same job ID, appears in either. Skip duplicates.

## 2. Where to search

Search in tiers. Tier 1 runs every time; Tier 2 runs the groups that match the user's Profile. Use web search or web fetch where a site can be read without signing in, and Claude in Chrome (the user's own signed-in session) where it can't.

**Tier 1: every search (India default)**

| Source | Why |
|---|---|
| Google job listings (search "<role> jobs <city>") | One search pulls listings from many boards and company sites at once |
| LinkedIn Jobs, plus LinkedIn hiring posts | Biggest reach; hiring posts often aren't listed anywhere else |
| Naukri | Largest Indian portal |

**Tier 2: by the user's profile**

| Group | Sources | Use when |
|---|---|---|
| Field boards | The Profile's Field boards (from `field-presets.md`), e.g. iimjobs for management, Hirist for tech, Behance for design | Always |
| Recruitment firms' own job pages | Michael Page, Robert Walters, Randstad, ABC Consultants, Antal | Mid-level and senior roles |
| Startups and product companies | Instahyre, Cutshort, Wellfound, Hirect | Open to startups (default yes) |
| Early career | Unstop, Internshala Jobs | Under 3 years' experience or fresher roles in the Profile |
| Large general portals | Foundit, Indeed India, Shine | To fill gaps when Tiers above return few roles |
| Remote, open to India | Himalayas, Remote OK, Working Nomads | The Profile allows remote roles from abroad |
| Company careers pages | Handled by `watchlist`; `search` may follow a lead there | Always, when a listing points to one |

**Company context (not a job source):** for each shortlisted company, a quick look at AmbitionBox or Glassdoor ratings may add one line to Why / Gaps (e.g. "Rating 3.1, reviews mention long hours"). Never drop a role on ratings alone.

**Without a browser**, lean on sources that can be read directly: Google's job listings (search "<role> jobs <city>" and open the listing pages it links to), company careers pages (official applicant systems such as Greenhouse, Lever, Workday and SuccessFactors are usually readable), recruitment firms' own job pages, and the remote boards. Prefer pages that show the full job description and a posting date.

Outside India, replace Tier 1 and the portals with that country's main boards and ask the user which they use.

Build search phrases from the Profile's target roles x locations, for example "FP&A manager Chennai", "product designer remote India", "HR business partner Jaipur". Keep the number of browser page loads modest and human-paced.

## 3. Filters

Apply in this order:

1. **Freshness:** posted within the Profile's number of days. Drop undated postings, except on company careers pages (see `watchlist.md`).
2. **Skip list:** drop roles matching the Profile's "roles to always skip".
3. **Experience:** drop roles whose minimum experience is above the Profile's limit. Keep fresher and early-career roles unless the Profile says otherwise.
4. **Location:** keep the Profile's cities, remote roles open to the user's country, and relocation cities if the user is open to relocating.
5. **Remote roles from abroad:** keep only roles that accept candidates in the user's country (worldwide, region including it, or the country itself). Note night-shift hours in the user's time zone as a flag, not a reason to drop.
6. **Pay:** never drop on pay. If listed pay tops out below the user's minimum, flag it ("Pay below <min>"). Convert foreign currency to the user's currency and show both figures.
7. **People to avoid:** drop roles at companies on the Profile's "People to avoid" list.

## 4. Score fit (0 to 100%)

Score each remaining role against the master CV and Profile, not against wishful reading:

| Weight | What |
|---|---|
| 40% | Must-have skills and experience in the job description that the CV truly shows |
| 20% | Role level and years of experience match |
| 15% | Industry or domain match |
| 15% | Location and work-mode match |
| 10% | Nice-to-haves present |

Write one line of **Why / Gaps** for each: the strongest match and the biggest gap, plus any flags (pay, night shift, "Never claim" skill required).

## 5. Show the shortlist

Newest first. For each role: company, role, city, platform, posted date and age (e.g. "3 Dec, 1 day"), fit score, Why / Gaps, link.

Then build documents for every role at or above the Profile's fit threshold, unless the user picks a subset.

**Never end empty-handed.** If no role reaches the threshold, show the closest 3 with their scores and gaps, and offer to build a CV for the best one anyway (one-role mode). If fewer than 5 roles were found at all, say which sources couldn't be read and what would unlock them (usually Claude in Chrome), and suggest widening the search: more cities, remote, related titles, or a longer posting window.

## 6. Build documents

For each role above the threshold:

1. Create the company folder in Applications: `<Company>_<City>` (e.g. `AcmeFoods_Chennai`). Reuse it if it exists. A second role at the same company gets the role in the name (e.g. `AcmeFoods_FPAManager_Chennai`).
2. Tailored CV: follow `cv-tailoring.md`. Save DOCX and PDF.
3. Cover letter, if the Profile says to: follow `writing-voice.md`. Save DOCX and PDF.
4. Log the row in the Tracker (`tracker.md`) with Status "Resume ready".

Roles below the threshold are logged with Status "Found" and no documents, so they are not shown again.

## 7. Summary

Roles found (with scores and ages), documents built (with folder links), roles skipped and why in one line, and the next step, usually `apply`.

## One-role mode

When the user shares a single job link or description: skip steps 2 and 3, score it, and build documents if they want them, even below the threshold (say the score honestly).
