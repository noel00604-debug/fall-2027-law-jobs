# Fall 2027 Job Search

Dashboard: https://noel00604-debug.github.io/fall-2027-law-jobs/

Agent link index (every source and open posting URL): https://noel00604-debug.github.io/fall-2027-law-jobs/links.html

Entry-level and bar-pending attorney roles in Miami-Dade and Broward (Fort Lauderdale and south) for a 2027 start. Tax roles first, then everything else as one group: law firms, in-house, accounting firms, government, courts and public interest, with none of them ranked above the others. An agent refreshes this every weekday morning; this file was generated Dec 1, 2026, 6:49 AM ET.

Open postings: 65 (tax 7, everything else 58). Programs tracked: 39. Runs logged: 19.

## Deadlines in the next 30 days

- Dec 11, 2026: [IRS Office of Chief Counsel: Honors Program Law Clerk (J.D. Students), GS-11, announcement CCCM-26-13078185-HON (Miami)](https://www.usajobs.gov/job/886745900)
- Dec 11, 2026: [IRS Office of Chief Counsel: Honors Program for entry-level attorneys (Law Clerk GS-11 to Attorney) and Tax LL.M. track (GS-12)](https://jobs.irs.gov/resources/honors-program-entry-level-attorneys)
- Dec 11, 2026: [IRS Office of Chief Counsel: Summer Intern (Legal Administrative Specialist), GS-9, announcement CCCM-26-13078050-SUM (Miami)](https://www.usajobs.gov/job/886742000)
- Dec 17, 2026: [Miami-Dade State Attorney's Office (11th Judicial Circuit): Assistant State Attorney, Public Records Unit (Position 21003323) (Miami)](https://jobs.myflorida.com/job/MIAMI-STATE-ATTORNEY'S-OFFICE,-11TH-CIRCUIT-ASSISTANT-STATE-ATTORNEY-21003323-FL-33136/1400935700/)
- Dec 31, 2026: [U.S. Attorney's Office, Southern District of Florida (DOJ): Early Career Assistant United States Attorney (Criminal, Civil, Appellate, Asset Forfeiture, National Security Divisions) (Miami / Fort Lauderdale (also West Palm Beach, Fort Pierce))](https://www.usajobs.gov/job/879692500)
- Dec 31, 2026: [U.S. Attorney's Office, Southern District of Florida: Early Career AUSA hiring and SAUSA paths](https://www.usajobs.gov/job/879692500)

## New in the last 7 days

- [Boyd Richards Parker & Colonnelli, P.L.: Associate Attorney, Community Association & EPL (Miami); firm also lists Civil Litigation (Fort Lauderdale)](https://www.indeed.com/q-first-year-associate-attorney-l-miami,-fl-jobs.html), Miami
- [U.S. District Court, Southern District of Florida (Magistrate Judge Eduardo I. Sanchez): Term Law Clerk (Announcement 2027-JDS-01)](https://www.flsd.uscourts.gov/sites/flsd/files/jobs/2027-JDS-01%20Term%20LC%20to%20Magistrate%20Judge%20Sanchez.pdf), Miami

## How it works

`data/jobs.json` is the database of postings, `data/programs.json` tracks structured hiring programs and cycles, `data/sources.json` is the checklist of places the agent searches, and `data/runs.json` is the run log. `tools/db.py` is the only thing that writes to those files; `tools/validate.py` checks them; `tools/build_dashboard.py` renders `docs/index.html` and this README. The agent's operating manual is `AGENT.md`.
