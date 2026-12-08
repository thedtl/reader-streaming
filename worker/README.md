# DTL Chapter Reader — Streaming Worker

This separate Worker preserves the existing reader's token and session checks
and 90-MiB source-size extraction cutoff. Larger sources use the separate
`dtl-chapter-slicer-streaming` Cloud Run service. Its chapter-only response body
passes through without buffering or copying `Content-Length`; slicer failure
never falls back to the original full PDF.

It keeps Dropbox credentials out of the browser, signs chapter tokens, and
creates chapter-only PDF responses for the streaming reader. The existing lab
Worker and stable ToC service are not deployment targets. `/toc` routes return 404.

## Secrets

Set these as Worker secrets, not as committed files:

- `DROPBOX_REFRESH_TOKEN`: durable Dropbox refresh token for server-side access.
- `DROPBOX_APP_KEY`: Dropbox app key.
- `DROPBOX_APP_SECRET`: Dropbox app secret.
- `TOKEN_SECRET`: a separate long random string used to sign this copy's patron links.
- `STAFF_PASSWORD`: staff-only password for link generation routes.
- `SLICER_SHARED_SECRET`: existing slicer credential reused by the new copy;
  original secret bindings and services remain unchanged.
- `OPENAI_API_KEY`: existing experimental bookmarker credential, provided as a
  Worker secret for citation suggestions; never sent to the browser.

For a quick short-lived smoke test only, `DROPBOX_ACCESS_TOKEN` can be used
instead of the three Dropbox refresh-token secrets. The refresh-token setup is
preferred because Dropbox access tokens expire.

## Variables

- `ALLOWED_ORIGINS`: allowed browser origins for CORS.
- `ALLOWED_PDF_REQUEST_ORIGINS`: origins allowed to request tokenized chapter
  PDFs. In production this should be the approved PDF.js reader origin.
- `SLICER_SERVICE_URL`: the deployed `dtl-chapter-slicer-streaming` URL.

`wrangler.jsonc` targets `dtl-chapter-reader-streaming` in account
`dfe98966f4ed213d2c127b6c7a09d214`. Workers Logs are enabled with invocation logs
disabled. Automatic traces include token-bearing request URLs, so trace sampling
is zero. Enabling trace sampling requires addressing that exposure first.

## Routes

- `GET /health`
- `GET /sign?password=...&dropbox=...&start=1&end=10&chapter=...`
- `POST /batch-sign`
- `GET /analyze?password=...&dropbox=...`
- `POST /suggest-heading`
- `GET /slice/source?token=...` is a short-lived source-PDF URL that also requires
  the slicer secret; it is not a patron route.
- `GET /reader-session?token=...` returns a short-lived reader session for the
  approved PDF.js viewer.
- `GET /?token=...` returns a temporary PDF containing only the token's page
  range. Patron PDF requests must include a valid `session=...` value.

For the first proof of concept, `dropbox` can be a Dropbox API file reference
such as `/Folder/Book.pdf` or `id:...`, or a Dropbox shared link. Shared links
require the Dropbox app permission `sharing.read`.

Do not put Dropbox API tokens or secrets in the browser-facing reader. Signed
reader tokens keep the Dropbox file reference encrypted.

Staff bookmark extraction can still use `/analyze` to let PDF.js inspect the
original bookmarked PDF. Patron links use `/?token=...`, which assembles a
chapter-only PDF before sending bytes to the browser.

To make copied URLs harder to reuse, the long-lived chapter token is not enough
to fetch PDF bytes. The PDF.js viewer first asks `/reader-session` for a
short-lived session, then PDF.js uses `/?token=...&session=...` internally.
Tokenized PDF requests must also come from an allowed reader origin. A raw Worker
URL pasted into a new tab should fail even when the token itself is valid.

For patron tokens, the original source page range is encrypted in the private
token payload. The public token range is rewritten to `1..chapter length` so the
reader works against the temporary chapter-only PDF, not the source PDF's page
numbers.

## Citation metadata

Capitalization release (2026-12-08): source `4f897a6` is deployed as
`47092c55-ab73-4898-82b1-80450012d6db` at 100%. All 81 Worker checks pass;
runtime, bindings and handlers match the prior version. Health/auth/CORS pass.
Only metadata formatting changed; no PDF, fresh AI request or stable-service action.

Observed English series designations such as NUMBER TWO display as no. 2;
letter suffixes and Roman numerals remain intact. An unresolved publisher stays
empty and gets a review note, even if its evidence quotes a copyright holder.
Copyright ownership alone is not a publisher observation. Missing cities need
no placeholder under Chicago 18. These changes reuse the existing scan; they
do not perform catalog lookups or claim newly measured reading accuracy.

Automatic English title/subtitle and series casing preserves exact observed acronyms and
Roman numerals, not ordinary words printed in capitals for emphasis. Raw scan
fields and manually edited citations stay unchanged; no extra AI call is added.
Series language and acronym observations are independent of the book title.
Non-English titles/series use sentence case with exact words classified in the
same scan as requiring prose capitals (proper names, German nouns, etc.). Unknown
language or unresolved classifications retain observed casing for manual review;
never add accents, infer subtitle boundaries or reconstruct hidden name spelling.

The same automatic display boundary also covers contributors, responsibility
credits, publisher/place names, editions and series-number labels. Ordinary
capitalized typography is not acronym evidence; per-field acronym observations
come from the existing scan. Preserve initials, numeral suffixes, raw readings
and manual citation edits; do not recase an assembled citation.

Released 2026-11-05: metadata scanning uses `gpt-5.6-luna` through OpenAI's
Responses API, matching the experimental bookmarker's model and credential.
It sends the same capped page images and citation prompt in one request, with
high image detail/reasoning, a 12,000-token output ceiling, a 300-second timeout,
`store: false`, and a strict schema for the existing fields. Incomplete/refused
responses and transport failures leave manual citation entry available. There
is no Gemini fallback. No new scan or reading-accuracy claim is implied by the
mocked transport tests. All 61 Worker tests pass. One real Responses API check
using a supplied title-page text excerpt completed in 12.649 seconds with the
expected contributor/title/series structure (3,727 input and 1,219 output tokens,
including 1,034 reasoning tokens). This checks integration, not image-reading
accuracy. Dry-run bundle comparison confirms reader/slicer/routes and library
bytes match the deployed version outside this metadata module. Source `ebe2f59`
is deployed as `4f588ad4-1361-4360-b9be-7eabd16c2895` at 100%, with the existing
bookmarker key copied directly into an encrypted `OPENAI_API_KEY` binding.
Live code matches the tested bundle; health, CORS, unauthorized-request rejection
and streaming ToC-route exclusion pass. Existing runtime, bindings and trace
settings are preserved; the old Gemini key is retained but unused. No new key,
account, GCP secret, IAM grant, PDF processing or Cloud Run change.

Released 2026-10-22: the same metadata request explicitly preserves
compound surnames and historical/locative names instead of assuming the final
word is a surname. Removed fallback surname inversion and two older repairs
that deleted `and/&` to join initials/names; malformed returned names now remain
for staff correction, not silent repair. Up to four bounded warnings reach the
existing response note. Current-volume cataloging may corroborate series/volume
(including letters), not override title-page identity or turn classification
numbers into volumes. Model, image coverage, request count and bindings are
unchanged. All 38 focused metadata tests pass with mocked inference; fresh
reading accuracy and latency remain unmeasured. Source `90ce3bc` deployed as
`85fb013d-0e71-43fb-b0b3-379899a00728` at 100%; runtime/binding metadata match
the prior version. All 46 Worker and 34 generator tests pass; health/auth/CORS
pass. Generator source `dc96446` is published and byte-matches the tested page.
Packaging reused installed Wrangler 4.103.0 and bundled pdf-lib 1.17.1 without
installing packages. No fresh AI scan, PDF access or original-service change.

Released 2026-10-14: the existing read requests consistent Chicago volume/edition
abbreviations, retaining observed letter suffixes and meaningful edition qualifiers.
Numbered series and multi-volume works remain distinct; missing details are omitted.
Exact visible evidence is unchanged. Prompt tests do not prove model adherence.
Source `a7c88be`, deployed version `6a44742e-aa81-4ee5-abdc-5c99d1d101c0` at 100%.
All 40 Worker and 27 generator checks pass; health/auth/CORS pass. Nonsecret
binding metadata, secret binding names, handlers and runtime match the prior
version. The generator's published source `b68b45e` matches the tested page.
No new model call, PDF access, credential change or ToC-service update.

Commentary roles (released 2026-10-14): a scholar credited
with a commentary's introduction, translation and notes is cited as its author,
not automatically as translator. The supplied Esther title page supports
`Moore, Carey A. Esther. The Anchor Bible.` No volume is inferred or missing-volume
notice added. Preserve the complete credit as evidence. Genuine translated
editions retain separately observed author/translator roles; the same phrase
does not make every annotated translation a commentary. This clarification uses
the existing scan, with no added pages or AI calls. Mocked tests verify the
instruction and formatting handoff, not fresh model accuracy.

Worker source `66bde7b` was deployed as `87e3900b-521e-4a17-96b9-30e3b5bb08b1`
at 100%; streaming generator source `c933331` is published. All 66 offline checks
pass. Served UI bytes match and its actual formatter preserves the Moore example;
health, authentication rejection (401) and Pages CORS pass. The first live check
incorrectly expected 403 instead of the existing 401; corrected the check only.
Runtime settings and binding names match the previous version. No new AI scan,
PDF download, stable-service change or storage change; temporary dependency link
removed without an install. Original reader/generator and ToC services untouched.

The existing scan distinguishes an original collected-work author, volume
editors, and general/series editors. Preserve the volume-specific title, number
and title date span; role formatting must not promote an editor over an author.
Only explicit page locators such as `(Page 4)` are stripped, not title years.
These changes add no pages or model calls. Mocked regression tests check prompt
delivery and citation assembly, not fresh model-reading accuracy.

2026-10-08 correction: the God Who Creates scan contains hidden
OCR such as `P. BBovx`, while PDF 3 visibly credits William P. Brown and
S. Dean McBride Jr. PDF 4 dates this book to 2000; 1989 belongs to the quoted
NRSV. A bounded replay of the exposed OCR lines reproduced the reported wrong
name/title/date through the heuristic fallback. The original API response was
not retained, so the reason that run fell back is not established.

Remove the Worker and browser text-layer citation builders and their overrides
of image readings. The previous overrides addressed real contributor/title
mistakes, but unreliable OCR cannot repair them: missing supported core fields
or an edition-only title now needs manual review. Read complete visible title,
credit and publication blocks in the existing single call, for every script.
Failed/incomplete scans leave metadata editable and chapter links available;
they never appear as successful invented citations. No model or page-count change.
All 40 Worker and 20 generator checks pass with mocked inference. The initial
full-suite attempt lacked local pdf-lib; the rerun used the already bundled
matching 1.17.1 package without installing anything. Fresh AI accuracy is untested.

Released 2026-10-08: Worker source `d83d61a`, version
`ea580e80-5096-4528-8790-9e70da8b8a4a` at 100%; generator `db85cde`.
All 60 offline checks pass. Published generator bytes match the tested source;
live health, authentication rejection and Pages CORS checks pass. Wrangler
4.103.0 matches the project pin; packaging reused bundled pdf-lib 1.17.1 through
a temporary dependency symlink, without an install or lockfile change.
Runtime variables, secret binding names and compatibility date are unchanged.
No fresh AI scan, PDF download, storage change or stable-service change ran.
Existing citations/manual edits are not rewritten; rescan or edit them explicitly.

Released 2026-10-06: Worker source `4238114`, deployed version
`f27d5cd7-8833-45d8-bf81-8be91fc47f0f` at 100%; generator `ba27d15`.
All 28 Worker and 13 generator checks pass. Published generator bytes match the
tested source; its live form preserves the reported Wesley title and initials.
Health, authentication rejection and Pages CORS pass. Existing variables,
secret bindings and compatibility date are unchanged. No fresh AI scan ran;
original reader/ToC services, PDF delivery and existing files are unchanged.

## Chapter PDF filenames

Removed in this release at the user's request: metadata extraction no longer requests or
returns a multi-volume chapter-filename label. Actual volume information remains
in citations. This does not change the ToC Creator's full bookmarked-PDF filenames.
Existing optional signed `fn` values and filename headers remain supported so
previously generated links keep working. Download permissions and ranges are unchanged.

Released 2026-10-07: Worker source `8cd177f`, version
`262bc981-3ddf-4a33-be7c-101bbcce9634` at 100%; generator `e698c17`.
All 50 offline checks pass. Published generator bytes match the tested source;
live health, authentication rejection and filename-header CORS checks pass.
Variables, secret binding names and runtime compatibility date are unchanged.
No fresh AI scan or patron download was run; old links and services are unchanged.

## Local check

Edition retention (released 2026-11-04): the same scan now returns its supported
`edition` separately for the generator's short display. Keep the current copy's
observed edition, including revised/expanded and non-English forms; do not infer
one from a printing, year, volume or cited source edition. If the polished heading
omits it, insert the supported designation at an identifiable title/responsibility
or publication boundary, preserving the heading's names and title. Equivalent
abbreviations do not duplicate it. If no safe boundary exists, retain the heading
and explicitly request manual edition placement. Missing facts stay absent.
No extra AI call or image read. All 59 Worker checks pass, including 51 metadata
checks; these exercise the handoff and formatting, not fresh model-reading accuracy.
Syntax and Wrangler dry-run packaging pass using the already bundled pdf-lib
1.17.1 via a temporary symlink, without installing dependencies or changing the lockfile.
Worker source `c748230` is live as version
`a4dc8daa-645f-4afc-a2ea-832ef2a7a05c` at 100%. All 10 binding definitions,
runtime compatibility/usage model and handlers match the prior deployed version.
Health, missing-password rejection, Pages CORS and absent ToC bridge checks pass.
No fresh metadata scan, PDF processing, new credentials or stable-service changes.
Temporary packaging files and the dependency symlink were removed after verification.

First-contributor formatting (released 2026-10-23): the existing metadata
scan returns optional observed `firstContributor` name components for the first
leading modern Latin-script contributor. The generator may use these only for
Short Display surname-first formatting when they match the citation's complete
first name. Compound family names stay whole; historical/locative, corporate,
non-Latin and uncertain names stay unsplit. Missing/invalid components return null,
without changing the bibliography or note. The same request must return the full
title including its subtitle, matching the title span in the heading. No extra
page scan, provider call, model change or new storage; mocked tests exercise the
response handoff, not fresh reading accuracy.
Source `f0b27da` is live as `4ce14a2c-770d-4504-ba69-59e0a8da6e79` at 100%.
All 52 Worker and 43 generator checks pass. Health/auth/CORS pass; binding names,
non-secret variables and runtime metadata match the prior version. The deployment
check's expected auth status was corrected from 403 to the existing 401 contract;
no runtime correction was necessary. Generator `a63b622` is published and matches
the tested HTML. No fresh scan, PDF request or original-service change.

Title italics update (2026-10-22): `/suggest-heading` also returns `title`, using
the separately supported title already present in the existing AI response.
No prompt, schema, model, provider call count or citation-heading change. Missing,
unsupported or non-string titles and unavailable headings return an empty title.
The generator requires an exact unambiguous match or an explicit manual selection;
it must not derive italics from name punctuation. All 49 Worker tests pass.
Source `20c3569` is deployed as `891fec3a-d1a9-4834-89dc-ffa05e8f3b27` at
100%; generator `1f50bd0` is published. All 88 combined checks pass, with live
health/auth/CORS and unchanged runtime/binding metadata. No fresh AI calls.

```sh
npm ci
npm run check
npm test
```

## Deploy later

Wrangler is pinned locally at 4.103.0. Deployment and secret setup must target
the new Worker explicitly; do not deploy until its secrets are ready.

```sh
npx wrangler deploy --config wrangler.jsonc
```

## Metadata consistency — 2026-11-30

The same single Luna request returns supported bibliographic fields, with observed
language/acronym context; code assembles one citation and returns `citationParts`
for the generator. This replaces the conflicting freeform heading, which formerly
protected against noisy support fields but could also override dates or invent an
imprint. Missing title/contributor leaves manual entry available; no OCR reconstruction.
The selected edition's publication year must occur in its supporting statement;
later unchanged printings do not automatically replace it. Exact acronym tokens,
compound surnames, edition/volume suffixes and punctuation survive display formatting.
72 offline Worker tests pass, including reader controls. No extra request, image
coverage change, provider call or measured claim about fresh reading accuracy.

## Contributor scope and name preservation — 2026-12-01

Series/set-only editorial credits are explicitly excluded from contributor and
responsibility fields. A separately established current-book/volume responsibility
is retained, including a genuine volume General Editor or another role held by the
same person. No person/series blacklist or extra inference request is added.
Responsibility formatting now preserves names when no by/par boundary is observed;
the streaming generator's matching formatter uses the same rule. The prior whole-line
sentence-casing fallback lowercased proper names and initials. 73 Worker and 52
generator checks pass; mocked scope controls do not prove a new image read is correct.

## Title/subtitle capitalization — 2026-12-01

Apply English display casing separately across existing colon-space boundaries.
A mixed-case subtitle no longer makes an ALL-CAPS main title look like acronyms;
exact observed acronyms, Roman numerals and numeric references stay intact.
No provider/schema change, extra call, raw-reading repair or manual-edit change.
73 Worker and 53 generator checks pass, covering both capitalization directions,
ASCA/LXX, full title italics and manual edits; these are formatting/transport tests.
