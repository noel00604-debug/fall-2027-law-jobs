# Fall 2027 Job Search

Dashboard: https://noel00604-debug.github.io/fall-2027-law-jobs/

Agent link index (every source and open posting URL): https://noel00604-debug.github.io/fall-2027-law-jobs/links.html

Entry-level and bar-pending attorney roles in Miami-Dade and Broward (Fort Lauderdale and south) for a 2027 start. Tax roles first, then everything else as one group: law firms, in-house, accounting firms, government, courts and public interest, with none of them ranked above the others. An agent refreshes this every weekday morning; this file was generated Dec 17, 2026, 6:47 AM ET.

Open postings: 64 (tax 5, everything else 59). Programs tracked: 39. Runs logged: 29.

## Deadlines in the next 30 days

- Dec 17, 2026: [Miami-Dade State Attorney's Office (11th Judicial Circuit): Assistant State Attorney, Public Records Unit (Position 21003323) (Miami)](https://jobs.myflorida.com/job/MIAMI-STATE-ATTORNEY'S-OFFICE,-11TH-CIRCUIT-ASSISTANT-STATE-ATTORNEY-21003323-FL-33136/1400935700/)
- Dec 31, 2026: [U.S. Attorney's Office, Southern District of Florida (DOJ): Early Career Assistant United States Attorney (Criminal, Civil, Appellate, Asset Forfeiture, National Security Divisions) (Miami / Fort Lauderdale (also West Palm Beach, Fort Pierce))](https://www.usajobs.gov/job/879692500)
- Dec 31, 2026: [U.S. Attorney's Office, Southern District of Florida: Early Career AUSA hiring and SAUSA paths](https://www.usajobs.gov/job/879692500)

## New in the last 7 days

- TAX [Direct Counsel (recruiter, client firm unnamed): Junior / Mid-Level Tax & Private Wealth Associate Attorney](https://www.ziprecruiter.com/Jobs/Offshore-Attorney/--in-Florida), Miami
- [Crescent Heights: Junior In House Counsel](https://www.indeed.com/cmp/Crescent-Heights/jobs), Miami
- [Focil Legal PLLC: Junior Immigration Attorney](https://indeed.com/jobs?from=mobRdr&l=Miami%2C+FL&q=Immigration), Miami
- [U.S. District Court, Southern District of Florida: Term Law Clerk to U.S. District Judge Beth Bloom (Ann. 2027-JDS-06)](https://www.flsd.uscourts.gov/sites/flsd/files/jobs/2027-JDS-06%20Term%20LC%20to%20Judge%20Bloom.pdf), Miami

## How it works

`data/jobs.json` is the database of postings, `data/programs.json` tracks structured hiring programs and cycles, `data/sources.json` is the checklist of places the agent searches, and `data/runs.json` is the run log. `tools/db.py` is the only thing that writes to those files; `tools/validate.py` checks them; `tools/build_dashboard.py` renders `docs/index.html` and this README. The agent's operating manual is `AGENT.md`.
