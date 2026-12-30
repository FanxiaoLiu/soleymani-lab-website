# Handover Document — Soleymani Lab Website

**Purpose:** everything the next maintainer needs to understand *how this
site exists*. This complements [README.md](README.md), which covers *how
to make day-to-day updates*. Read the README first for workflows; read
this doc for context, accounts, infrastructure, and known quirks.

**Last updated:** December 2026 (last substantive maintainer: Franky Liu)

---

## 1. What this is

A single-page React application that serves as the public website for the
**Soleymani Lab** at McMaster University (Department of Engineering
Physics / School of Biomedical Engineering). It lists the lab's team,
alumni, publications, research areas, news, and open positions. Most
content lives as JSON files in the repo; a suite of interactive Node
scripts (see Part 3 of the README) wraps those files so updates don't
require editing JSON by hand.

- **Live URL:** <https://geneticsensing.com>
- **Fallback URL:** <https://soleymani-lab-website.vercel.app>
- **GitHub repo:** <https://github.com/FanxiaoLiu/soleymani-lab-website>
- **Default branch:** `main` (every push auto-deploys to production via Vercel)

---

## 2. People and roles

| Role | Who | Notes |
|---|---|---|
| Principal Investigator | Dr. Leyla Soleymani | `soleylab@mcmaster.ca` (general) / `soleymanipositions@gmail.com` (position inquiries) |
| Site maintainer (current) | Franky Liu | Undergraduate thesis student; the primary editor through late 2026 |
| GitHub repo owner | `FanxiaoLiu` | The GitHub account that owns the repo |
| Vercel project owner | *[TBD — ask Franky; probably the same GitHub account]* | Who holds the Vercel login that controls deployment |
| Cloudflare account owner | *[TBD — ask Franky]* | Holds the DNS zone for `geneticsensing.com` |
| Site5 account owner | *[TBD — ask Franky]* | Holds the domain registration for `geneticsensing.com` |

> **If you are taking over:** the single most important handover item is
> getting access transferred for the four accounts above (GitHub,
> Vercel, Cloudflare, Site5). Request access in that order; Vercel and
> Cloudflare can be invited by the current owner without any password
> sharing.

---

## 3. Infrastructure — who serves what

```
Browser
   │
   │  (DNS lookup)
   ▼
┌──────────────────────┐
│  Cloudflare DNS      │   ← domain delegated here from Site5
│  ed.ns.cloudflare.com│      (nameservers only — no proxy)
│  wren.ns.cloudflare…│
└──────────────────────┘
   │
   │  resolves apex to 76.76.21.21
   │  resolves www   to cname.vercel-dns.com
   ▼
┌──────────────────────┐
│  Vercel edge         │   ← all page/content hosting + HTTPS
│  Serves the built    │      Automatic rebuild + deploy on git push.
│  React/Vite SPA      │      Edge POPs worldwide except mainland China.
└──────────────────────┘
```

### 3a. Domain registration — Site5

- Registrar: **Site5**, under a legacy "HostBasic" plan
- The only DNS control exposed in Site5's current UI is the **Change
  Nameservers** field — we use that to delegate DNS to Cloudflare
- **Risk:** HostBasic is a legacy product. Site5 (owned by Newfold
  Digital) may sunset it with little notice. If that happens, the domain
  can be transferred to any other registrar; Cloudflare itself offers
  registration at cost (around $9/yr for `.com`).

### 3b. DNS — Cloudflare

- Free plan
- Only DNS records in the zone are:
  - `A @ 76.76.21.21` (Vercel apex IP) — set to **DNS only** (gray cloud)
  - `CNAME www cname.vercel-dns.com` — set to **DNS only** (gray cloud)
- **Do not** turn on the orange-cloud proxy on these two records unless
  you also configure Vercel for it (SSL mode Full-Strict, matching
  verification). Flipping the cloud without the matching setup will
  break SSL cert provisioning.
- No MX records — email for `geneticsensing.com` is intentionally
  unconfigured. Lab email flows through `@mcmaster.ca` and the
  `soleymanipositions@gmail.com` alias.

### 3c. Hosting — Vercel

- Project name: `soleymani-lab-website`
- Root Directory in Vercel settings: `client` (the React app lives in a
  sub-folder because scripts live at the repo root)
- `client/vercel.json` contains the SPA-fallback rewrite that makes
  direct-URL navigation to `/research`, `/people/alumni`, etc. work
  instead of 404-ing
- **Auto-deploy:** every push to `main` triggers a Vercel build;
  typically live within ~90 seconds
- **Deploy status:** check at <https://vercel.com> (sign in as the
  project owner) if the live site ever looks stale

### 3d. Prior hosting — WordPress.com (historical, now replaced)

Before this React site, `geneticsensing.com` pointed at a WordPress.com
site titled "Home — Lab on a chip" (Elementor-built). The WordPress
site still exists on WordPress.com's servers but is no longer reachable
at this domain. If the lab has an active paid WordPress.com plan
associated with it, it can likely be cancelled.

---

## 4. Tech stack

- **Framework:** React 19 (functional components only, no classes)
- **Build tool:** Vite 7 (`client/vite.config.js`)
- **Routing:** `react-router-dom` v7 with `BrowserRouter`
- **Styling:** Tailwind CSS v4 (utility classes inline; design tokens
  for the McMaster maroon/gold palette)
- **Icons:** `lucide-react`
- **Hosting runtime:** Vercel (static files + edge)
- **Data layer:** JSON files in `client/src/data/`, imported directly
  into React components at build time — no API, no database, no backend
- **Content management:** Node 16+ scripts at the repo root (see
  README Part 3)

### Dependency choices worth knowing

- `node-fetch` is kept as a dependency even though modern Node has
  built-in `fetch` — it's imported by two of the maintenance scripts
  for HTTP calls. Node 16 (the version listed in Franky's
  `node --version` probe) doesn't have native fetch. If you move to
  Node 20+ and want to clean up, you can swap to native `fetch` and
  remove the dep.
- `@tailwindcss/vite` is the official Vite plugin for Tailwind v4 —
  configuration lives inline in `vite.config.js`, not in a
  `tailwind.config.js` file.

---

## 5. Repository layout

```
soleymani-lab-website/
├── README.md                       ← Maintainer onboarding (read this first)
├── HANDOVER.md                     ← This file
├── package.json                    ← npm scripts for all maintenance tools
├── pubs.config.json                ← Semantic Scholar author IDs + filter
├── featured.config.json            ← Journal impact factors + score weights
│
├── script-utils.mjs                ← Shared helpers for all scripts
├── add_contacts.mjs                ← npm run contacts:update
├── add_news.mjs                    ← npm run news:add
├── add_publication.mjs             ← npm run pubs:add
├── graduate.mjs                    ← npm run team:graduate
├── map_research_pubs.mjs           ← npm run research:map
├── pick_featured.mjs               ← npm run featured:pick
├── set_pub_image.mjs               ← npm run pubs:image
├── update_alumni.mjs               ← npm run alumni:add
├── update_pubs.mjs                 ← npm run pubs:sync
├── update_team.mjs                 ← npm run team:add
│
└── client/                         ← The React app (Vercel's Root Directory)
    ├── index.html
    ├── vite.config.js
    ├── vercel.json                 ← SPA-fallback rewrite (critical!)
    ├── public/
    │   ├── people/                 ← Team photos
    │   ├── pub-images/             ← Graphical abstracts
    │   ├── news/                   ← News entry images
    │   └── *.jpg, *.webp           ← Hero/research-area imagery
    └── src/
        ├── main.jsx, App.jsx
        ├── index.css               ← Tailwind entry, color-token defs
        ├── assets/hero/            ← Hero-carousel images (imported, not /public)
        ├── components/
        │   ├── Navbar.jsx
        │   └── Footer.jsx
        ├── pages/                  ← One file per route
        │   ├── Home.jsx
        │   ├── Research.jsx
        │   ├── People.jsx
        │   ├── Alumni.jsx
        │   ├── Publications.jsx
        │   ├── News.jsx
        │   ├── Positions.jsx
        │   └── Contact.jsx
        └── data/                   ← All CMS data (edited via scripts)
            ├── team.json
            ├── alumni.json
            ├── publications.json
            ├── featured_publications.json
            ├── research_areas.json
            └── news.json
```

### Conventions worth preserving

- **Numeric IDs on every data entry.** Scripts assume `id` is a number
  (except the PI entry in `team.json` which uses `"pi-1"` as a string).
- **No data file is hand-edited unless the README says so.** The
  scripts preserve custom images, keep IDs stable across syncs, and
  write `.bak` backups.
- **`.claude/` is gitignored.** It's scratch space for Claude Code and
  should never be tracked. There was previously an accidental submodule
  reference at `.claude/worktrees/<name>` — that was cleaned up in
  commit `28bf2fc`.
- **`*.bak` is gitignored.** Scripts write a backup file (e.g.,
  `publications.json.bak`) before any destructive write; these are
  per-maintainer and don't belong in git.

---

## 6. Maintenance scripts — quick reference

Full detail is in the README. One-line summary of each:

| Command | What it does |
|---|---|
| `npm run team:add` | Add a current team member |
| `npm run team:graduate` | Move a team member → alumni in one step |
| `npm run alumni:add` | Add a historical alumnus (never on current team) |
| `npm run contacts:update` | Edit LinkedIn / email for existing team members |
| `npm run pubs:sync` | Pull latest papers from Semantic Scholar |
| `npm run pubs:add` | Manually add a paper (sticky across syncs) |
| `npm run pubs:image` | Set a graphical-abstract image for a paper |
| `npm run featured:pick` | Auto-pick featured publications for the home page |
| `npm run research:map` | Curate "key publications" under each research area |
| `npm run news:add` | Add / edit / delete news entries |

Every script accepts `--dry-run` for a safe preview.

---

## 7. Recurring maintenance

| Task | How often | Command |
|---|---|---|
| Sync publications | Monthly, or whenever a new lab paper is released | `npm run pubs:sync` |
| Refresh featured pubs (reads citation counts) | Quarterly | `npm run featured:pick` |
| Update team photos / roster | As people join or leave | `npm run team:add`, `npm run team:graduate` |
| Post news | When news happens | `npm run news:add` |
| Review open positions wording | Semesterly | Edit `client/src/pages/Positions.jsx` by hand |
| Check Vercel deploy health | After any push, briefly | <https://vercel.com> dashboard |

---

## 8. Known quirks / gotchas

### 8a. Semantic Scholar profile contamination

There is at least one **other** academic named "Leyla Soleymani" (a
cancer-research author, frequent co-author of M. Ashrafizadeh,
K. Hushmandi, A. Zarrabi). Semantic Scholar's author-profile system has
occasionally merged her papers into our PI's profiles. Defense: the
`authorFilter` block in `pubs.config.json` requires every imported paper
to have ≥1 author matching the McMaster lab roster, and outright rejects
any paper with a known wrong-Soleymani co-author on the deny list. If a
new contamination pattern appears, add the offending co-author's name to
`authorFilter.denyAuthors` in `pubs.config.json` and re-run
`npm run pubs:sync`.

### 8b. Publisher scraping is blocked

An attempt was made to auto-scrape graphical-abstract images from paper
pages (`og:image` meta tags). It was abandoned — Wiley, Elsevier,
Oxford, ECS, etc. all use Cloudflare / Radware / Bot-Manager layers that
reject HTTP scrapers even with full browser-style headers. Realistic
success rate is ~3%. If you want images, use `npm run pubs:image` and
paste image URLs manually (right-click the figure on the publisher's
page → Copy Image Address). See the README section for `pubs:image`.

### 8c. Google Maps iframe fails in China

The Contact page embeds a Google Maps iframe for the McMaster ETB
location. Google Maps is blocked by the Great Firewall, so visitors
from mainland China see a blank frame. Everything else on the site
loads fine for them (via Vercel's Hong Kong / Singapore / Tokyo edges),
but the map is a casualty. Three fix options are documented in the
chat transcript that produced this doc; the simplest is to replace the
iframe with a static map image + a "Click for directions" link.

### 8d. Node version

Franky's machine runs Node 16. The scripts are written to be compatible
with Node 16's quirks (specifically, the classic `readline` API's weird
behaviour with piped stdin — the queue-based reader in
`script-utils.mjs` is a workaround). If you upgrade to Node 20 LTS or
newer, the scripts will keep working. You could also simplify
`script-utils.mjs` to use `node:readline/promises` on newer Node, and
replace `node-fetch` with native `fetch`.

### 8e. Backups

There is no backup system beyond:
1. The `.bak` file each script writes before overwriting a JSON file
2. Git history (every commit is a snapshot)

For a lab site this is fine. If the scope of content ever grows, add a
scheduled export.

---

## 9. Not-yet-built: Applicant Portal (status: planning complete, awaiting approval)

Late 2026 there was discussion of adding a full applicant-tracking
system to the website — a public application form, candidate portal,
reviewer dashboard, interview scheduling, etc. A detailed planning doc
was produced; the recommended path was a **hybrid architecture**:

- Public form built in React (hosted on this site at `/apply`)
- Airtable as the data backend (lab manager uses Airtable's UI directly)
- Calendly for interview scheduling
- Resend for transactional email
- Cloudflare Turnstile for spam protection

Estimated effort: ~55 hours for Phases 1–3, around $0–20/mo in
services. **Status as of handover:** planning document reviewed, no
build approved. If you inherit this project and want to pick it up, the
discussion transcript has the full plan; ask the PI whether McMaster
has an institutional ATS that needs to be used instead.

---

## 10. What to do if something breaks

| Symptom | First thing to check |
|---|---|
| Site shows an old version after push | Vercel deploy status; hard-refresh the browser |
| Direct URL `/research` returns 404 | `client/vercel.json` was deleted / modified — restore it |
| `npm run pubs:sync` fails | Semantic Scholar API down (try later); or `node-fetch` missing (`npm install`) |
| A paper shows up that shouldn't | Add its author to `pubs.config.json`'s `denyAuthors`, re-sync |
| A paper is missing after sync | Check if `minYear` in `pubs.config.json` filters it out, or if the lab-author filter missed it (adjust `authorFilter.minLabAuthors` or add names to `additionalLabAuthors`) |
| Domain goes dark | Check DNS at <https://dnschecker.org>; check Site5 account is active (domain hasn't expired); check Cloudflare nameservers still delegated correctly |
| SSL cert error | Vercel re-issues automatically — check Vercel dashboard. If stuck, confirm Cloudflare DNS still has A/CNAME pointing to Vercel and proxy is OFF (gray cloud) |

---

## 11. Credential storage recommendations

**None of the following are stored in this repo** (and must not be):

- Site5 login
- Cloudflare login
- Vercel login
- GitHub account passwords
- API keys for any future services

Keep these in a password manager (Bitwarden, 1Password, LastPass, or
McMaster's institutional vault if they offer one). If handing off the
site, the previous maintainer should:

1. Add the new maintainer as a collaborator on the GitHub repo
2. Invite the new maintainer to the Vercel project and Cloudflare account
3. Transfer Site5 account ownership (or change the email on file) via
   Site5's account UI

Once the new maintainer has access everywhere, the old maintainer can
remove their own access (or keep it as a backup — ask the PI).

---

## 12. Questions? Who to ask

- **How something works in the site code or scripts:** this document,
  then the README, then the git log (`git log --oneline` — commit
  messages are kept descriptive).
- **Content decisions (what papers are featured, who's in alumni):**
  the PI, Dr. Soleymani.
- **Infrastructure / accounts:** the previous maintainer (Franky Liu, as
  of this writing — leaves a forwarding address with the PI).
- **McMaster IT, privacy, or ATS requirements:** McMaster Research
  Office or Privacy Office.

---

*End of handover document. For how-to-do-things, see
[README.md](README.md).*
