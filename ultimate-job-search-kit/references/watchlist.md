# watchlist

Checks the official careers pages of the user's dream companies (the Watchlist tab) and brings back new relevant roles. Runs only when the user asks.

The user can name a category or companies: "watchlist FMCG only", "watchlist Acme Foods, Globex".

## Source: official careers pages only

- Use each company's own careers site or its official applicant system page (Workday, SuccessFactors, Taleo, Greenhouse, Lever and so on). No job boards or alerts in this command.
- If Careers Page is blank, find the official one (the company's own domain or its official applicant system), make sure it lists roles in the user's country, and write the URL into the row.
- If a page won't load, blocks automated access or needs a sign-in, try it through Claude in Chrome. If it still can't be read, write "Careers page not readable: <reason>" in Notes, skip it, and list it in the summary.

## For each row with Active = Y

1. Open the careers page and filter for the Profile's target roles in the row's Locations (else the Profile's locations), plus remote roles open to the user's country.
2. Apply the `search.md` filters. Careers pages often show no posting date: keep an undated role only if it wasn't open at the previous check (compare with the row's Notes), and write "Date not shown, new since <last check>" in Why / Gaps. On a company's first check, keep undated roles with "Date not shown, first check".
3. Skip roles already in the Tracker or Archive.
4. Score fit and log every new role in the Tracker with Platform "Careers page" and the direct job link.
5. Build a tailored CV and cover letter for each role at or above the fit threshold (`cv-tailoring.md`). Status "Resume ready". Below the threshold: Status "Found", no documents.
6. Update the Watchlist row: Last Checked = today, and in Notes the titles and job IDs currently open, so the next run can tell what's new.

## Pacing

Work in Watchlist order. If a run gets long, finish the current company, save everything, and say which companies are left for next time.

## Summary

New roles (company, role, city, fit, date or no-date note, folder link), companies with nothing new in one line, unreadable pages with reasons, and one next step.

## Never

Never apply, fill forms or contact anyone from this command. Never run on a schedule. Never delete or reorder Tracker or Watchlist rows.
