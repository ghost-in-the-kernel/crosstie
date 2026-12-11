# Automated site review: crosstietech.com

24 pages of `https://crosstietech.com`, read on 2026-12-11 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

**1 major, 2 minor.** Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on.

## What this review checked

Of 41 checks, 37 ran on this crawl; 4 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 95 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler
- Pages a script or a test cannot scroll: not confirmed

Markup, accessibility and search (13 of 13 ran)
- Links and buttons with nothing for a screen reader to say
- Form fields without a label
- Images with no address
- Placeholder text left on pages
- The viewport setting for phones
- Canonical links that point somewhere else
- Images without alt text
- The language each page declares
- The main heading of each page
- Links to a part of the page that is not there
- Descriptions for search results
- The year in the copyright notice
- Form fields whose only label is a placeholder

Loading and speed (4 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source: not confirmed

The site's own addresses, certificate and headers (9 of 9 ran)
- Addresses of the site that do not answer
- Response headers that browsers act on
- Server software and version announced in headers
- The certificate's end date, name and trust
- Whether the http address sends visitors to https
- The sitemap
- A contact for security reports (security.txt)
- One site answering at two names
- The certificate chain, as the crawler's machine sees it

Not confirmed: the crawl file records what such a check saw only when it saw something, so it cannot show whether the check ran and found nothing, or did not run.

</details>

## What the crawl saw of the sitemap

The sitemap lists 57 addresses. 33 addresses of them were not linked from any page the crawl read. By kind of address, the most unseen first:

- `/company/press/*` 29 listed, 0 read, 0 linked but not read, 29 not seen; e.g. `/company/press/from-fbi-claims-handling-to-ai-assisted-workflows`, `/company/press/carrier-management-insurtech-summit-2026`, `/company/press/ai-as-a-tool-or-ai-as-a-product`, `/company/press/life-stress-and-why-recovery-is-never-just-medical`, `/company/press/if-ai-is-so-efficient-why-aren%E2%80%99t-insurers-seeing-the-savings`
- `/blog/*` 3 listed, 0 read, 0 linked but not read, 3 not seen; e.g. `/blog/sheakley-partners-with-crosstie`, `/blog/crosstie-research-brief-attorney-involvement-rarely-arrives-without-a-warning---august-2026`, `/blog/crosstie-guidewire-claims-automation`
- `/*` 6 listed, 5 read, 0 linked but not read, 1 not seen; e.g. `/blog`
- `/solutions/*` 8 listed, 8 read, 0 linked but not read, 0 not seen
- `/company/*` 6 listed, 6 read, 0 linked but not read, 0 not seen
- `/case-studies/*` 4 listed, 4 read, 0 linked but not read, 0 not seen
- `/` 1 listed, 1 read, 0 linked but not read, 0 not seen

A page that no page links to may be one the site stopped linking to on purpose and still hosts: it is counted here, never read. Open a few by hand to see if they belong in the tests. A page linked but not read was left by the page limit or because its kind had enough samples; a larger --max-pages reads more.

## major SITE-07 At least 6 links and buttons on 24 pages have nothing for a screen reader to say

**Why it matters.** A blind visitor hears only "link" or "button", with no idea where it goes or what it does. Accessibility audits flag it under WCAG 4.1.2 \(Name, Role, Value\), the standard that laws such as the ADA and the European Accessibility Act are commonly measured by; an automated read shows a likely barrier, not a legal finding, so a person confirms each one.

**Likely fix.** Give each one words: visible text, an aria-label, or an alt on the image inside it \(an icon link to a cart: aria-label="Cart"\).

<details open>
<summary>6 links and buttons listed</summary>

- `/solutions/loss-control` \`\<a href="../"\>\`, on 18 pages: /solutions/loss-control, /company/partner, /solutions/intelligent-document-processing and 15 more
- `/` \`\<a href="./"\>\`, on 6 pages: /, /lines-of-business, /contact and 3 more
- `/company/press` \`\<a `` href="https://www.carriermanagement.com/features/2026/06…` ``
- `/company/press` \`\<a `` href="https://theinsurtechsummit.com/">` ``
- `/company/press` \`\<a `` href="https://www.insurancethoughtleadership.com/ai-mach…` ``
- `/company/press` \`\<a `` href="https://www.workcompwire.com/2026/04/guest-post-li…` ``

Up to 26 more may not be listed: the crawl notes the first 5 different ones on each page \(/company/press showed 31, 5 listed\).

Each line stands for every one alike on a page: / has 2 like the one listed; /solutions/loss-control has 2 like the one listed; /company/partner has 2 like the one listed; and 20 more pages.

</details>

## minor SITE-15 24 pages have no main heading

**Why it matters.** Screen reader users jump to the h1 to learn what a page is, and search engines read it as the page's subject; none, or several competing, says neither.

**Likely fix.** Give each page one h1 naming what it shows; the site's name in the header is not it.

<details>
<summary>24 pages</summary>

- `/` no h1 with words shown
- `/solutions/loss-control` no h1 with words shown
- `/company/partner` no h1 with words shown
- `/lines-of-business` no h1 with words shown
- `/contact` no h1 with words shown
- `/demo` no h1 with words shown
- `/case-studies` no h1 with words shown
- `/privacy-policy` no h1 with words shown
- `/solutions/intelligent-document-processing` no h1 with words shown
- `/solutions/intelligent-voice` no h1 with words shown
- `/solutions/claimant-experience` no h1 with words shown
- `/solutions/insurance-native-etl` no h1 with words shown
- `/solutions/customer-portal` no h1 with words shown
- `/solutions/intake` no h1 with words shown
- `/company/about` no h1 with words shown
- `/company/career` no h1 with words shown
- `/company/press` no h1 with words shown
- `/company/recognition` no h1 with words shown
- `/company/security` no h1 with words shown
- `/case-studies/tpa-document-heavy-demand-reviews-competitive-advantage` no h1 with words shown
- `/case-studies/how-msa-source-delivers-faster-more-accurate-and-lower-risk-wcmsa-outcomes-with-crosstie%E2%80%99s-ai` no h1 with words shown
- `/case-studies/optimizing-claim-adjuster-workflows-using-crosstie` no h1 with words shown
- `/solutions/claim-intelligence` no h1 with words shown
- `/case-studies/optimizing-claim-adjuster-workflows-with-crosstie` no h1 with words shown

</details>

## minor SITE-17 6 pages share a description with pages that differ

**Why it matters.** Search results show the description under the title; without one, the search engine picks a line of the page, often the menu or a cookie notice.

**Likely fix.** Give each page a \<meta name="description"\> of a sentence or two saying what it offers.

<details open>
<summary>6 pages</summary>

- `/` shares \`Crosstie helps claims organizations automate workflows, s...\`
- `/case-studies` shares \`Crosstie helps claims organizations automate workflows, s...\`
- `/case-studies/tpa-document-heavy-demand-reviews-competitive-advantage` shares \`Crosstie helps claims organizations automate workflows, s...\`
- `/case-studies/how-msa-source-delivers-faster-more-accurate-and-lower-risk-wcmsa-outcomes-with-crosstie%E2%80%99s-ai` shares \`Crosstie helps claims organizations automate workflows, s...\`
- `/case-studies/optimizing-claim-adjuster-workflows-using-crosstie` shares \`Crosstie helps claims organizations automate workflows, s...\`
- `/case-studies/optimizing-claim-adjuster-workflows-with-crosstie` shares \`Crosstie helps claims organizations automate workflows, s...\`

</details>

## minor SITE-24 2 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Content-Security-Policy.

<details open>
<summary>2 missing headers</summary>

- `/` no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- `/` no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)

</details>

## minor SITE-25 The server says which software and version it runs `(Framer/4ef7f18`\): unconfirmed \(what every free site checker reports\)

**Why it matters.** A version number tells an attacker which known holes to try, without having to look; it helps no visitor.

**Likely fix.** Turn off the version in the server's configuration \(nginx: server\_tokens off; Apache: ServerTokens Prod; PHP: expose\_php = Off\). Behind a CDN or a storage service, the header is that service's: remove or rewrite it in the CDN's response headers.

<details open>
<summary>1 header</summary>

- `/case-studies/optimizing-claim-adjuster-workflows-with-crosstie` server: `Framer/4ef7f18`

</details>

## minor SITE-29 The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## info SITE-39 9 links to other sites did not answer the crawler: unconfirmed \(many sites block automated visitors\); open each in a browser

**Why it matters.** Many sites block an automated visitor, or answer it slowly, while they answer a person: the crawler cannot tell a site that turned it away from one that is down, so this is not said as a fact.

**Likely fix.** Open each in a browser. If it does not load there either, point the link at where the page lives now, or take it out.

<details open>
<summary>9 links</summary>

- `https://www.workcompwire.com/2026/04/guest-post-life-stress-and-why-recovery-is-never-just-medical/` answered 502, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.workcompwire.com/2026/02/waypoint-mutual-launches-claimpoint-platform-powered-by-crosstie/` answered 502, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.businesswire.com/news/home/20260202560541/en/Introducing-Crosstie-Gain-Life-Rebrands-to-Expand-Workflow-Automation-Across-PC-Insurance-Operations` no answer in time, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.businesswire.com/news/home/20251106030242/en/Former-Liberty-Mutual-CIO-Gary-DeGruttola-Joins-Gain-Life-Advisory-Board` no answer in time, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.workcompwire.com/2025/07/guest-post-loneliness-epidemic-the-role-of-ai-in-supporting-injured-workers/` answered 502, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.workcompwire.com/2025/01/tycho-speekenbrink-john-peters-automating-routine-communications-in-workers-comp-claims/` answered 502, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.workcompwire.com/2025/01/tycho-speekenbrink-john-peters-reducing-paperwork-load-for-workers-compensation-adjusters-with-technology/` answered 502, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.workcompwire.com/2024/12/danielle-lisenbey-joins-gain-life-advisory-board/` answered 502, asked twice; linked from /company/press; only in a closed part of the page
- `https://www.workcompwire.com/2023/08/work-comp-college-and-plethy-launch-tech-education-initiative/` answered 502, asked twice; linked from /company/press; only in a closed part of the page

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
