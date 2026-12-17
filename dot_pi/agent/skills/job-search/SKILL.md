---
description: Run saved job searches from the JobSearch vault file, find new postings since last check, and file them under To Apply. Use when the user says "run my saved searches", "check for new job postings", "any new jobs up", or asks to check the saved searches in JobSearch.org.
---

# job-search

Run the saved job searches in `~/Vaults/Projects/Work/Secondary/Professional/JobSearch/JobSearch.org` and report anything new.

## Workflow

1. **Read the org file** to get the list of saved-search URLs and the current entries under `** To Apply` and any `** DONE` headings.
2. **Fetch each saved search URL** (use `fetch_content` or `fetch_content` with `urls` for parallel fetches). For each, extract the individual job postings visible on the results page: title, employer, location, salary, posting URL.
3. **Diff against the org file.** A posting is "new" if its URL, employer+title, or job ID is not already recorded anywhere in `JobSearch.org` (including closed/DONE entries — do not re-surface applied jobs).
4. **Report** the new postings first: one line each — title, employer, pay, location, URL. If nothing is new, say so plainly.
5. **File** new postings under the `** To Apply` heading in `JobSearch.org` using the existing entry format:

   ```org
   *** Job Title — Employer (Source)
   $SALARY · location · notes
   https://posting-url
   ```

6. **Update the org file** with the append; keep heading structure intact. Do not touch DONE entries or the Context section.

## Notes

- Some sites (Indeed, ATS portals) block simple fetches. If a fetch fails or returns a bot-wall, try `web_search` with the site + role + location instead, and note in the report which search could not be fully checked.
- Postings move fast; if a fetched listing looks stale or the job is closed, flag it rather than silently filing it.
- The org file is the source of truth for what has already been seen. Never remove entries.
