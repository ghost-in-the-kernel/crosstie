<!-- Filed by Suite Builder: a system bug. To close it yourself, move this file to bugs/closed/. -->
# SITE-15: 24 pages have no main heading

Filed from the crawl of 2026-12-11, by Suite Builder: a finding about the site, not the suite (KNOWN-ISSUES.md has it in full).

**What it blocks:** No test of the regular run trips on it: the audit tests re-check each item.

**Why it matters:** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix:** Give each page one h1 naming what it shows; the site's name in the header is not it.

**Where:**

- https://crosstietech.com/: no h1 with words shown
- https://crosstietech.com/solutions/loss-control: no h1 with words shown
- https://crosstietech.com/company/partner: no h1 with words shown
- https://crosstietech.com/lines-of-business: no h1 with words shown
- https://crosstietech.com/contact: no h1 with words shown
- https://crosstietech.com/demo: no h1 with words shown
- https://crosstietech.com/case-studies: no h1 with words shown
- https://crosstietech.com/privacy-policy: no h1 with words shown
- https://crosstietech.com/solutions/intelligent-document-processing: no h1 with words shown
- https://crosstietech.com/solutions/intelligent-voice: no h1 with words shown
- https://crosstietech.com/solutions/claimant-experience: no h1 with words shown
- https://crosstietech.com/solutions/insurance-native-etl: no h1 with words shown
- https://crosstietech.com/solutions/customer-portal: no h1 with words shown
- https://crosstietech.com/solutions/intake: no h1 with words shown
- https://crosstietech.com/company/about: no h1 with words shown
- https://crosstietech.com/company/career: no h1 with words shown
- https://crosstietech.com/company/press: no h1 with words shown
- https://crosstietech.com/company/recognition: no h1 with words shown
- https://crosstietech.com/company/security: no h1 with words shown
- https://crosstietech.com/case-studies/tpa-document-heavy-demand-reviews-competitive-advantage: no h1 with words shown
- https://crosstietech.com/case-studies/how-msa-source-delivers-faster-more-accurate-and-lower-risk-wcmsa-outcomes-with-crosstie%E2%80%99s-ai: no h1 with words shown
- https://crosstietech.com/case-studies/optimizing-claim-adjuster-workflows-using-crosstie: no h1 with words shown
- https://crosstietech.com/solutions/claim-intelligence: no h1 with words shown
- https://crosstietech.com/case-studies/optimizing-claim-adjuster-workflows-with-crosstie: no h1 with words shown

## Items expected open

- `SITE-15-03609acd` /solutions/claimant-experience: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-1c7c12e0` /solutions/insurance-native-etl: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-205d699f` /case-studies/optimizing-claim-adjuster-workflows-using-crosstie: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-2c13d274` /company/partner: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-46598c6d` /case-studies: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-4a5dcfc8` /company/recognition: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-565cc46e` /solutions/customer-portal: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-5dcc258d` /case-studies/tpa-document-heavy-demand-reviews-competitive-advantage: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-5e1341c0` /company/about: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-6647632f` /contact: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-6f013ccf` /solutions/claim-intelligence: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-84689877` /company/career: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-8b9e4275` /company/security: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-98ef4f4d` /company/press: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-b1998502` /case-studies/optimizing-claim-adjuster-workflows-with-crosstie: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-b1a0f600` /solutions/intake: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-b1a994e1` /case-studies/how-msa-source-delivers-faster-more-accurate-and-lower-risk-wcmsa-outcomes-with-crosstie%E2%80%99s-ai: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-b3c25271` /solutions/intelligent-document-processing: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-b6a38260` /solutions/loss-control: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-b8250ef4` /lines-of-business: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-d75867c4` /privacy-policy: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-dc45e5c8` /solutions/intelligent-voice: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-ee70d611` /demo: has no main heading (h1) with words (since 2026-12-11)
- `SITE-15-ffaee1b2` /: has no main heading (h1) with words (since 2026-12-11)

Each item closes by `node menu/audit.mjs accept <id>` after an audit run saw it fixed, or by a rebuild from a crawl that no longer finds it; this file goes with its last item. `node menu/audit.mjs dismiss <id> --why "..."` marks one a false finding or an accepted risk.

**How it closes:** a rebuild from a new crawl that no longer finds it removes this file (one line goes to
bugs/FIXED.md), and its tests count again. To close it yourself (it will not be fixed, or another ticket tracks
it), move this file to bugs/closed/: its tests count again. A rebuild that still finds it files it again,
so it is looked at again.
