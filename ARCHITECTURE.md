# MyNDIS Architecture

MyNDIS is a multi-layered archival and documentation project for the National Disability Insurance Scheme. This document describes the system architecture, data flows, and components.

## System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    GitHub Repository                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────────┐         ┌──────────────────────────┐ │
│  │  Automated       │         │   Manual Sources         │ │
│  │  Web Scrapers    │         │   & Configuration        │ │
│  ├──────────────────┤         ├──────────────────────────┤ │
│  │ • NDIS.gov.au    │         │ • gov-sources.json       │ │
│  │ • NDIS Review    │         │ • gov-organisations.json │ │
│  │ • Health.gov.au  │         │ • Manual government      │ │
│  │ • Victorian Govt │         │   tracker entries        │ │
│  │ • Engage NDIS    │         └──────────────────────────┘ │
│  └──────────────────┘                                       │
│           │                                                  │
│           ▼                                                  │
│  ┌─────────────────────────────────────────────────────────┐
│  │          archive/ (Preserved Source Material)            │
│  ├─────────────────────────────────────────────────────────┤
│  │  ├── ndis/                 (NDIS website automation)    │
│  │  ├── gov/                  (Government & policy)        │
│  │  │   ├── ndis-review/      (NDIS Review website)        │
│  │  │   ├── engage-ndis/      (Engagement site)            │
│  │  │   ├── health/           (Health.gov.au material)     │
│  │  │   ├── ndia/             (NDIA official pages)        │
│  │  │   ├── aph/              (Parliament House bills)      │
│  │  │   ├── ndis-commission/  (Commission pages)           │
│  │  │   ├── vic-gov/          (Victorian reforms)          │
│  │  │   └── ai/               (AI governance policy)        │
│  │  ├── advocacy/             (Independent advocacy)        │
│  │  ├── dataresearch/         (NDIS datasets & research)    │
│  │  ├── press/                (Media coverage)              │
│  │  └── reports/              (Aggregated ledgers & stats)  │
│  │      ├── change-ledger.csv (cumulative events)           │
│  │      └── dashboard.json    (computed statistics)         │
│  └─────────────────────────────────────────────────────────┘
│           │                                                  │
│           ▼                                                  │
│  ┌──────────────────────────────────────────────────────────┐
│  │         Build & Aggregation Pipeline                     │
│  ├──────────────────────────────────────────────────────────┤
│  │  • change_ledger.py  → Per-domain CSV ledgers            │
│  │  • build_dashboard.py → HTML tracking dashboard          │
│  │  • build_change_pages.py → Per-project HTML histories    │
│  └──────────────────────────────────────────────────────────┘
│           │                                                  │
│           ▼                                                  │
│  ┌──────────────────────────────────────────────────────────┐
│  │     GitHub Pages (Public Live Views)                     │
│  ├──────────────────────────────────────────────────────────┤
│  │  • project/dashboard.html      (Live tracker status)     │
│  │  • project/changes.html        (Overall change overview) │
│  │  • archive/*/changes.html      (Per-project histories)   │
│  └──────────────────────────────────────────────────────────┘
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

### 1. Source Capture

**Automated trackers** (cron-triggered GitHub Actions):
- `archive-ndis.yml` — pulls NDIS website sitemap daily, captures pages and linked documents
- `archive-dataresearch.yml` — captures NDIS research hub entries and publications
- `archive-ndis-review.yml` — crawls NDIS Review website for policy and consultation materials
- `archive-engage-ndis.yml` — archives engagement site pages and project details
- `archive-health-ndis.yml` — crawls Health.gov.au for NDIS legislation, disability, and consultation pages
- `archive-vic-gov.yml` — searches Victorian government sitemap for thriving-kids and disability-reform material
- `archive-gov.yml` — captures configured government and policy pages from `gov-sources.json`

**Manual sources** (via `gov-sources.json`):
- Snapshot single policy pages, standards documents, ministerial pages
- Sources are archived with visible-text change tracking and changelog generation
- Advocacy sources are stored outside `archive/gov/` under `archive/advocacy/`
- AI policy sources are grouped under `archive/gov/ai/`
- Falls back to Jina Reader when direct fetch fails (Health tracker)

### 2. Deduplication and Manifest Management

Each tracker maintains a **manifest.json** with:
- URL → SHA-256 hash mapping (detects content changes)
- Retrieval method (direct, jina-fallback, snapshot)
- Last checked timestamp
- Fetch failures and partial run indicators

The manifest ensures:
- Only changed content triggers updates
- Missing pages remain archived rather than deleted
- Failures don't discard prior successful captures

### 3. Change Ledger & Aggregation

**`change_ledger.py`** runs after all captures complete:
1. Snapshots all files in `archive/gov/` and `archive/advocacy/`
2. Compares current files to prior snapshot (stored in `change-ledger-state.json`)
3. Writes per-domain CSV ledgers under `archive/reports/<domain>/change-ledger.csv`
4. Generates human-readable `latest-changes.md` summaries

**Change event types:**
- `NEW` — first capture of a page
- `MODIFIED` — content hash changed
- `REMOVED` — page no longer in manifest (only recorded when run is complete, not partial)

### 4. HTML Dashboard & Change Pages

**`build_dashboard.py`** generates:
- `project/dashboard.html` — live tracker status matrix with:
  - Each domain: page count, last check, latest change counts
  - Issue reports (fetch failures, robots.txt exclusions, partial runs)
  - Links to detailed change pages
- Machine-readable metadata in `archive/reports/dashboard.json`

**`build_change_pages.py`** generates:
- `project/changes.html` — overview of all tracked projects and latest changes
- `archive/<project>/changes.html` — detailed per-project history with:
  - Inline expandable change details (limited to 20KB per section)
  - Byte-only vs. visible-change filtering (reduces noise on large projects)
  - Latest-run statistics (resources changed, lines added/removed)
  - Links to full changelog and manifest

### 5. Publication via GitHub Pages

All generated HTML is deployed to `myndiswiki.github.io/MyNDIS/` on merge to main:
- **Dashboard**: Real-time view of all tracker status
- **Change pages**: Detailed history for each tracked domain
- **Changelogs**: Markdown records of per-domain changes

## Archive Structure

### Core Directories

```
archive/
├── ndis/                          NDIS website (automated crawler)
│   ├── pages/                    Raw HTML snapshots
│   ├── files/                    Linked documents (PDFs, DOCX, etc.)
│   ├── changes/                  JSON change reports
│   └── manifest.json             URL → SHA-256 registry
│
├── dataresearch/                  NDIS data & research hub
│   ├── manifest.json
│   └── latest-run.json            Capture status, errors, robots exclusions
│
├── gov/                           Government and policy sources
│   ├── ndis-review/              NDIS Review website
│   ├── engage-ndis/              Engagement & consultation site
│   ├── health/ndis/              Health.gov.au NDIS material
│   ├── ndia/                      NDIA official pages
│   ├── aph/                       Parliament House bills & materials
│   ├── ndis-commission/          NDIS Commission governance
│   ├── vic-gov/                   Victorian disability reforms
│   └── ai/                        AI governance policy
│
├── advocacy/                       Independent advocacy organizations
│   ├── clearly-raising/          Substack newsletter archives
│   ├── block-the-cuts/           Campaign material
│   ├── ndia-accountability/      Accountability tracking
│   └── decode-ndis/              Analysis tools
│
├── press/                          Journalism & media coverage
│
├── research/                       Research papers & evidence
│
└── reports/                        Aggregated analytics & ledgers
    ├── <domain>/change-ledger.csv Per-domain change history
    ├── <domain>/latest-changes.md Latest run summary
    ├── dashboard.json              Dashboard metadata
    └── change-ledger-state.json   Snapshot state for diffing
```

### File Organization Within Trackers

**Automated site crawlers** (NDIS, Review, Victorian):
```
archive/<site>/
├── manifest.json          URL → SHA-256 registry + status
├── pages/                 Raw HTML by URL path
└── <domain>/
    └── <path>/current.html or current.md
```

**Government snapshot tracker** (`gov_tracker.py`):
```
archive/gov/<domain>/
├── <path>/
│   ├── current.html       Current snapshot
│   ├── metadata.json      URL, hash, check timestamp
│   └── changelog.md       Visible-text diff history
```

**Health NDIS tracker** (hybrid crawler + fallback):
```
archive/gov/health/ndis/
├── manifest.json          URL → SHA-256 + retrieval method
└── <path>/
    └── current.html or current.md (determined by content type & retrieval method)
```

## Scraper Categories

### 1. Full-Site Crawlers

**NDIS Website** (`ndis_tracker.py`):
- Seed: NDIS sitemap (`/sitemap`)
- MAX_PAGES: ~10,000
- Scope: All same-domain links
- Captures: HTML pages + linked documents (PDFs, DOC, XLS, ZIP)
- Output: `archive/ndis/manifest.json`

**NDIS Review** (`ndis_review_tracker.py`):
- Seed: `https://www.ndisreview.gov.au/`
- MAX_PAGES: 2,000
- Scope: Same-domain links only
- Captures: HTML pages
- Output: `archive/gov/ndis-review/manifest.json`

**Engage NDIS** (`engage_ndis_tracker.py`):
- Seed: `https://engage.ndis.gov.au/` and projects page
- MAX_PAGES: 2,000
- Scope: Same-domain engagement pages
- Output: `archive/gov/engage-ndis/manifest.json`

**Victorian Government** (`vic_gov_tracker.py`):
- Seed: `https://www.vic.gov.au/thriving-kids`
- Strategy: Sitemap discovery + keyword relevance filtering
- Seed terms: thriving-kids, foundational-support, ndis, disability-reform, early-childhood, etc.
- MAX_PAGES: 250 (high relevance threshold to avoid noise)
- Output: CSV registry + change ledger

### 2. Hybrid Crawler + Fallback

**Health NDIS Tracker** (`health_ndis_tracker.py`):
- Seeds: 
  - NDIS legislation changes page
  - About & news sections
  - "Disability and carers" filtered listing
  - Thriving Kids materials
  - AI transparency statement
- Strategy: Direct fetch → Jina Reader fallback when GitHub runners timeout
- Hosts: `health.gov.au`, `consultations.health.gov.au`
- Scope: Paths starting with `/our-work/ndis-*` + keyword matching for secondary pages
- Output: Manifest with retrieval method tracking

### 3. Single-Page Snapshots

**Government Tracker** (`gov_tracker.py`):
- Config: `gov-sources.json` (manually curated URLs)
- Strategy: Fetch → visible-text parse → changelog generation
- Change tracking: SHA-256 before/after + unified diff of visible text
- Handles credential redaction (Mapbox tokens)
- Sources include:
  - Parliament bills
  - NDIA governance pages
  - Health ministerial pages
  - AI policy documents
  - Thriving Kids pages

The current configuration also includes:
- Independent advocacy: Clearly Raising, Block the Cuts, NDIA Accountability, and Decode NDIS
- AI policy: AI.gov.au, Digital.gov.au, Finance AI material, and the Australian AI ethics principles
- Health and disability: Health ministerial material and Health Thriving Kids
- NDIS Review: resources and commissioned reports

### 4. Research Hub Scraper

**NDIS Data & Research** (`dataresearch.py`):
- Seed: NDIS data and research portal
- Strategy: Entry parsing + CSV export lists
- Handles: 404s and robots.txt exclusions as warnings (not failures)
- Output: `archive/dataresearch/manifest.json` + `latest-run.json`

## Workflow Automation

### Scheduled Runs (Cron + GitHub Actions)

| Workflow | Schedule | Timeout | Purpose |
|----------|----------|---------|---------|
| `archive-ndis` | Daily 00:30 AEDT | 60 min | Full NDIS website capture |
| `archive-dataresearch` | Daily 01:00 AEDT | 90 min | Research hub + gap handling |
| `archive-ndis-review` | Daily 02:00 AEDT | 45 min | Review website crawler |
| `archive-engage-ndis` | Daily 03:00 AEDT | 45 min | Engagement site crawler |
| `archive-health-ndis` | Daily 04:17 AEDT | 30 min | Health.gov.au crawler + fallback |
| `archive-vic-gov` | Daily 03:43 AEDT | 60 min | Victorian sitemap discovery |
| `archive-gov` | Daily 03:43 AEDT | 30 min | Configured government sources |
| `build-change-pages` | On ledger change | — | Rebuild dashboards & histories |

### Run Flow

1. **Capture phase**: Each scraper runs independently, commits changes
2. **Ledger phase**: `change_ledger.py` generates CSV ledgers
3. **Build phase**: `build_dashboard.py` + `build_change_pages.py` generate HTML
4. **Commit**: All changes staged and committed as single workflow run
5. **Deploy**: GitHub Pages rebuilds (5-15 min after merge)

## Technology Stack

**Scrapers:**
- Python 3.12
- `urllib.request` — HTTP fetching
- `html.parser` — HTML parsing
- `xml.etree.ElementTree` — Sitemap parsing
- Curl — Direct fetching with fallback support

**Data handling:**
- JSON — Manifests, metadata, stats
- CSV — Cumulative change ledgers
- Markdown — Human-readable changelogs

**Building & Publishing:**
- Python + Jinja2 templates — HTML dashboard & change pages
- GitHub Actions — Automated capture & build
- GitHub Pages — Public deployment

**Git:**
- Worktree-based sessions for concurrent work
- Merge-conflict resolution for overlapping captures
- Rebase strategy for linear history

## Key Design Decisions

### 1. Immutable Archive

- Deleted pages remain archived, marked as removed
- SHA-256 hashing ensures integrity detection
- Full git history preserves all prior versions
- Rationale: Deletion or replacement of official information can be historically significant

### 2. Manifest-Driven Deduplication

- Each tracker maintains its own manifest
- Change detection is hash-based, not timestamp-based
- Partial runs preserve prior entries rather than deleting
- Rationale: Network transience is common; failures should not be destructive

### 3. Visible-Text Change Filtering

- Byte-only changes (scripts, metadata, tracking) filtered from display
- Both recorded in summary counts for completeness
- Reduces noise on large projects (e.g., NDIS: ~10k raw events → ~404 visible)
- Rationale: Markup changes ≠ meaningful policy changes

### 4. Fallback Retrieval (Health Tracker)

- GitHub-hosted runners experience timeouts from Health.gov.au
- Jina Reader fallback for reliability
- Canonical URLs remain Health.gov.au
- Retrieval method tracked in manifest
- Rationale: Availability > perfection; proxy-derived content is acceptable if marked

### 5. Per-Domain Isolation

- Each tracker responsible for its own archive path
- No cross-tracker interference or shared state
- Ledgers aggregate independently
- Dashboard synthesizes results
- Rationale: Modularity, testability, independent scheduling

## Future Enhancements

1. **Automated Keyword Indexing** — Extract NDIS concepts and cross-reference across sources
2. **Diff Visualization** — Interactive before/after highlighting for major changes
3. **Full-Text Search** — Elasticsearch or similar for archive content discovery
4. **API Layer** — JSON endpoints for programmatic ledger and manifest queries
5. **Multi-Language Support** — Track and serve content in multiple languages
6. **Structured Data Export** — RDF, JSONLD for semantic web integration

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- Folder structure and ownership rules
- Adding new source trackers
- Pull request expectations
- Validation and testing procedures

## License

Archived government and public materials remain under their original copyright and licensing terms. The repository does not have a LICENSE file yet.
