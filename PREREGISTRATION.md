# Pre-registration: can a researcher find out who to tell?

Written before any request was sent to any federal domain.

## The question

When someone finds a security hole on a US federal website, can they find out who to tell without guessing? RFC 9116 defines a small public file for this, `security.txt`, served at `/.well-known/security.txt`. How many federal `.gov` domains serve one, how many of those are usable, and what goes wrong?

## Why this and not a compliance check

CISA's Binding Operational Directive 20-01 (2 September 2020) requires federal executive agencies to publish a vulnerability disclosure policy at `/vulnerability-disclosure-policy` on the agency's primary `.gov` site. As far as we read it, it does not require `security.txt`, and RFC 9116 is an Informational RFC, not a standard. So this measures adoption of a public convention, not compliance with any rule, and the page says so.

## What is scanned

- The list of federal domains published by the `.gov` registry operator, `current-federal.csv` in cisagov/dotgov-data (CC0), fetched on the day of the scan. It lists second-level domains only (for example `example.gov`, never `www.example.gov`).
- For each domain, at most two kinds of request, both plain `GET`s over HTTPS: `https://<domain>/.well-known/security.txt`, and, only if that did not give a file, the legacy path `https://<domain>/security.txt`. Redirects are followed up to five times and the final host is recorded. Nothing else is requested: no other path, no port scan, no login, no form, no parameter.
- A client that says what it is, requests spaced across hosts, a modest number of workers, 15 second timeout, at most 64 KB read from any response.
- No site was visited in a browser and no page content other than the file is read.

## Classes, fixed in advance

For the `/.well-known/` request:

1. **valid**: HTTP 200, `Content-Type` is `text/plain`, at least one `Contact` field, and exactly one `Expires` field with a parseable RFC 3339 date. These are the two fields RFC 9116 says must be present.
2. **incomplete**: HTTP 200 and the body has at least one recognised field line, but `Contact` or `Expires` is missing, or `Expires` repeats or cannot be parsed.
3. **wrong type**: the body has recognised field lines but the `Content-Type` is not `text/plain`.
4. **not a file**: HTTP 200 with no recognised field line (an HTML page, an empty body, a soft 404).
5. **absent**: any other HTTP status (404, 403, 5xx and so on), counted by code.
6. **unreachable**: no HTTP answer (TLS failure, timeout, DNS failure, refusal), counted by kind and retried once.

A recognised field line is a line that starts with one of the RFC 9116 field names followed by a colon. `Contact`, `Expires`, `Encryption`, `Acknowledgments`, `Canonical`, `Policy`, `Hiring`, `Preferred-Languages`.

## Measures

- **Q1.** Share of domains in each class for `/.well-known/security.txt`, and how many have a file only at the legacy path.
- **Q2.** Of the files (classes 1 to 3), how many are expired at scan time, how many have `Expires` more than a year ahead (RFC 9116 recommends less), how many repeat or miss a required field.
- **Q3.** The same split by registry domain type (Executive, Legislative, Judicial). A type with fewer than 20 domains is folded into "Other".
- **Q4.** How many HTTP 200 answers are not files (class 4), as a share of all 200 answers.
- **Q5.** Optional fields among valid files: `Policy`, `Encryption`, `Acknowledgments`, `Canonical`, `Hiring`, a PGP signature. Contact kinds: email, web page, phone, other.
- **Q6.** Where the contact points: the same domain, another `.gov` domain, or outside `.gov`. Counted, never listed.
- **Q7.** The registry also holds a security contact for most federal domains. How many domains have a registry contact but serve no valid file? The contact addresses themselves are not read into any published file.
- **Q8.** How many domains redirect to a different host before the file, and how many are unreachable.

## Publication rule

The per-domain results stay on the analyst's machine. The published data and the page give totals only, and hide any group of fewer than 20 domains. No domain, agency or address is named, because the aim is the state of the practice and not a list of who has not done it. Findings that would let a reader pick out one domain are not published.

## Limits stated in advance

- We request the apex domain only. A federal site that serves `security.txt` on `www.` while the apex does not answer is counted by what the apex does after redirects, and that can miss real files.
- A domain whose security contact is published in another way, such as a policy page, a contact form, or the registry record, is counted as having no file.
- One scan on one day from one network. A blocked or rate-limited request looks like an error or an absence.
- We did not read each site's `robots.txt`. `/.well-known/security.txt` is a path defined for researchers to fetch, we fetch it once per domain, and the client says what it is, but this is a gap and the page says so.
- Absence is not a failure to comply with anything.

## Amendment 1 (before the full scan, after a 12-domain test)

The test showed that a third of the apex domains gave no HTTPS answer at all (TLS error, timeout, DNS failure). Many agency sites answer only on `www.`. So, for a domain whose apex gives **no HTTP answer on either path**, we make the same two requests once to `www.<domain>`. Results are reported separately ("found on www only") and never mixed into the apex figures. A domain that answers at the apex, even with a 404, is not tried on `www.`. RFC 9116 says the file applies to the exact host, so a `www.` file is a real file for that host, but it is not the host the registry lists. The 12 test domains are part of the scan.
