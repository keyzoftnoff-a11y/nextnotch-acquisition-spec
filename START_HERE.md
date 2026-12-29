# START HERE — Point d'entrée unique (Orchestrateur & Subagents)

## 0. Règles critiques de l'environnement de build (LIRE EN PREMIER)
1. **Aucun second cerveau privé sur cette machine** : le vrai vault Obsidian, le vrai fork T3 Code, les vrais comptes/clés et les vrais clients de Monsef **ne sont PAS présents** sur la machine de construction. Ne jamais chercher de dossiers privés, ne jamais bloquer là-dessus : construire et tester tous les bridges/connecteurs contre des **fixtures synthétiques réalistes + contrats stricts**, et marquer honnêtement les branchements privés `NON VÉRIFIÉ (à activer sur le Mac cible)` dans `RELEASE/ETAT.md`.
2. **Mode 100 % autonome (zéro question humaine)** : ne jamais s'arrêter pour demander validation, poser une question ou attendre « continue ». Enchaîner les 5 vagues automatiquement jusqu'à la livraison finale.
3. **Priorité d'effort** : **~75–80 % sur les mécanismes, le code backend, les connecteurs réels et les parcours business** ; **~20–25 % sur le frontend moderne React/Vite/Tailwind et le polish visuel à la fin** (ne pas locker une palette rigide, ne pas garder le CSS brut V1).

## 1. Ordre de lecture pour l'orchestrateur (et lui seul)
1. Ce fichier (`START_HERE.md`)
2. [AGENTS.md](AGENTS.md) — plan des 5 vagues auto-enchaînées et des 10–14 rôles
3. [docs/V1-DEFECTS.md](docs/V1-DEFECTS.md) — les 10 régressions V1 à reproduire puis corriger
4. [docs/MISSION.md](docs/MISSION.md) + [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — parcours produit & socle technique faible RAM
5. [docs/ACCEPTANCE.md](docs/ACCEPTANCE.md) — définition exacte de « fini » (`PORTABLE-READY` vs `COMMISSIONED-MAC`)

## 2. Règles de délégation aux subagents (pour ne jamais les perdre)
**Ne jamais envoyer tout le dépôt ni `CHECKLIST-MANIFEST.json` entier à un subagent.** Pour chaque subagent lancé, l'orchestrateur lui transmet strictement :
- Son rôle + son objectif concret + sa liste de fichiers autorisés ;
- Le rappel : *« Pas de second cerveau/clés privées sur cette machine → fixtures + contrats uniquement, zéro envoi ni dépense réelle, zéro question humaine »* ;
- **Uniquement les fichiers de sa ligne dans la table de routage ci-dessous** :

| Vague & Rôle | Fichiers `docs/` à lire (et rien d'autre) | IDs à couvrir |
|---|---|---|
| **V0 · R01 Architecte Contrats & V1** | `V1-DEFECTS.md`, `ARCHITECTURE.md`, `MISSION.md` | `R01–R10`, `F01–F05` |
| **V0 · R02 Sources & Licences** | `SOURCES.md`, `PROVIDERS.md` | `Q01–Q04` |
| **V1 · R03 Fondation SQLite & Sécu** | `V1-DEFECTS.md`, `ARCHITECTURE.md` | `R01–R10`, `F01–F18`, `F20` |
| **V1 · R04 CLI, Mac & Tauri v2** | `ARCHITECTURE.md` | `F02`, `F04`, `F05`, `F19`, `U25`, `U32` |
| **V2 · R05 Acquisition, Audit & Treg/Jev** | `MISSION.md` (§2), `PROVIDERS.md` (P0/P1), `SOURCES.md` | `A01–A21`, `P01–P07`, `P20`, `P26–P27` + `PC-REG/TRG/JEV/JSEO/SEARCH` |
| **V2 · R06 Vente, CRM & Cold Call** | `MISSION.md` (§3), `CONTEXT.md`, `PROVIDERS.md` (Messagerie) | `S01–S18`, `P16` + `PC-GMAIL` |
| **V2 · R07 Contenu, Monid, FreeAPI & Shorts** | `MISSION.md` (§4), `PROVIDERS.md` (Social), `SOURCES.md` | `C01–C13`, `P08–P13`, `P23` + `PC-MONID/META` |
| **V2 · R08 Livraison, Finance & Tier 2** | `MISSION.md` (§5), `PROVIDERS.md` (Tier 2), `DESIGN.md` (§5) | `L01–L12`, `P14–P15`, `P17–P18`, `P22`, `P24–P25`, `U19–U22`, `U28` |
| **V2 · R09 Bridge Brain / T3 / Friday** | `BRAIN-T3.md`, `ARCHITECTURE.md` (Outbox) | `B01–B24` (fixtures synthétiques) |
| **V3 · R10 Frontend Core (React/Vite/TW)** | `DESIGN.md` (§1–3), `MISSION.md`, contrats API R01 | `U01–U12`, `U29` |
| **V3 · R11 Polish UI & Immersion Lazy** | `DESIGN.md` (§4–6), `AGENT-OFFICE.md` | `U13–U18`, `U27`, `U30`, `U32` |
| **V4 · R12 QA Indépendante & Playwright** | `ACCEPTANCE.md`, `CHECKLIST.md`, `PROVIDER-CHECKS.md`, `DESIGN.md` (§6) | Tous les 441 IDs (script sur `CHECKLIST-MANIFEST.json`) + `U23–U26`, `U31` |
| **V4 · R13 Release Manager** | `ACCEPTANCE.md`, rapports R01–R12 | `Q05–Q13`, livrables `RELEASE/*` |

## 3. Chaîne d'exécution
`Vague 0 (contrats + sources)` → `Vague 1 (SQLite + fixes V1 + CLI)` → `Vague 2 (5 modules métier & connecteurs en parallèle)` → `Vague 3 (UI React/Vite/Tailwind + polish + Immersion lazy)` → `Vague 4 (QA indépendante + captures Playwright + 1 passe corrections + RELEASE/)`.

Démarre immédiatement sur [AGENTS.md](AGENTS.md).
