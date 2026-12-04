# apply

Prepare applications for tracker rows with Status "Resume ready" or "Ready to Apply", up to the final Submit button. **The user clicks Submit.**

Uses Claude in Chrome. Load the `chrome-browser` skill first if available. Without a browser, give the user a ready-to-paste pack per role instead: apply link, files to attach, and every answer.

## 1. Pick the roles

List the eligible rows (company, role, fit, age) and ask which to prepare. Suggest the best 3 to 5 for one session.

## 2. Prepare each application

- **LinkedIn Easy Apply:** fill the form, attach `<Full Name>-CV.pdf` from that role's company folder (download it first so the local file has the plain name), answer screening questions, and type a short note if there's a box for one.
- **Company career sites** (Workday, SuccessFactors, Taleo, Greenhouse, Lever, Keka and others): the user must be signed in already. Fill the application and attach the CV, plus the cover letter if one exists.
- **Job portals** (Naukri, Instahyre, etc.): same, if the user is signed in.

Stop at the final Submit, Apply or Send button. Do not click it.

## 3. Answers come only from known facts

| Field | Source |
|---|---|
| Name, email, phone, city | Profile |
| Current pay | Profile (leave blank if not given; ask) |
| Expected pay | See "Expected pay" below |
| Notice period | Profile |
| Relocation | Profile |
| Qualifications, experience | Master CV and Profile |

Anything unknown: leave blank and ask. Never guess. Yes/no questions about skills follow the truth rule: if it's on the "Never claim" list, the answer is no.

## Expected pay

1. If the tracker's Notes already show a figure quoted to this company, reuse it.
2. Otherwise suggest one figure within the Profile's expected range, with a one-line reason:
   - **Budget visible** (job ad, portal band, recruiter message): at or near the top of the band, never above the band or the Profile's maximum. If the band's top is below the Profile's minimum, flag it before preparing.
   - **Budget not visible:** estimate from role level and company type. Junior roles near the bottom of the range, manager-level roles near the top.
3. The user confirms or changes it in the review list.
4. Log it in Notes, e.g. "Exp pay quoted: 20 LPA (band 15 to 21)".

## 4. Review list

Before leaving anything for the user's click, show for each application: company and role, platform, files attached (by name), expected pay and reason, every answer in full (notes included), and any field left blank.

## 5. Hand over

For each one the user approves: leave the filled form open in its own tab with Submit unclicked, and list which tabs are waiting. Set the row's Next Action to "Form filled, waiting for your Submit".

When the user says they've submitted (or a confirmation email or screen shows it): Status "Applied", Date Applied = today, Notes (platform, pay quoted), Follow-up Date = 7 days later, Next Action "Wait for reply".

## Limits

- Never enter passwords, OTPs or verification codes, and never solve CAPTCHAs. Ask the user to do that step.
- Ask before ticking any consent box beyond what the application itself requires.
- LinkedIn: a handful of applications per session.
- Browser tips: re-read the page after it changes before clicking; use direct input on date fields instead of calendar clicking; for skill-tag fields, type then click the suggestion; never click buttons that open browser alert dialogs. If a file upload fails, tell the user exactly which file to attach and from which folder.
