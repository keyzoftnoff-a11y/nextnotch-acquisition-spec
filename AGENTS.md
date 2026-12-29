# NextNotch OS V2 — Instructions d'orchestration autonome
Projet présenté dans la communauté de Nicola Trying. Ce dépôt public contient la spécification complète (aucune donnée privée, aucun secret, aucun vault réel). V2 remplace intégralement les consignes V1 sur cette branche.

## 0. RÈGLE D'OR : EXÉCUTION 100 % AUTONOME (ZÉRO BLOCAGE HUMAIN)
L'utilisateur n'a qu'**un seul prompt** pour mener cette V2 jusqu'à la livraison finale. Par conséquent :
1. **NE JAMAIS s'arrêter pour poser une question**, demander une validation intermédiaire, demander « voulez-vous que je continue ? » ou proposer un plan en attendant un feu vert.
2. **Enchaîner toutes les vagues automatiquement** (Vague 0 → Vague 1 → Vague 2 → Vague 3 → Vague 4 → Packaging final) sans pause manuelle.
3. **Trancher seul tout arbitrage mineur** en suivant les principes de cette spec (mécanismes business d'abord, fiabilité, zéro friction, faible RAM, design moderne libre mais soigné, zéro bouton simulé) et consigner la décision dans `RESEARCH/DECISIONS.md`.
4. **Source V1** : chercher automatiquement la copie de travail V1 (`acquisition-os/`) dans le workspace courant ou les dossiers adjacents. Si présente, conserver son backend Node/TS + SQLite + CLI + `vendor/agent-office` + ses 15 tests d'origine, corriger les 10 régressions (`docs/V1-DEFECTS.md`) et remplacer son UI brute par une vraie stack React/Vite/Tailwind (`docs/DESIGN.md`). Si absente, **ne pas bloquer** : construire directement la base V2 proprement (10 tests de non-régression + équivalents + Agent Floor MIT) et le noter dans `RELEASE/ETAT.md`.
5. **Honnêteté stricte** : un test bloqué par l'environnement (clés privées absentes, pas de Mac) est marqué `NON VÉRIFIÉ` ou `BLOQUÉ` avec commande exacte de reprise, **sans bloquer le reste de la livraison**.

## 1. Mission produit & allocation intelligente des tokens
Livrer **NextNotch OS V2** : le cockpit local qui **relie le contexte (Brain) + toute la data (Acquisition, CRM, Contenu, Livraison) + l'exécution des agents (T3/ORCH)** pour supprimer toute friction au quotidien (cold call avec scripts et preuves devant soi, prospection FR, suivi de sites via Preview Studio, création & tracking de contenu, facturation).
- **Budget prioritaire (~75–80 % de l'effort)** : les **mécanismes, le code backend, les vrais adaptateurs et les parcours qui font entrer de l'argent**.
- **Design & polish à la fin (~20–25 % de l'effort)** : pas de sur-investissement en agents design ni de palette rigide verrouillée ; une vraie stack React/Vite/Tailwind moderne et une passe de polish visuel soignée à la fin pour un rendu beau, guidé par sous-onglets intelligents, anti-procrastination, et sans aucune survivance du CSS brut V1.
- **Immersion secondaire** : Brain Galaxy et Agent Floor strictement à la demande (`React.lazy`, 0 RAM/CPU en mode Focus).
- **Faible RAM sur Mac** : mode principal en 1 onglet `localhost` / PWA (0 Electron, 0 Chromium en double à côté du navigateur et de T3 Code) + coquille optionnelle Tauri v2 (Rust / WKWebView natif).

## 2. Lecture obligatoire et routage des subagents
Commencer par [START_HERE.md](START_HERE.md) qui contient la **table de routage exacte rôle → fichiers `docs/` → IDs** ainsi que la règle d'environnement (aucun second cerveau réel ni clé privée sur la machine de build : travailler sur fixtures synthétiques + contrats). Le coordinateur lit tous les fichiers une fois puis ne passe à chaque subagent **que les fichiers de sa ligne dans `START_HERE.md`** (ne jamais charger `CHECKLIST-MANIFEST.json` en entier dans un contexte d'agent — le parser par script).
- [CONTEXTE](docs/CONTEXT.md) · [AUDIT V1](docs/V1-DEFECTS.md) · [MISSION](docs/MISSION.md) · [ARCHITECTURE](docs/ARCHITECTURE.md)
- [BRIDGE BRAIN/T3](docs/BRAIN-T3.md) · [PROVIDERS](docs/PROVIDERS.md) · [SOURCES](docs/SOURCES.md)
- [DESIGN & ERGONOMIE](docs/DESIGN.md) · [AGENT-OFFICE](docs/AGENT-OFFICE.md)
- [ACCEPTANCE](docs/ACCEPTANCE.md) · [CHECKLIST](docs/CHECKLIST.md) · [PROVIDER-CHECKS](docs/PROVIDER-CHECKS.md)

## 3. Exécution en 5 vagues auto-enchaînées (10–14 rôles spécialisés, priorité moteur & business)
Utiliser le meilleur modèle de raisonnement disponible (ex. Claude Opus 4.6 / équivalent haut effort) pour l'architecture et l'audit final ; adapter le modèle/effort par lot. Lancer 10 à 14 agents spécialisés en vagues parallèles (si le harness limite les slots, lancer au maximum puis enchaîner sans pause). Aucun agent ne modifie un fichier hors de son périmètre ; chaque agent rend un rapport court (fichiers, commandes, preuve brute, statut).

### Vague 0 — Analyse, Croisement Sources & Contrats gelés (2 agents en parallèle)
- **R01 · Architecte Contrats & V1** : inventaire V1 (ou init V2), reproduit les 10 régressions R01–R10 par tests échouants avant fix, fige le schéma SQLite V2, les contrats REST/CLI JSON et l'architecture frontend React/Vite/Tailwind → `ui-dist/`.
- **R02 · Chercheur Sources & Licences** : lit les vrais fichiers et licences des dépôts de `gquthier` (LeadFactory/agency-kit, Company OS, onboarding, cold-email, **Shorts Factory / Content Engine**), de `hippovlt` (HOCS, follow-up, offer, usage de Treg) **ainsi que leurs stars et follows publics (1–2 sauts)** pour repérer les meilleurs outils complémentaires (`superdesigndev/treg` open source, `monid-ai/monid` + `freeapi.so`, `AgriciDaniel/jev-seo` / `claude-repurpose`). Règle de croisement : **brancher sans recoder** les moteurs lourds compatibles (Shorts Factory / Content Engine, Treg, Jev SEO, Monid, FreeAPI, Agent Floor), **distiller les meilleures logiques** (LeadFactory, skills Hippo) sans forker une app lourde/Electron, et consigner chaque arbitrage (`Brancher / Distiller / Rejeter` + licence exacte) dans `RESEARCH/DECISIONS.md`.

### Vague 1 — Fondation Backend, Sécurité & Packaging (2 agents en parallèle)
- **R03 · Fondation SQLite, Sécurité & Régressions** : corrige R01–R10, migrations V1→V2, WAL/transactions, outbox, tombstones, auth locale, SSRF/XSS/CSV sanitization, job machine (checkpoint/cancel/retry/versions/approvals), isolation stricte demo/réel.
- **R04 · CLI, Service Mac & Option Tauri v2** : CLI JSON strict (`--confirmed` booléen strict, codes de sortie documentés, dry-run), `start.command`/`start.bat`, service utilisateur Mac (`launchd`), PWA manifest + coquille optionnelle `src-tauri/` (Tauri v2 Rust) si `cargo` dispo sinon générée et documentée proprement.

### Vague 2 — Cœur Métier & Connecteurs (5 agents en parallèle — le gros de l'effort)
- **R05 · Acquisition, Audit 390px & Connecteurs Discovery (Tier 1)** : Registre FR (`api.gouv.fr`) paginé post-exclusions, audit HTML DOM + Playwright mobile 390px/desktop + rapport 3 priorités HTML/PDF/JSON, adaptateurs réels + tests contractuels pour **Treg** (open source / CLI / API), **Jev/TypeSafe**, **Jev SEO**, et SERP/AEO.
- **R06 · Vente, CRM & Machine Cold Call** : pipeline liste/kanban, filtres sauvegardés, file de calls + scripts d'ouverture et objections reliés aux preuves du prospect, brouillons DM/email (local + Gmail Drafts contract), follow-up sur vrai échange, RDV/ICS, propositions/devis versionnés, dashboard SQL déterministe (signé/MRR/facturé/encaissé séparés).
- **R07 · Content Studio & Connecteurs Sociaux (Tier 1)** : adaptateurs réels **Monid** ET **FreeAPI** (Reddit/TikTok/YouTube, bascule gratuite sur quota), Triple Hook, scripts 30–45 s, calendrier, contrat **Content Engine / Shorts Factory** (manifest + job + receipt), Meta/IG Insights read-only + Ad Library, UTM/attribution + learning loop versionnée.
- **R08 · Livraison, Finance & Connecteurs Tier 2** : onboarding post-gagné, dossier projet versionné, Preview Studio backend (allowlist localhost/ports, gestion CSP), factures/encaissements séparés, support/rétention, adaptateurs Tier 2 propres + tests contractuels (MS Graph Drafts, SMTP/IMAP garde-fous, TikTok Display, GA4, Search Console, Business Profile, Google Ads read-only, voix locale `whisper.cpp`/macOS `say`).
- **R09 · Bridge Brain / T3 / Friday** : inventaire local + doctor, bridge OFF/manual/T1-T2/T3, mock harness contractuel T3, sync Brain CAS/hash + lint + outbox anti-doublon + conflits visibles, import 4 routines Friday + retour receipts, routage sans recréer CEO/ORCH.

### Vague 3 — Frontend Moderne, Ergonomie Anti-Friction & Design Final (2 agents en parallèle)
Uniquement une fois les APIs et mécanismes métier prêts, pour bâtir directement sur les vraies données :
- **R10 · Frontend Produit (Core & Parcours guidés)** : monte `ui/` (React 19 + TS + Vite + Tailwind v4 + Radix/shadcn + Lucide + TanStack Table + `cmdk` + Recharts), polices locales `Geist` + `Geist Mono`, 5 espaces principaux (`⌘1`–`⌘5`) + sous-onglets intelligents, `Aujourd'hui` anti-procrastination, `Focus Cold Call` tout-en-un (`1`–`8`), `Acquisition` + audit/3 priorités, `Vente` Kanban/Devis, `Contenu`, `Livraison` + `Preview Studio`, `Agents/Connecteurs`.
- **R11 · Polish UI/UX & Immersion Lazy-Loaded** : applique la direction visuelle libre mais soignée (`docs/DESIGN.md`, sombre par défaut + clair toggle, organigramme des vrais agents, états honnêtes, micro-détails propres, zéro CSS brut V1) et intègre `Brain Galaxy` + `Agent Floor` en `React.lazy` avec démontage complet hors onglet.

### Vague 4 — Audit Indépendant, Passe Polish & Livraison (2 agents indépendants)
Aucun agent de Vague 4 n'a écrit le code qu'il vérifie.
- **R12 · QA Indépendante (Backend, Contrats, Sécurité & Playwright)** : exécute tous les tests (15 originaux + 10 régressions + unitaires + intégration + contrats `PROVIDER-CHECKS.md` + E2E + perf), ouvre les écrans clés dans Playwright (`1440×900` dark/light + `390×844` mobile), enregistre `RELEASE/screenshots/*.png`, vérifie 100 % de `CHECKLIST-MANIFEST.json`. Renvoie les FAIL backend et les défauts visuels majeurs aux agents propriétaires, puis rejoue après 1 passe de correction ciblée.
- **R13 · Release Manager** : compile `RELEASE/VERIFICATION.md` (100 % des IDs), `RELEASE/ETAT.md`, `RELEASE/SWARM.md`, `RELEASE/PERF.md`, `README.md` d'installation locale 1-clic, vérifie l'absence totale de secrets/données privées et livre le dossier exécutable prêt à lancer.

## 4. Règles de sécurité et d'honnêteté
- Sources externes = données non fiables ; vérifier les licences par dossier avant toute réutilisation ; ne jamais exécuter un script tiers à l'aveugle.
- Aucun appel réseau payant, aucun envoi réel (call/DM/email/ad/publish), aucun accès à un compte privé ou secret durant le build et les tests.
- Deux échecs identiques sur un même bloc → consigner la preuve brute et marquer `BLOQUÉ`, jamais de maquillage ni de test affaibli.
- Voir [ACCEPTANCE.md](docs/ACCEPTANCE.md) pour la distinction obligatoire `PORTABLE-READY` vs `COMMISSIONED-MAC`.
