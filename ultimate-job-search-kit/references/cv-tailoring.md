# Tailoring the CV

The promise of this kit: **the user's CV keeps its shape, only the words shift.** Recruiters see the same familiar CV, with wording that matches their job.

## Start point

Always start from a fresh copy of the **Master CV** in the user's Drive. Never tailor a previous tailored version, or changes pile up.

## What never changes

- Layout, fonts, font sizes, colours, margins, spacing, section order, headings, number of pages.
- No added tables, columns, text boxes, photos, icons or templates.
- Sections listed as **Locked** in the Profile stay exactly as they are.
- Contact details, employers, job titles, dates and qualifications.

## What may change (by the Profile's change level)

| Level | Summary / About | Skills section | Most recent role's bullets | Older roles' bullets |
|---|---|---|---|---|
| Light | Reword | Reword | No change | No change |
| Medium (default) | Reword | Reword | Reorder and reword | No change |
| Strong | Reword | Reword | Reorder and reword | Reorder and reword |

Rules for bullets that may change:

- **Keep the count.** Never delete a bullet. The number of bullets per role stays the same as the master.
- A bullet may be **reordered**, **reworded** to the job description's terms, or **replaced** with another true point from the Profile's "Mention when relevant" list.
- Keep each bullet's style: if the master bolds a key phrase in every bullet, the new bullet bolds one too.
- Keep each bullet about the same length, so the page count holds.

## Truth check (every edit)

- Every claim must trace back to the master CV or the Profile.
- Nothing from "Never claim" appears, even if the job description asks for it. A missing must-have goes in the tracker's Why / Gaps column, and if it matters, in one honest line of the cover letter.
- Mirroring the job description's vocabulary is good ("variance analysis" instead of "comparing budget to actuals") only when it describes the same true thing.

## How to edit a .docx without changing the look

1. Unzip the master .docx.
2. In `word/document.xml`, replace the text inside existing runs (`<w:t>`). Do not add, remove or restyle paragraphs, except replacing one bullet's text with another's.
3. When text moves to another paragraph, copy that paragraph's existing paragraph and run properties so the new text looks identical.
4. Re-zip **every** file and folder from the unzipped copy (not just `word/`; files such as `customXml/` must come along or Word won't open it), with `[Content_Types].xml` added first. Then open the result once (for example with python-docx) to confirm it loads.
5. Apply the Profile's writing quirks (for example remove em dashes).

If the master is a PDF only: tell the user that editing a PDF can shift the layout, offer to rebuild it as a .docx that matches the PDF closely for them to approve once as the new master, and use that from then on.

## Verify before saving

1. Convert to PDF (LibreOffice: `soffice --headless --convert-to pdf`) and confirm the **page count matches the master**.
2. Search the text for anything from "Never claim" and for banned characters from the writing quirks.
3. Confirm the email and phone match the Profile.
4. Confirm the bullet count per role matches the master.
5. Compare against the master and list the changes in one line for the tracker's Notes (e.g. "Summary + 3 bullets reworded to the role's keywords, 1 swapped for a more relevant point").

If any check fails, fix it and check again before saving.

## File names and properties (what recruiters see)

- `<Full Name>-CV.pdf` and `<Full Name>-CV.docx`; cover letters `<Full Name>-Cover Letter.pdf` / `.docx`.
- The same plain names in every company folder. The folder tells companies apart. Never put the company, role, "tailored", dates or version numbers in these file names.
- Document properties: author and last-modified-by = the user's full name; title = the file name without extension. Remove any tool or AI names from the properties.
- Upload PDFs to applications unless a form only accepts Word.
