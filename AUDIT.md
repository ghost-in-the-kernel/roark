# Automated site review: roark.ai

63 pages of `https://roark.ai`, read on 2026-12-20 by Suite Builder's crawler in a real browser, logged out, as a first-time visitor sees them. Nothing was sent, bought or signed in to. This review reads the public site as it is served. It also observes the site's own security guards, as a visitor's browser sees them. It sends nothing and attacks nothing.

**0 major, 0 minor.** Not counted above: 2 minor and 1 info findings marked unconfirmed \(SITE-24, SITE-29, SITE-40\), listed last \(security headers and security.txt: what every free site checker reports; other sites may turn an automated visitor away\). Major: lets a visitor or a search engine down now. Minor: worth fixing. Info: said for the record; counts against nothing. Each finding lists every page the read saw it on; the read is a sample of a big site, so a finding can reach further than it lists.

## What this review checked

Of 41 checks, 38 ran on this crawl; 3 could not be confirmed.

<details>
<summary>The checks, by kind</summary>

Pages and links (11 of 12 ran)
- Pages that answer an error yet draw content
- Links that answer an error
- Links that redirect before they arrive
- Page titles that are shared or missing
- An address that cannot exist but answers as a page
- Chains of redirects
- Images that do not load: 60 of the 144 images seen were asked, the site's own first
- Links that send visitors from https to http
- Links to other sites that lead nowhere: 100 of the 219 addresses seen were asked, the most linked first
- Links that answer an error on purpose
- Links to other sites that did not answer the crawler: 100 of the 219 addresses seen were asked, the most linked first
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

Loading and speed (5 of 7 ran)
- Scripts, style sheets and data requests that fail to load
- Errors thrown by the site's own scripts
- Pages slow to answer or to load
- Requests over plain http from an https page
- Requests to other sites' hosts that fail: not confirmed
- Pages that did not finish loading: not confirmed
- What failed for the crawler on other sites, or from no known source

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

The sitemap lists 131 addresses. Every one of them is linked from a page the crawl read. By kind of address:

- `/blog/*` 97 listed, 28 read, 69 linked but not read
- `/*` 16 listed, 16 read, 0 linked but not read
- `/industries/*` 8 listed, 8 read, 0 linked but not read
- `/product/*` 4 listed, 4 read, 0 linked but not read
- `/careers/*` 3 listed, 3 read, 0 linked but not read
- `/customers/*` 2 listed, 2 read, 0 linked but not read
- `/` 1 listed, 1 read, 0 linked but not read

A page linked but not read was left by the page limit or because its kind had enough samples; a crawl with a higher page limit reads more.

## Minor · SITE-24: 4 security headers no page sends: unconfirmed \(what every free site checker reports\)

**Why it matters.** Each header closes off one way the site could be misused \(a downgrade to http, a script slipped in, the site framed in another to trick a click, a file's type guessed from its content\). A missing one is a weaker defence, not a sign the site has been attacked; security reviews ask for them, and each costs a line of server configuration.

**Likely fix.** Add the missing headers in the web server or the CDN \(one setting each\), starting with Strict-Transport-Security.

<details open>
<summary>4 missing headers</summary>

- no page of the site sends Strict-Transport-Security \(without it, browsers are not told to keep to https\)
- no page of the site sends Content-Security-Policy \(without it, nothing limits which scripts a page may run\)
- no page of the site sends X-Frame-Options or frame-ancestors \(without it, another site can frame the page to trick a click\)
- no page of the site sends X-Content-Type-Options: nosniff \(without it, a browser may guess a file's type from its content\)

</details>

## Minor · SITE-29: The site publishes no security.txt, the file that tells security researchers whom to contact: unconfirmed \(what every free site checker reports\)

**Why it matters.** Researchers who find a security problem look for /.well-known/security.txt to know whom to tell \(RFC 9116\); without it they may not report it, or report it publicly.

**Likely fix.** Publish /.well-known/security.txt with a Contact line \(an email address or a form\) and an Expires line.

<details open>
<summary>1 address</summary>

- `/.well-known/security.txt` answered 404

</details>

## Info · SITE-40: 63 scripts and style sheets from other sites' hosts did not load on 63 pages, as seen by an automated visitor: unconfirmed \(other sites may block automated visitors\); check in a browser

**Why it matters.** Another site's script or style sheet \(a video player, a widget, an analytics tag\) failed while the crawler read the page. Many such services refuse or slow an automated visitor while they serve a person, so this is not said as a fact about the site; when it also fails in a browser, the part of the page that uses it does not work.

**Likely fix.** Open the page in an ordinary browser with the developer tools' network tab and console. If the request fails there too, check the embed's address and the account with that service, or remove the embed.

<details>
<summary>63 pages</summary>

- `/` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/dpa` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/customers` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/evals` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/build` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/pricing` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/security` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/partners` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/about` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/careers` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/brand-kit` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/privacy` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/terms` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/product/simulation` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/product/post-call-analysis` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/product/human-review` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/product/self-improvement` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/healthcare` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/finance` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/insurance` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/home-services` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/real-estate` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/hospitality` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/retail` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/industries/customer-support` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/roark-v2` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agents-mcp-servers` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-preemptive-generation-voice-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/careers/ai-voice-engineer` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/customers/strala` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/careers/product-engineer` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/order-form` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/responsible-ai` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/careers/founding-account-executive` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/customers/seek-pass` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/your-voice-agent-vendor-cannot-be-your-qa` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-outbound-ivr-navigation-voice-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/two-minute-voice-agent-qa-gap` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agents-that-quote-prices` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/vendor-simulations-arent-your-acceptance-test` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-ai-collections-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/red-teaming-voice-agents-prompt-injection` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-async-tool-calls-in-voice-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/containment-rate-is-not-resolution-voice-ai` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agents-unstable-asr-partials` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/how-to-test-retell-ai-voice-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agents-fnol-insurance-claims-intake` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/roark-vs-bluejay` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/voice-ai-benchmarks` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agents-code-switching` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-full-duplex-voice-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/leaderboard-is-not-your-voice-agent-benchmark` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agents-audio-decision-layer` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agent-medication-name-pronunciation` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-alphanumeric-capture-voice-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/roark-vs-hamming` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-llm-authored-audio-tags-voice-ai-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-voice-agents-background-noise` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/testing-hangup-voice-ai-agents` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)
- `/blog/containment-rate-isnt-a-launch-metric` 1 request: b2bjsstore.s3.us-west-2.amazonaws.com/b/LNKLDHP2ZPOJ/LNKLDHP2ZPOJ.js.… \(ERR\_BLOCKED\_BY\_ORB\)

</details>

Read by Suite Builder's crawler, which identifies itself in its User-Agent and obeys robots.txt.
