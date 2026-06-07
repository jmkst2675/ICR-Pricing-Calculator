# ICR Blog & Backlink Automation Agent — Setup Plan

**Business:** Integrated Contracting & Renovations (ICR) — Pittsburgh design-build / home
renovation firm (kitchens, bathrooms, basements, decks, patios, driveways, additions).
**Primary site:** integratedcontractingandrenovations.com (blog at `/journal`)
**Audience:** Greater Pittsburgh / South Hills homeowners planning renovation projects.
**Goal:** Automate (a) regular blog post drafting and (b) legitimate, durable backlink
growth — without tripping search-engine spam penalties.

---

## TL;DR — what an agent can and can't do for you

| You want | Verdict | Why |
|---|---|---|
| Generate SEO blog drafts on a schedule | ✅ Great fit | This is the highest-leverage, lowest-risk automation. |
| Internal linking between your own posts/services | ✅ Great fit | Pure white-hat SEO, fully automatable. |
| Local SEO content (neighborhood/project pages) | ✅ Great fit | Highest ROI for a local contractor. |
| Find backlink/outreach targets + draft pitches | ✅ Good fit | Automate the research & drafting; **you** send/approve. |
| Track who links to you + monitor rankings | ✅ Good fit | Reporting is easy to automate. |
| Auto-post links to forums/comments/directories at scale | ❌ Won't build | Violates [Google link-spam policy](https://developers.google.com/search/docs/essentials/spam-policies); gets sites penalized/deindexed. |
| Buy links / PBNs / link exchanges at scale | ❌ Won't build | Same — a way to *lose* rankings, not gain them. |

**The core truth about backlinks:** they work when other people *choose* to link to
content worth citing. Automation accelerates the legit funnel (research → outreach →
content worth linking to → tracking). It cannot fake authority, and trying to gets you
penalized.

---

## Phase 0 — Prerequisites (one-time, ~30 min, needs you)

1. **Confirm the CMS.** The site blocks bots so I couldn't auto-detect it. On any page,
   right-click → *View Page Source*, then Ctrl+F for `generator`, `wp-content`,
   `squarespace`, `webflow`, `wix`, or `_next`. Tell me what you find. This decides the
   publishing path (see Phase 2). The `/journal` URL style suggests **Squarespace or
   Webflow**, but confirm.
2. **Decide the publishing posture:** fully auto-publish vs. *draft-for-human-approval*.
   **Strong recommendation: draft + approve**, at least for the first 1–2 months. AI drafts
   need a human pass for accuracy (prices, code/permit claims, project specifics) and brand
   voice.
3. **Gather inputs I'll need:**
   - Brand voice notes / 2–3 existing posts you like as style references.
   - Service list + service areas (neighborhoods: South Hills, Mt. Lebanon, Upper St. Clair,
     Bethel Park, etc.).
   - Any pricing ranges you're comfortable publishing (drives high-traffic "cost guide" posts).
   - Access/credentials for whichever publishing method we pick (kept in secrets, never in git).

---

## Phase 1 — Blog post generation (build first)

**What it does:** turns a keyword/topic into a publish-ready, SEO-structured draft tailored
to ICR's voice and Pittsburgh market.

**Components:**
- `topics/keyword-backlog.md` — prioritized topic list (I'll seed it; see starter list below).
- A generation prompt/template that produces, per post:
  - SEO title + meta description (with target keyword)
  - H1/H2/H3 outline + full body (800–1500 words)
  - Internal links to relevant ICR service pages + prior posts
  - Suggested image slots with alt text
  - `Article`/`LocalBusiness` JSON-LD schema markup
  - FAQ section (feeds Google "People also ask")
- Output as Markdown (or your CMS's import format) into a `drafts/` folder for review.

**Starter topic ideas (local + high-intent, low-competition):**
- "How Much Does a Kitchen Remodel Cost in Pittsburgh? (2026 Guide)"
- "Finished Basement Permits in Allegheny County: What Homeowners Need to Know"
- "Best Deck Materials for Pittsburgh Winters"
- "Bathroom Remodel Mistakes South Hills Homeowners Make"
- "Driveway Replacement Cost in the South Hills"
- Neighborhood project spotlights (Mt. Lebanon, Upper St. Clair, Bethel Park...)

**Cadence:** start at 2–4 posts/month. Consistency beats volume.

---

## Phase 2 — Publishing pipeline (build second, after CMS is confirmed)

Path depends on Phase 0 finding:

- **WordPress** → publish drafts via the REST API (cleanest full automation).
- **Squarespace** → no robust write API; agent prepares formatted drafts + images, you
  paste/schedule. (Semi-automated.)
- **Webflow** → CMS API supports programmatic post creation (good automation).
- **Static site / Git** (like this repo) → agent commits Markdown posts as files; a build
  step renders them. Fully automatable via GitHub Actions.

A **GitHub Action** (scheduled `cron`) can run the whole pipeline weekly: pick next topic →
generate draft → open a PR for your approval → publish on merge.

---

## Phase 3 — Backlink / authority growth (legit playbook)

Ordered by ROI for a *local contractor*:

1. **Local citations & directories (highest ROI).** Ensure consistent NAP (Name, Address,
   Phone) on Google Business Profile, Houzz, Angi, Yelp, BBB, Porch, Thumbtack, Nextdoor,
   chamber of commerce. Agent maintains a tracking sheet + flags inconsistencies. *These are
   the "backlinks" that actually move a local business.*
2. **Linkable content assets.** Cost guides, calculators, and checklists earn links
   naturally. (Note: this repo is literally named *ICR-Pricing-Calculator* — a Pittsburgh
   renovation cost calculator would be an excellent linkable asset. Worth building.)
3. **Outreach automation (research + draft, human sends).** Agent finds relevant Pittsburgh
   blogs, suppliers, realtors, neighborhood associations, and local press; drafts
   personalized pitch emails for guest posts / partnerships / project features. You review
   and send.
4. **Supplier & partner links.** Manufacturers and trade partners often list "where to buy /
   find a pro." Agent compiles the list; you request inclusion.
5. **Tracking & reporting.** Monthly report: new backlinks, lost backlinks, keyword
   rankings, top blog traffic. (Via Google Search Console export + a backlink data source.)

**Explicitly out of scope (won't build):** comment/forum link spam, link farms, PBNs,
paid-link schemes, scraped auto-submissions. They violate search guidelines and risk a
manual penalty on your domain.

---

## Recommended build order

1. Phase 0 prerequisites (you) — confirm CMS + posture.
2. Phase 1 blog generator + 3 sample drafts you can react to.
3. Phase 2 publishing pipeline for your confirmed CMS.
4. Phase 3 local-citation tracker + outreach drafting.
5. Optional: the Pittsburgh renovation **cost calculator** as a flagship linkable asset.

## How this runs as an "agent"

- **Scheduled GitHub Action** (cron) for hands-off recurring drafts → PR for approval.
- **On-demand**: ask me in a Claude Code session ("draft a post on X", "find 10 outreach
  targets for decks") and I produce it live.
- Secrets (API keys, CMS creds) live in GitHub Actions secrets / environment config — never
  committed.

---

*Next step: confirm the CMS (Phase 0, item 1) and your publish posture, and I'll build the
Phase 1 blog generator with 3 sample ICR drafts.*
