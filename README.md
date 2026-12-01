live-webs-te-url:5000
# Portfolio Monorepo

This repository combines PortfolioWebsite ([](https://github.com/huynhli/portfolioWebsite)) as its home page and [SearchMe](https://github.com/huynhli/SearchMe) as its search experience. The parent repository manages project metadata, the generated search index, frontend assembly, routing, and deployment configuration. Source-backed projects under `projects/` are separately versioned Git submodules. ReactGoWebsiteTemplate remains searchable through its parent-owned manifest; its private source is not checked out because the site build does not use it.

## Routes and features

- `/` — PortfolioWebsite's Phaser game.
- `/notGame` — PortfolioWebsite's text portfolio.
- `/search/` — the standalone SearchMe app with keyword and semantic search. The semantic model loads when a submitted query needs it; keyword search remains available if semantic retrieval fails.
- `/work/{slug}/` — a SearchMe overview for each registered project, including verified section links.
- `/projects/{slug}/` — an app built for static publication. Currently ScholarlySources is published here. Construct's frontend builds, but its app route is disabled until its Go API and database setup are ready.

PortfolioWebsite includes a floating SearchMe launcher across its routes. Open or close it by clicking the launcher, pressing **Ctrl+K**, or pressing controller **Start**. The embedded panel and standalone search page use the same SearchMe implementation; the game pauses while the panel is open.

## Build and run locally

Requirements: Python 3.10+, Node.js 20.19+, npm, Git, and Docker Compose.

Clone the parent repository and its pinned submodules:

```bash
git clone --recurse-submodules https://github.com/huynhli/OneRepoToRuleThemAll.git
cd OneRepoToRuleThemAll
```

From the repository root, install dependencies, build the static site and generate the local gateway configuration:

```bash
python scripts/bootstrap.py
python scripts/build_frontends.py
python scripts/generate_nginx.py
python scripts/generate_compose.py
docker compose up --build
```

Open <http://localhost:8080>. `bootstrap.py` initializes the required source submodules and installs SearchMe's dependencies. `build_frontends.py` builds the committed project sources in temporary directories, generates the parent-owned search index, and assembles the site in `dist/`. It does not modify the project submodules. The first semantic-index build may download the pinned embedding model and requires network access.

ScholarlySources is an optional local API service with a persistent model cache:

```bash
docker compose --profile scholarlysources up --build
```

Stop Compose services with `docker compose down`. See [deployment](docs/deployment.md) for service requirements, environment configuration, and deployment limits.

To preview the Cloudflare Worker locally after building `dist/`:

```bash
npx --yes wrangler@4.162.0 dev --config infrastructure/cloudflare/wrangler.jsonc
```

The Worker and Nginx gateway preserve direct navigation and refreshes for the portfolio, SearchMe, project overview, and published app routes. The Worker keeps missing static assets as 404 responses. API requests are only forwarded for configured project backends; the current Render API target list is empty.

## Verification

Run the parent and SearchMe checks from the repository root:

```bash
python scripts/validate_projects.py
python -m unittest discover -s tests -v
npm --prefix projects/searchme test
npm --prefix projects/searchme run typecheck
npm --prefix projects/searchme run verify:semantic
docker compose config -q
```

Build the complete static site with `python scripts/build_frontends.py`. For a local HTTP preview, start Wrangler as shown above. The Worker can be checked without deployment using:

```bash
npx --yes wrangler@4.162.0 deploy --dry-run --config infrastructure/cloudflare/wrangler.jsonc
```

## Adding a project

Use the onboarding script to create a manifest proposal for a public Git repository:

```bash
python scripts/add_project.py --repo https://github.com/OWNER/new-project.git --slug new-project
```

Review the generated `config/projects/{slug}.json`, then validate and rebuild. A project overview is available for every registered manifest. Its app route is published only when its frontend builds successfully and its manifest enables publication. See [adding projects](docs/adding-projects.md) for the supported metadata and backend settings.

## Repository layout

- `projects/` — pinned source Git submodules, including PortfolioWebsite and SearchMe. ReactGoWebsiteTemplate is metadata-only and its private source is not checked out.
- `config/projects/` — searchable metadata, verified sections, frontend settings, and optional backend configuration.
- `config/search/` — embedding model and retrieval settings.
- `scripts/` — project validation, onboarding, search-index generation, frontend assembly, and Nginx/Compose generation.
- `generated/search-index/` — local generated search documents, vectors, and build metadata; not committed.
- `infrastructure/` — Cloudflare Worker, Nginx, Docker, and Render configuration.
- `tests/` — parent-owned search-index and deployment checks.
- `docs/` — [architecture](docs/architecture.md), [search design](docs/search-architecture.md), [submodules](docs/submodules.md), and [deployment](docs/deployment.md) notes.

The parent repository's license is in [LICENSE](LICENSE). Project submodules are independent repositories and may have separate license terms.
