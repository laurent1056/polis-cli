# Polis for Normal People — Market Analysis & Marketing Plan

> **Purpose.** Inform product direction toward a version of polis that ordinary web
> citizens would use at a price point under $5/month. This is a marketing document,
> not a spec. It is deliberately opinionated, and it argues against parts of the
> current positioning.
>
> **Method.** Five review passes: (1) product teardown from this repo and the live
> `polis.pub`; (2) competitive landscape; (3) market sizing; (4) audience
> segmentation; (5) a red-team pass that killed the weaker conclusions of passes
> 1–4. Externally-sourced figures are cited inline and dated; treat any number
> without a citation as an internal estimate, labelled as such.

---

## 1. Executive summary

**What polis actually is today:** a complete, working, decentralized publishing and
social product — signed markdown on your own domain, a full web app (feed, drafts,
comments, blessings, E2E-encrypted DMs, themes), and a hosted on-ramp at
`polis.pub` where a handle and an email get you a live site in under a minute. It is
much further along than "a CLI." The engineering is not the bottleneck.

**What the market says:** the bottleneck is that *nobody knows it exists*, and the
thing it currently leads with — ownership, keys, decentralization — has never once
been sufficient to move normal people. Mastodon has had a decade and roughly
750k–1M monthly actives ([Fediview, 2026](https://fediview.com/articles/mastodon-vs-bluesky-vs-nostr-2026/)).
Bluesky reached ~27.5M monthly actives ([Sprout Social, 2026](https://sproutsocial.com/insights/bluesky-statistics/))
by being a *good Twitter*, not by being decentralized. Normal people have never
bought sovereignty. They buy an outcome.

**The recommendation, in one line:**

> Stop selling *ownership*. Sell **"one page on the internet that is actually
> yours — and provably you."** Ship it as a mobile-first, jargon-free
> `handle.polis.pub` that is free forever, and charge $3–5/month for the custom
> domain and the things that make it feel like a real home. Ownership becomes the
> reason it's *better*, discovered after the sale, not the pitch that makes it.

**The strategic reframe that makes the price point work:** polis's static-file
architecture means a free user costs next to nothing to serve. That is a structural
advantage over every database-backed competitor, and it is what lets polis run the
enormous top-of-funnel that a sub-$5 price point mathematically requires (§5.3).

**Honest ceiling.** At this price and category, a realistic 3-year outcome is
roughly **$2M–7M ARR** (§5.3). That is an excellent bootstrapped business and a
poor venture outcome. Every recommendation below is optimized for the former. If
the goal is the latter, this plan is the wrong plan and the answer is a different
market (developer/enterprise provenance infrastructure), noted in §9.

---

## 2. Pass 1 — What the product actually is

Read from this repo (`README.md`, `docs/general/vision.md`,
`docs/general/concepts/`, `webapp/`, `CHANGELOG.md` through v0.66.0) and from the
live landing page at `polis.pub`.

### 2.1 The shipped surface

| Layer | State | Normie-relevant? |
|---|---|---|
| **Identity** | Ed25519 keypair + domain, published at `.well-known/polis` | Invisible — good |
| **Content** | Signed markdown files, versioned, exportable | Invisible — good |
| **Hosted on-ramp** | `handle.polis.pub`, handle + email magic link, no password | **Yes — this is the product** |
| **Web app** | Go SPA: feed, drafts, publish, comments, blessings, profiles, notifications, settings, site download (~60 API routes) | Yes |
| **Social** | Follow, cross-domain comments, blessing (author-curated replies), network feed | Yes |
| **DMs** | End-to-end encrypted, password-derived keys, BIP39 recovery, server-to-server delivery with no broker (v0.65.0) | Yes — and underused in marketing |
| **Presentation** | Two shapes (blog / infinity stream), seven CSS themes | Yes |
| **CLI** | `polis init/post/follow/comment/render/dm/tag/migrate/...`, all `--json` | No — builders only |
| **PQL** | Query language driving every read surface, public `/pql/<sentence>` endpoint | No — builders only |
| **Discovery Service** | Metadata coordination layer (source not in this repo) | Invisible — good |

**Assessment:** the "Level 5–7" rungs of the ladder in `docs/general/vision.md` are
substantially built, not aspirational. A non-technical person can get a live,
signed, exportable site today without touching a terminal. That is the single most
important and least-communicated fact about this project.

### 2.2 What's missing for normal people

Ranked by how much each one blocks the plan in §7.

1. **No mobile-native experience.** The web app is a desktop-shaped SPA. Normal
   people compose on phones. This is the #1 blocker, and everything in §7 assumes
   it gets fixed.
2. **The signature is invisible.** Every post is cryptographically signed and
   nothing in the reader-facing UI makes that legible or shareable. This is the
   single biggest wasted asset in the product (§4.3).
3. **The empty-network problem is unmitigated.** No import, no cross-posting, no
   "bring your existing audience." The vision doc explicitly endorses syndicating
   *into* existing networks; the product doesn't do it yet.
4. **Jargon leaks into the consumer surface.** *Bless, shape, bundle, PQL,
   discovery service, snippet, beseech.* Every one of these is a comprehension tax
   on a first-time visitor.
5. **No in-flow domain purchase.** The $5 tier's core value (custom domain)
   currently requires the user to go buy a domain elsewhere and configure DNS.
   That is where the funnel will leak hardest.

### 2.3 The current pitch, assessed

`polis.pub` today leads with: *"yours, truly"*, signed content, no lock-in, the
blessing model, and portability (`flynn.polis.pub → flynn.vercel.app → flynn.com`).

The writing is genuinely good — better than almost anything in the category. But
that third example URL tells you exactly who the copy is written for. Someone who
knows what Vercel is, is not a normie. The FAQ is excellent and should largely
survive; the hero should not.

---

## 3. Pass 2 — Competitive landscape

### 3.1 Where polis actually competes

Polis's self-image is "decentralized social network," which puts it against
Mastodon/Bluesky/Nostr. **That is the wrong frame for a normie plan** — it's the
hardest, most crowded, most network-effect-locked market on the internet, and
`docs/general/vision.md` already concedes that step four is where these attempts
die.

The frame that pays is **owned personal presence**: the market where people already
hand over money, monthly, for a small piece of the web with their name on it.

| Category | Player | Scale | Price | What polis has that they don't |
|---|---|---|---|---|
| Link-in-bio | **Linktree** | ~70M profiles, $61.6M revenue ([Sacra, 2026](https://sacra.com/c/linktree/)) | Free / $5–24 | You own it; it's a real site, not a rented card |
| One-page sites | **Carrd** | 4M+ sites, $1.5M+ ARR, ~2 people ([case study, 2024](https://medium.com/@rohidasgowda/carrd-case-study-5f48a7131e0c)) | $9–49/yr | Writing, social graph, portability |
| Indie blogging | **Bear Blog** | Thousands | **$5/mo** ([bearblog.dev](https://bearblog.dev/)) | Identity, network, signatures, export |
| Indie blogging | **Micro.blog / Micro.one** | Tens of thousands | **$1–5/mo** ([micro.blog](https://micro.blog/about/pricing)) | Cryptographic identity, true file export |
| Newsletters | **Substack** | 50M active subs, 5M paid | Free + 10% cut | No cut; you own the list's home |
| Newsletters | **Ghost / beehiiv** | — | $18 / $49 per mo | 4–10× cheaper |
| Decentralized social | **Bluesky** | ~42M registered, ~27.5M MAU ([Sprout, 2026](https://sproutsocial.com/insights/bluesky-statistics/)) | Free | A real indexable website, not a repo |
| Decentralized social | **Mastodon** | ~10.5M accounts, ~750k–1M MAU ([Fediview, 2026](https://fediview.com/articles/mastodon-vs-bluesky-vs-nostr-2026/)) | Free | No instance to pick; no instance to lose |

Underlying market: website builder platforms ≈ **$2.36B in 2026**
([Business Research Insights](https://www.businessresearchinsights.com/market-reports/website-builder-platforms-market-107190));
link-in-bio ≈ **$1.8B in 2025 → $6.4B by 2034**
([Dataintelo](https://dataintelo.com/report/link-in-bio-platform-market)).

### 3.2 The three lessons from the comp set

**Bear Blog and Micro.blog prove the price point is real.** $5/mo and $1/mo for a
personal writing space are live, working, sustainable products with paying
customers. Polis does not have to invent willingness-to-pay in this category —
only to win share of it with a materially better product, which it plausibly has.

**Carrd proves the operating model.** 4M sites and $1.5M ARR on a team of ~2, with
no VC, no ads, and effectively no marketing spend. This is the closest analogue to
what polis should be aiming at, and it's an encouraging one.

**Linktree proves the brutal arithmetic.** $61.6M revenue across ~70M profiles is
**~$0.88 per profile per year**. Carrd is ~$0.38 per site per year. At sub-$5
price points, freemium conversion in this category runs in the low single digits.
Plan for 1–3%, not 10%. This drives everything in §5.3.

### 3.3 Zero market presence

A web search for `polis.pub` in July 2026 returns nothing — no reviews, no
listicles, no directory entries, no coverage. Polis is absent from every "best
decentralized social networks 2026" roundup while Farcaster, Lens, Mastodon and
Bluesky are all present.

This is the actual state of the business: **a strong product with no distribution
and no awareness.** It is also the cheapest problem on the list to start fixing
(§7.2).

---

## 4. Pass 3 — Market sizing and the 2026 tailwinds

### 4.1 The macro numbers

| Signal | Figure | Source |
|---|---|---|
| Registered domain names | **401.6M** (Q2 2026, +6.5% YoY) | [Verisign/DNIB](https://www.businesswire.com/news/home/20260723750413/en/DNIB.com-Reports-Internet-Has-401.6-Million-Domain-Name-Registrations-at-the-End-of-the-Second-Quarter-of-2026) |
| Creators worldwide | **~207M**, ~50M semi-pro | [Demandsage, 2026](https://www.demandsage.com/creator-economy-statistics/) |
| Creator economy value | **$234B–310B**, ~22% CAGR | ibid. |
| Half of creators earn | **< $15,000/yr** | ibid. |
| Website builder market | **$2.36B (2026)** | [BRI](https://www.businessresearchinsights.com/market-reports/website-builder-platforms-market-107190) |
| Link-in-bio market | **$1.8B (2025) → $6.4B (2034)** | [Dataintelo](https://dataintelo.com/report/link-in-bio-platform-market) |

### 4.2 The cultural tailwind — and the trap inside it

2026 is an unusually good year to be the anti-platform:

- **55%** of Americans post less than they did five years ago
  ([Incogni, 2026](https://blog.incogni.com/digital-fatigue-and-burnout/)).
- **47%** have deleted a social or messaging app because of stress or anxiety (ibid.).
- **53%** have become stricter about who can see their posts (ibid.).
- About half cut back on social media in 2025 and more plan to in 2026
  ([SAN, Jan 2026](https://san.com/cc/in-2025-americans-detoxed-from-social-media-in-2026-theyre-quitting-altogether/)).

**The trap:** that first statistic is *evidence against a publishing product*.
People posting less is a headwind for anything whose core loop is "write a post."
The correct read is not "everyone wants to publish somewhere better." It is:

> People are withdrawing from *performing for strangers*, not from *having a
> presence*. The demand is for a **quiet, permanent, low-obligation place that is
> you** — with no metrics, no dogpiles, and no feed pressure.

That is a materially different product brief from "decentralized Twitter," and it
happens to be exactly what polis's architecture produces: no engagement metrics,
no algorithm, author-curated replies, a page instead of a stream.

### 4.3 The 2026 wedge nobody else in this category has: provenance

This is the strongest finding of the whole review.

- **67%** of consumers want to know when they're viewing AI-generated content
  (Edelman Trust Barometer, early 2026, via
  [Internet Pros](https://internet-pros.com/blog/ai-content-provenance-watermarking-c2pa-2026/)).
- **EU AI Act Article 50** machine-readable marking obligations begin
  **2 August 2026**; **California SB 942** took effect 1 January 2026
  ([Sesamedisk](https://sesamedisk.com/ai-content-provenance-2026-c2pa-watermarking/)).
- Industry framing has flipped: *"not signing your content is now the costly
  choice, because unsigned media is increasingly treated as suspect"*
  ([Internet Pros, 2026](https://internet-pros.com/blog/ai-content-provenance-watermarking-c2pa-2026/)).

**Polis has cryptographically signed every piece of content since day one, and says
nothing about it to consumers.** Every post carries an Ed25519 signature over
canonical content, verifiable by anyone, tied to a domain the author controls. That
is a human-authorship provenance claim, sitting unused in the product, in the exact
quarter that provenance becomes a mainstream consumer concern and a regulatory
requirement.

**Caveat, stated plainly:** a signature proves *who published it and that it hasn't
changed* — not that a human typed it. Polis must never claim "proof a human wrote
this," because that claim is false and one debunk would be fatal to the brand. The
defensible claim is narrower and still strong: **"Signed by a person, at an address
they own. Not a platform account. Not an anonymous repost."** Attribution, not
authorship. Market it as *"know who you're reading,"* never *"proof it isn't AI."*

Adjacent standards work (C2PA Content Credentials v2.3, Feb 2026) is focused on
images/video and device/edit chains; polis's signature is over text on an owned
domain. These are complementary, not competing — and long term, aligning the
polis signature so it can be *expressed* as a Content Credential is a cheap
strategic option worth holding.

---

## 5. Pass 4 — Audience and pricing

### 5.1 Who this is actually for

Three segments, in the order they should be pursued. Sizes are internal estimates
built from the cited totals in §4.1.

**Segment A — "The Un-poster" (primary, the normie beachhead).**
30–55, was active on Facebook/Instagram/Twitter, now posts rarely, still has things
to say and no comfortable place to say them. Doesn't want followers; wants a place.
Will pay a small amount to keep it and to have their own name on it.
*Job to be done:* "Give me somewhere on the internet that's mine, that nobody can
take, that I'm not performing in."
*Reachable population, estimate:* 15–25M in English-speaking markets, of whom
perhaps 5–8% would ever pay for personal web presence → **~1M–2M realistic paying
prospects.**
*Why polis wins:* no metrics, no algorithm, blessed comments mean no dogpiles, and
the thing is genuinely permanent.

**Segment B — "The Displaced Writer" (fastest to convert, best word-of-mouth).**
Already writes — Substack, Medium, a newsletter, a dying blog. Angry about the 10%
cut, or about a platform's politics, or about Medium's paywall, or about an
algorithm change. Technically comfortable but not a developer.
*Job to be done:* "Let me keep writing without renting my audience."
*Size:* of ~207M creators, the ~50M semi-professional cohort is the pool; the
sliver that both writes text and resents its platform is maybe **2–5M**.
*Why polis wins:* 0% cut vs Substack's 10%; $3–5 vs Ghost's $18 and beehiiv's $49;
real export vs. a CSV of emails.
*Why to court them second, not first:* they're the loudest and the best
evangelists, but they are not normies, and building for them exclusively is how the
product stays a builder's product.

**Segment C — "The Quiet Family Archivist" (highest emotional value, lowest volume).**
Wants photos, recipes, letters, a life, somewhere that outlives Facebook and
outlives them. Cares enormously about permanence and export.
*Size:* small as a marketing target, but disproportionately high LTV and retention,
and it produces the best organic press.
*Treat as a campaign, not a strategy.*

**Who this is explicitly NOT for:** anyone chasing reach, virality, brand deals, or
audience growth. Polis has no algorithm to game and shouldn't build one. Say so out
loud — it's a positioning asset, not an apology.

### 5.2 Positioning

**Positioning statement (internal):**

> For people who want a place on the internet that's actually theirs, polis is a
> personal home page and quiet social space where everything you write is signed
> with your own key and lives as plain files on your own address — so it can't be
> deplatformed, throttled, or taken away. Unlike Linktree, Substack, or a social
> profile, you can walk away with all of it at any time, and it still works.

**Consumer-facing message ladder** — each rung earns the next:

1. **Hook (what they buy):** *"A page on the internet that's actually yours."*
2. **Proof (why it's true):** *"Your writing is plain files at your own address,
   signed with your own key. Download all of it any time. Nothing to cancel."*
3. **Difference (why it's better):** *"No algorithm, no follower counts, no
   strangers in your replies unless you invite them."*
4. **Depth (for the ones who dig):** *"It's an open protocol. Self-host it, fork
   it, or leave — the network doesn't run through us."*

Ownership is rung 2, not rung 1. That single reordering is the core of this plan.

**Language to retire from consumer surfaces** (keep in docs and builder channels):
*decentralized, protocol, keypair, Ed25519, bundle, shape, PQL, discovery service,
beseech, tenant.*

**On "bless":** `docs/general/reference/in-defense-of-bless.md` makes a good case
and the word is real brand equity. Recommendation: **keep the word in the brand
voice and the story; do not make it the button.** The button should read *"Show
this on my page."* Test it — but the burden of proof belongs on the jargon, not on
the plain English.

### 5.3 Pricing — and the arithmetic that constrains it

The brief is under $5. Here is a structure that fits it and stays consistent with
the promise in `docs/general/vision.md` (§"It pays for itself without locking you
in": everything below the ownership bar is free; the test for the paid side is
*"can a technical user do it for free?"*).

| Tier | Price | What's in it |
|---|---|---|
| **Free — forever** | $0 | `handle.polis.pub`, unlimited posts, follow/comment/bless, DMs, all themes, **full export**. Not a trial. |
| **Polis** | **$3/mo** or **$30/yr** | Your own domain, media/photo storage, simple visitor counts (no follower metrics), extra themes |
| **Polis+** | **$5/mo** or **$50/yr** | Everything above, plus multiple spaces (family/projects), larger media, priority support, early features |
| **Domain bundle** | **+$2/mo** | Domain registered and renewed for you, DNS configured in-flow, one click |

Every paid line is *convenience*, never permission — a technical user can do all of
it free by self-hosting. The promise holds.

**The arithmetic, stated so nobody is surprised later.** Using the comp-set
conversion rates from §3.2 (1–3%) and a blended ~$3.50/mo:

| Registered free users | @1.5% paid | @3% paid | ARR @1.5% | ARR @3% |
|---|---|---|---|---|
| 100,000 | 1,500 | 3,000 | ~$63k | ~$126k |
| 500,000 | 7,500 | 15,000 | ~$315k | ~$630k |
| 1,000,000 | 15,000 | 30,000 | ~$630k | ~$1.26M |
| 3,000,000 | 45,000 | 90,000 | ~$1.9M | ~$3.8M |

**Reaching $1M ARR requires on the order of one to two million registered free
users.** There is no version of a sub-$5 consumer plan that escapes this. Two
consequences, and they are the most important product implications in this
document:

1. **The free tier must be nearly free to serve.** Polis is uniquely well-placed
   here: static signed files on a CDN, no per-user database load, no feed-ranking
   compute. Budget for it deliberately and treat cost-per-free-user as a tracked
   metric. This is a genuine structural moat versus every DB-backed competitor.
2. **Top-of-funnel is the whole game.** Every product decision should be graded on
   whether it increases signups, not ARPU. Do not add a fourth tier. Do not
   discount. Grow the numerator.

**Headwind to price against:** 41% of consumers report subscription fatigue and
active cancellations hit 47% in 2026, up from 31% in 2024
([Readless](https://www.readless.app/blog/subscription-fatigue-statistics-2026)).
Mitigations: lead with annual pricing ($30/yr reads as "a domain," not "a
subscription"); make the free tier permanently good so churn lands on free rather
than gone; and consider a **lifetime tier ($99–149)** — it suits the permanence
story, converts the archivist segment, and front-loads cash.

---

## 6. Pass 5 — Red team

Every claim above, attacked. What survived is what the plan rests on.

**"Ownership sells."** *Killed.* Diaspora, Solid, IndieWeb, Nostr and Mastodon all
led with it; none crossed to normal people. Bluesky won by being a nice Twitter.
Ownership is a retention and differentiation asset, not an acquisition one.
→ Demoted to rung 2 of the message ladder.

**"The anti-social-media moment is a tailwind."** *Survived, with a correction.*
It's real (47% deleted an app; 55% post less), but it's a withdrawal from
performance, not a migration to a better publishing tool. → Reframed the product
around *presence*, not *posting* (§4.2).

**"Provenance is the wedge."** *Survived, narrowed.* The demand and the regulation
are real and 2026-timed, but a signature proves attribution, not human authorship.
→ Claim restricted to "know who you're reading." Any "not AI" claim is prohibited.

**"$5 is a proven price."** *Survived.* Bear Blog is live at exactly $5/mo,
Micro.one at $1/mo. Not speculative.

**"Normies will pay for a website."** *Survived, but weakly, and this is the plan's
central risk.* Most will not. The comps say 1–3%. → Built into §5.3 rather than
wished away.

**"Polis can win decentralized social."** *Killed.* Bluesky has ~27.5M MAU and
polis has no public awareness at all. Fighting for that frame is fighting the
strongest network effects on the internet with no distribution.
→ Reframed to compete in *owned personal presence* against Linktree/Carrd/Bear.

**"The blessing model is a killer feature."** *Survived as substance, killed as
messaging.* The mechanic genuinely solves the reply-guy problem that's driving the
47% away. The word is a comprehension tax at first contact.
→ Keep the mechanic, plain-language the UI, keep "bless" as brand voice.

**"E2E DMs are a selling point."** *Partially survived.* Real and impressive
engineering, but polis will not beat Signal or iMessage at messaging and shouldn't
try. → Position DMs as *"and you can talk to people privately here too"* — a
completeness proof and a retention feature, not a headline.

**"Self-hosting is the differentiator."** *Killed for this audience.* Under 1% of
the target segments will ever self-host. It's the guarantee that makes the promise
credible, and it belongs in the FAQ, not the hero. (`polis.pub`'s current FAQ
already handles this well.)

**Biggest unmitigated risk the red team could not dismiss:** polis is a
publishing product being sold into a moment when people are publishing *less*. The
plan's answer is to sell presence over posting — but if usage after signup is
"created a page, wrote twice, stopped," retention and word-of-mouth both die. This
is the thing to instrument first (§8).

---

## 7. The plan

### 7.1 Product direction (what marketing needs built, in order)

1. **Mobile-first web app (PWA).** Non-negotiable and first. Compose, publish,
   read the feed, reply, on a phone, well. Nothing else in this plan works without
   it.
2. **Make the signature visible and shareable.** A verified marker on every post
   and profile — *"Signed by alice.com"* — clicking through to a plain-English
   explanation of what was verified and what wasn't. This turns invisible
   cryptography into the product's most differentiated visible feature, in the
   quarter the market starts caring (§4.3).
3. **In-flow domain purchase and DNS.** Register, configure, and renew a domain
   inside the upgrade flow. This is the paid tier's core value and currently the
   largest funnel leak.
4. **Import and syndication.** Import from Substack/Medium/WordPress/RSS on
   signup; auto-cross-post to Bluesky and Mastodon with a canonical link home.
   This solves the empty-network problem, and `docs/general/vision.md` already
   blesses the strategy ("syndicate *into* the networks above rather than having to
   defeat them").
5. **De-jargon the consumer surface.** A copy pass over the web app and landing
   page against the retire-list in §5.2.
6. **Onboarding that produces a finished page in 90 seconds.** Handle → email →
   name, photo, one line about you → *published, share this link.* Getting a
   shareable artifact out of signup is what drives the referral loop the funnel
   depends on.
7. **"Download everything" made prominent.** `docs/general/vision.md` is right that
   it matters more for being *seen* than clicked. Put it where people see it.

Explicitly **not** on this list: an algorithm, follower counts, trending, growth
tools. Their absence is the positioning.

### 7.2 Go-to-market

Budget assumption: near-zero paid spend, small team. Carrd's model (§3.2) is the
template.

**Fix the front door first (weeks 1–4).** Rewrite the `polis.pub` hero to the §5.2
ladder. Replace `flynn.vercel.app` with something a normal person recognizes. Add
20 real example sites — the empty-gallery problem is a conversion killer. Then get
listed everywhere polis is currently absent: AlternativeTo, Product Hunt,
privacytools.io, every "best decentralized social" and "Linktree alternative"
roundup, IndieWeb wiki, Awesome lists. This is cheap, and it is the entire reason
§3.3 exists.

**SEO against the comp set (ongoing, compounds).** The highest-intent queries in
this market are comparative and already have volume: *Linktree alternative that I
own, Substack alternative no cut, Medium alternative own domain, how to leave
Substack, personal website that isn't Wix, own your blog domain.* Write one honest,
genuinely useful comparison page per competitor — including where they're better.
This is how Bear Blog and Carrd got found.

**Ride the provenance news cycle (Aug–Oct 2026).** EU AI Act Article 50 marking
obligations begin 2 August 2026. Publish a clear, technically honest piece —
*"What signing your writing actually proves (and what it doesn't)"* — that explains
attribution vs. authorship better than anyone else, with polis as the working
example. The intellectual honesty is the marketing; this project's docs are already
written that way.

**Launch moments (2–3 in year one).** HN and Product Hunt, but with the *normie*
framing, not the protocol framing. The strongest HN-shaped story available is the
one this repo already tells: *"We built a social network where the docs are the
product"* (`AGENTS.md`, trail markers, guided tours). Note that HN converts
builders, not the primary segment — treat it as credibility and contributor
acquisition, not user acquisition.

**Displaced-writer partnerships (quarters 2–4).** Every platform controversy —
a Substack policy fight, a Medium paywall change, a fee increase — is a demand
spike. Have a migration tool and a landing page ready *before* the next one. Offer
free Polis+ to 50 mid-sized writers in exchange for nothing but honest public
feedback. Segment B's evangelism is the cheapest growth channel available.

**The referral loop.** Every polis page is a real, indexable website carrying a
tasteful *"made with polis"* mark. 4M Carrd sites is what that compounds into.
Combined with the one-click follow link the landing page already describes, this is
the organic engine — protect it and measure it.

### 7.3 Twelve-month shape

| Quarter | Focus | Milestone |
|---|---|---|
| Q1 | Front door + mobile PWA + de-jargon | 10k registered; funnel instrumented end to end |
| Q2 | Domain purchase in-flow; paid tiers live; provenance content push | First 500 paying; ≥1.5% conversion confirmed |
| Q3 | Import/syndication; writer partnerships; SEO compounding | 100k registered; ~2k paying |
| Q4 | Retention work driven by Q1–Q3 data; lifetime tier | 300k registered; ~6k paying (~$250k ARR) |

Treat these as hypotheses with dates attached, not forecasts.

---

## 8. Metrics and kill criteria

**Instrument these four before spending anything on acquisition:**

1. **Signup → published-first-post rate.** Target > 60%. Below 40%, onboarding is
   broken and no channel work will save it.
2. **30-day return-and-post rate.** This is the direct test of §6's unmitigated
   risk. Target > 25%.
3. **Free → paid conversion.** Target 1.5–3% (comp-set range). Below 1%, the price
   or the paid value proposition is wrong, not the funnel.
4. **Cost per free user per month.** Should be cents. If it isn't, the free tier
   that the whole model depends on is not viable and the architecture advantage in
   §5.3 isn't being realized.

**Kill criteria — decide in advance what would change your mind:**

- If 30-day return-and-post stays below 15% after onboarding and mobile ship, the
  *publishing* frame is wrong for normies. Pivot to pure presence — a permanent
  personal page and link hub, publishing optional — and compete directly with
  Linktree on ownership.
- If conversion is under 1% at 100k users with domains in-flow, the sub-$5
  consumer plan doesn't clear. Move upmarket to Segment B at $9–12 with newsletter
  and paid-subscriber features, and accept a smaller, richer audience.
- If signups stall under 10k after the front-door fix and two launches, the problem
  is the *category*, not the copy. Re-examine §9.

---

## 9. The alternative thesis (hold this open)

Everything above optimizes for a bootstrapped consumer business of $2M–7M ARR.
There is a second, differently-shaped opportunity sitting in the same codebase, and
this document would be dishonest not to name it.

Polis is, incidentally, **a working system for publishing cryptographically signed,
verifiable, machine-readable text at a stable, owned address** — with an open
protocol, an export guarantee, and a documented query API. In a 2026 where EU AI
Act Article 50 marking obligations begin, where unsigned content is becoming
suspect by default, and where AI agents increasingly need to consume text with a
credible attribution chain, that is infrastructure with buyers who are not
price-sensitive: publishers, newsrooms, research organizations, and agent platforms
that need provenance for what they read and write.

That is a smaller number of much larger customers, and it does not conflict with
the consumer plan — the consumer network *is* the proof and the corpus. Do not
pursue both at once with a small team. But if §8's kill criteria fire, this is
where to look next rather than starting over.

---

## 10. The five things that matter

1. **Lead with the outcome, not the ideology.** *"A page that's actually yours"* —
   ownership is the proof, not the pitch.
2. **Ship mobile.** Nothing else in this plan functions without it.
3. **Make the signature visible.** The most differentiated asset in the product is
   currently invisible, in the exact quarter the market begins to care.
4. **Free must be permanent, excellent, and nearly free to serve.** A sub-$5 plan
   needs a million-user funnel; polis's static architecture is what makes that
   affordable. That is the real moat.
5. **Fix the front door before buying traffic.** Polis has no public footprint at
   all. The cheapest growth available is simply existing where people already look.

---

*Prepared July 2026. All external figures cited inline with source and date;
unsourced figures are internal estimates and are labelled as such. Conversion
rates, segment sizes, and the quarterly milestones in §7.3 are hypotheses to be
tested against the metrics in §8, not forecasts.*
