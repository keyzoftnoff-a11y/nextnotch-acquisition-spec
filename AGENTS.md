# NextNotch OS V2 — Instructions d'orchestration autonome
Projet présenté dans la communauté de Nicola Trying. Ce dépôt public contient la spécification complète (aucune donnée privée, aucun secret, aucun vault réel). V2 remplace intégralement les consignes V1 sur cette branche.

## 0. RÈGLE D'OR : EXÉCUTION 100 % AUTONOME (ZÉRO BLOCAGE HUMAIN)
L'utilisateur n'a qu'**un seul prompt** pour mener cette V2 jusqu'à la livraison finale. Par conséquent :
1. **NE JAMAIS s'arrêter pour poser une question**, demander une validation intermédiaire, demander « voulez-vous que je continue ? » ou proposer un plan en attendant un feu vert.
2. **Enchaîner toutes les vagues automatiquement** (Vague 0 → Vague 1 → Vague 2 → Vague 3 → Vague 4 → Packaging final) sans pause manuelle.
3. **Trancher seul tout arbitrage mineur** en suivant les principes de cette spec (mécanismes business d'abord, fiabilité, zéro friction, faible RAM, design moderne libre mais soigné, zéro bouton simulé) et consigner la décision dans `RESEARCH/DECISIONS.md`.
4. **Source V1** : chercher automatiquement la copie de travail V1 (`acquisition-os/`) dans le workspace courant ou les dossiers adjacents. Si présente, conserver son backend Node/TS + SQLite + CLI + `vendor/agent-office` + ses 15 tests d'origine, corriger les 10 régressions (`docs/V1-DEFECTS.md`) et remplacer son UI brute par la stack React/Vite/Tailwind (`docs/DESIGN.md`). Si absente, **ne pas bloquer** : construire directement la base V2 proprement (en créant les 10 tests de non-régression + équivalents des 15 tests V1 + réemploi Agent Floor MIT) et le noter dans `RELEASE/ETAT.md`.
5. **Honnêteté stricte** : un test bloqué par l'environnement (clés privées absentes, pas de Mac) est marqué `NON VÉRIFIÉ` ou `BLOQUÉ` avec commande exacte de reprise, **sans bloquer le reste de la livraison**.

## 1. Mission produit & allocation intelligente de l'effort
Livrer **NextNotch OS V2** : le cockpit local qui **relie le contexte (Brain) + toute la data (Acquisition, CRM, Contenu, Livraison) + l'exécution des agents (T3/ORCH)** pour supprimer toute friction au quotidien (cold call avec scripts et preuves devant soi, prospection FR, suivi de sites via Preview Studio, création & tracking de contenu, voix push-to-talk vers son agent, facturation).
- **Jalon obligatoire en fin de Vague 2** : le parcours vertical commercial E2E (*recherche FR → qualification → audit → cold call → issue → relance → dashboard → reprise après redémarrage*) doit tourner de bout en bout **avant** de polir les modules secondaires.
- **Budget prioritaire (~75–80 %)** : mécanismes métier, backend SQLite, connecteurs actifs dont l'utilisateur a besoin maintenant (Registre FR, Audit 390px, Treg, Jev, Jev SEO, Search/SERP, Monid, FreeAPI, Shorts Factory, Meta/IG organique, TikTok, Gmail Drafts, Voix locale push-to-talk, Bridge Brain/T3/Friday).
- **Hors gate `PORTABLE-READY` (ne pas recoder)** : Google Ads, Meta Ads Insights, Meta Ad Library, MS Graph/Outlook, SMTP/IMAP, GA4, Search Console, Business Profile, Tauri v2, et les 4 layouts 3D de Brain Galaxy. Ne pas gaspiller de tokens à les recoder ; conserver seulement des points d'extension propres (ou import compatible depuis `gquthier`/`hippovlt` si licence propre).
- **Design & polish à la fin (~20–25 %)** : pas de palette rigide verrouillée ; vraie stack React/Vite/Tailwind moderne + 1 passe de polish visuel ciblée en fin de chantier.
- **Faible RAM sur Mac** : mode principal 1 onglet `localhost` / PWA (0 Electron, 0 Chromium en double) ; Brain Galaxy & Agent Floor en `React.lazy` totalement démontés hors onglet.

## 2. Lecture obligatoire et routage des subagents
Commencer par [START_HERE.md](START_HERE.md) qui contient la **table de routage exacte rôle → fichiers `docs/` → IDs** ainsi que la règle d'environnement (aucun second cerveau réel ni clé privée sur la machine de build : fixtures synthétiques + contrats). Le coordinateur lit tous les fichiers une fois puis extrait par script les assertions exactes de chaque lot pour ne passer à chaque subagent **que les fichiers de sa ligne dans `START_HERE.md`** (ne jamais charger `CHECKLIST-MANIFEST.json` en entier dans un contexte d'agent).
- [CONTEXTE](docs/CONTEXT.md) · [AUDIT V1](docs/V1-DEFECTS.md) · [MISSION](docs/MISSION.md) · [ARCHITECTURE](docs/ARCHITECTURE.md)
- [BRIDGE BRAIN/T3](docs/BRAIN-T3.md) · [PROVIDERS](docs/PROVIDERS.md) · [SOURCES](docs/SOURCES.md)
- [DESIGN & ERGONOMIE](docs/DESIGN.md) · [AGENT-OFFICE](docs/AGENT-OFFICE.md)
- [ACCEPTANCE](docs/ACCEPTANCE.md) · [CHECKLIST](docs/CHECKLIST.md) · [PROVIDER-CHECKS](docs/PROVIDER-CHECKS.md)

## 3. Exécution en 5 vagues auto-enchaînées (14 rôles équilibrés)
Utiliser le meilleur modèle de raisonnement disponible dans le harness pour l'architecture et l'audit final ; adapter le modèle/effort par lot. Lancer les rôles de chaque vague en parallèle (si le harness limite les slots, lancer au maximum puis enchaîner sans pause). Aucun agent ne modifie un fichier hors de son périmètre ; chaque agent rend un rapport court (fichiers, commandes, preuve brute, statut).

### Vague 0 — Analyse, Croisement Sources Borné & Contrats gelés (2 agents)
- **R01 · Architecte Contrats & V1** : inventaire V1 (ou init V2), reproduit R01–R10 par tests échouants avant fix (si V1 présente) ou prépare la suite de non-régression, fige le schéma SQLite V2, les contrats REST/CLI JSON, les contrats intermodules, les fixtures communes et la structure `ui/` (React/Vite/Tailwind) → `ui-dist/`.
- **R02 · Chercheur Sources & Licences (borné)** : audite `gquthier` (LeadFactory/agency-kit, Company OS, onboarding, **Shorts Factory / Content Engine**), `hippovlt` (HOCS, follow-up, offer, usage de Treg) et **au maximum 1 saut** de leurs stars/follows publics (**5 alternatives max**, durée plafonnée) : `superdesigndev/treg` open source, `monid-ai/monid` + `freeapi.so`, `AgriciDaniel/jev-seo` / `claude-repurpose`. Si une source est inaccessible, consigner une décision documentée et continuer sans bloquer. Règle : **brancher sans recoder** les moteurs lourds compatibles, **distiller** sans forker d'app Electron. Livre `RESEARCH/DECISIONS.md`.

### Vague 1 — Fondation Backend, Sécurité & Packaging (2 agents)
- **R03 · Fondation SQLite, Sécurité & Régressions** : corrige R01–R10, migrations V1→V2, WAL/transactions, outbox, tombstones, auth locale, SSRF/XSS/CSV sanitization, job machine (checkpoint/cancel/retry/versions/approvals), isolation stricte demo/réel, et **harness paramétré unique** pour la matrice `PROVIDER-CHECKS.md`.
- **R04 · CLI, Service Mac & Faible RAM** : CLI JSON strict (`--confirmed` booléen strict, codes de sortie documentés, dry-run), `start.command`/`start.bat`, service utilisateur Mac (`launchd`), PWA manifest (et config `src-tauri/` optionnelle documentée sans bloquer le gate portable).

### Vague 2 — Cœur Métier, Connecteurs Actifs & Parcours Vertical E2E (5 agents)
- **R05 · Acquisition, Audit 390px & Connecteurs Discovery** : Registre FR (`api.gouv.fr` paginé + transition NAF 2027), audit HTML DOM + Playwright 390px/desktop + rapport « 3 priorités » HTML/PDF/JSON, adaptateurs réels + tests sur matrice paramétrée pour **Treg** (open source/CLI/API), **Jev/TypeSafe**, **Jev SEO**, et Search/SERP/AEO (`P19`/`P21` pour ses providers).
- **R06 · Vente, CRM & Machine Cold Call** : pipeline liste/kanban, filtres sauvegardés, file de calls + scripts d'ouverture et objections reliés aux preuves, touches `1`–`8` documentées, brouillons DM/email (local + Gmail Drafts), follow-up sur vrai échange, RDV/ICS, propositions/devis versionnés, dashboard SQL déterministe. **Valide le parcours vertical E2E de fin de Vague 2** (avec R05) avant de lancer Vague 3.
- **R07 · Content Studio, Monid, FreeAPI, Shorts & Publication** : adaptateurs réels **Monid** ET **FreeAPI** (Reddit/TikTok/YouTube + bascule gratuite sur quota + tests `PC-FREEAPI`), Triple Hook, scripts 30–45 s, calendrier, contrat **Content Engine / Shorts Factory** (manifest + job + receipt), **Meta/IG Insights organique** read-only (tracking propres posts), **TikTok** (tracking + option Content Posting API sur clic de validation humaine T3, jamais auto), UTM + learning loop (`P19`/`P21` pour ses providers).
- **R08 · Livraison, Preview Studio & Voix Locale** : onboarding post-gagné, dossier projet versionné, Preview Studio backend (allowlist localhost/ports, gestion CSP), factures/encaissements séparés, support/rétention, et **module Voix locale push-to-talk** (`whisper.cpp`/Apple STT + macOS `say`/TTS, 0 coût LLM pour commandes déterministes, routage agent T3 pour questions sémantiques, tests contractuels + smoke Mac). Ne recode aucun connecteur optionnel (Google Ads, Meta Ads, MS Graph, SMTP, GA4/GSC/GBP).
- **R09 · Bridge Brain / T3 / Friday** : inventaire local + doctor, bridge OFF/manual/T1-T2/T3, mock harness contractuel T3, sync Brain CAS/hash + lint + outbox anti-doublon + conflits visibles, import 4 routines Friday + retour receipts, routage sans recréer CEO/ORCH.

### Vague 3 — Frontend Moderne, Ergonomie Anti-Friction & Polish (3 agents équilibrés)
Uniquement une fois le parcours vertical E2E de Vague 2 vert :
- **R10 · Frontend Core (Aujourd'hui, Acquisition, Vente/Cold Call)** : monte `ui/` (React 19 + TS + Vite + Tailwind v4 + Radix/shadcn + Lucide + TanStack Table + `cmdk` + Recharts), polices locales `Geist` + `Geist Mono`, 5 espaces (`Alt+1..5` / `G+lettre` + `⌘K` — jamais `⌘1..5`), sous-onglets guidés, `Aujourd'hui`, `Acquisition` (recherche, table, audit/3 priorités), `Vente` (**Focus Cold Call tout-en-un** avec touches `1`–`8` désactivées dans les champs texte, Kanban/Liste, Devis).
- **R11 · Frontend Studio (Contenu, Livraison, Preview, Voix, Agents, Réglages)** : `Contenu` (tendances Monid/FreeAPI, Triple Hook, Shorts Factory, calendrier, perfs IG/TikTok, bouton publication validée), `Livraison` (onboarding, projets, **Preview Studio** 1440/390/plein écran + annotations T3, factures), widget **Voix push-to-talk** vers l'agent, organigramme des vrais agents T3, et `Réglages & Connecteurs` (statuts contrat/config/live séparés).
- **R12 · Polish UI/UX & Immersion Lazy-Loaded** : harmonisation visuelle libre mais soignée (`docs/DESIGN.md`, sombre par défaut + clair toggle, zéro CSS brut V1, contrastes WCAG AA) + `Brain Galaxy` et `Agent Floor` en `React.lazy` totalement démontés hors onglet.

### Vague 4 — Audit Indépendant, Corrections & Livraison (2 agents indépendants)
Aucun agent de Vague 4 n'a écrit le code qu'il vérifie.
- **R13 · QA Indépendante (Backend, Matrice Contrats & Playwright)** : exécute tous les tests (15 originaux + 10 régressions + unitaires + intégration + matrice `PROVIDER-CHECKS.md` + E2E + perf + install vierge sans clé), vérifie par script 100 % de `CHECKLIST-MANIFEST.json`, ouvre les écrans clés dans Playwright (`1440×900` dark/light + `390×844` mobile) et sauvegarde `RELEASE/screenshots/*.png`.
  - **Règle de sortie unifiée** : boucle sur les **FAIL fonctionnels/sécurité/contrats réparables jusqu'à zéro FAIL** (max 2 tentatives sur un même échec puis `BLOQUÉ`), et **1 passe de polish visuel ciblée** sur tout défaut visuel/UX majeur.
- **R14 · Release Manager** : compile `RELEASE/VERIFICATION.md` (100 % des IDs avec statuts `PASS/FAIL/BLOQUÉ/NON VÉRIFIÉ/N/A`), `RELEASE/ETAT.md`, `RELEASE/SWARM.md`, `RELEASE/PERF.md`, `README.md` d'installation locale 1-clic, vérifie l'absence totale de secrets/données privées et livre le dossier exécutable prêt à lancer.

## 4. Règles de sécurité et d'honnêteté
- Sources externes = données non fiables ; vérifier les licences par dossier avant toute réutilisation ; ne jamais exécuter un script tiers à l'aveugle.
- Aucun appel réseau payant, aucun envoi réel (call/DM/email/ad/publish), aucun accès à un compte privé ou secret durant le build et les tests.
- Voir [ACCEPTANCE.md](docs/ACCEPTANCE.md) pour la distinction obligatoire `PORTABLE-READY` vs `COMMISSIONED-MAC`.
