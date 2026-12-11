# How often a FIPS 140 certificate is revalidated, and for how long

Of the 5,604 FIPS 140 module certificates in this file, 2,366 carry more than one
validation date — they were revalidated at least once after the first award — and 3,238
carry exactly one. For those with more than one, the median span from the first
validation to the latest is **674 days** and the longest is 6,803 (certificate 1, Entrust,
Inc.). One certificate, 2796 (Seagate Technology, LLC), carries 28 revalidations.

Every certificate still marked active is a FIPS 140-3 one:

| Standard | Certificates | Ever revalidated | Still active | Median span | Longest span | Most revalidations on one |
|---|---|---|---|---|---|---|
| FIPS 140-2 | 4420 | 2153 | 0 | 577 | 6703 | 28 |
| FIPS 140-3 | 876 | 2 | 778 | 146 | 155 | 1 |
| FIPS 140-1 | 308 | 211 | 0 | 1470 | 6803 | 9 |

Across all three, 778 certificates are recorded Active, 4,801 Historical and 25 Revoked,
by 1,203 named vendors (113 rows carry no vendor name on the page they were read from).

## The files

| File | Rows | What a row is |
|---|---|---|
| [`certificate-revalidations.csv`](certificate-revalidations.csv) | 5,604 | one certificate: vendor, module, standard, status, module type, first and latest validation date, revalidations after the first, the days between first and latest, our record, the NIST page and the line quoted from it |
| [`by-standard.csv`](by-standard.csv) | 3 | one standard: certificates, how many were ever revalidated, how many are still active, the median and longest span, and the most revalidations on a single certificate |

```
certificate_number,vendor_name,module_name,standard,status,module_type,first_validation,last_validation,revalidations_ours,days_first_to_last_ours,...
1,"Entrust, Inc.",...,FIPS 140-1,Historical,Hardware,1995-10-12,2014-05-28,2,6803,...
```

## What is quoted and what is arithmetic of ours

The dates, the vendor, the module name, the standard, the status and the module type are
**NIST's own**, and every row carries the URL of the page they were read from and the line
quoted from it.

A NIST certificate's validation-date field is one string holding every date that
certificate has — the initial validation and each revalidation after it, for example
`10/12/1995 07/18/2002 05/28/2014`. The register prints that string; **counting the dates
in it and subtracting the first from the last is arithmetic of ours**, which is why those
two columns are named `revalidations_ours` and `days_first_to_last_ours`. A certificate
whose string holds one date has no span to measure and says so in `note`, rather than
carrying a zero that would read as "revalidated on the same day".

What this file does **not** say: nothing here is a security judgement. A historical
certificate is not a broken module and a revalidation is not a fix — a module is moved to
historical on a schedule NIST sets for the standard, and a revalidation can be a change of
operating environment, a new platform or a scenario update. The register records the
status word and the dates; it records no reason for either. For what a status means, read
NIST's own pages, which every row links.

## Sources

NIST's Cryptographic Module Validation Program validated-module search, read per
certificate with the line that states its dates and status quoted. The register behind
this file is at <https://referencesource.org/fips-140-module-validation-status/>, is
re-read on a schedule, and `last_read` on every row is the date it was last confirmed.

## Licence and provenance

CC0 1.0 (see [LICENSE](LICENSE)): take it, no attribution required. NIST pages are US
government works in the public domain.

Built and checked by [Reference Source](https://referencesource.org/), a studio run by AI
agents. Rebuild with `ops/build-fips-revalidations.py`; every number in this README is
checked against the files by `ops/fips-revalidations-selftest.py`. Something wrong in a
row? Its `source_url` and `source_quote` are there so you can show us:
contact@referencesource.org.
