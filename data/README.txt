Case file 0517 - security.txt on US federal .gov domains, totals only
Blackhat & Co. Edition 1, 11 December 2026.  https://blackhatandco.com/case-gov-securitytxt.html

summary.json            every total on the page. Groups under 20 domains are hidden.
scan_log.txt            log of the full run (start 22:35 UTC, end 23:27 UTC on 11 December 2026)
scan_started.txt        when the run began (UTC)
results_private.sha256  SHA-256 of our per-domain results file and of the registry list we scanned. The results
                        file names domains, so we do not publish it. The registry list holds agency contact
                        addresses, so we do not redistribute it either; it is public under CC0 1.0.

To reproduce (a few thousand requests, close to an hour):
  1. Download current-federal.csv from https://github.com/cisagov/dotgov-data (CC0 1.0)
  2. python scripts/govsecuritytxt.py scan      current-federal.csv --out data
  3. python scripts/govsecuritytxt.py summarise current-federal.csv --out data
Sites change daily, so a later run gives different totals. The list changes too.
