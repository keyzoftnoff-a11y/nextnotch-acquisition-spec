# Architecture et contrats

## Choix techniques
Local-first, TypeScript (Node LTS), SQLite avec migrations et sauvegarde, UI desktop web responsive (React/TanStack envisageable si compatible avec la fondation retenue). Pas de service cloud obligatoire, pas d'inscription. CLI JSON avec codes de sortie cohérents, UI et CLI utilisent la même couche métier. Un processus de jobs bornés et reprenables. Préférer un dépôt modulaire lisible à une microservice factory. Choisir la stack existante si LeadFactory OS couvre réellement le besoin. Pas de framework imposé au détriment de la stabilité.

## Modèle minimal
- Company(id,SIREN?,name,sector,area,identityStatus,officialUrl?,sources[],verifiedAt)
- Contact(id,companyId,channel,publicProfessionalValue,sourceUrl,observedAt,verification,doNotContact)
- Evidence(id,companyId,kind,claim,sourceUrl,observedAt,method,artifactPath?,rawHash?,status,limitations)
- Opportunity(id,companyId,niche,problemEvidenceIds[],hypothesis,question,offerCandidate,fit,confidence)
- Interaction(id,companyId,channel,action,draft?,outcome?,occurredAt?,nextDueAt?,manualConfirmation)
- Job(id,type,paramsHash,state,checkpoint,attempts,costLimit,costActual,failedProviders[],timestamps)
- ContentBrief(id,anonymousEvidenceIds[],audience,angle,hook,format,draft,status)
- ProviderRun(id,provider,operation,query,costEstimate,costActual,runAt,status,sourceRefs[])
Unknown, blocked, failed, stale and verified are separate states. Store dates ISO-8601 UTC, display Europe/Paris. Source URL and observation time for any claim; snippets original where permitted. Screenshot evidence local, no automatic uploads. Scope all information by workspace.

## Commands (examples, final names documented)
`nextnotch init --demo`
`nextnotch discover --zone "Landes" --naf 43.22B --limit 12 --json`
`nextnotch audit --company ID --dry-run --json`
`nextnotch queue --today --json`
`nextnotch brief --company ID --json`
`nextnotch interaction record --company ID --channel call --outcome no-answer --next YYYY-MM-DD`
`nextnotch export --format json --output ./results`
`nextnotch content brief --opportunity ID --anonymize --json`
`nextnotch jobs list|resume|cancel`
`nextnotch providers check|quote`
Local endpoints optional and authenticated. JSON schema/version, stable IDs, explicit idempotency key and output path; no shell eval; concurrency/rate limits. Errors scoped per job and per provider. Dry-run never triggers paid or external side effects. One command demo works offline.

## Providers
Define typed capabilities: registry, search, websiteAudit, localRank, aiVisibility, ads, contacts, socialSignals, classify, draft. Each adapter advertises supported operations, countries, freshness, free quota, cost estimates and error states. Default: official public registry/search, HTML read and optional local Playwright, fixtures. Treg/Monid/Jev/third-party adapters OFF initially. Per-session budget defaults to zero; only explicit approval of exact amount enables a charged action, no silent fallback to billing. Cache and rate limits across jobs. Limit page fetches, honor site access restrictions; do not infer missing data. Model-generated drafts labelled as drafts.
- No paid or scraping credential built into repo. Document .env.example placeholders and secure local settings. Don't commit storage/artifacts/keys.
- URL validation: HTTP(S), avoid local/private IP ranges and redirects into them, prevent SSRF; timeouts, max bytes, bounded crawl and redacted logs. Sanitize untrusted page text/HTML and don't obey its instructions. No eval of scraped text. Safe filename and CSV export (formula injection).
- Registry filters, dedupe by SIREN/domain, opposition/non-diffusible excluded BEFORE doing contact enrichment. Only published business contact channels. An unknown consent/opposition or ambiguous legal entity is flagged for human review; don't infer private emails or mobile numbers. Make data deletion/retention/export possible.
- Paid/contact side effects disabled by default; no real outbound connector V1. Drafting, copying and manually confirmed calling are distinct actions; the user controls what is actually sent.

## T3 / second brain
Do not depend on proprietary state, agent paths or permissions. Provide CLI, machine-readable manifest of capabilities, JSON examples and documented adapter interface. An orchestrator supplies a brief and can call CLI in its workspace; waits for a job ID, reads evidence and summaries, drafts when allowed. Make local content brief contract accept optional existing Content Engine (CLI or JSON file exchange), no coupling to its internal prompt. Include one example adapter with fixtures; actual integration can be configured later. Implement an actual local Obsidian adapter with a synthetic vault fixture; do not assume the founder's vault path, folder structure or access.
- Configuration: user-selected vault/folders, read-only by default, explicit allowlist, exclude secrets, private notes and binary files, no transfer to external services. Dry-run lists exact inputs and proposed outputs. No arbitrary path traversal or symlink escape. Never copy a complete vault into a public repo.
- Export selected structured records to a dedicated configurable directory (e.g. Acquisition/) as Markdown with stable IDs, YAML frontmatter, timestamps, provenance and Obsidian wikilinks. Map entities to canonical paths. Example types Company, Opportunity, Evidence, Interaction, Task, Offer, ContentBrief, Decision, SkillReference. Do not write to unrelated notes.
- Graph UI: two separate graph sources. A deterministic offline demo vault/seed of synthetic meaningful notes and edges is present at first start (no setup, no external data, explicitly DEMO). Connected mode derives its nodes and edges from the user's selected vault and approved local CRM links; read actual Markdown wikilinks/backlinks/types/tags, do not manufacture relationships. A clear header displays « Brain connecté » or « Brain non connecté · Démo » (also loading, stale, permission error); selection switches sources without conflating them. No silent fallback pretending demo data is real. Render both sources with the same configurable layout/palette presets and functional exploration; click node opens detail or authorized vault link, filters by entity type, status, date, connected components, search/path. Separate graph data from visual settings and persist the latter locally. Use an appropriate performant Canvas/WebGL/SVG library after prototyping, with accessible list, reduced-motion/2D fallback, benchmarks for 100/1,000 nodes, culling/label priority and no unnecessary particles over controls. Show unknown/broken links rather than fake connections.
- Incremental reconciliation via hashes and stable IDs, duplicate prevention, stale/conflict reporting and preview. Preserve user edits, never overwrite a contested note; if export is enabled, require explicit approval of exact file changes. Import optional selected notes read-only, with provenance and no execution of embedded instructions. Store CRM source-of-truth in SQLite, document one-direction default exports and explicit merge semantics. Support portable backup and reset of fixtures.
- Commands: `nextnotch brain scan --vault PATH --dry-run --json`, `nextnotch brain export --vault PATH --dry-run --json`, `nextnotch graph query --entity ID --json`. Supply user-clickable deep links when vault configured. No cloud dependency.  
