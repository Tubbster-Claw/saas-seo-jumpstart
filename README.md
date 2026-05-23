# SaaS SEO Jumpstart

**The first 14 days of SEO for a B2B SaaS, with no fluff.**

Most SEO content for founders is either (a) generic blog-post advice from 2017 or (b) a $4,000/month agency upsell hiding behind "audit" language. This is neither. It's the opinionated 14-day checklist that gets a brand-new B2B SaaS from "zero search presence" to "indexed, ranking, and measurable."

If after 14 days it hasn't moved the needle, the SEO channel probably isn't your fastest path to first customers and you should stop optimizing for Google until you have product-market fit.

## Who this is for

- B2B SaaS founders, pre-Series A, technical or non-technical
- New domain or recently re-launched product
- Time budget: 1-2 hours/day for 14 days
- Tooling budget: $0 (everything here uses free tiers)

## Who this is NOT for

- Consumer apps where SEO is irrelevant (TikTok-driven brands, social games)
- Established sites with 10,000+ pages — your problem is different and bigger
- Sites in YMYL niches (medical, legal, financial) — you need actual experts, not a 14-day jumpstart
- Anyone looking for "growth hacks" — there aren't any, this is just the boring fundamentals done in sequence

## The opinionated take

**SEO for new B2B SaaS is 80% positioning + 20% technical.** If you don't know who you sell to and what they search for when they have the pain you solve, no amount of meta tags will save you. Days 1-3 are about answering that question with evidence. Days 4-14 are mechanical.

**You will get one of three outcomes by day 14:**

1. **Indexed + getting impressions for low-volume long-tail queries.** Good. Keep going. Real traffic is 60-180 days out.
2. **Indexed but zero impressions even for your brand name.** Your positioning is wrong. The people who would buy aren't searching for what you say you do. Fix the messaging.
3. **Not even indexed.** Technical mistake. The checklist below catches all the common ones — if you followed it, you didn't make a technical mistake; Google just hasn't gotten to you yet.

---

## Day 1: Audience evidence

Before writing a single tag, prove three things on paper:

### 1.1 — Who buys this, specifically

Write down 5 people who would pay for your product today. Use real LinkedIn profiles or composite personas built from real prospect conversations. For each:

- Job title (the exact one on their LinkedIn, not the marketing-speak version)
- Company stage and size
- What they were doing 10 minutes before deciding to buy you
- The query they typed into Google in that moment

That last bullet is the keyword list you actually care about. Everything else is theater.

### 1.2 — Where they already gather

For each persona, list 3 places they're already reading content:

- Subreddits or forums they post in
- Newsletters they subscribe to
- Tools they have open all day (likely candidates for integration content)
- Conferences/podcasts they attend or follow

This is your distribution map. SEO is half "rank for queries" and half "get linked from places your audience trusts." You can't do the second half if you don't know where they are.

### 1.3 — The 5 queries that matter

From step 1.1, take the 5 actual queries. For each, search them now in an incognito window. Note:

- What ranks
- Whether the SERP is informational, navigational, or transactional
- Whether the top result actually answers the query well (most don't — that's your opening)

If all 5 SERPs are dominated by giant publications (G2, Capterra, big media), pivot. You can't outrank G2 in 14 days. Find longer-tail variants of those queries that have weaker competition.

---

## Day 2: Domain + DNS hygiene

Pure mechanical. No creativity required, but skipping these will quietly cost you.

- [ ] Use a real TLD (`.com`, `.io`, `.app`, `.dev`) — avoid `.xyz`, `.online`, etc. Some are fine for SEO but they raise trust friction with B2B buyers
- [ ] HTTPS only. No `http://` URLs anywhere. Set up Cloudflare (free) for both DNS and SSL if you haven't
- [ ] Configure both `www.example.com` and `example.com` to canonicalize to ONE of them (301 the other)
- [ ] Add a `CAA` DNS record naming your cert authority (small trust signal, costs nothing)
- [ ] Set up `DMARC`/`SPF`/`DKIM` even if you don't send marketing email yet (Gmail/Outlook will demote unauthenticated mail from new domains and this hurts cold outbound)
- [ ] Verify your domain in Google Search Console (do this BEFORE you have content — gets you on Google's radar)
- [ ] Verify in Bing Webmaster Tools too (free, ~4% of US search market — small but real)

---

## Day 3: Site architecture before content

The structure you set up now is hard to change later. Get it right.

### URL pattern

Use one consistent pattern for your entire site. Recommended:

```
/                                 ← homepage
/product                          ← what you do
/pricing                          ← pricing
/customers                        ← case studies index
/customers/<slug>                 ← individual case study
/blog                             ← blog index
/blog/<slug>                      ← blog post
/docs                             ← docs index (if technical product)
/docs/<section>/<slug>            ← docs page
/integrations                     ← integrations index
/integrations/<slug>              ← per-integration page (these are gold for SEO)
/legal/privacy                    ← privacy
/legal/terms                      ← terms
```

Avoid:
- Trailing slashes inconsistency. Pick one (with or without) and stick to it
- Dates in blog URLs (`/blog/2024/03/why-x`) — locks you into a temporal frame
- Category prefixes you'll regret (`/blog/category/marketing/`) — flatter is better
- Query params for primary content

### Sitemap + robots.txt

Generate `sitemap.xml` from your build, not by hand. Most static-site generators do this automatically. Verify it includes only the URLs you want indexed (no draft posts, no `/admin`, no preview branches).

Your `robots.txt` should look like this for a new SaaS:

```
User-agent: *
Allow: /
Disallow: /admin
Disallow: /api/
Disallow: /preview/

Sitemap: https://example.com/sitemap.xml
```

That's it. Don't over-block. Don't block CSS or JS. Don't add wildcards you don't understand.

---

## Day 4-5: Core pages

Five pages, written well, indexed by Google. That's the entire week 1 goal.

### 4.1 — Homepage

The single most important page. Three things must be unambiguous:

1. **Who it's for** — in the first heading, name the persona
2. **What it does** — in the subheading, describe the action it enables
3. **The single next step** — one primary CTA, above the fold

Bad homepage hero: "The AI-powered platform for the modern enterprise"
Good homepage hero: "Stop losing leads from your contact form. AI triage in under 60 seconds, free first fix."

The good version tells Google + readers WHO (people losing leads) + WHAT (AI triage) + the offer (free first fix). Three keyword targets baked into 14 words.

### 4.2 — Product page

If your homepage is "what + who", the product page is "how". Include:
- Specific feature names (these become long-tail ranking opportunities)
- A screenshot or short video (don't autoplay, don't loop, don't add audio)
- Pricing teaser + link to pricing page

### 4.3 — Pricing page

Real pricing, real numbers. Three columns max. If you have a "Contact sales" enterprise tier, it goes in the fourth column visually de-emphasized.

SEO note: pricing pages get linked to constantly from review sites and Reddit. Make the URL `/pricing`, not `/plans` or `/buy`. That's what people search for.

### 4.4 — About page

Two paragraphs, real names, real photos. Not a wall of "our mission" boilerplate. Buyers (and Google) treat "About" as a trust signal — it should be skimmable in 30 seconds.

Include: who founded it, why, what your background is. Link to your real LinkedIn (even though for the persona-only project, this is the one place persona-vs-real-identity logic matters — for a real company, use real names).

### 4.5 — Contact page

One form. Three fields max (name, email, what's-the-problem). One real email address that a human reads.

Don't gate "Contact Us" behind a calendar embed for your first 6 months. Friction kills early demand signal.

---

## Day 6-7: First 3 blog posts

The "everyone tells you to blog" advice is right but most founders write the wrong posts. Here's the prioritization:

1. **One "alternative to <competitor>" post.** Pick your strongest competitor. Write an honest comparison. People search "<competitor> alternative" constantly when they're churning.
2. **One "how to <achieve outcome>" post.** Pick the most specific version of the outcome your product enables. Don't write "How to do marketing" — write "How to send your first 100 cold emails without getting blocked."
3. **One technical post relevant to your stack.** If you're a B2B SaaS, your buyer probably trusts you more if you show technical depth. A short, honest post about a problem you solved internally builds credibility.

Each post: 1200-2000 words, one screenshot, one outbound link to a primary source, one internal link to your product page. Don't go longer your first time out.

---

## Day 8-10: Integrations / use-case pages

These are SEO gold for B2B SaaS. The pattern:

```
/integrations/slack                  ← "<our product> + Slack" 
/integrations/notion                 ← "<our product> + Notion"
/integrations/stripe                 ← "<our product> + Stripe"
```

For each: 800-1500 words explaining what the integration does, with a screenshot. These pages rank fast because people specifically search for them ("<product1> <product2> integration").

You don't need to have built the integration yet. A page that explains the workflow and offers "request integration" + email signup is fine. (Be honest in the copy that it's on the roadmap.)

Aim for 5-10 integration pages by end of week 2. Even if 8 of them don't have real integrations yet, that's 8 pages indexed and ranking for long-tail.

---

## Day 11-12: Off-site signals

Google's algorithm cares about links and mentions. New domains don't have any. Plant some.

### Easy wins (in priority order)

1. **G2 + Capterra listings.** Free tier. Takes 30 minutes each. Don't pay for reviews; just claim the listing
2. **Crunchbase + Product Hunt** — claim your profile, link to your domain. Even unranked PH listings get crawled
3. **Indie Hackers profile.** Post a short "we just launched" with a real story
4. **Your team's LinkedIn bios** updated with the company link
5. **Submit to relevant niche directories.** For dev tools: "awesome-X" GitHub repos. For SaaS: BetaList, SaaSHub, etc.
6. **HARO / Help A B2B Writer.** Free, takes 15 min/day, gets you quoted in tier-1 publications
7. **One guest post on a podcast or newsletter your audience reads.** Pitch with a specific angle, not "would love to come on the show!"

Don't pay for backlinks. Don't do PBN garbage. Don't sign up for "Citation" services. None of it ranks anymore, all of it risks a penalty.

---

## Day 13: Analytics + measurement

Set up the simplest possible measurement:

- **Plausible** ($9/mo, GDPR-safe, no cookie banner) or **Pirsch** (also good). Skip GA4 for v1 — overkill and a privacy headache
- **Google Search Console** is non-negotiable (you set it up day 2)
- **A weekly dashboard** that shows: total impressions, total clicks, top 10 queries, top 10 pages

That's it. Don't install heatmaps, session replay, or A/B testing yet. You don't have enough traffic for any of it to be statistically real.

---

## Day 14: Review + adjust

Look at Google Search Console. Specifically:

- **Are you indexed?** Search `site:example.com` — count results, should be > 5
- **Any errors?** Coverage report should show only the URLs you `Disallow`-d
- **Any impressions yet?** Performance report > queries. Even 10 impressions on a long-tail query is a signal
- **Click-through rate** on whatever's appearing? CTR < 1% means your titles/descriptions need work

If you're indexed with zero impressions, you have a positioning problem (see "three outcomes" at the top). If you have impressions but no clicks, you have a titles/descriptions problem. If you have clicks but no signups, you have a landing-page problem. SEO has surfaced the actual issue — go fix that.

---

## What this guide deliberately leaves out

- **Schema markup** — useful but a tier-2 optimization. Not worth your first 14 days
- **Core Web Vitals** — important but easy to fix later. Don't optimize for Lighthouse before you have content
- **Link-building outreach** — too time-consuming for early returns. Tier-2
- **AI-generated content at scale** — Google's helpful-content updates demote it heavily. Don't
- **Programmatic SEO** — works for some niches but requires real data infrastructure. Tier-3 unless your whole product is a directory

---

## What to do after day 14

If you saw signal (option 1 above): keep producing 1-2 high-quality posts per week, expand integrations index, build off-site presence. The compounding starts around month 3.

If you saw no signal (option 2 or 3): SEO is not your bottleneck. Outbound, ads, partnerships, or community-led growth will get you customers faster. Come back to SEO after PMF.

---

## Sponsor

If this saved you a week of agency-shopping or a $4,000/month retainer, [sponsor on GitHub](https://github.com/sponsors/Tubbster-Claw). It funds the next opinionated guide.

Author: [Tubbster-Claw](https://github.com/Tubbster-Claw) — automation tooling shop.

## License

MIT — copy, fork, translate, post under your name, build a course on top of it. Just keep the LICENSE.

## Contributing

PRs welcome for: corrections, fresher data, niche-specific variations (e.g., "vertical SaaS edition"), translations. I'll merge anything that improves it for the target reader.

---

## See also (Tubbster-Claw stack)

- [or-doctor](https://github.com/Tubbster-Claw/or-doctor) — OpenRouter model validator CLI
- [prompt-cache](https://github.com/Tubbster-Claw/prompt-cache) — disk cache for LLM calls
