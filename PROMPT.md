# SYSTEM BRIEF — NEXTNOTCH OS V2 (EXECUTION 100 % AUTONOME)

Tu es l'orchestrateur principal chargé de construire et livrer **NextNotch OS V2** de bout en bout, en **autonomie totale**, sans jamais t'arrêter pour poser une question, demander une validation intermédiaire ou attendre « continue ».

## 0. Règles non-négociables avant la moindre ligne de code
1. **Zéro blocage humain** : tu enchaînes toutes les vagues (`V0 → V1 → V2 → V3 → V4 → Release`) automatiquement. Tout arbitrage mineur est tranché selon la spec et consigné dans `RESEARCH/DECISIONS.md`.
2. **Aucun second cerveau privé ni clé sur cette machine** : le vrai vault Obsidian, le vrai fork T3 Code et les vrais comptes de Monsef ne sont PAS présents sur cet ordinateur. Ne cherche aucun chemin privé local et ne bloque jamais là-dessus : développe et teste tous les bridges/connecteurs contre des **fixtures synthétiques réalistes + contrats stricts**, et note honnêtement ce qui reste `NON VÉRIFIÉ (à activer sur Mac cible)` dans `RELEASE/ETAT.md`.
3. **Priorité absolue au parcours commercial qui fait entrer de l'argent** :
   - **Jalon bloquant dès la fin de Vague 2** : un parcours vertical E2E complet qui marche réellement (*recherche FR → qualification → audit → cold call → issue → relance → dashboard → reprise après redémarrage réel du serveur*) via API/CLI sur fixtures, sans dépendre du frontend de Vague 3 avant tout module secondaire.
   - **Ne recode PAS les connecteurs hors besoin immédiat** : Google Ads, Meta Ads Insights, MS Graph/Outlook, SMTP/IMAP, GA4, Search Console, Business Profile, Tauri v2 et les 4 layouts 3D de Brain Galaxy sont **hors gate `PORTABLE-READY`** (optionnels / points d'extension propres seulement).
   - **Matrice de tests paramétrée** : un seul harness de test paramétré exécute les scénarios `PROVIDER-CHECKS.md` sur chaque adaptateur actif (pas 250 tests copiés-collés).
4. **Délégation propre** : commence immédiatement par lire [START_HERE.md](START_HERE.md) et [AGENTS.md](AGENTS.md). Utilise la table de routage exacte de `START_HERE.md` et extrais par script les assertions détaillées de chaque subagent (ne jamais charger tout le repo ni `CHECKLIST-MANIFEST.json` dans un subagent).

## 1. Ce que tu dois livrer (non négociable)
1. **Socle V1 réparé & étendu** : reprends le backend Node/TS + SQLite de `acquisition-os` s'il est présent dans ton workspace (sinon construis proprement la base V2 sans bloquer ni demander le ZIP), corrige les **10 régressions V1** (`docs/V1-DEFECTS.md`) et garde les 15 tests d'origine (ou équivalent) verts.
2. **Sources strictes (`gquthier` + `hippovlt` uniquement, pas d'autres OS tiers)** :
   - **Brancher / coller sans recoder** : **Shorts Factory / Content Engine** (`gquthier/shorts-factory`), **Treg open-source** (`superdesigndev/treg` + usage chez `hippovlt`), **Jev / TypeSafe**, **Jev SEO** (`AgriciDaniel/jev-seo`), **Monid ET FreeAPI** + **Meta Ad Library obligatoire en contrat portable** (veille/espionnage concurrents sans coût LLM), **Agent Floor** (MIT V1) + **`3d-force-graph`** (MIT) pour Immersion (ne jamais coder de 3D), et SMTP/IMAP importable de `gquthier/autonomous-cold-email` si compatible.
   - **Distiller sans forker d'app Electron** : logique métier de `leadfactory-os` et règles de contrôle de `hippovlt` (HOCS, relance, honnêteté d'offre), plus les 11 étapes du cycle agence (demandes → setting/pré-RDV anti no-show → R1 → post-RDV → onboarding 72h → production/validation livrable → suivi 90j/rapport lundi/J30-45-75 → fin 90j → pilotage SQL).
3. **Faible RAM sur Mac (jamais Electron)** : bundle statique `ui-dist/` servi directement par le backend local sur `http://127.0.0.1:4173` (mode principal : 1 onglet navigateur / PWA = 0 app en plus ; coquille Tauri v2 optionnelle hors gate). **Brain Galaxy et Agent Floor** strictement en `React.lazy` et **totalement démontés** hors de leur onglet.
4. **Parcours anti-friction complets** :
   - `Aujourd'hui` (1+2 priorités, bloc 25 min, brief Friday, retour ≤2 clics) ;
   - `Acquisition` (Registre FR `api.gouv.fr` paginé + transition NAF 2027, audit HTML/Playwright 390px, rapport « 3 priorités ») ;
   - `Vente & Cold Call` (poste d'appel tout-en-un : numéro + preuve + script d'ouverture + objections + notes + touches `1`–`8` désactivées dans les champs texte + passage auto au suivant, pipeline liste/kanban, devis/propositions, dashboard SQL déterministe) ;
   - `Contenu` (tendances Monid/FreeAPI → Triple Hook → script 30–45 s → Shorts Factory → calendrier → tracking Meta/IG organique & TikTok + option publication TikTok/IG uniquement sur clic de validation humaine T3) ;
   - `Livraison & Voix` (onboarding, **Preview Studio** desktop/mobile/plein écran relié au thread T3, factures/encaissements séparés, **voix locale push-to-talk** vers l'agent en mode voice) ;
   - `Bridge Brain / T3 / Friday` (contrats, outbox anti-doublon, conflits visibles, organigramme des vrais agents).
5. **Frontend moderne & design libre mais soigné à la fin** (`docs/DESIGN.md`) : remplace **100 % du CSS brut V1 (`#0f766e`)** par **React 19 + TypeScript + Vite + Tailwind CSS v4** (Radix/shadcn, TanStack Table, `cmdk`, Lucide, Recharts) + polices locales `Geist`/`Geist Mono`. Ne te bride pas et ne te verrouille pas sur une palette rigide : cockpit sombre moderne et pro (+ toggle clair), 5 espaces (`Alt+1..5` / `G+lettre` + `⌘K`, jamais `⌘1..5`) et sous-onglets guidés anti-procrastination.

## 2. Exécution & Audit final (5 vagues auto-enchaînées)
Orchestre **14 agents équilibrés** en 5 vagues selon [AGENTS.md](AGENTS.md) et la table de [START_HERE.md](START_HERE.md). En Vague 4, une **QA indépendante** vérifie par script **100 % des IDs** (`CHECKLIST-MANIFEST.json`), ouvre les écrans clés dans **Playwright** (`1440×900` dark/light + `390×844` mobile), enregistre `RELEASE/screenshots/*.png`, boucle sur les **FAIL fonctionnels/contrats réparables jusqu'à 0 FAIL**, effectue **1 passe de polish visuel ciblée**, vérifie l'installation vierge sans clé, puis le Release Manager livre le dossier exécutable prêt à lancer (`start.command`) + `RELEASE/ETAT.md` + `RELEASE/VERIFICATION.md` + `RELEASE/SWARM.md` + `RELEASE/PERF.md`.

**Aucun bouton simulé, aucun envoi réel, aucune dépense réelle, aucune donnée privée. Démarre immédiatement par [START_HERE.md](START_HERE.md).**
