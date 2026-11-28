# Guest photographs at an event — research and recommendation

*Research date: 10 September 2026. Written against Revelle Société's actual stack as it
stands today, not a generic one.*

**Status: research. Nothing here is built. Nothing here is committed.**

A note on how to read this. Every factual claim is marked. **[verified]** means I fetched
the page this session and it said that; the URL and the page's own date are in the Sources
section. **[prior]** means I am telling you something I believed already and could not
confirm this session — treat those as leads to check, not as findings. **[inference]**
means I reasoned from two verified facts to a third thing, and you should read the
reasoning before trusting the conclusion.

One correction to the brief before anything else. The brief said "Cloudflare sits in front."
That is true but not in the way it sounds. `revellery.com`'s nameservers are GoDaddy's
(`ns19/ns20.domaincontrol.com`), and the response headers carry `server: cloudflare` and a
`cf-ray` — which is **Render's** Cloudflare, used for its DDoS protection, not a Cloudflare
zone anyone at Revelle can log into. **[verified]** Render documents this: *"We're using
Cloudflare's industry-leading DDoS protection infrastructure behind the scenes, and you
don't have to do anything to benefit."* **[verified]** The practical consequence is that
there is no Cloudflare dashboard here — no WAF rules, no cache rules, no zone rate
limiting, no Cloudflare Images through the zone. Anything Cloudflare-shaped in this
document has to be bought and wired up deliberately. It is not already there.

**Contents**

| | |
|---|---|
| **§1** | The recommendation |
| **§2** | The simplest possible version — what to build for one party next month |
| **§3** | What the guest sees, and the one thing that will go wrong |
| §4 | The join mechanism — QR, link, NFC, shared albums, compared on guest effort |
| §5 | The upload path — `accept` as a codec switch, HEIC, presigned uploads, resumability, video |
| §6 | Storage and cost, with 2026 figures |
| §7 | Consent, moderation, retention, deletion — the parts that hurt |
| §8 | Link security — what an unguessable URL does and does not protect against |
| §9 | The second choice, and the third |
| §10 | What shipping products actually do in 2026 |
| **§11** | The decisions that are yours, not mine |
| §12 | Sources |
| §13 | Confidence register — what is *not* verified |

If you read three sections, read **§1, §2 and §11**.

---

## 1 · The recommendation, in one paragraph

**Build a per-event capability URL that opens a page with one big button, which opens the
phone's own photo picker, and upload the selected files straight to Cloudflare R2 with
presigned URLs. Convert and thumbnail on the existing in-process job runner. Show guests a
gallery they can see without doing anything. Do not ask for a name, an email, a code, or a
tap they do not need.**

That is the whole design. The rest of this document is the evidence for it and the places
it gets sharp.

The second choice, if that is wrong, is in §9.

### Why this one

Three constraints do most of the deciding.

**The guest cannot have an account, so the link *is* the account.** Every alternative to a
capability URL — an emailed code, a PIN on a card, a "join event" step — adds a moment
where a person at a party gives up. The link carries the authority. That is a real
security posture with real holes, and §8 says honestly what they are.

**The phone's own photo picker is the only upload UI a drunk person already knows how to
use.** A plain `<input type="file" multiple>` opens the native picker on both platforms.
No custom gallery, no camera view, no permission dialogue you wrote. The guest has used
this exact screen a thousand times. Anything you build instead is worse, and that is not a
pessimistic reading — it is what "super super simple" means when you take it literally.

One detail on that input is worth putting in the summary rather than burying in §5,
because it is the highest-leverage line of code in the whole feature: **write
`accept="image/jpeg,image/png"`, not `accept="image/*"`.** On iOS the `accept` attribute is
not a filter, it is a *codec switch* — `image/*` makes the phone hand you the original
HEIC, and a restricted list makes it hand you a transcoded JPEG. **[verified from WebKit
source]** That one attribute deletes most of the HEIC problem before it starts.

**Object storage with free egress is the only sane place for the bytes, and Revelle has
none today.** Both existing image pipelines in this repo store bytes as `bytea` **inside
Postgres**, on a `basic-256mb` plan, with no mounted disk and no S3 SDK anywhere in
`package.json`. That precedent works for seven member photographs per application. It does
not survive guest event photography — §6 does the arithmetic. This is the largest new
piece of infrastructure the feature needs, and there is no existing answer in the codebase
to reuse.

### The guest's actual path, tap by tap

1. Points phone camera at a QR code on the table. A banner appears. *(0 taps — iOS and
   Android both scan QR from the stock camera app.)* **[prior]**
2. Taps the banner. Safari opens the event page. **(1 tap)**
3. Page says the event's name and one button: **Add your photographs**. Taps it. **(2)**
4. The system photo picker opens. Selects photos. **(3, plus selection taps)**
5. Taps *Add*. Uploads begin with visible thumbnails and progress. **(4)**

Four taps and a photo selection. The page never asked who they were. There is no step 6 —
the guest does not confirm, does not name themselves, does not press "submit". The upload
starting *is* the submit.

The one deliberate extra: a **first-time-only** consent line, shown once above the button,
not as a dialogue to dismiss. §7 covers what it should say.

---

## 2 · The simplest possible version

*Separate from the full design, because the full design is not what you should build for one
party next month.*

You have a party in October. Here is the smallest thing that works, in rough order of how
much you'd have to build.

### Option 0 — build nothing at all

Print a QR code pointing at a **Dropbox file request** or equivalent hosted upload form,
and download the folder the morning after.

This works: Dropbox states *"Anyone can send a file to you, whether they have a Dropbox
account or not,"* with a 2 GB per-file limit on Basic/Plus/Family. **[verified, help page
updated 15 May 2025]** The destination folder is private by default. (Note that the feature
page moved into the help centre; the old marketing URL now 404s.)

A hosted form behind a QR is a one-evening setup, costs nothing, and answers the only
question that matters at this stage — *do people do this at all?* — before you spend a month
on infrastructure.

Two costs. It looks like Dropbox: for a company whose entire product is that the evening is
designed, handing guests a generic upload form is a brand failure, and you may decide that
alone disqualifies it. And **guests cannot see each other's photographs**, which removes
most of the reason anyone uploads. That makes this a test of the *mechanics*, not of the
*feature*.

An alternative worth pricing against your own time: **buy one event from a competitor for
$39–$49 and watch real guests use it.** §10 lists them. The category's entire business model
is a one-time per-event fee, so a single party costs less than an afternoon of your time and
you would learn what the flow actually feels like in a room.

### Option 1 — the smallest thing that is actually Revelle

Roughly a week of work, and it is a genuine subset of the full design rather than a
throwaway:

- **One new table.** An `event_upload_link` row per occasion: `revelle_id`, a 128-bit
  random token, `expires_at`, `revoked_at`. No per-guest tokens. One link for the party.
- **One page** at `/moments/[token]` — a server-rendered page, styled in the occasion's
  world tokens, with the consent line and one file input. The naming matters: `/apply/photos`
  is already taken and already means something else entirely (design evidence from the
  member, read by a VLM). Do not overload the word.
- **One route handler** that takes the multipart POST, validates, and writes. Reuse
  `checkUpload` / `sniffImage` / `sha256Hex` from `src/lib/desk/images.ts` — house rule 21
  says a security decision has one implementation, and that door is already written.
- **Storage: R2 from day one.** Not Postgres `bytea`. This is the one place I would not cut
  the corner, because migrating bytes later is the expensive kind of rework and adding the
  S3 SDK now costs an afternoon. R2's free tier is 10 GB-month, 1M Class A and 10M Class B
  operations. **[verified]** One party fits inside the free tier with room to spare.
- **Conversion on the existing job runner** (`src/lib/jobs/`), which already exists in-process
  with a `job` table, leases and backoff. Do not build a new worker.
- **The gallery is the same page.** After upload, the page shows what's been added. Same
  token, same URL. Nothing to navigate to.
- **Moderation is the host, after the fact.** No pre-approval queue. A host-only view with
  a *remove* button on each photo. See §7 for why *after* rather than *before* is not
  merely the lazy choice.

- **`accept="image/jpeg,image/png"` on the input**, not `image/*`. One attribute, and iOS
  converts HEIC to JPEG on the phone for free. §5.1 is the whole argument; it is the cheapest
  correct decision in this document.
- **Strip GPS, keep orientation.** Call `.rotate()` before resizing so orientation is baked
  into the pixels, and drop location metadata. §7.7 explains why both halves matter and cites
  the person who had to re-upload 10 GB after getting it wrong.

Two pieces of paperwork that cost almost nothing and are much harder to add retroactively:

- **Designate a DMCA agent with the Copyright Office. $6, renewable every three years.**
  **[verified]** It is a precondition of § 512(c) safe harbour and takes an afternoon (§7.5).
- **Write the abuse-report route and point a real inbox at it.** Under 18 U.S.C. § 2258A you
  have no duty to *look*, only a duty to act once you *know* — which makes the report route,
  not a scanner, the thing that actually matters (§7.4).

What Option 1 deliberately does **not** have: per-guest attribution, guest self-delete,
resumable uploads, video, automated NSFW scanning, face grouping, download-all, or a
retention timer. Every one of those is in the full design and none is needed to find out
whether the thing works at one party.

---

## 3 · What the guest sees, and the one thing that will go wrong

The failure mode is not the upload. It is the **venue wifi**, and it is worth stating
plainly because it shapes §5.

A guest selects twelve photographs. Each iPhone original is three to four megabytes
**[prior]** — call it forty megabytes over a congested guest network shared by everyone
else at the party doing the same thing. On a good connection that is fifteen seconds. On a
bad one it is four minutes, and the guest locks their phone at ninety seconds, and on iOS
that suspends the page.

Two mitigations, and I would do both:

- **Compress in the browser before uploading.** Resizing to a 1600px long edge before
  sending turns a 3.5 MB original into roughly 400 KB — an order of magnitude less to
  push through the venue's wifi. The existing code already uses a 1600px long edge and
  480px thumb for the desk image bank, so the numbers are house numbers.
- **Never make the guest wait for completion.** The page should show the thumbnail
  immediately from the local `File` object and let uploads finish in the background.
  Perceived speed is the product here.

And one thing that will *not* save you: **Background Sync is not supported in Safari (v3.1
through 27) or iOS Safari (v3.2 through 26.6), and Background Fetch is Chromium-only.**
**[verified]** If the guest locks their phone mid-upload, the upload stops. Design for
resumption on return, not for completion in the background — and say so to the guest in one
short line rather than letting them discover it.

---

## 4 · The join mechanism — how a guest gets from the room to the upload

Ranked by guest effort, which is the only ranking that matters here.

| Mechanism | Guest effort | Host setup | Verdict |
|---|---|---|---|
| **QR on printed matter** | Point camera, tap banner. **1 tap.** | Revelle already prints things. The code goes on a place card, the menu, or a table tent. Zero marginal cost. | **This is the answer.** |
| **Short link, spoken or printed** | Type ~20 characters, badly, in a dark room. | Needs a short domain and a redirector. | Necessary **fallback**, never the primary. |
| **NFC tag on the table** | Tap phone to tag. **1 tap**, arguably 0. | Buy tags (~$0.30 each **[prior]**), write a URL to each, place them. Per-event physical labour. | Charming, unreliable. See below. |
| **Apple/Google shared album** | Varies wildly; often requires the platform account. | Free, but platform-locked. | See below. |
| **Airdrop / "drop it to the host"** | Several taps, host must be present and awake. | None. | Does not scale past ten guests. |
| **Web Share Target** (share sheet → your app) | 2–3 taps, *after* installing a PWA. | Needs a PWA the guest installs. | Disqualified — installation is an app by another name. |

### Why QR, specifically

Both iOS and Android scan QR codes from the **stock camera app** with no separate scanner
app — a banner appears and one tap opens the browser. **[prior — this is long-settled
behaviour rather than something I re-verified this session, but it is the assumption every
shipping event-photo product makes.]** A QR code on a place card is also the only mechanism
on this list that Revelle is *already producing the medium for*: the house prints things, in
the occasion's world tokens, and a code can be part of the design rather than stapled onto
it.

Two design notes worth writing down now:

- **Print the short link under the code.** Some guests will photograph the QR rather than
  scan it; some will be handed the card by someone else. The human-readable fallback costs
  one line of type.
- **One code per party, not per guest.** Per-guest codes buy attribution, but they cost the
  host a per-guest print run and they break the moment someone hands their card to a
  friend. §7 discusses whether attribution is worth that; my view is that it is not, and
  that device-local identity gets you most of the benefit for none of the cost.

### Why not NFC

**Web NFC is not supported in Safari or on iOS at all** — caniuse shows no support across
every tested version through 26.6, with support only in Chrome for Android from v152, and
44.02% global usage. **[verified]** Firefox and Safari have formally opposed the API.
**[verified]**

That kills NFC as a *browser API*, but it is not the whole story, and the distinction
matters: a **passive NFC tag carrying a URL** is read by iPhones natively — background tag
reading surfaces a notification that opens the URL in Safari, with no app and no Web NFC
involved. **[prior — I could not verify this session; Apple's Core NFC documentation did
not render usefully via fetch. Verify before shipping anything that depends on it.]** So
NFC tags remain *possible*; they are just an unreliable second channel with per-event
physical labour and a hardware cost, and older phones without background tag reading fail
silently, which is the worst way to fail at a party.

### Why not Apple or Google shared albums

The honest reason is control, not capability. An Apple Shared Album or a Google Photos
shared album is free and well-built, but it moves the evening's photographs onto a platform
that (a) requires a platform account from at least some participants in order to
*contribute*, (b) renders in that platform's chrome rather than the occasion's, and (c)
leaves Revelle with no ability to set retention, deletion or consent policy. For a product
whose proposition is *the evening was designed*, handing the record of it to Apple's UI is
a strategic choice rather than a technical one.

*(A parallel research pass on what shipping event-photo products actually do — including
exactly which of them require accounts despite advertising "no app" — is summarised in §10.)*

---

## 5 · The upload path

This is the longest section because it is where the "super super simple" requirement meets
the parts of the platform that do not care about it. One finding here is worth more than
the rest of the document combined, so it goes first.

### 5.1 · The single highest-leverage decision: the `accept` attribute is a codec switch

Everyone writes `accept="image/*"`. On iOS that is the wrong choice, and the reason is
buried in WebKit's source rather than in any documentation.

iOS decides whether to hand your page the **original HEIC** or a **transcoded JPEG** based
on whether `accept` restricts the image types. The logic lives in
`WKFileUploadPanel.mm`'s `_preferredAssetRepresentationMode`, and `accept="image/*"` maps
specifically to `UTTypeImage`, which selects *original format*: **[verified — WebKit trunk
source, fetched 2026-09-10]**

| `accept` value | iOS representation mode | What your JavaScript receives |
|---|---|---|
| absent, or `*/*` | `Current` | the original **`.HEIC`** |
| **`image/*`** | `Current` | the original **`.HEIC`** |
| `image/jpeg,image/png` | `Compatible` | a **transcoded JPEG** |
| `.jpg,.png` | `Compatible` | a **transcoded JPEG** |
| `image/heic` *(only)* | `Compatible` | a **JPEG** — you asked for HEIC and got JPEG |

That last row is a known, still-open WebKit bug (239001, filed 2022, radar
rdar://problem/91807745, status NEW). **[verified]** The conditional behaviour itself is
recent: before the fix for WebKit bug 267277 (resolved 2024-03-05, commit `275726@main`),
**iOS converted HEIC to JPEG unconditionally**. **[verified]** Which Safari release carried
that commit is **[prior — believed 17.5 / May 2024, not confirmed]**, and the practical
consequence is benign: on older iOS you get JPEG either way.

**So: write `accept="image/jpeg,image/png"` and the HEIC problem largely disappears at zero
cost.** The phone does the conversion, on the phone, using hardware the guest already paid
for. No WASM decoder, no server-side libheif, no patent question. This is the cheapest fix
available anywhere in this document and it is one attribute.

Two caveats, both honest:

- The behaviour is gated on an `@optional` delegate method,
  `fileUploadPanelPhotoPickerPrefersOriginalImageFormat:`, whose implementation could not be
  located this session. If Safari does not implement it or returns `NO`, the mode is
  `Compatible` — i.e. always transcode — which is still the outcome we want. **[verified
  that the gate exists; unverified which way Safari answers]** **Test on a real iPhone set
  to *High Efficiency* before shipping.**
- Restricting `accept` also greys out non-matching files in the picker. That is a feature
  here, not a cost.

**You still need a server-side HEIC path as a safety net**, because `accept` only governs
iOS: Android phones that write HEIF (some Samsungs, when configured) hand you `.heic` with
no conversion **[prior]**, and desktop drag-and-drop of a `.heic` bypasses the picker
entirely.

### 5.2 · Why HEIC has to be dealt with at all

**No browser except Safari can display it.** caniuse (data currency August 2026, 14.63%
global) shows HEIF supported in Safari 17.0+ and iOS Safari 17.0+, and **not supported** in
Chrome through 155, Firefox through 158, Edge through 152, Opera, or Samsung Internet. The
stated reason: the format is *"complex and expensive to license."* **[verified]** For
contrast, **AVIF is at 95.36% global** — Chrome 85+, Firefox 93+, Edge 121+, Safari 16.4+,
iOS Safari 16.0+. **[verified]**

Translation: an unconverted HEIC in your gallery is invisible to every Android guest at the
party.

Server-side conversion options, all verified this session:

| Tool | Decodes HEIC? | The catch |
|---|---|---|
| **`sharp`** (already a dependency, v0.35.3) | **Not in the prebuilt binary** | Prebuilt input formats are *"JPEG, PNG, Ultra HDR, WebP, AVIF, TIFF, GIF and SVG"*. The API docs state HEIC *"requires the use of a globally-installed libvips compiled with support for libheif, libde265 and x265."* **x265 is GPL** — a real distribution-licence question for a commercial product, and one worth asking counsel rather than a search engine. |
| **Cloudflare Images** | **Yes** | Input formats explicitly include HEIC. Limits: remote images 100 MB, hosted images 10 MB, 100 MP area, 12,000 px max dimension. Outputs AVIF, WebP, JPEG, PNG. Absorbs the patent problem for you. |
| **imgproxy** | **Yes, in the open-source edition** | HEIC is a source *and* result format, not gated behind Pro. Self-hosted, so it is another service to run. |
| **ImageMagick** | Yes, with the `libheif` delegate | Same underlying licence question as sharp. |
| **libheif** directly | Yes | LGPL itself; decode via libde265, encode via GPL x265 or BSD kvazaar. |

Client-side WASM decoding (`heic2any`, `libheif-js`) exists but is the wrong trade on
mobile: `heic2any@0.0.4`'s minified bundle is **1,351,840 bytes — about 1.32 MB** —
essentially all embedded decoder, to solve a problem that one `accept` attribute solves for
free. **[verified]** (`libheif-js` at 1.23.2 is the better-maintained base if you ever need
it.)

**My recommendation:** restricted `accept` as the primary fix, plus **Cloudflare Images or
imgproxy** as the server-side net. I would *not* build a custom libvips for sharp — the
licensing exposure is disproportionate to the number of files it would rescue.

### 5.3 · Direct-to-storage, not through the app

Upload straight from the browser to R2 using **presigned URLs** your server mints. The app
sees a request for permission and a completion callback; it never sees the bytes.

Verified mechanics: **[verified]** R2 supports presigned GET, HEAD, PUT and DELETE,
generated server-side with AWS SDK v3 (SigV4) with **no call to R2 required to mint one**,
expiry from 1 second to 7 days. Caveats that will bite:

- **`POST` — HTML *form* uploads directly to the bucket — is not supported.** So the
  no-JavaScript "form posts straight to storage" trick that works on S3 does not work on
  R2. (Note this is *form* POST; S3-style **multipart is fully supported** — all seven
  operations, `CreateMultipartUpload` through `ListMultipartUploads`. **[verified]**)
- **Presigned URLs work only on the S3 API domain, not custom domains.** **[verified]**
- **CORS must be configured on the bucket** even though presigned URLs handle auth. You
  must expose `ETag` in `ExposeHeaders` or multipart cannot work, allow `Content-Type` in
  `AllowedHeaders`, and write `AllowedOrigins` as `scheme://host[:port]` with no path.
  Changes take **up to 30 seconds** to propagate. **[verified]**
- **The nastiest one: R2 omits CORS headers on expired-presigned-URL 403 responses**, so an
  expired URL surfaces in JavaScript as an opaque network failure rather than a readable
  403. **[verified]** Budget debugging time for this, and re-mint URLs generously.
- Each URL is a bearer token: whoever holds it can perform that operation until it expires.
  **[verified]**

### 5.4 · Why not through the app

Three reasons, two of them hard limits.

**Next.js Server Actions cap request bodies at 1 MB by default.** *"By default, the maximum
size of the request body sent to a Server Action is 1MB"* — raisable via
`serverActions.bodySizeLimit`; the limit applies to the raw body including multipart
boundary overhead, for which the docs suggest budgeting an extra 10–20 KB. **[verified,
Next.js docs v16.3.4, 2026-09-07]** A single iPhone photograph exceeds the default.

**Cloudflare caps request bodies at 100 MB on Free and Pro**, 200 MB on Business, up to
5 GB self-serve on Enterprise; exceeding it returns **413**; and — quoted — *"Request body
size limits depend on your Cloudflare account plan, not your Workers plan."* **[verified,
page updated 2026-09-05]** Since Render fronts every service with Cloudflare **[verified]**,
that ceiling applies to Revelle whether or not anyone chose it, and there is no dashboard
in which to raise it. **[inference — Render does not document this limit itself; I am
combining Render's own statement that it uses Cloudflare with Cloudflare's published plan
limits. Worth an empirical test with a 150 MB POST.]** Survivable for photographs; fatal
for 4K video.

**And the soft reason:** Revelle's web service is a single `starter` instance that *also*
runs the in-process job runner. Streaming forty megabytes of guest uploads through it
during a party is exactly when you do not want to be sharing CPU with page rendering.

### 5.5 · Resumability on bad venue wifi

**tus** is the mature resumable-upload protocol — version 1.0.0, dated March 2016, declared
*"ready for general adoption"*, resuming by `HEAD` to learn the offset then `PATCH` to
continue. **[verified]** Its IETF successor is **`draft-ietf-httpbis-resumable-upload-12`,
dated 2026-07-06, still in state "I-D Exists"** — working-group consensus exists,
publication does not. **[verified]** Do not plan around an RFC number.

**R2 does not speak tus.** **[verified]** Supabase Storage does (6 MB chunks, mandated;
upload URLs expire after 24 hours) and Cloudflare Stream does for video (chunks must be
divisible by 256 KiB; videos over 200 MB *require* tus). **[verified]** Using tus with R2
means running `tusd` in front of it — a new service, which cuts against "nothing extra to
operate."

**The practical answer for R2 is S3 multipart via presigned URLs, driven by Uppy.** Uppy's
AWS S3 plugin (docs v5.2.1) supports multipart with server-signed URLs through a single
`/s3/presign` endpoint signing six operations; *"an interrupted upload can resume where it
stopped instead of starting over"*; resume needs `GET` and `DELETE` in CORS; and *"any
service that speaks the S3 API works in every signing mode"*, **with Cloudflare R2 given as
an explicit example**. **[verified]** One route handler, one client library, no new service.

**The honest cost of that choice**, and it is the strongest argument on the other side:
S3/R2 multipart parts have a **5 MiB floor** (max 10,000 parts, 5 GiB per part), and R2 is
*stricter* than S3 — *"all parts except the last must be the same size"* **[verified]**.
Resume granularity therefore cannot be finer than 5 MiB, so on a genuinely bad connection a
guest can burn 5 MiB of uplink repeatedly without making progress. tus has no such floor.
**For 400 KB compressed photographs this is irrelevant — each file is one part, well under
the floor, and multipart does not even engage. It only matters if you accept video.** That
is another reason §6 argues for photographs first.

Two further R2 multipart facts worth knowing: *"uploading to the same part number replaces
the previous part. If a subsequent upload to the same part fails, the original part is lost
and must be re-uploaded"*; and incomplete multipart uploads are auto-removed after **7
days**. **[verified]**

**And the limit of all of it: resumability rescues an upload interrupted by a flaky
connection. It does not rescue one interrupted by the guest locking their phone.**

### 5.6 · Background upload does not exist on iPhone

This is settled and worth stating flatly so nobody designs around it. **[verified]**

- **Background Sync:** Chrome 49+, Chrome Android 152+, Edge 79+. **Safari not supported
  across v3.1–27; iOS Safari not supported across v3.2–26.6.** Firefox not supported.
- **Background Fetch:** "Limited availability", experimental, Chromium only.

*"The upload continues after the guest closes the tab"* is **not achievable on iOS Safari in
2026 by any mechanism.** The ceiling is: keep the tab alive, show progress, persist upload
state so that returning to the page resumes rather than restarts, and tell the guest in one
short sentence not to switch apps during a large upload. Anything more is a promise you
cannot keep.

### 5.7 · Client-side compression

Resize before upload. It is the highest-leverage thing you can do for guest experience,
turning ~3.5 MB per photo into ~400 KB — roughly a 9× reduction in time on the venue's wifi.

The pipeline: `createImageBitmap(file)` → draw to `OffscreenCanvas` →
`convertToBlob({type, quality})`. `OffscreenCanvas.convertToBlob` is **Baseline, widely
available since March 2023** **[verified]**, runs in a Worker so it does not jank the main
thread, and supports `image/jpeg` and `image/webp` with a quality parameter.

`browser-image-compression` (v2.0.2) wraps this, with `maxSizeMB`, `maxWidthOrHeight`,
`useWebWorker` (default true), `onProgress`, `preserveExif` (default **false** — see §7),
and an `AbortSignal`. **Its supported inputs are JPEG, PNG, WebP and BMP — HEIC is not
mentioned.** **[verified]** That is not a library limitation but a platform one: canvas
compression requires the browser to decode the input, and only Safari 17+ can decode HEIC
at all. It is the same fact as §5.1, arriving from the other direction, and it is why the
restricted `accept` is load-bearing rather than merely tidy.

**No new native compression API landed.** WebCodecs' full interface list contains
`ImageDecoder` but **no `ImageEncoder`** — it can decode images, not encode them — and
`ImageDecoder` itself is "Limited availability" with no documented format list (probe with
`isTypeSupported()`). WebCodecs overall: Chrome 94+, **Safari partial 16.4–18.7 and full
only from 26.0**, Firefox 130+. **[verified]** In 2026 the only image-compression primitive
on the web platform is still canvas.

### 5.8 · Video, if you accept it at all

Three verified facts that should inform the decision in §6:

1. **iOS re-encodes video before your JavaScript sees it, always.** With a restricted
   `accept`, PHPicker delivers a compatibility transcode; with `accept="image/*"` or none,
   WebKit runs its *own* `AVAssetExportSession` at **`AVAssetExportPresetHighestQuality`**
   and emits a QuickTime `.MOV` with the extension forced to uppercase. **[verified, WebKit
   source]** The transcoder does not check whether the source codec was already acceptable.
2. **The re-encode can make the file *larger* than the original**, because
   "HighestQuality" is a quality target, not a size one. **[verified by inspection of the
   preset used]**
3. **There is no progress event for any of this.** Between the guest tapping *Done* and your
   `change` handler firing there is an unbounded, unobservable delay proportional to the
   number and length of the selected items — WebKit bug 237190, open since 2022, requests
   exactly such an event. **[verified]** Your UI will look frozen and you cannot show a
   spinner, because you do not know it started.

Approximate iPhone video sizes per minute — **[prior, from the iOS Settings → Camera →
Record Video screen; Apple's page renders this table via JavaScript and could not be
fetched]**: 1080p/30 ≈ 60 MB, 1080p/60 ≈ 90 MB, 4K/24 ≈ 135 MB, 4K/30 ≈ 170 MB, **4K/60 ≈
400 MB**, ProRes 4K/30 ≈ 6 GB/min. Treat as indicative.

Against a 100 MB Cloudflare body limit and a starter instance, this is why video goes in
version two, behind real evidence from real parties.

### 5.9 · Concurrency: twenty people at once

Direct-to-R2 makes this a non-problem, and that is most of why it is the recommendation.
Twenty simultaneous uploads are twenty connections to Cloudflare's edge, not twenty
connections to a `starter` instance. The app handles twenty *signature requests* — a few
milliseconds of CPU each.

What you still need to bound:

- **Cap in-flight uploads per client** (three or four), or one guest with sixty photos
  saturates their own uplink and everything looks broken. Uppy's default concurrency limit
  is 20 **[verified]** — lower it.
- **Discourage enormous single selections.** Two open WebKit bugs say the picker leaks:
  318572, *"every file passed through the Photos picker for `<input type=file>` permanently
  leaks its full size into Safari's 'Documents & Data' storage"*, and 323317, *"each file
  chosen via `<input type=file multiple>` permanently consumes a sandbox extension"* — both
  NEW. **[verified]** There is no WebKit-imposed count cap (`selectionLimit = 0`), so the
  limit has to be yours.
- **Rate-limit signature minting per token.** This is where abuse of an open link shows up
  first. This repo already rate-limits `/api/quiz` by email and IP; inherit the pattern.
- **Enforce limits server-side at signing time**, not in the browser: max bytes, max count
  per token, allowed content types. The house rule from `apply/photos/upload/route.ts`
  holds: *"an id in a POST body is not an authorisation."*
- **Verify after the fact, not only before.** A presigned PUT is a bearer token; the guest
  can send whatever bytes they like within the constraints. The job that picks the object
  up must re-sniff the magic bytes — `sniffImage` already exists in `src/lib/desk/images.ts`
  — and quarantine anything that lied.

---

## 6 · Storage and cost

### The headline, before the tables

**At 200 photographs × 50 events a year, storage cost is not a decision input.** Every
credible provider lands somewhere between two and sixty dollars a year. Anyone who tells
you to pick a provider on price at this volume is answering a question you do not have.

The thing to pick on is **egress**, and not because of this year's bill — because of the
shape of the risk. A gallery is an egress-heavy object: one upload, then thirty people
scrolling it, then the host linking it, then someone hotlinking an image into a group chat
that renders previews for forty people. Storage grows linearly and predictably. Egress
grows with *attention*, which is the variable you are trying to increase.

### The volume, worked out

Assumptions, each of which you should challenge:

| Quantity | Assumption | Basis |
|---|---|---|
| Photos per event | 200 | given in the brief |
| Events per year | 50 | given in the brief |
| Original iPhone photo | ~3.5 MB | **[prior]** — typical 12MP HEIC/JPEG |
| Display derivative (1600px long edge, JPEG) | ~400 KB | matches this repo's existing `LONG_EDGE = 1600` |
| Thumbnail (480px) | ~40 KB | matches this repo's existing `THUMB_EDGE = 480` |
| Viewers per event | 30 | **[assumption]** |

**Photographs only, keeping originals plus both derivatives:**

- Per event: 200 × (3.5 MB + 0.4 MB + 0.04 MB) ≈ **0.79 GB**
- Per year: ≈ **39 GB added**, accumulating
- Egress per event: 30 viewers × (200 thumbs × 40 KB + ~30 full views × 400 KB) ≈ **0.6 GB**
- Egress per year: ≈ **30 GB**

**Year-one cost at those numbers** (average stored volume ≈ 20 GB over the year):

| Provider | Storage $/GB-mo | Egress | Request fees | Year 1, approx. |
|---|---|---|---|---|
| **Cloudflare R2** | $0.015 | **$0 — free** | $4.50/M Class A, $0.36/M Class B | **≈ $3.60**, and the first 10 GB-month + 1M Class A + 10M Class B is free anyway |
| **Backblaze B2** | $0.00695 ($6.95/TB) | free to 3× stored volume, then $0.01/GB; free via Cloudflare/Bunny/Fastly CDN | Class A/B/C free; Class D $0.004/10k | ≈ **$1.70** |
| **Bunny.net** | $0.01 (HDD, 1 region) | CDN $0.01/GB EU/NA; storage→CDN free | **none — "No API fees"** | ≈ **$12** (a $1/mo minimum dominates) |
| **AWS S3 Standard** | $0.023 | $0.09/GB after 100 GB/mo free | $0.005/1k PUT, $0.0004/1k GET | ≈ **$5.50** |
| **Supabase Storage** | $0.0213 (Pro), 1 GB free | $0.09/GB; **cached** $0.03/GB | — | needs the $25/mo Pro plan |
| **Vercel Blob** | $0.023 (iad1) | $0.05/GB blob transfer | $0.40/M simple, $5.00/M advanced | ≈ **$7** |
| **DigitalOcean Spaces** | $5/mo flat incl. 250 GiB + 1 TiB transfer | included | none listed | **$60/yr** — the flat fee dominates |

*All figures **[verified]** this session; S3's come from the AWS Price List offer file
(publication date 2026-08-31) rather than the JS-rendered pricing page.*

At this volume the difference between the top four is the price of a coffee. **The reason to
choose R2 anyway is the egress term, which is `0` rather than `small`.** If one gallery goes
semi-viral, or a host embeds it somewhere, or you later add video, the R2 bill changes by the
storage delta only. On a per-GB-egress provider that same event is an unbounded line item.
Buying a permanent zero on your least predictable variable is worth more than the two dollars.

B2 is the close second and is genuinely cheaper on storage; its free-egress allowance is 3×
average monthly storage, which at 20 GB stored is 60 GB/**month** — comfortably above the
30 GB/**year** modelled here. **[verified]** It is a perfectly defensible choice. R2 wins on
the tail, not the median. Bunny is the dark horse: $0.01/GB storage, $0.01/GB CDN egress,
**no request fees at all**, and a built-in CDN.

### The two numbers that actually matter, and neither is the storage bill

**First: Render's outbound bandwidth allowance is small, and serving photographs through the
app would eat it.** Hobby includes **5 GB/month**, Pro **25 GB/month**, Scale 1 TB; overage
is **$0.15/GB** over the public internet. **[verified]** The modelled 30 GB/year of gallery
egress fits inside Pro — but only just, and it would be competing with the rest of the site.
Serving images from R2 on a custom domain moves that traffic off Render's meter entirely, for
free. *That* is the cost argument, not the per-GB storage rate. (Render does note that
same-region traffic to S3 or Google Cloud Storage is not billed as outbound bandwidth
**[verified]** — R2 is not same-region, so this exemption does not apply, but the egress in
question is R2→guest, which never touches Render at all.)

**Second: the existing `bytea`-in-Postgres precedent is the expensive option, not the cheap
one.** Render Postgres includes 1 GB of storage; expansion is **$0.30/GB/month**.
**[verified]** Storing the modelled 39 GB of year-one photographs in Postgres costs
**≈ $11.70/month, ≈ $140/year** — forty times R2 — before considering what it does to backup
size, restore time, PITR windows and connection-pool memory on a plan sized for rows. And
Render persistent disks, the other in-house option, are **$0.25/GB/month** and make a service
un-scalable to multiple instances and ineligible for zero-downtime deploys. **[verified]**

This is the concrete reason not to extend the existing pattern. It is not aesthetic.

### Video changes the arithmetic, and it is the decision to make consciously

One minute of iPhone 4K video is on the order of 350–400 MB **[prior — verify]**. Twenty
short clips per event at, say, 50 MB each adds **1 GB per event** — more than the entire
photo payload — and takes the yearly accumulation from 39 GB to roughly 90 GB. That is
still cheap on R2 (~$16/year at year-end volume). But video also breaks the *upload* story
far more than it breaks the cost story: a 50 MB file over congested venue wifi is where
resumability stops being a nicety. See §5.

**Decision for the founder: does the first version accept video at all?** I would say no —
take still images only for the first parties (`accept="image/jpeg,image/png"`, per §5.1) and
add video once you have seen real upload success rates on real venue wifi. But "guests can't
post the video of the toast" is a product loss, not just a scope cut, and that is your call
rather than mine. §5.8 has three more reasons to wait.

### Image conversion and thumbnails — buy or build

Two routes, and the choice is less obvious than it looks because of the HEIC facts in §5.2.

**Build:** `sharp` is already a dependency at `^0.35.3`, and the in-process job runner
already exists. Resizing and thumbnailing are a solved problem here. Cost: the CPU of a
`starter` Render instance, shared with serving the site.

**Buy:** Cloudflare Images. The Free plan includes *"up to 5,000 unique transformations
each month for free"* and — importantly — **transformations work on images stored outside
Images, such as in R2**. **[verified]** Beyond that: *"First 5,000 unique transformations
included + $0.50 / 1,000 unique transformations / month"*; storage *"$5 / 100,000 images
stored / month"*; delivery *"$1 / 100,000 images delivered / month"*. **[verified]** At
10,000 photos/year needing perhaps three variants each, you are inside or barely outside
the free allowance.

**My recommendation is both, and they do different jobs.** Resize and thumbnail with `sharp`
on the existing job runner, because you already have both and the work is ordinary. Keep
**Cloudflare Images as the HEIC safety net only** — its input formats explicitly include
HEIC **[verified]**, which `sharp`'s prebuilt binary does not, and going that route avoids a
custom `libvips` build and the GPL/HEVC licensing question that comes with it (§5.2).

At 10,000 photos a year you would be inside or barely outside the free 5,000
transformations/month allowance, and the net-new cost is plausibly zero.

Note the input limits if you go this way: remote images **100 MB**, hosted images **10 MB**,
**100 MP** area, **12,000 px** maximum single dimension. **[verified]** The 10 MB hosted
limit is the one to watch — an unconverted iPhone original is well under it, but a
high-megapixel Android file may not be.

---

## 7 · The parts nobody thinks about until they hurt

This section is longer than it is comfortable for it to be. That is the finding: the
photographs are easy and the consequences of holding them are not. None of what follows is
legal advice — it is what the sources say, with the decisions that are genuinely yours
named as decisions rather than answered.

### 7.1 · Consent and privacy — the defensible default

**Start from the fact that decides the shape of everything else.** The GDPR's "household
exemption" — the thing that lets an ordinary person photograph their own party without
becoming a data controller — is written so that it protects the host and explicitly does
**not** protect you. Recital 18, last sentence, verbatim: *"However, this Regulation applies
to controllers or processors **which provide the means for processing personal data for such
personal or household activities**."* **[verified]**

So the host may well be exempt. Revelle, as the provider of the means, is not. That is not a
grey area; it is the text.

**The host's side of it turns on one phrase.** In *Lindqvist* (C-101/01, 6 Nov 2003) the
CJEU held the exception covers only private and family life, *"which is clearly not the case
with the processing of personal data consisting in publication on the internet so that those
data are made accessible to **an indefinite number of people**."* **[verified]** *Ryneš*
(C-212/13, 2014) added that the exception *"must be narrowly construed"* and the activity
must be *"purely"* personal. **[verified]** And the EDPB's video-devices guidelines give a
worked example that maps almost exactly onto a party gallery: a tourist who *"shows the
footage to friends and family but does not make it accessible for an indefinite number of
people"* falls inside the exemption. **[verified, EDPB Guidelines 3/2019, final 30 Jan 2020]**

**Therefore the defensible default, and I would state it plainly in the product:**

> **Photographs from an evening are visible to the people who were at that evening, and to
> nobody else. There is no public gallery. There is no shareable-to-the-world view.**

This is not merely cautious. It is the thing that keeps *the host* on the right side of
*Lindqvist*, which is a benefit you are providing to your customer rather than a
restriction you are imposing on her. That is worth saying in the copy — carefully, under
rule 10, because the line must credit her evening, not our compliance.

**And it has a second payoff that is larger than it looks.** Under the EU's Digital Services
Act, Recital 14 says information is disseminated to the public *"only where recipients of the
service seeking to access the information are **automatically registered or admitted without
a human decision or selection of whom to grant access**."* **[verified, from the Official
Journal text]** An online platform, in DSA terms, is a hosting service that disseminates to
the public. **So if the host decides who is admitted, the gallery is not disseminated to the
public, the service is not an "online platform", and the whole of DSA Chapter III Section 3
never engages.** If instead you ship an open "anyone with the link is in, automatically"
mode, you convert the same product into an online platform — saved then only by the
micro-enterprise exemption in Art. 19, which expires the day you pass 50 staff or €10m.
**[verified]**

That is one product toggle with a very large regulatory delta, and it is the first named
decision in §11.

### 7.2 · The line about face recognition, which is the single highest-stakes decision here

**Photographs are personal data. They are not special-category biometric data — until you
group faces.**

GDPR Recital 51, verbatim: *"The processing of photographs should not systematically be
considered to be processing of special categories of personal data as they are covered by
the definition of biometric data **only when processed through a specific technical means
allowing the unique identification or authentication** of a natural person."* **[verified]**
The EDPB's guidelines say the same at para 82: Art. 9 applies where the controller stores
templates *"in order to uniquely identify a person."* **[verified]**

Grouping *is* unique identification. So "find all the photos of me" — the feature every
competitor is adding, and which GuestCam sells as a $45 add-on called MagicFind
**[verified]** — moves you from ordinary personal data into Art. 9 special-category data in
one step.

**What that one step costs, across four regimes at once:**

- **Illinois BIPA.** The statute excludes *"photographs"* from "biometric identifier" and
  includes *"scan of hand or face geometry"*. **[verified, 740 ILCS 14/10]** Illinois courts
  have read deriving face geometry *from* a photograph as producing a covered identifier
  notwithstanding the photograph exclusion **[prior — statutory text verified, the judicial
  gloss is not]**. §15(b) then requires, *before* collection, **a written release executed by
  the subject**. **[verified]** The subject of a party photograph is a guest who did not
  upload it and may never touch your service. **There is no realistic way to obtain that
  release.** §20 gives a private right of action at **$1,000 liquidated for negligent and
  $5,000 for reckless or intentional violations, plus attorneys' fees**. **[verified]** One
  Illinois resident in one photograph is enough to start.
- **Texas CUBI.** Same shape; **$25,000 per violation**, AG-enforced, **no private right of
  action**, and destruction required *"not later than the first anniversary"* of the purpose
  expiring. **[verified]** Materially less dangerous than Illinois, because Illinois has a
  plaintiffs' bar and fee-shifting.
- **GDPR Art. 27.** A non-EU controller must appoint an EU representative, but 27(2)(a)
  exempts processing that is *"occasional"* and does not involve special-category data *"on
  a large scale"*. **[verified]** Face-grouping makes special-category processing a routine
  feature and makes that exemption much harder to hold. **The biometrics decision and the
  EU-representative decision are the same decision.**
- **EU AI Act.** Art. 5(e) prohibits creating or expanding facial recognition databases
  through untargeted scraping — which grouping *within one closed event* is not. **But if
  templates persist across events and accumulate into a cross-event index, the
  characterisation gets much less comfortable.** Annex III remote biometric identification
  obligations land **2 December 2027**. **[verified timeline]**

**My recommendation is unambiguous, and the sources point here harder than anywhere else in
this document: do not build face grouping.** If it is ever built, the only posture worth
exploring is on-device matching where no template ever reaches a server — and that needs
counsel, not a research document.

### 7.3 · The place liability arises from *your* act rather than a guest's

Everything above is about holding other people's photographs. **New York Civil Rights Law
§§ 50–51 is about using them**, and it is the one exposure created by Revelle's own conduct
rather than a user's.

§50 makes it a misdemeanour to use *"for advertising purposes, or for the purposes of trade,
the name, portrait, picture, likeness, or voice of any living person **without having first
obtained the written consent of such person**"*; §51 adds civil damages and **exemplary
damages at the jury's discretion** for a knowing use. **[verified]**

Hosting a guest's photographs for that guest is neither advertising nor trade. **Putting a
real guest's face on the landing page, in a demo gallery, in a deck, or in a screenshot is
both** — and the *uploader's* consent is not the *subject's* consent. "Written" is statutory,
not a nicety. The company is in Brooklyn, so this is the home forum.

**Practical rule: no photograph from a real event is ever used in marketing without a signed
release from every identifiable person in it.** Commission the marketing imagery instead —
which is exactly the conclusion `docs/image-rights.md` already reached for a different
reason, and the two arguments reinforce each other.

### 7.4 · Moderation — what shipping products actually do, and what you actually owe

**What the category does, from fourteen vendors surveyed:** moderation is thin and is sold as
an upsell. Only Kululu (Pro tier only), Wedding Photo Swap, EventShare, Wedibox, PhotoShare
and Fotify mention it at all; **GuestCam and PicturesQR — both mainstream, both $39–$49 —
mention none whatsoever.** **[verified]** Default behaviour is publish-immediately, with the
host able to hide or delete after the fact. Automated filtering is claimed by exactly two
vendors, neither describing a mechanism, and Kululu's marketing page claims automatic
detection that its own newer help documentation does not corroborate. **[verified]**

**What you actually owe is a different list, and it is mostly paperwork rather than
engineering.**

**US — the child-safety duty.** 18 U.S.C. § 2258A applies to any "remote computing service",
defined as *"the provision to the public of computer storage or processing services by means
of an electronic communications system"* **[verified]** — which a photo-sharing SaaS plainly
is. There is **no size threshold**. The structure is the important part:
**§ 2258A(f) imposes no duty to monitor, to screen, or to affirmatively search** **[verified]**
— but the moment you have *actual knowledge*, you must report to NCMEC "as soon as reasonably
possible", and a completed report is treated as a request to preserve the contents **for one
year** (extended from 90 days in 2024). **[verified]** Penalties for knowing and wilful
failure to report run to **$600,000 for a first violation**. **[verified]**

**Read that structure carefully, because it tells you where to spend.** You are not required
to look. You are required to act when you know. **The load-bearing artefact is therefore an
abuse-report route that a human reads — not a scanner.** For scale context: NCMEC received
**21.3 million CyberTipline reports in 2025**, of which just over 300 of 2,000+ registered
providers actually submitted any, and five providers accounted for over 75%. **[verified]**

**US — Section 230, and the bit everyone forgets.** § 230(c)(1) shields you from being
treated as the publisher of what a guest uploaded. **[verified]** But the provision that
matters more for design is **(c)(2)**, which removes civil liability for good-faith removal
of material you consider *"obscene, lewd, lascivious, filthy, excessively violent, harassing,
or otherwise objectionable"* — explicitly *"whether or not such material is constitutionally
protected."* **[verified]** **You are legally freer to take something down than to leave it
up.** Design accordingly: make removal cheap and reversible, and do not build an
adjudication process you do not need.

Note also § 230(e)(1): the shield expressly does not impair chapter 110 of title 18 — which
is where § 2258A lives. **[verified]** Section 230 does not help you there.

**UK — the Online Safety Act, and this is the real compliance item.** A guest-upload gallery
is the textbook s.3(1) user-to-user service, and **none of the Schedule 1 exemptions reach
it** — they cover email, SMS, one-to-one voice, comments on provider-published content,
internal business services, and public bodies. **[verified]** Regulation attaches on "links
with the United Kingdom", which includes UK users being a target market. **[verified]** The
illegal-content duties came into force **17 March 2025**. **[verified, gov.uk]** Penalties
reach **£18 million or 10% of qualifying worldwide revenue, whichever is greater**, and
gov.uk notes Ofcom runs a *"small but risky supervision taskforce."* **[verified]**

**There is no de minimis exemption.** What actually lands at your scale:

1. A written **illegal content risk assessment** (s.9), redone before any significant design
   change. **[verified]**
2. Proportionate systems to take illegal content down **swiftly** when alerted (s.10), with a
   **48-hour clock for intimate image content**. **[verified]**
3. Terms of service naming the priority illegal content categories (s.10). **[verified]**
4. A **content reporting** route (s.20) and a **complaints procedure** (s.21). **[verified]**
5. **Records** of the assessments and the measures (s.23). **[verified]**

All five are documents and a form. This is a week of writing, not a quarter of engineering —
and the risk is not that it is hard, it is that it is invisible until somebody asks.

*Caveat worth flagging loudly: `ofcom.org.uk` blocked every fetch this session, so all
OSA facts above come from `legislation.gov.uk` and `gov.uk` rather than the regulator's own
guidance. The specific deadlines for completing the first risk assessments, and whether
Ofcom has used its s.23 power to exempt classes of small services, are **[prior]** and must
be checked directly.*

**EU — the DSA, if §7.1's admission toggle goes the wrong way.** Even as a micro-enterprise
you owe, regardless of Art. 19: a **single point of contact** (Art. 11), a **notice-and-action
mechanism** anyone can use to report illegal content (Art. 16), a **statement of reasons** to
the person whose content you removed (Art. 17), and a duty to **promptly inform law
enforcement** on suspicion of a criminal offence threatening life or safety (Art. 18).
**[verified]** Transparency reporting (Art. 15) *is* exempt for micro/small. **[verified]**

**The sleeper is Art. 13**: a provider without an EU establishment that offers services in
the Union must designate an EU legal representative — **with no micro-enterprise escape
hatch**, unlike GDPR Art. 27. **[verified]** Whether you "offer services in the Union" is a
marketing, language and currency decision, not a legal one. Decide it deliberately.

**The tooling, with real 2026 prices.** The distinction that governs everything: hash-matching
CSAM tools and generic nudity classifiers are **not substitutes**, and two vendors say so in
writing.

| Tool | What it is | 2026 cost |
|---|---|---|
| **Microsoft PhotoDNA Cloud Service** | CSAM hash matching. Live; Microsoft's own June-2026-updated docs point to it. | **Free for qualified customers**, case-by-case vetting **[verified]** |
| **Google Content Safety API / CSAI Match** | CSAM classification + video hash matching | Free to approved partners **[verified]** |
| **Cloudflare CSAM Scanning Tool** | Backstop; scans **cached** content only | **Free on all plans** — but requires your site to be on Cloudflare, which Revelle's is not **[verified]** |
| **Thorn Safer** | The best capability; 172.5M+ verified hashes | **≈ $45,384/yr floor**, 12-month contracts, no small tier **[verified]** |
| AWS Rekognition moderation | Generic adult/violent content | **$0.0010/image** to 1M/mo — ≈ **$10/mo** at 10,000 images **[verified]** |
| Google Vision SafeSearch | Generic | **$1.50/1,000**, or **free** if you also request Label Detection on the same image **[verified]** |
| OpenAI `omni-moderation-latest` | Generic | **Free** — but its `sexual/minors` category is **text-only and does not apply to images** **[verified]** |

**Azure Content Moderator is deprecated** (retiring 15 March 2027), and Azure AI Content
Safety states in its own docs *"You can't use Azure AI Content Safety to detect illegal child
exploitation images."* **[verified]** Do not let anyone describe a generic classifier as CSAM
detection.

**A realistic stack for a company this size:** apply for PhotoDNA now rather than when you
need it (free, but gated on vetting with an unknown timeline), add Rekognition or Vision
SafeSearch at ~$10–14/month for generic triage, and put the engineering effort into the
report route and the takedown path. Whichever vendor you use, **the § 2258A duty runs to you,
not to them.**

### 7.5 · The tension between moderation and DMCA safe harbour, and how to resolve it

`docs/image-rights.md` already established that **human approval of each item destroys the
§ 512(c) safe harbour** (*Mavrix v. LiveJournal*), and that this is why the `/desk/images`
loop cannot claim it. A guest photo feature is structurally different — guests own their own
photographs and submit them **at their own direction**, which is precisely the § 512(c)
posture the house currently lacks. Getting it is cheap: designate an agent with the Copyright
Office for **$6 per designation, expiring and requiring renewal after three years**
**[verified]**, publish the agent's contact details, respond expeditiously to notices, and
adopt a repeat-infringer termination policy (§ 512(i)). **[verified]**

**But a pre-approval queue would throw it away**, because it makes a human the selector of
what appears. So the two regimes appear to pull in opposite directions: the DSA wants a human
deciding admission, and the DMCA punishes a human deciding content.

**They do not actually conflict, and the resolution is the design.** DSA Recital 14 is about
*"whom to grant access"* — the **recipients**. *Mavrix* is about curating the **content**.
So:

> **A human (the host) decides who is admitted. Nothing human decides what appears.**
> Uploads publish immediately; removal is fast, cheap and available to more than one party.

That posture keeps you out of "online platform" under the DSA, keeps § 512(c) available,
satisfies OSA s.10's "swiftly take down when alerted", and uses § 230(c)(2)'s protection for
aggressive removal. It is also, not coincidentally, the simplest thing to build and the least
friction for the guest.

**The cost, stated honestly:** something unpleasant will be visible for the minutes between
upload and somebody noticing. That is a real product risk at a party with a projected
slideshow, and it is the second named decision in §11.

### 7.6 · Retention and deletion

**The most striking finding in the whole survey: not one comparable service publishes a
retention period for photographs.** Google, Dropbox, Apple, SmugMug, Pic-Time, ShootProof,
GuestPix and PhotoCircle all say "as long as the account exists" or "as long as necessary".
What they publish instead are *deletion latencies*. **[verified]**

The event vendors are different, and better. **Every one of them models expiry as two
separate clocks — an upload window and a storage window — and they are almost always
different lengths.** **[verified]** GuestCam: *"6-month upload window, 12-month storage"*, and
notably *"upload and storage windows begin on your wedding date, not purchase date."*
GuestPix: 3 months upload / 12 months hosting at the entry tier. Kululu: separate "active
time" and retention, 24 hours / 7 days on free, 3 months / 1 year on Pro. **GuestSnap is the
only vendor that says outright what happens at the end** — 12 months upload, 18 months
gallery, *"after that, uploaded media are permanently deleted."* **[verified]**

**Adopt the two-clock model.** It is the category's one genuinely good idea, it matches how
people actually think about a party, and it turns retention from a policy nobody reads into a
product behaviour everybody understands.

**On who may delete, the two big platforms chose opposite defaults, and this is the most
useful single finding for the design:**

- **Google Photos — owner primacy.** *"You must be the owner of the album to remove
  someone"*; a contributor can only remove what they added. **[verified]**
- **Apple iCloud Shared Photo Library — uploader primacy, in two stages.** *"Any participant
  … can move photos and videos to the Recently Deleted album, where they remain for 30 days
  before being permanently deleted. **Only the person who added the photo or video to the
  shared library can permanently delete it.**"* **[verified]**

Apple built both models — its older Shared Albums feature uses owner primacy — and chose
uploader primacy for the newer one. **[verified]**

**The Apple two-stage model is the right fit for a party, and I would copy it:**

> **Anyone at the evening can hide a photograph immediately. Only the person who uploaded it
> can destroy it. The host can hide anything.**

Soft-delete open to everyone means a guest who does not like a photograph of themselves gets
relief in one tap, with nobody adjudicating. Hard-delete reserved to the uploader means
nobody's photographs are destroyed out from under them. And it maps cleanly onto OSA s.10's
"swiftly take down" and DSA Art. 16's notice-and-action, which both need a *fast hide usable
by someone who is not the uploader.*

**Now the gap that is a genuine differentiator.** Across roughly fourteen vendors surveyed:

- **Guest self-deletion is documented by exactly one — Kululu**: *"guests can delete only the
  photos and videos they uploaded"*, and *"they cannot delete uploads from other guests."*
  **[verified]**
- **A route for a person who appears in a photograph, did not upload it, and has no account
  is documented by nobody at all.** **[verified — this is the clearest category-wide gap
  found.]**

That is not a settled practice to copy; it is an unmet obligation. **GDPR Art. 17 gives that
person a right to erasure regardless of what any policy says**, and Art. 12 requires a
response *"without undue delay and in any event within one month"*, extensible by two further
months with notice inside the first month — **and a refusal still requires a reasoned reply
within the month.** **[verified]**

So: **build the "that's me, take it down" route.** Nobody has it, the law assumes it exists,
and for a company whose product is a designed evening among people who know each other, being
the one service that lets a guest quietly remove a photograph of themselves is not just
compliance. It is the brand.

**The device-local identity trick worth knowing.** You can give a guest control over their
own uploads without an account: mint an opaque per-device token on first visit, store it in
`localStorage`, and record it against each upload. That guest can then delete what they
uploaded from that device, forever, with no login. It fails if they clear storage or switch
phones — so it is a *convenience*, not an *entitlement*, and the "that's me" route above has
to exist independently for the cases where it fails.

### 7.7 · A note on EXIF, which has bitten someone already

Two facts pull in opposite directions and both are real.

**Strip it, and you have a problem.** `docs/image-rights.md` established that removing
copyright management information is an independent claim under **17 U.S.C. § 1202(b) at
$2,500–$25,000 per image**. That analysis was about third-party images, and a guest's own
photograph of their own party is a different posture — but the instinct "just strip
everything" is not free.

**Keep it, and you have a different problem.** Photographs carry **GPS coordinates**, and a
gallery that quietly republishes the host's home address to forty guests is a privacy failure
nobody asked for.

**And strip it carelessly and you break the pictures.** The one engineering write-up found on
this exact problem is a developer who built a wedding gallery on Nuxt and R2, converted
everything with `sharp`, and discovered that ***"Sharp strips all metadata by default"*** —
losing EXIF orientation, so rotated phone photographs rendered sideways, and he had to
**re-upload 10 GB** to fix it. **[verified, dev.to, June 2025]** The existing
`src/lib/photo-store.ts` already calls `.rotate()` for exactly this reason; inherit that.

**The defensible default:** bake orientation into the pixels, **strip GPS and device
identifiers**, keep the timestamp (it is what makes a gallery sortable into the shape of an
evening), and keep any author/copyright field the camera wrote. Decide it deliberately and
write down why — this is a rule 17 decision if ever there was one.

---

## 8 · Link security — what an unguessable URL actually buys you

This deserves to be said precisely, because "we'll use a long random token" is the answer
everyone reaches for and it is *load-bearing* here in a way it usually is not: the link is
the only authority in the system.

The W3C TAG's finding on **capability URLs** is the canonical treatment. **[verified]** Its
own summary of the risk is blunt: unguessable URLs prevent casual discovery by sequential
scanning, but *"the risk of exposure of capability URLs is very high, particularly when
they are accessed through a browser."* And on compromise: *"there is nothing to distinguish
legitimate access from illegitimate access."* **[verified]**

The leakage vectors it enumerates, each of which applies to a party: **[verified]**

- `Referer` headers, if the page ever links out to a third party
- Browser history — and **synced** browser history, which means the link reaches every
  device on that person's iCloud or Google account
- Email transmission and anything that scans it
- URL shortening services
- Third-party scripts and toolbars on the page
- Search engine indexing
- **Application server logs** — yours, and Render's
- Bookmark syncing

Its recommended practices map cleanly onto what you should build: **[verified]** HTTPS for
both the capability URL *and* the page that distributes it; time-limited or single-use
expiry; a **revocation** mechanism, ideally with multiple URLs per resource so one can be
burned without killing the rest; `rel="noreferrer"` on any outbound link; listing the paths
in `robots.txt`; cryptographically strong identifiers; `410 Gone` or `404` on expiry; and
*telling the user what sharing the link does*.

### So, honestly:

**What an unguessable link protects against.** Enumeration. Someone cannot walk `/moments/1`,
`/moments/2`. With 128 bits of CSPRNG entropy, guessing is not a threat model.

**What it does not protect against.** Anyone the link is *given* to. A guest who screenshots
the place card and posts it to a group chat has just published the party. A guest whose
browser syncs history to a shared family iPad has leaked it. A screenshot of the QR code on
Instagram is a working key. The link cannot tell any of these apart from the intended guest,
and no amount of entropy changes that.

**The mitigations that actually help,** in rough order of value per unit of guest friction:

1. **Expire the link.** Uploading closes 48 hours after the party; viewing closes later.
   Most leak paths are slow, and a dead link is a solved leak.
2. **Separate the upload token from the view token.** A leaked *upload* link gets you spam
   into a gallery the host can clear. A leaked *view* link exposes photographs of people.
   These are different severities and should not share a secret.
3. **Make the link revocable and re-issuable,** exactly as the TAG finding recommends. If
   the host says "this got out", they need a button.
4. **`noindex, nofollow, noimageindex` and `robots.txt`.** The existing view route in this
   repo already sets `x-robots-tag: noindex, nofollow, noimageindex` — inherit it.
5. **Never put the token in a query string.** Path segments leak less through logs and
   analytics than query parameters do, and are less likely to be stripped or forwarded.
6. **Rate-limit the upload endpoint and put Turnstile on it.** Cloudflare Turnstile *"can
   be embedded into any website without sending traffic through Cloudflare"* **[verified]**
   — which matters here, given that Revelle does not control a Cloudflare zone. The free
   plan allows up to 20 widgets with unlimited challenges. **[verified]** Its *invisible*
   and *non-interactive* modes mean zero guest taps in the common case. **[verified]**
   This is the cheapest real defence against an open upload endpoint being found and abused.

### The one inherited lesson you must not lose

This codebase has already been burned by a tokenised link, and wrote down what it learned.
`src/app/login/[token]/page.tsx` records that **mail-security scanners pre-fetched and burned
every magic link**, locking a curator out — and the fix: *"pre-fetchers and link scanners
issue GETs; they do not submit forms."* Both `/login/[token]` and `/apply/[token]` are
therefore **interstitial pages with a button**, not GET-consuming links, and they render
identically for a valid and a junk token so that nothing is learned by probing.

If a guest upload link is ever single-use or ever emailed, it must follow the same pattern.
For a QR code on a table this matters less — nothing scans a printed card — but the moment
the host texts the link to the group chat, every link-preview bot in that chat fetches it.

---

## 9 · The second choice, and when I would switch to it

### Second choice: the host's own cloud, brokered by Revelle

Revelle creates the album — a shared folder on a storage provider the *host* owns, or a
Revelle-owned one the host is granted — and the QR code points at a Revelle-designed page
whose only job is to hand the guest to that provider's upload flow. Revelle never holds the
bytes. It holds a link, a design, and a record.

**Why you would do this.** It removes, at a stroke, almost everything in §7: you are not
the controller of photographs of identifiable people, you are not a hosting provider with
DMCA and moderation obligations, you have no retention question, and you have no storage
bill. For a two-person company that is not a small saving.

**Why I did not recommend it first.** It breaks "super super simple" at exactly the moment
that matters. Every consumer cloud provider's upload flow either wants an account or
presents its own chrome, and you have no control over which. The guest's fourth tap lands
on someone else's product. And it forfeits the thing that is actually valuable long-term —
that the photographs of the evening live inside the designed object rather than beside it.

**I would switch to it if** the answer to the consent question in §7 comes back
conservative, or if the founder decides Revelle should never be in the position of holding
other people's photographs of each other. That is a values decision, not a technical one,
and it is a legitimate place to land.

### Third choice, worth naming because it is cheap: no gallery at all

Guests upload; nobody browses. The photographs go to the **host** — as a download, a
zip, or a link only they hold — and the guest-facing surface is upload-only, with no view
of anyone else's contribution.

This is meaningfully less fun and meaningfully less risky. It converts the hardest problem
in this document (who may see photographs of identifiable people at a private party) into
the easiest one (the host, who was there and invited everyone, gets the photographs of their
own party). If the consent analysis gets uncomfortable, this is the fallback that keeps the
feature alive.

It is also, notably, a **strict subset** of the recommended design — which means you can
ship the recommended design with the gallery behind a host toggle, default off, and let the
first few parties tell you.

---

## 10 · What shipping products actually do, 2026

Fourteen vendors were fetched and read this session. This is the category Revelle would be
entering, and it is more settled than I expected.

### The five patterns

**1 · "No app, no account" is genuinely the category standard, not marketing.** I went in
expecting to find vendors who advertise "no app" and then demand an email. **I found none.**
GuestPix states it in capitals — *"NO APP & NO GUEST REGISTRATION — GUESTS JUST SCAN &
UPLOAD"*. GuestCam: *"No app, account, or email required."* GuestSnap, Wedibox, PicturesQR,
Fotify, Kululu, EventShare, PhotoShare, Wedding Photo Swap all say the same. **[verified]**

The services that *do* require an account are precisely the non-specialists: **Joy** (uploads
go through Joy's own mobile app **[verified]**), **Google Photos** (a Google Account is needed
to *contribute*, though not to *view* via link **[verified]**), **Apple Shared Albums** (an
Apple Account to contribute; a public web link for viewing **[verified]**), and **FotoOwl**
(guests register on scan).

**The bar is therefore already set, and it is exactly where the founder put it.** "Super
super simple" is not a differentiator in this category — it is table stakes. Whatever Revelle
does to stand out has to be somewhere else.

**2 · The business model is a one-time per-event fee, clustered tightly.** Entry $29–$49,
premium $79–$119. GuestSnap $45 · PicturesQR $39 · Wedibox $49/$79 · GuestCam $49/$97 ·
EventShare $47/$97 · GuestPix $49/$89/$119 · Kululu $39/$99 · Fotify $29.99–$79.99.
**[verified]** Subscriptions appear only where the customer is a professional (Pic-Time
$7–$50/mo, FotoOwl $16–$31/mo) or where the storage is the customer's own (Wedbox $2.50/mo;
WedUploader, which writes into the couple's own Google Drive, is free after an unlock).
**[verified]**

**3 · Free tiers converge on about fifty uploads.** Kululu 50, Wedibox 50, GuestPix 50,
Fotify 50. EventShare is the outlier at 20 photos / 30-second video / two weeks.
**[verified]** That is a useful number: it is what the category thinks a free trial of this
is worth.

**4 · Everybody uses two clocks.** Covered in §7.6 — an upload window and a storage window,
nearly always different lengths.

**5 · Video is the paywall lever, and the caps are strict where published.** GuestPix,
Wedding Photo Swap and Fotify all gate video behind higher tiers. Fotify publishes the most
granular limits anywhere in the category: 30-second / 80 MB clips, plus 100 "long videos" up
to 5 minutes. EventShare: 30 seconds on free, 1 hour on Plus. **[verified]** That the two
vendors who publish caps both chose ~30 seconds is a strong hint about what actually works
over venue wifi.

### The three gaps

These are where a new entrant has room, and all three were covered in §7:

- **Moderation is thin and sold as an upsell.** Two mainstream vendors at the $39–$49 price
  point mention none at all. **[verified]**
- **Guest self-deletion is documented by one vendor out of fourteen.** **[verified]**
- **Subject-initiated removal — "that's a photo of me, take it down" — is documented by
  nobody.** **[verified]**

### HEIC is a category-wide documentation blind spot

**Not a single vendor page fetched addresses HEIC or Live Photo handling.** The closest is
Wedding Photo Swap's *"Most standard phone photo/video formats are supported."* **[verified]**
By contrast, Apple documents its formats precisely. Given §5.1 and §5.2, this means either
every vendor has quietly solved it with a restricted `accept` attribute, or some of them are
serving HEIC files that Android guests cannot see. I would bet on the former, but it is
unverified either way.

### The platform alternatives, precisely

| | Contribute without an account? | View without an account? | Notable limits |
|---|---|---|---|
| **Apple Shared Albums** | **No** — Apple Account required | **Yes**, via the optional public website | 5,000 items; video ≤15 min, **delivered at up to 720p**; content does not count against iCloud storage; **no expiry** **[verified]** |
| **Apple Shared Photo Library** | No | No public link | **Maximum 6 people total.** Wrong tool for a party. **[verified]** |
| **Google Photos shared album** | **No** — Google Account required to add | **Yes**, *"anyone that has the shared link will be able to view"* | Owner-primacy deletion **[verified]** |
| **Dropbox file request** | **Yes** — *"whether they have a Dropbox account or not"* | No — private folder | 2 GB/file on Basic/Plus/Family; deadlines need a paid tier **[verified]** |

Apple Shared Albums is the strongest free option and the one a technically-minded host will
reach for. Its two disqualifiers for Revelle are that contributing needs an Apple Account —
so half a party is locked out — and that **video is degraded to 720p**, which is a quiet
quality loss nobody warns you about.

### One engineering write-up worth reading

No vendor in the category publishes an engineering blog. The only substantive build post
found is an indie one: *"How Hard Can It Be? Building a Photo Sharing App is easy!"*
(dev.to, June 2025). **[verified]** Nuxt 3 on a VPS, **Cloudflare R2 free tier**, deliberately
no Google account. Three transferable findings:

1. **`sharp` strips all metadata by default** → EXIF orientation lost → rotated phone photos
   rendered sideways → **10 GB re-uploaded** to fix it. (§7.7.)
2. **Rendering 3,000+ high-resolution images stuttered the browser**; fixed with placeholder
   divs, `IntersectionObserver` lazy-loading, and `requestAnimationFrame`-batched DOM updates.
   Worth knowing before the gallery page is written.
3. **Total cost ≈ $2/month**, versus a $14.99/month commercial alternative — and **his own
   conclusion was that buying would have been correct**, because it took five days to build.

That last point deserves to sit next to §2's "buy one event from a competitor and watch real
guests use it."

### Corrections to the brief's candidate list

Worth recording so nobody re-researches these: **popphoto.com is *Popular Photography*
magazine**, not an event product. **eversnapapp.com is dead and the domain now serves a
crypto-casino affiliate farm** — treat Eversnap as defunct. **veri.photos** does not resolve.
**luvi.io** is a Jamstack CMS. **vowsly.com** redirects to a domain-sale listing. **Pic-Time's
"Event Share" could not be confirmed to exist** — the URL 404s and it appears nowhere on their
pricing page; do not assert it. **Zola and The Knot both 403'd**, so nothing about them should
be stated from this research. **[all verified as stated]**

---

## 11 · The decisions that are yours, not mine

Where the research runs out and a judgement is required, the honest thing is to name the
fork rather than pick a side and present it as a finding. There are nine.

**1 · Open link, or host-admits?**
Does anyone with the link get in automatically, or does the host decide who is admitted?
This is one toggle with a very large regulatory delta: automatic admission makes the service
an "online platform" under the DSA (§7.1), and host-admission keeps it out of that
definition entirely. It is also the difference between a guest handing their phone to a
friend and it just working, and a guest hitting a wall. **This is the first decision because
several others depend on it.**

**2 · Auto-publish, or host-approves-first?**
§7.5 argues for auto-publish: it preserves DMCA safe harbour, it is what the category does,
and it is far simpler. The cost is that something unpleasant is visible for the minutes
before somebody notices — which matters a great deal more if there is a projected slideshow
in the room, and not much at all if there is not. **The slideshow question and the moderation
question are the same question.**

**3 · Face grouping: never, or later?**
§7.2 recommends never, more strongly than anything else in this document. But "find photos of
me" is a real feature that a competitor sells for $45, and saying no to it is a product
decision with a cost. If the answer is "not now", say so as a *decision* rather than a
backlog item, because the whole architecture is cleaner if biometric templates are never
contemplated.

**4 · Do you offer services in the EU and the UK?**
Not a legal question — a marketing, language, currency and targeting question, which then
determines GDPR Art. 3(2), the DSA Art. 13 legal representative (which has **no**
small-business exemption), and OSA s.4. **[verified]** Deciding it deliberately is much
cheaper than discovering it.

**5 · Video in version one, or not?**
§5.8 and §6 both argue no: iOS re-encodes every clip before you see it, possibly making it
larger; there is no progress event so your UI looks frozen; a 100 MB request ceiling sits in
front of the app; and the two vendors who publish caps both landed near 30 seconds. But "the
guests couldn't post the video of the toast" is a product loss, not merely a scope cut.

**6 · How long do photographs live, and does the host choose?**
The category uses two clocks (upload window, storage window) and nobody publishes an actual
end date except GuestSnap. **[verified]** Stating a real retention period is simultaneously a
differentiator and a constraint. And a related sub-decision: does the host get to extend, and
does that cost money?

**7 · The naming collision.**
"Photos" in this codebase already means design evidence from the member — `/apply/photos`
exists, is read by a VLM, and `docs/photo-redirect.md` §8 leaves open whether members upload
at all. A guest photo feature must not overload the word. §2 suggests `/moments`; the right
name is a house question, not a technical one.

**8 · Does this reverse the standing "don't keep the photos" ruling?**
`docs/image-rights.md` records the founder's ruling verbatim — *"dont keep the photos, I have
them anyway"* — made about **harvested third-party reference images**, where there was no
safe harbour and real § 1202(b) exposure. Guest-submitted photographs are a structurally
different posture: the guest owns the work, submits it at their own direction, and § 512(c)
is available (§7.5). **I believe the ruling does not reach this case, but it will be argued,
and it should be distinguished explicitly rather than quietly stepped around.** Rule 14 says
superseded reasoning is preserved, never deleted — so the distinction needs writing down.

**9 · Is the gallery even part of version one?**
§9's third option — uploads go to the host, guests never browse — removes almost every hard
problem in §7 at the cost of most of the fun. Because it is a strict subset, it can ship as a
host toggle defaulting off, and the first three parties can decide it.

### Two things that are not decisions, but need doing

- **Test HEIC on a real iPhone**, set to *High Efficiency*, in Safari and in the in-app
  browsers guests actually use (Instagram, WhatsApp). Thirty minutes. §5.1 depends on it.
- **Test a large POST through Render**, because Render documents no request-size limit at
  all and the 100 MB figure is an inference from Cloudflare's published plan limits. §5.4
  depends on it.

---

## 12 · Sources

All fetched 10 September 2026. Dates given are the page's own stated date where it had one.

### Platform and browser behaviour
- WebKit `WKFileUploadPanel.mm` (trunk source, fetched 2026-09-10) — https://raw.githubusercontent.com/WebKit/WebKit/main/Source/WebKit/UIProcess/ios/forms/WKFileUploadPanel.mm — the `accept`→representation-mode logic and the video `AVAssetExportSession` transcode
- WebKit bug 239001 (filed 2022-04-08, NEW) — https://bugs.webkit.org/show_bug.cgi?id=239001 — `accept="image/heic"` returns JPEG
- WebKit bug 267277 (resolved 2024-03-05) — https://bugs.webkit.org/show_bug.cgi?id=267277 — conditional transcoding introduced
- WebKit bug 270470 (NEW, 2024-03-04) — https://bugs.webkit.org/show_bug.cgi?id=270470
- WebKit bug 237190 (NEW, 2022-02-25) — https://bugs.webkit.org/show_bug.cgi?id=237190 — no event for HEIC→JPEG conversion
- WebKit bugs 318572 and 323317 (both NEW) — picker storage and sandbox-extension leaks
- caniuse HEIF (Aug 2026, 14.63%) — https://caniuse.com/heif
- caniuse AVIF (Aug 2026, 95.36%) — https://caniuse.com/avif
- caniuse Web NFC (44.02%; no Safari/iOS) — https://caniuse.com/webnfc
- caniuse Background Sync (Aug 2026; no Safari, no iOS Safari) — https://caniuse.com/background-sync
- caniuse WebCodecs (Aug 2026) — https://caniuse.com/webcodecs
- MDN `<input type="file">` (2026-08-27) — https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/input/file
- MDN `OffscreenCanvas.convertToBlob` (2025-06-23; Baseline since March 2023) — https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas/convertToBlob
- MDN WebCodecs API (2026-08-12) — no `ImageEncoder` — https://developer.mozilla.org/en-US/docs/Web/API/WebCodecs_API
- MDN Background Synchronization API (2024-04-22) — https://developer.mozilla.org/en-US/docs/Web/API/Background_Synchronization_API
- MDN Web NFC API (2024-07-26) — https://developer.mozilla.org/en-US/docs/Web/API/Web_NFC_API
- Apple, HEIF/HEVC formats — https://support.apple.com/en-us/HT207022

### Upload, storage and image pipeline
- Next.js `serverActions` config (v16.3.4, 2026-09-07) — https://nextjs.org/docs/app/api-reference/config/next-config-js/serverActions
- Cloudflare Workers platform limits (2026-09-05) — https://developers.cloudflare.com/workers/platform/limits/
- Cloudflare R2 presigned URLs (2026-08-22) — https://developers.cloudflare.com/r2/api/s3/presigned-urls/
- Cloudflare R2 S3 API compatibility (2026-07-31) — https://developers.cloudflare.com/r2/api/s3/api/
- Cloudflare R2 multipart objects (2026-07-29) — https://developers.cloudflare.com/r2/objects/multipart-objects/
- Cloudflare R2 CORS (2026-07-31) — https://developers.cloudflare.com/r2/buckets/cors/
- Cloudflare R2 public buckets (2026-06-16) — https://developers.cloudflare.com/r2/buckets/public-buckets/
- Cloudflare R2 platform limits (2026-06-08) — https://developers.cloudflare.com/r2/platform/limits/
- Cloudflare R2 pricing (2026-08-07) — https://developers.cloudflare.com/r2/pricing/
- Cloudflare Images pricing (2026-07-08) — https://developers.cloudflare.com/images/pricing/
- Cloudflare Images input formats incl. HEIC — https://developers.cloudflare.com/images/llms-full.txt and https://developers.cloudflare.com/images/optimization/features/ (2026-06-16)
- Cloudflare Turnstile overview (2026-08-14) — https://developers.cloudflare.com/turnstile/
- Cloudflare Turnstile plans (2026-08-14) — https://developers.cloudflare.com/turnstile/plans/
- tus resumable upload protocol 1.0.0 (2016-03-25) — https://tus.io/protocols/resumable-upload
- IETF `draft-ietf-httpbis-resumable-upload-12` (2026-07-06, "I-D Exists") — https://datatracker.ietf.org/doc/draft-ietf-httpbis-resumable-upload/
- Uppy AWS S3 plugin (docs v5.2.1) — https://uppy.io/docs/aws-s3/
- tus-js-client API docs — https://github.com/tus/tus-js-client/blob/main/docs/api.md
- AWS S3 multipart limits — https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html
- AWS S3 pricing (Price List offer file, publication date 2026-08-31) — https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonS3/current/us-east-1/index.json
- Backblaze B2 pricing — https://www.backblaze.com/cloud-storage/pricing
- Bunny.net storage and CDN pricing — https://bunny.net/pricing/storage/ and https://bunny.net/pricing/
- Supabase pricing and resumable uploads — https://supabase.com/pricing and https://supabase.com/docs/guides/storage/uploads/resumable-uploads
- Vercel Blob usage and pricing (2026-08-11) — https://vercel.com/docs/vercel-blob/usage-and-pricing
- DigitalOcean Spaces pricing — https://www.digitalocean.com/pricing/spaces-object-storage
- Scaleway object storage pricing — https://www.scaleway.com/en/pricing/storage/
- sharp install docs (v0.35.4, 2026-08-26) and output API — https://sharp.pixelplumbing.com/install/ and https://sharp.pixelplumbing.com/api-output/
- libheif README — https://github.com/strukturag/libheif
- imgproxy format support — https://docs.imgproxy.net/image_formats_support
- ImageMagick formats — https://imagemagick.org/formats/
- `heic2any@0.0.4` bundle size — https://data.jsdelivr.com/v1/packages/npm/heic2any@0.0.4
- `browser-image-compression` v2.0.2 README — https://github.com/Donaldcwl/browser-image-compression
- Cloudinary pricing — https://cloudinary.com/pricing · imgix pricing — https://imgix.com/pricing
- Render pricing — https://render.com/pricing · outbound bandwidth — https://render.com/docs/outbound-bandwidth · DDoS protection (Cloudflare) — https://render.com/docs/ddos-protection

### Law, consent and moderation
- GDPR Art. 2, Art. 3, Art. 4, Art. 12, Art. 17, Art. 26, Art. 27 and Recitals 18 and 51 — https://gdpr-info.eu/
- CJEU C-101/01 *Lindqvist* (2003-11-06) — https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A62001CJ0101
- CJEU C-212/13 *Ryneš* (2014-12-11) — https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A62013CJ0212
- EDPB Guidelines 3/2019 on video devices (final, adopted 2020-01-30) — https://www.edpb.europa.eu/sites/default/files/files/file1/edpb_guidelines_201903_video_devices_en_0.pdf
- Regulation (EU) 2022/2065 (DSA), Official Journal text, Arts. 3, 11, 13, 15–19, 24 and Recital 14 — https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32022R2065
- EU SME definition — https://single-market-economy.ec.europa.eu/smes/sme-fundamentals/sme-definition_en
- EU AI Act implementation timeline and Art. 5 — https://artificialintelligenceact.eu/implementation-timeline/ and /article/5/
- Online Safety Act 2023 ss.3, 4, 9, 10, 23 and Schedule 1 — https://www.legislation.gov.uk/ukpga/2023/50/
- UK Government, Online Safety Act explainer (updated 2025-04-24) — https://www.gov.uk/government/publications/online-safety-act-explainer/online-safety-act-explainer
- 740 ILCS 14/10, 14/15, 14/20 (BIPA) — https://codes.findlaw.com/il/chapter-740-civil-liabilities/
- Tex. Bus. & Com. Code § 503.001 (CUBI) — https://codes.findlaw.com/tx/business-and-commerce-code/bus-com-sect-503-001/
- NY Civil Rights Law §§ 50 and 51 — https://www.nysenate.gov/legislation/laws/CVR/50 and /51
- 18 U.S.C. § 2258A and § 2258E — https://www.law.cornell.edu/uscode/text/18/2258A and /2258E
- 18 U.S.C. § 2711 — https://www.law.cornell.edu/uscode/text/18/2711
- 47 U.S.C. § 230 — https://www.law.cornell.edu/uscode/text/47/230
- 17 U.S.C. § 512 — https://www.law.cornell.edu/uscode/text/17/512
- US Copyright Office DMCA designated agent directory and FAQ ($6, 3-year expiry) — https://www.copyright.gov/dmca-directory/ and /faq.html
- W3C TAG, *Good Practices for Capability URLs* (First Public Working Draft, 2014-02-18) — https://www.w3.org/TR/capability-urls/
- NCMEC CyberTipline API documentation (2026-08-26) — https://report.cybertip.org/ispws/documentation
- NCMEC CyberTipline data (CY2025) — https://www.missingkids.org/cybertiplinedata
- Microsoft PhotoDNA — https://www.microsoft.com/en-us/photodna · Azure Content Moderator deprecation — https://learn.microsoft.com/en-us/azure/ai-services/content-moderator/overview · Azure AI Content Safety — https://learn.microsoft.com/en-us/azure/ai-services/content-safety/overview
- Google, protecting children tools for partners — https://protectingchildren.google/tools-for-partners/
- Cloudflare CSAM Scanning Tool (2026-05-01) — https://developers.cloudflare.com/cache/reference/csam-scanning/
- AWS Rekognition pricing — https://aws.amazon.com/rekognition/pricing/ · Google Cloud Vision pricing — https://cloud.google.com/vision/pricing · Hive — https://thehive.ai/pricing · OpenAI moderation — https://developers.openai.com/api/docs/guides/moderation

### Products
- GuestPix — https://guestpix.com/ , /weddings-pricing/ , /parties-pricing/ , /faq
- Kululu — https://www.kululu.com/ , /pricing , and help.kululu.com articles dated Jan–Apr 2026
- GuestCam — https://guestcam.co/pricing and /photo-sharing/weddings
- GuestSnap — https://www.guestsnap.com/ · Wedibox — https://www.wedibox.com/pricing
- EventShare — https://eventshare.io/pricing · PicturesQR — https://www.picturesqr.com/pricing
- Fotify — https://fotify.app/pricing · Wedding Photo Swap — https://www.weddingphotoswap.com/prices and /faqs
- Wedbox — https://www.wedbox.com/ · WedUploader — https://www.weduploader.com/
- Joy — https://withjoy.com/features · Pic-Time — https://www.pic-time.com/pricing/client-delivery-suite and /legal/privacy-policy (June 2026)
- Apple Shared Albums (2026-05-08) — https://support.apple.com/en-us/108314 · Shared Photo Library (2026-01-14) — https://support.apple.com/en-us/118229 and https://support.apple.com/guide/icloud/use-icloud-shared-photo-library-mm544e1bd039/icloud
- Google Photos shared albums — https://support.google.com/photos/answer/6131416
- Dropbox file requests (2025-05-15) — https://help.dropbox.com/share/create-file-request
- SmugMug privacy policy (2026-06-25) · ShootProof privacy policy (2023-03-01) · PhotoCircle privacy policy (2026-03-31)
- *"How Hard Can It Be? Building a Photo Sharing App is easy!"*, dev.to, June 2025 — https://dev.to/wimadev/how-hard-can-it-be-building-a-photo-sharing-app-is-easy-19mo

---

## 13 · Confidence register — what is *not* verified

Listed separately because the brief asked for it and because the difference matters more
than the confidence. Everything here should be checked before it is relied on.

**Blocked sources.** `ico.org.uk`, `ofcom.org.uk` and `iapp.org` returned 403 on every path
attempted; `theknot.com`, `zola.com`, `pixieset.com` and `pic-time.com` also blocked or
403'd. **So every UK Online Safety Act statement in §7.4 comes from the legislation and from
gov.uk, not from the regulator's own guidance.** Specifically unverified: the deadline for
completing the first illegal-content risk assessment (believed 16 March 2025), the children's
access assessment deadline (believed 16 April 2025), the commencement of s.20A and of the
48-hour intimate-image duty, and whether Ofcom has used its s.23 power to exempt small
services.

**Also unverified:**

- **Whether Safari opts into original image format.** The `accept`-as-codec-switch behaviour
  in §5.1 is gated on an `@optional` WebKit delegate method whose implementation could not
  be located. Both possible answers give you JPEG under a restricted `accept`, so the
  recommendation holds either way — but test it.
- **Which Safari release carried the WebKit 267277 fix** (believed 17.5 / May 2024).
- **Live Photo delivery format** — inferred from the absence of any live-photo handling in
  the WebKit source, not from a statement.
- **iPhone 4K video file sizes** — from the iOS Settings screen, approximate; Apple's page
  renders the table in JavaScript and could not be fetched.
- **Android Chrome does not transcode** — believed, not verified. Some Samsung devices can
  be configured to write HEIF, in which case you receive `.heic` with no fallback.
- **QR scanning from the stock camera app** on iOS and Android — long-settled behaviour, not
  re-verified this session.
- **iPhone background NFC tag reading** opening a URL without an app — Apple's Core NFC docs
  did not render usefully.
- **Whether Cloudflare's 100 MB request-body limit applies to Render-hosted services** — an
  inference from Render's statement that it uses Cloudflare plus Cloudflare's published plan
  limits. Render documents no request-size limit at all; its entire published docs corpus was
  grepped and returned nothing. **Test empirically.**
- **Whether R2 presigned uploads bypass that limit** — strongly indicated (R2 independently
  documents a 5 GiB single-part ceiling on the S3 endpoint, and presigned URLs cannot use
  custom domains) but never stated by Cloudflare in those words.
- **Explicit Cloudflare documentation of presigned `UploadPart`** — all seven multipart
  operations are documented and presigning works on the S3 endpoint, but no worked multipart
  presigning example was found.
- **The BIPA judicial gloss** that face geometry derived from a photograph is covered despite
  the photograph exclusion — the statutory text is verified, the case law is not.
- **The amending vehicles** for BIPA's 2024 single-recovery provision (believed SB 2979 /
  P.A. 103-0769) and for CUBI's AI exceptions (believed HB 149 / TRAIGA) — the amended texts
  are verified, the bill numbers are not.
- **US state comprehensive privacy laws** — IAPP's tracker is member-gated. The belief that a
  business this size falls below every applicability threshold *except possibly for biometric
  provisions* is prior knowledge and needs a proper check. Washington's My Health My Data Act
  and Colorado's biometric amendments are the specific ones to look at.
- **EU Digital Omnibus** — no working URL found on three EU domains. The AI Act date shifts
  are verified; the instrument that caused them is inferred.
- **COPPA's 2025 amendments** — the FTC confirms an amended rule published 22 April 2025, but
  the substance could not be retrieved. Relevant because children attend parties.
- **NCMEC ESP credential intake** — there is no self-serve registration portal; the API docs
  say credentials must be requested from NCMEC. Timeline unknown.
- **Google Photos trash window** returned as 30 days where it has historically been
  documented as 60 for backed-up items. Discrepancy unresolved.
- **Dropbox's file-request behaviour for uploader-to-uploader visibility** is not documented.
- **Pic-Time "Event Share"** could not be confirmed to exist. Do not assert it.
- **`eu-digital-services-act.com` is unreliable for DSA structure** — it described Art. 19 as
  exempting "Articles 16–24"; the Official Journal text shows it disapplies Section 3
  (Arts. 19–28) only. The correction in §7.4 comes from the source text.
