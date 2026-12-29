# START HERE — Point d'entrée unique (Orchestrateur & Subagents)

## 0. Règles critiques de l'environnement de build (LIRE EN PREMIER)
1. **Aucun second cerveau privé sur cette machine** : le vrai vault Obsidian, le vrai fork T3 Code, les vrais comptes/clés et les vrais clients de Monsef **ne sont PAS présents** sur la machine de construction. Ne jamais chercher de dossiers privés, ne jamais bloquer là-dessus : construire et tester tous les bridges/connecteurs contre des **fixtures synthétiques réalistes + contrats stricts**, et marquer honnêtement les branchements privés `NON VÉRIFIÉ (à activer sur le Mac cible)` dans `RELEASE/ETAT.md`.
2. **Mode 100 % autonome (zéro question humaine)** : ne jamais s'arrêter pour demander validation, poser une question ou attendre « continue ». Enchaîner les 5 vagues automatiquement jusqu'à la livraison finale.
3. **Priorité absolue au parcours commercial qui fait entrer de l'argent** :
   - **Premier jalon bloquant dès la fin de Vague 2** : un parcours vertical E2E qui fonctionne réellement (*recherche FR → qualification → audit → cold call → issue → relance → dashboard → reprise après redémarrage*). Aucun module secondaire ne doit retarder ce cœur.
   - **Effort** : ~75–80 % sur les mécanismes métier/backend/connecteurs actifs ; ~20–25 % sur le frontend moderne React/Vite/Tailwind et 1 passe de polish visuel à la fin.
   - **Modules hors gate `PORTABLE-READY` (NE PAS RECODER)** : Google Ads, Meta Ads Insights, Meta Ad Library, MS Graph/Outlook, SMTP/IMAP, GA4, Search Console, Business Profile, Tauri v2, et les 4 layouts 3D de Brain Galaxy sont marqués `optional-contract` / hors gate portable. S'ils existent déjà dans un repo compatible (`gquthier`/`hippovlt`), garder un simple point d'extension propre sans les recoder ni bloquer la livraison dessus.
   - **Tests fournisseurs en matrice paramétrée** : utiliser **un seul harness de test paramétré** qui exécute les 15 scénarios standards sur chaque adaptateur actif (au lieu de copier-coller 250 tests à la main).

## 1. Ordre de lecture pour l'orchestrateur (et lui seul)
1. Ce fichier (`START_HERE.md`)
2. [AGENTS.md](AGENTS.md) — plan des 5 vagues auto-enchaînées et des 14 rôles équilibrés
3. [docs/V1-DEFECTS.md](docs/V1-DEFECTS.md) — les 10 régressions V1 à reproduire puis corriger
4. [docs/MISSION.md](docs/MISSION.md) + [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — parcours produit & socle faible RAM
5. [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md) — définition exacte de « fini » (`PORTABLE-READY` vs `COMMISSIONED-MAC`)

## 2. Règles de délégation aux subagents (pour ne jamais les perdre)
**Ne jamais envoyer tout le dépôt ni `CHECKLIST-MANIFEST.json` entier à un subagent.** Pour chaque subagent lancé, l'orchestrateur extrait par script ses assertions détaillées (pas juste les numéros) et lui transmet strictement :
- Son rôle + son objectif concret + sa liste de fichiers autorisés ;
- Ses assertions exactes extraites de `CHECKLIST-MANIFEST.json` ;
- Le rappel : *« Pas de second cerveau/clés privées sur cette machine → fixtures + contrats uniquement, zéro envoi ni dépense réelle, zéro question humaine »* ;
- **Uniquement les fichiers de sa ligne dans la table de routage ci-dessous** :

| Vague & Rôle | Fichiers `docs/` à lire (et rien d'autre) | IDs & familles exactes |
|---|---|---|
| **V0 · R01 Architecte Contrats & V1** | `V1-DEFECTS.md`, `ARCHITECTURE.md`, `MISSION.md` | `R01–R10`, `F01–F05` + contrat intermodules + fixtures communes |
| **V0 · R02 Sources & Licences** | `SOURCES.md`, `PROVIDERS.md` | `Q01–Q04` (**borné : 1 saut max, 5 alternatives max**) |
| **V1 · R03 Fondation SQLite & Sécu** | `V1-DEFECTS.md`, `ARCHITECTURE.md` | `R01–R10`, `F01–F18`, `F20` |
| **V1 · R04 CLI, Service Mac & Low-RAM** | `ARCHITECTURE.md` | `F02`, `F04`, `F05`, `F19`, `U25`, `U32` |
| **V2 · R05 Acquisition, Audit & Treg/Jev** | `MISSION.md` (§2), `PROVIDERS.md` (P0/P1), `SOURCES.md` | `A01–A21`, `P01–P07`, `P19–P21`, `P26–P27`, `PC-REG`, `PC-TRG`, `PC-JEV`, `PC-JSEO`, `PC-SEARCH` |
| **V2 · R06 Vente, CRM & Cold Call** | `MISSION.md` (§3), `CONTEXT.md`, `PROVIDERS.md` (Messagerie) | `S01–S18`, `P16`, `P19`, `P21`, `PC-GMAIL` + **E2E vertical Vague 2** |
| **V2 · R07 Contenu, Monid, FreeAPI & Shorts** | `MISSION.md` (§4), `PROVIDERS.md` (Social), `SOURCES.md` | `C01–C13`, `P08–P12`, `P14`, `P19`, `P21`, `P23`, `PC-MONR`, `PC-MONT`, `PC-MONY`, `PC-FREEAPI`, `PC-IG`, `PC-TT` |
| **V2 · R08 Livraison, Preview & Voix locale** | `MISSION.md` (§5), `DESIGN.md` (§5) | `L01–L12`, `U19–U22`, `U28` (voix push-to-talk vers agent) |
| **V2 · R09 Bridge Brain / T3 / Friday** | `BRAIN-T3.md`, `ARCHITECTURE.md` (Outbox) | `B01–B24` (fixtures synthétiques + contrats) |
| **V3 · R10 Frontend Core (Aujourd'hui, Acq, Vente)** | `DESIGN.md` (§1–4), `MISSION.md` (§1–3), contrats R01 | `U01–U09`, `U29` (touches `1–8` cold call + `Alt+1..5` / `G+lettre`) |
| **V3 · R11 Frontend Studio (Contenu, Livraison, Voix, Agents)** | `DESIGN.md` (§3–5), `MISSION.md` (§4–5), contrats R01 | `U10–U12`, `U19–U22`, `U29` (Preview Studio, organigramme agents, réglages) |
| **V3 · R12 Polish UI & Immersion Lazy** | `DESIGN.md` (§4, §6), `AGENT-OFFICE.md` | `U13–U14`, `U16–U18`, `U27`, `U30`, `U32` (`Brain Galaxy` + `Agent Floor` lazy) |
| **V4 · R13 QA Indépendante & Playwright** | `ACCEPTANCE.md`, `CHECKLIST.md`, `PROVIDER-CHECKS.md`, `DESIGN.md` (§6) | Vérif script 100 % `CHECKLIST-MANIFEST.json`, matrice providers, `U23–U26`, `U31` |
| **V4 · R14 Release Manager** | `ACCEPTANCE.md`, rapports R01–R13 | `Q05–Q13`, livrables `RELEASE/*`, install vierge sans clé vérifiée |

Démarre immédiatement sur [AGENTS.md](AGENTS.md).
