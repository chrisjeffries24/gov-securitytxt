# gov-securitytxt

Can a researcher find out who to tell about a security hole on a US federal website? This counts how many
federal `.gov` domains serve a `security.txt` (RFC 9116), how many of those are valid and current, and what goes wrong.

Case file 0517 by Blackhat & Co.: https://blackhatandco.com/case-gov-securitytxt.html

- `PREREGISTRATION.md` the questions, classes and publication rule, written before the scan, with one dated amendment
- `scripts/govsecuritytxt.py` the scanner and summariser (Python 3.9+, standard library only)
- `data/summary.json` the totals the page reports; groups under 20 domains are hidden
- `data/README.txt` what each file is and how to reproduce

The scan makes at most two plain HTTPS GET requests per domain (`/.well-known/security.txt`, then `/security.txt`),
plus the same two to `www.` where the bare domain gives no answer. It reports totals only and names no domain.
The domain list is the .gov registry's public `current-federal.csv` (cisagov/dotgov-data, CC0 1.0). Run it only against
that public list or against your own domains. Absence of a file is not a failure to comply with anything.

MIT licence for the code.
