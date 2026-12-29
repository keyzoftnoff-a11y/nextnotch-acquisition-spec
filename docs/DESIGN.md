# Interface, Ergonomie Anti-Friction & Direction Visuelle — NextNotch OS V2

## 1. Ordre des priorités (NE PAS INVERSER)
1. **D'abord les mécanismes qui font entrer de l'argent** : backend fiable, vrais adaptateurs (Registre FR, Treg, Jev, Jev SEO, Monid, FreeAPI, Shorts Factory, Brain/T3), parcours d'acquisition, cold call, vente, contenu et livraison.
2. **Ensuite le design & polish en fin de chantier** : ne pas cramer la majorité des agents ou des tokens sur le visuel, mais livrer un produit **vraiment beau, moderne et fluide** — **jamais** le CSS brut/administratif de la V1 (`#0f766e` / vanilla DOM bricolé).

## 2. Stack UI moderne (léger en RAM, rapide à bâtir)
- Remplacer l'UI vanilla JS de la V1 par **React 19 + TypeScript + Vite + Tailwind CSS v4** + primitives accessibles (**Radix UI / shadcn**, **Lucide Icons**, **TanStack Table**, **`cmdk`**, **Recharts** uniquement sur données réelles), compilé en bundle statique `ui-dist/` servi directement par le serveur local Node (`127.0.0.1:4173`).
- **Faible RAM** : aucune 3D chargée en mode travail ; **Brain Galaxy** et **Agent Floor** sont chargés en `React.lazy` uniquement à l'ouverture de leur vue et totalement démontés en quittant.

## 3. Ergonomie anti-friction & guidage intelligent (cœur du produit)
Conçu pour quelqu'un qui procrastine dès qu'il y a trop de friction ou trop de fenêtres à ouvrir pour prospecter :
- **Zéro mur de 20 widgets** : **5 espaces principaux** (`Aujourd'hui`, `Acquisition`, `Vente`, `Contenu`, `Livraison`) accessibles via raccourcis non-conflictuels navigateur (**`Alt+1`–`Alt+5`** ou séquence **`G` puis `A/P/V/C/L`** façon Linear, **jamais `⌘1`–`⌘5`** qui changent d'onglet dans Chrome/Safari) + palette `⌘K` / `Ctrl+K`, avec des **sous-onglets intelligents** à l'intérieur de chaque espace pour guider étape par étape sans noyer l'écran.
- **L'action devant soi immédiatement** :
  - **Aujourd'hui** : 1 priorité dominante + 2 suivantes déjà prêtes (cause, contexte, temps), 1 bouton principal pour démarrer un bloc 25 min (ajustable, pause/reprise), brief Friday importé, retour après interruption en ≤2 clics.
  - **Cold Call tout-en-un** : numéro en gros (`tabular-nums`) + clic copie/tel, preuve observable du prospect, **script d'ouverture et réponses aux objections juste sous les yeux**, notes rapides et **8 issues clavier figées** (`1` pas de réponse · `2` message vocal · `3` rappeler · `4` veut des infos · `5` intéressé · `6` rendez-vous · `7` refus · `8` ne plus contacter/opposition — **strictement désactivées quand le focus est dans un champ texte/textarea** et avec confirmation explicite sur `7`/`8`) qui enregistrent et enchaînent automatiquement sur le prospect suivant. Tout est lié sur le même écran, zéro onglet à chercher.
  - **Acquisition → Vente → Contenu → Livraison** : chaque fiche relie directement le **contexte (Brain)**, la **data/preuves (audit 390px, 3 priorités, historique)** et **l'exécution (mini-composeur vers le bon thread T3/ORCH + Preview Studio desktop/mobile/plein écran)** dans un tiroir latéral persistant.
- **États honnêtes** : composants clairs pour `demo`, `vide`, `offline`, `partial`, `blocked`, `failed`, `stale`, `waiting_approval`, `quota`, `no_key`.
- Ne jamais présenter l'app comme un outil médical/TDAH ; concevoir simplement le chemin le plus court, clair et sans bruit possible (principes [W3C user focus](https://www.w3.org/WAI/WCAG2/supplemental/objectives/o5-user-focus/)).

## 4. Liberté créative & niveau visuel attendu (ne pas se brider, ne pas locker)
**Ne pas verrouiller une palette rigide ni copier une interface existante.** Laisser l'agent UI proposer une vraie identité NextNotch originale, moderne et mémorable qui donne envie d'ouvrir l'OS chaque matin — en visant le niveau de finition des meilleurs cockpits modernes :
- **Ce qu'il est possible de faire (ambition visuelle sans bride)** :
  - **Cockpit sombre haute précision par défaut** (+ mode clair propre en toggle 1-clic) : surfaces sombres profondes avec vraie hiérarchie (bordures fines, touches HUD/télémétrie discrètes ou verre fumé parfaitement lisible si maîtrisé, contraste WCAG AA garanti).
  - **Typographie expressive & nette** : polices locales `Geist` + `Geist Mono` (déjà vendored dans `vendor/agent-office/web/assets/`) avec chiffres tabulaires et possibilité d'une touche éditoriale/signature sur le titre ou la marque.
  - **Accents maîtrisés** : une couleur d'action forte et élégante (touches bordeaux/crimson ou accent signature cohérent, jamais du vert canard administratif ni un sapin de Noël), états sémantiques sobres (vert confirmé, ambre attente, rouge refus/erreur, gris inconnu).
  - **Vues riches mais rangées** :
    - Vue **Équipe / Agents** façon organigramme propre des vrais orchestrateurs/agents locaux (rôle, skills disponibles, état réel, bouton direct vers le thread T3 — jamais d'agents inventés).
    - Vue **Pilotage / Vue d'ensemble** avec vrais chiffres clés et mini-courbes sobres (uniquement si données réelles).
    - Vue **Immersion à la demande** (Brain Galaxy lumineuse & fluide + Agent Floor 3D) quand l'utilisateur veut prendre du recul ou se détendre — jamais imposée sur l'écran de cold call.
- **Ce qui est interdit** : le rendu HTML/CSS brut de la V1 (`#0f766e`), les cartes grises plates sans hiérarchie, le texte illisible sur fond chargé, les animations qui ralentissent le clic, ou le gaspillage de tokens sur des effets gratuits.

## 5. Voix locale (demandée en V2 — push-to-talk vers l'agent, 0 coût LLM déterministe)
Push-to-talk explicite (`whisper.cpp` Apple Silicon / Apple on-device si disponible, jamais écoute continue) + lecture vocale via macOS `say` / `AVSpeechSynthesizer` pour pouvoir parler à son agent et recevoir une réponse vocale. Commandes déterministes = SQL/templates locaux (0 appel LLM) ; questions sémantiques routées vers le bon agent/thread T3. Transcription modifiable avant action ; aucune action irréversible sans validation humaine. Si non testable hors Mac : adaptateur + tests contractuels + smoke Mac, statut `NON VÉRIFIÉ`.

## 6. Vérification visuelle pragmatique en fin de chantier (1 passe ciblée)
En fin de build (après que le backend et les parcours métier tournent), un vérificateur indépendant ouvre les écrans clés dans Playwright (`1440×900` dark/light + `390×844` mobile), enregistre les captures dans `RELEASE/screenshots/` (Aujourd'hui, Acquisition, Focus Cold Call, Pipeline, Contenu, Livraison/Preview Studio, Agents/Connecteurs, Immersion), vérifie clavier/focus/reload/3D unmount et corrige **en une passe de polish ciblée** tout défaut visuel réel (chevauchement, contraste faible, look brut V1, friction UX). Consulter [Impeccable](https://github.com/pbakaus/impeccable) pour les règles produit (hiérarchie, spacing, polish) sans sur-dépenser en tokens.
